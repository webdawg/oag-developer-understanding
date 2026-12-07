# 0373 — Actor API keys: hash-only issuance, CLI-only management, duplicate/revoke semantics, and the spec/code mismatch

Claim `B-0373`: the implemented `ACTOR_KEY_ADD`/`ACTOR_KEY_REVOKE`
events are **API-key grant/revoke events**, not actor signing-key
updates. The add payload is `actor_id` + the BLAKE3 hash of a raw API
key + a permission list; the projector inserts an `actor_keys` row
(`key_hash` primary key, `actor_id` foreign key, permissions JSON,
`created_at`, `revoked_at` null). The raw key is generated once by
`GraphService::create_key` as `oagk_` + 32 random bytes hex, hashed
with BLAKE3, and returned once; only the hash is stored or signed.
The actor's own Ed25519 public key/possession proof is a different
mechanism in `ActorDeclare`/`PublicKeyProof`, not part of
`ActorKeyAdd`. The spec/docs event table's
"`ACTOR_KEY_ADD` = actor id + public key + possession proof; updates
the actor's `public_key`" is stale/misleading for the code; the
`spec/09` API-keys section matches the implementation. Key management
is CLI/data-dir-trust only; the projector does not re-check the CLI's
active-key or actor authorization for a remotely ingested add/revoke
event. A duplicate key hash is a hard primary-key failure and rolls
back; a revoke of an unknown/already-revoked key is a committed no-op
in the projector (while the CLI pre-check errors before committing);
a revoke that precedes its add in replay order silently no-ops and a
later add can leave the key active; and the projector ignores the
revoke payload's `actor_id`, revoking by key hash alone.

## Why it matters

A developer reading the spec table may expect `ACTOR_KEY_ADD` to
register or rotate an actor's Ed25519 signing key and a possession
proof to bind it. The code does something narrower and more
credential-like: it mints a bearer API key for an existing (or newly
declared) actor, stores only its BLAKE3 hash, and grants explicit
permissions. The actor signing key/proof is a separate
`ACTOR_DECLARE` path. That distinction changes the trust model: an
API key is a bearer secret shown once, not a long-term signing key;
the event contains only the hash, so the key cannot be recovered from
the log; and the projector's authorization is the origin's signature
plus the actor/foreign-key constraints, not the CLI's
active-key/ownership checks. The duplicate and revoke ordering edges
matter operationally: a re-add is not an update, a revoke of an
unknown/already-revoked key is silently accepted by the remote path
but rejected by the CLI, and a revoke-before-add in a replayed log
leaves the key active.

## Local/CLI flow

### `oag key create` / `key_create`

`oag-cli/src/commands.rs:721-761` and `main.rs:481-521,689-698`:

- `key_create` parses `--actor-type`, optional `--name`,
  repeatable `--permission` values (each parsed with
  `Permission::parse`; an unknown permission is an error before any
  commit), optional `--public-key`/`--key-proof` (both-or-neither;
  the public key must be 32 bytes and the proof 64 bytes), and an
  optional `--identity-uri`.
- It calls `graph.declare_actor(actor_type, name, identity_uri,
  public_key_proof)`, which validates the proof over the exact
  actor type/name/identity URI and commits an `ACTOR_DECLARE`.
  Without a public-key proof, the actor id is derived from the
  declaring event id (a new actor per call); with a verified proof,
  the actor id is key-derived and repeated declarations with the same
  key dedupe to the same actor id. The command does not accept an
  existing actor id; it declares/derives the actor as part of key
  creation.
- It then calls `graph.create_key(actor_id, permissions)` and prints
  `actor_id` and `api_key` (the raw key), with the note that only the
  hash is stored. There is no `--actor <id>` option for minting a key
  for an already existing actor through this CLI; the
  `GraphService::create_key` library method is the way to do that
  from an embedder.
- The spec/09 API-keys section (`spec/09-authentication-and-
  authorization.md:6-16`) says keys are created locally via
  `oag key create`, bound to one actor and explicit permissions, only
  the BLAKE3 hash is stored, and key management is CLI-only with no
  REST/MCP surface. The CLI's actor declaration/derivation step is
  part of the command; the spec's "bound to one actor" is satisfied,
  but the command is actor-creating/deriving rather than a direct
  existing-actor key-minting command.

### `GraphService::create_key` and `GraphService::revoke_key`

`oag-graph/src/service.rs:286-354`:

- `create_key` generates `raw = oag_crypto::random_bytes_32()`,
  formats `oagk_{hex}`, computes `blake3::hash(raw_key.as_bytes())`,
  and commits `ActorKeyAdd { actor_id, key_hash, permissions }` via
  `commit_local_event`. It returns the raw key exactly once. The raw
  key is not in the event payload or the database; only the BLAKE3
  hash and the typed permission list are. The doc says the raw key
  is shown once and only its hash is persisted (spec section 57).
- `revoke_key` decodes the hex hash, requires 32 bytes, acquires a
  connection, calls `find_active_key`, and returns
  `GraphError::NotFound` if there is no active key (unknown or
  already revoked). If active, it commits
  `ActorKeyRevoke { actor_id: existing.actor_id, key_hash }` and
  returns `Ok(())`. The CLI `key_revoke`
  (`commands.rs:770-775`) prints "revoked key {hash}" only after
  `GraphService::revoke_key` succeeds; `key_list`
  (`commands.rs:763-768`) prints the `ApiKeyInfo` JSON for every
  key (hash, actor, permissions, created, revoked). The CLI help
  (`main.rs:515-520`) says revoke takes the hash `oag key list`
  shows. The GraphService doc says key management is a data-dir-
  filesystem-trust CLI operation, same as backup/rebuild, not a
  REST/MCP surface; the API tests call `graph.create_key` directly
  for bootstrap keys, not through an HTTP route.

### The projector and repo

`oag-events/src/projector.rs:385-423`,
`oag-storage/src/repo/actors.rs:135-155,228-239`, and the schema
`0001_init.sql:84-92`:

- `project_actor_key_add` parses the actor id, decodes the key hash
  as 32 bytes, filters the permission strings with
  `Permission::parse(...).filter_map(...)` (unknown strings are
  dropped, not rejected), and calls `actors::create_key` with the
  filtered permissions and the event `created_at`.
- `actors::create_key` is a plain `INSERT INTO actor_keys
  (key_hash, actor_id, permissions, created_at) VALUES (...)`. The
  schema makes `key_hash` the primary key and `actor_id` a foreign
  key to `actors`; `revoked_at` is nullable and starts null. The raw
  key is not stored. The projector does not check the actor exists;
  the foreign key does. It does not check for an existing key hash;
  the primary key does.
- `project_actor_key_revoke` decodes only the key hash (it does not
  parse or use the payload `actor_id`) and calls
  `actors::revoke_key`, which is
  `UPDATE actor_keys SET revoked_at = ? WHERE key_hash = ? AND
  revoked_at IS NULL`, returning whether a row changed. The projector
  ignores the boolean and returns `Unit`. So a revoke of an unknown
  or already-revoked key is a committed no-op: the event, the origin
  head, and the transaction commit, but the key row is unchanged.
  The payload `actor_id` is not used by the projector at all; the
  key hash is the only projection key. The CLI path avoids this
  no-op by pre-checking `find_active_key` and returning `NotFound`
  before committing, so the CLI never creates a no-op revoke event
  for an unknown/already-revoked key.

A remote `ACTOR_KEY_ADD`/`ACTOR_KEY_REVOKE` event is ingested by
`ingest_remote_event` after the origin signature/chain checks; the
projector then applies it. The ingest does not check acting-actor
permissions or key ownership; the projector does not either. The
local CLI's `find_active_key` pre-check is not part of the projector.
The local CLI/data-dir trust is the key-management boundary; a
remote origin that can sign a valid `ACTOR_KEY_ADD`/`ACTOR_KEY_REVOKE`
event can add a key to any existing actor (subject to the new key-hash
PK and the actor FK) or revoke an active key by hash (subject to the
conditional update). The spec/09 CLI-only posture describes the local
operator surface, not a remote authorization check in the projector.

## Duplicate, ordering, and failure behavior

- **Duplicate add (same key hash, any actor):** `create_key` is a
  plain `INSERT` with `key_hash` primary key. The second insert
  fails the primary key, so the transaction rolls back: the event,
  projection, and origin head are not committed. The old key row,
  its actor, and its permissions remain. The projector does not
  update or merge permissions. A key can be added only once; re-adding
  the same raw key/hash is not supported. A new raw key produces a
  new hash and a new row. Because the hash is globally unique, a key
  cannot be re-attributed to another actor; the old row remains. The
  local `GraphService::create_key` returns the storage error; the
  remote ingest returns the error and does not advance the origin
  head. The projector's actor FK requires the target actor to exist;
  an unknown actor id fails the foreign key and rolls back. The
  CLI's `key create` declares/derives the actor first, so its normal
  path has an actor; it does not check for an existing key hash
  before committing, but it mints a new raw key/hash each time.
- **Add with unknown permission strings (remote/JSON event):** the
  projector's `filter_map` drops unparseable permissions. A list of
  all-unknown permissions creates a key with `[]`; a mixed list
  creates a key with only the recognized permissions. The CLI
  validates every permission and errors on an unknown one before
  committing, so the local command does not silently reduce
  permissions. `find_active_key` also filters unknown strings when
  authenticating, so a stored/corrupt row with unknown strings would
  have reduced permissions at use time. The spec/docs do not
  explicitly state whether remote unknown permissions should be
  rejected or dropped; the code drops them.
- **Revoke unknown/already revoked (projector path):** the conditional
  update affects zero rows; the projector ignores the bool and
  commits the event/origin head as a no-op. The key row remains
  listed with its original `revoked_at` (the first successful
  revoke's event time) and is excluded by `find_active_key`. A new
  revoke event with a new event id for an already-revoked key is
  therefore a committed no-op, not a stored second revocation time.
  A replay of the same event id is `AlreadyKnown` at the ingest and
  is not re-executed. The CLI `key_revoke` pre-checks active and
  returns `NotFound`, so the CLI does not create this no-op event.
- **Revoke before add in replay/ingest order:** the conditional
  update finds no active key yet and zero-rows; the projector ignores
  it; a later `ACTOR_KEY_ADD` for the same hash inserts the key as
  active. The earlier revoke remains in the event log but has no
  effect on the final projection. This is a cross-event ordering
  hazard, not a foreign-key failure, because the revoke does not
  require the key to exist. The local CLI normally creates the add
  before the revoke, and a single local chain is ordered; the hazard
  is a replay/ingest where a revoke event from another origin is
  applied before the add. The rebuild replays the event log in
  insertion order (`ORDER BY rowid`, 0365/0370), so a log that
  literally contains the revoke before the add would leave the key
  active. The code does not detect or reject this ordering. This is
  `Inferred` from the code path; no synthetic out-of-order log was
  executed.
- **Revoke actor-id mismatch:** the projector ignores the payload
  `actor_id` and revokes by hash. A remote revoke event carrying a
  different actor id for the same key hash still revokes the key. The
  local CLI fills the actor id from the active key; the event still
  includes it for audit/canonicalization, but the projection does not
  use it. There is no ownership or admin check in the projector. The
  only gate for a remote event is the origin signature/chain and the
  operator's trust in that origin; the CLI's active-key/actor
  context is not re-applied.
- **Rebuild/order and raw-key recovery:** `actor_keys` is a projection
  table included in `clear_projection_tables` (0365), and the rebuild
  replays the event log in insertion order through the projector.
  The CLI test `key_revoke_deactivates_the_key_and_survives_rebuild`
  (`oag-cli/src/commands.rs:1299-1331`) creates an actor/key, revokes
  it, confirms the raw key no longer authenticates, confirms the key
  is still listed with `revoked_at` set, rebuilds, and confirms the
  revocation survives (the replayed `ACTOR_KEY_REVOKE` sets
  `revoked_at` again; the raw key is not needed). The raw key is not
  in the event, so it cannot be recovered from the log; the hash and
  permissions are. A duplicate add or unknown-actor add rolls back;
  an unknown/already-revoked revoke via the projector is a committed
  no-op; a revoke-before-add ordering leaves the key active; a
  revoked key's `revoked_at` is not updated by later no-op revokes.

## Spec/code distinction and the event-table mismatch

The implemented event is an API-key grant/revoke:

- `ActorKeyAddPayload` (`oag-events/src/payload.rs:127-131`) is
  `actor_id`, `key_hash`, `permissions`. It has no public key and no
  possession proof. The projector
  (`projector.rs:385-403`) calls `actors::create_key`, which inserts
  into `actor_keys` (schema `0001_init.sql:84-92`), not
  `actors.public_key`. The raw API key is generated in
  `GraphService::create_key` (`service.rs:289-309`) and returned once;
  only its BLAKE3 hash is in the event and table.
- The actor's Ed25519 public key/possession proof is
  `ActorDeclarePayload` (`payload.rs:119-124`, with an optional
  `public_key`) plus the `PublicKeyProof` argument to
  `GraphService::declare_actor` (`service.rs:231-284`), which verifies
  `sign_with_domain(signing_key, "OAG:ACTOR_KEY_PROOF:v1:",
  canonical_json_bytes({actor_type, name, identity_uri}))`. That is
  the `ACTOR_DECLARE` path; the `spec/09` "Actor key proofs" section
  (`spec/09:41-50`) describes it. The `ACTOR_KEY_ADD` event does not
  carry or verify that proof, and it does not update
  `actors.public_key`.
- `spec/02-event-protocol.md:132` and
  `docs/event-protocol.md:114` say `ACTOR_KEY_ADD` is "actor id +
  public key + possession proof" and "Updates the actor's
  `public_key`." That does not match the implemented payload,
  projector, or table. It conflates the API-key add with the actor
  declaration/proof. The `spec/09` API-keys section (`09:6-16`) is
  the accurate description: BLAKE3 hash only, `oag key create`/
  `list`/`revoke`, CLI-only, no REST/MCP. The `docs/event-protocol`
  `ACTOR_KEY_REVOKE` row (actor id + key hash) matches the payload,
  but the projector uses only the hash; the actor id is not an
  authorization check.
- The `spec/09` "bound to one actor" language is satisfied by the
  `key create` flow's declared/derived actor, but the CLI does not
  mint a key for an existing actor id; the library
  `GraphService::create_key(actor_id, permissions)` does. The spec
  does not describe a dedicated existing-actor key command, so this
  is a scope/UX gap rather than a direct contradiction. The spec/09
  CLI-only/no-REST-MCP statement matches the GraphService doc and
  the absence of key-management routes; the API tests construct keys
  directly for bootstrap, not via HTTP.
- The `ACTOR_KEY_REVOKE` event includes `actor_id` in the payload,
  but the projector ignores it; the spec/docs row says actor id +
  key hash. The code's projection uses the hash. The actor id is
  still part of the signed canonical event and the event log, so it
  is audit data, but it is not an ownership/authorization check.

## What is durable, rejected, and left behind

Durable:

- A successful add commits the event, the `actor_keys` row
  (key hash, actor, filtered permissions, created_at, revoked_at
  null), and the origin head. The raw key is returned once by the
  CLI/library and is not stored; only the hash is durable. The key
  row is a projection and is rebuilt from the add event.
- A successful revoke of an active key commits the revoke event and
  sets `revoked_at` to the revoke event's `created_at`; the key row
  remains (listed by `oag key list`) but no longer authenticates.
  The raw key is not needed for revocation. The revocation survives
  rebuild because the revoke event replays after the add and sets
  `revoked_at` again (CLI test).
- A duplicate add rolls back the whole transaction; no key row or
  event is committed. An unknown-actor add fails the actor FK and
  rolls back. A malformed hash length/hex is rejected before the
  commit by the payload/projector or CLI. An unknown permission in
  the CLI is rejected before commit; in a remote/JSON add, unknown
  permissions are silently dropped and the key is created with the
  reduced permission set.
- A revoke of an unknown/already-revoked key through the projector
  commits the event/origin head but changes no key row (the CLI
  instead errors before commit). A revoke-before-add in replay order
  no-ops and a later add leaves the key active; the earlier revoke
  remains in the log. A remote revoke with a mismatched actor_id
  still revokes by hash; the actor_id is not enforced.

Rejected / left behind:

- A duplicate key hash is a hard primary-key failure and rollback,
  not an update/merge; the old key and permissions remain. A key
  cannot be re-added under a different actor because the hash is the
  global primary key.
- A revoke of an unknown/already-revoked key is a committed no-op in
  the remote/projector path; the CLI pre-check makes the CLI path
  error instead. The key row is not deleted; it remains auditable
  with `revoked_at`.
- A revoke before its add leaves the key active after the later add;
  the earlier revoke event is not retried or reapplied. The projector
  does not detect this ordering.
- A revoked key remains in `list_keys` with `revoked_at` set; it is
  not removed. A raw key cannot be recovered from the database or
  the event log; only the hash and permissions are stored.

## Evidence labels

- `Implemented`: the payload shapes, the raw-key generation/BLAKE3
  hash/return-once behavior, the projector's permission filter and
  actor-key insert/revoke conditional update, the repo's plain insert
  and boolean revoke, the schema PK/FK/nullable `revoked_at`, the
  CLI create/list/revoke flow and its actor declaration/derivation,
  the CLI pre-check `NotFound` for unknown/already-revoked, the
  rebuild test, and the spec/docs event-table mismatch. Source-level
  facts only; no target test, server, migration, or client was run.
- `Inferred`: that a revoke-before-add in replay/ingest order leaves
  the key active (the conditional update and projector ignore the
  bool; not executed with a synthetic out-of-order log); that a
  remote trusted origin can add/revoke keys for any existing actor
  subject to the PK/FK and the origin signature (the projector has
  no ownership/permission check; not executed as a remote event
  test); and that the CLI's active-key pre-check is not replicated
  in the projector.
- `Unknown`: whether the spec's "public key + possession proof"
  `ACTOR_KEY_ADD` description is intended for a future key type or is
  stale; whether a dedicated existing-actor key-create command is
  intended; whether remote unknown permissions should be rejected
  rather than dropped; whether the revoke payload `actor_id` should
  be enforced for ownership; and whether the event table/spec should
  be corrected in the source repositories (this repository only
  documents the code behavior and the mismatch).

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0373a | API-key payload shapes, hash-only generation, projector create/revoke, repo plain insert/conditional revoke/boolean, schema PK/FK/nullable revoked_at | `oag-events/src/payload.rs:119-142`; `oag-events/src/projector.rs:385-423`; `oag-storage/src/repo/actors.rs:135-155,162-239`; `oag-storage/migrations/0001_init.sql:84-92`; `oag-graph/src/service.rs:286-354` |
| B-0373b | CLI create/list/revoke, actor declaration/derivation, active-key pre-check, rebuild test, no REST/MCP key-management surface | `oag-cli/src/commands.rs:721-775,1299-1339`; `oag-cli/src/main.rs:481-521,689-698`; `oag-graph/src/service.rs:316-354`; `oag-api/src/tests.rs:33-110` |
| B-0373c | Spec/API-keys section vs. event-table mismatch and actor-key-proof section | `spec/09-authentication-and-authorization.md:6-50`; `spec/02-event-protocol.md:121-139`; `docs/event-protocol.md:103-119` |
| B-0373d | Rebuild replay and actor_keys projection boundary | findings 0365/0370; `oag-storage/src/repo/rebuild.rs:1-44`; `oag-cli/src/commands.rs:1299-1331` |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0370 documented the repo write functions and the actor-key
plain-insert/conditional-revoke duplicate edges. Finding 0372
documented the fork lifecycle. This finding closes the actor-key
lifecycle: the API-key vs. actor-signing-key distinction, the
hash-only raw key and CLI/data-dir-only management, the duplicate-
add rollback and revoke no-op/ordering semantics, the ignored revoke
`actor_id`, the rebuild-safe replay, and the spec/docs event-table
mismatch. No source head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the actor declaration/key-proof/
`identity_assurance` path — `GraphService::declare_actor`,
`PublicKeyProof`, `sign_actor_key_proof`, the `ActorDeclare` projector
arm and deterministic actor id, the `identity_assurance` ranking
signal, and the `spec/09` proof section — to separate the actor
signing-key lifecycle from the API-key lifecycle documented here.
