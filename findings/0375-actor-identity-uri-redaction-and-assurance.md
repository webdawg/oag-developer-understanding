# 0375 — Actor `identity_uri` redaction: local tombstone, rebuild reapplication, and the post-redaction assurance drop

Claim `B-0375`: `GraphService::redact_actor_identity_uri` is an
Admin-gated **local operator tombstone**, not an event. Under
`BEGIN IMMEDIATE`, it rejects a repeat with
`ActorAlreadyRedacted`, blanks only `actors.identity_uri` (0 rows
means the actor is `NotFound`), inserts a
`actor_identity_uri_redactions(actor_id, redacted_at, reason)`
tombstone with no foreign key to `actors`, and commits. The tombstone
is excluded from `clear_projection_tables`; `rebuild_projection`
wipes and replays the event log (restoring the original URI from
`ActorDeclarePayload`) and then reapplies every outstanding actor
redaction, returning `actor_redactions_reapplied`. The public key,
name, actor type, key-derived actor id, API keys, assertions, and
evidence are untouched; only the descriptive identity URI is blanked.
Because `identity_assurance_score` reads the post-redaction actor
row, a key+URI actor drops 1.0 -> 0.7, a URI-only actor 0.3 ->
0.0, and a key-only/bare actor is unchanged; the mean across the
edge's distinct actors changes. The original URI remains in the
immutable event log and in other peers' copies; the redaction is
local-only and is not an erasure from the log or from an earlier
backup. The spec/17 explicitly predicts the assurance drop as an
expected side effect and says the redaction is local-only.

## Why it matters

The actor redaction is often described as "deleting" the URI. The
code is more precise: it blanks the local projection field and keeps
a durable tombstone so a rebuild does not resurrect the URI from the
immutable `ACTOR_DECLARE` event. The event log and replicated
copies are unchanged. The assurance signal is not a separate stored
score; it is recomputed from the actor row, so redaction changes it
indirectly. The public key remains, so the actor stays the same
key-derived actor and its API keys/assertions remain; the redaction
is a descriptive-metadata/ranking change, not an authorization
removal. The tombstone/no-FK design exists because the actor table
is wiped and replayed by rebuild; a foreign key would make the wipe
fail. The rebuild's blind reapplication and the later same-key
declaration/INSERT OR IGNORE interaction are the subtle parts.

## Redaction operation

`oag-graph/src/redaction.rs:98-148` and
`oag-storage/src/repo/actors.rs:68-80`,
`oag-storage/src/repo/actor_redactions.rs:1-59`:

1. `redact_actor_identity_uri(auth, actor_id, reason)` requires
   `Permission::Admin` and a reason of at most 2048 bytes
   (`MAX_REASON_LEN`, matching the evidence redaction limit). It
   opens `BEGIN IMMEDIATE` (read-then-write; a deferred transaction
   could hit `SQLITE_BUSY_SNAPSHOT`).
2. It checks `actor_redactions_repo::exists(actor_id)`; a tombstone
   already present returns `GraphError::ActorAlreadyRedacted(actor_id)`
   before touching the actor or inserting anything.
3. It calls `actors::redact_identity_uri`, which is
   `UPDATE actors SET identity_uri = NULL WHERE actor_id = ?`,
   returning whether any row was affected. If 0, the function returns
   `GraphError::NotFound(actor id)` before inserting a tombstone.
   The service has no explicit pre-read of the URI and no
   "already blank" branch; it relies on the update's rows-affected
   for existence. The named tests use an actor with a non-NULL URI;
   the already-NULL case is not covered by those tests.
4. It inserts the tombstone `(actor_id, self.now(), reason)` and
   commits. The blank and tombstone are atomic: if the insert fails,
   the transaction rolls back the blank. The actor must exist at
   redaction time; the tombstone table itself has no foreign key to
   `actors`, and the service does not keep the URI in the tombstone
   (only actor id, time, optional reason).
5. `list_actor_redactions` requires Admin and returns the
   `ActorRedaction { actor_id, redacted_at, reason }` rows. The API
   `GET /api/v1/redactions` and CLI `oag redact list` include them
   alongside evidence redactions and suppressed nodes.

The tombstone table is
`actor_identity_uri_redactions(actor_id BLOB PRIMARY KEY,
redacted_at INTEGER NOT NULL, reason TEXT)` (migration
`0014_actor_identity_uri_redactions.sql:19-23`). The migration
comment explains the missing FK: `actors` is wiped and replayed by
`oag rebuild`, and a FK would make that delete fail for as long as a
tombstone survives; `rebuild_projection` reapplies outstanding
tombstones after replay. The table is excluded from
`clear_projection_tables` (the same durable-operator-decision
category as `redactions` and `search_suppressions`; see
`oag-storage/src/repo/rebuild.rs:1-43`).

## Rebuild reapplication

`oag-graph/src/rebuild.rs:15-82`:

- `rebuild_projection` begins `BEGIN IMMEDIATE`, calls
  `clear_projection_tables` (which deletes the eleven projection
  tables including `actors`, but not
  `actor_identity_uri_redactions`), reads the event log in
  insertion order (`ORDER BY rowid`), and replays every event through
  `oag_events::projector::project`.
- It then lists `redactions_repo::list_all` and reapplies
  `assertions_repo::redact_evidence` for each evidence redaction,
  then lists `actor_redactions_repo::list_all` and reapplies
  `actors_repo::redact_identity_uri` for each actor tombstone.
- It commits and returns `RebuildSummary { events_replayed,
  redactions_reapplied, actor_redactions_reapplied }`. The actor
  redaction count is the number of tombstones, not the number of
  rows actually changed; the reapplication does not check whether
  the actor exists. If an actor row is missing at rebuild (for
  example after a manual/DB operation, though normal redaction
  required it to exist), the `UPDATE` affects 0 rows but the
  tombstone remains and is still counted. The actor table wipe is
  why the tombstone has no FK; the rebuild reapplication is the
  compensating step.
- The event log is not modified. Replaying `ACTOR_DECLARE` inserts
  the actor with the original `identity_uri`; the subsequent
  tombstone reapplication blanks it. Without the tombstone, the
  rebuild would restore the URI. The raw URI remains in
  `events.canonical_payload`; the projection is redacted, not the
  immutable log. The spec/17 says the same for evidence redaction
  (the original bytes remain in the event log; nothing reads them
  back) and the actor section says `identity_uri` is descriptive
  metadata, never cryptographic material, and is not re-verified
  after declaration.

## Assurance interaction

`oag-graph/src/corroboration.rs:144-157,198-203,351-363` and the
`Actor` struct (`oag-core/src/actor.rs:53-65`):

- `identity_assurance_score` depends only on
  `actor.public_key.is_some()` and `actor.identity_uri.is_some()`:
  both 1.0, key only 0.7, URI only 0.3, neither 0.0. There is no
  proof/assurance column. After redaction, the actor row's
  `identity_uri` is NULL, so the score drops by exactly the URI
  tier: a key+URI actor 1.0 -> 0.7; a URI-only actor 0.3 -> 0.0; a
  key-only actor (0.7) or bare actor (0.0) is unchanged. The
  public key/name/type remain, so the actor id/key-derived id and
  API keys/assertions are unaffected.
- `get_edge_corroboration` computes the edge's `identity_assurance`
  as the mean of the per-actor scores across the edge's distinct
  actors (missing actor row 0.0), not a max. The redaction changes
  that actor's contribution and therefore the mean; one redacted
  actor does not necessarily make the whole edge 0.0 unless all
  distinct actors are affected. The human UI formats the edge
  signal to two decimals; the roadmap template displays it; the
  signal is a ranking input, not an authorization gate.
- The spec/17:67-69 explicitly says the one real side effect is
  that an actor with a blanked `identity_uri` and no `public_key`
  scores lower on `identity_assurance_score`, "an expected
  consequence of redaction, not a correctness break." The code's
  read-time score produces exactly that. The actor's public key is
  retained, so a key+URI actor does not drop to 0.0; it drops to the
  key-only 0.7. Only a URI-only actor drops to 0.0.

## Surfaces, repeat/unknown/admin behavior, and local-only scope

- CLI: `oag redact actor-identity-uri <id> [--reason] --force`
  (`oag-cli/src/commands.rs:606-625`) requires `--force`; without it
  it bails with a warning that the redaction permanently blanks the
  local `identity_uri`, cannot be undone by any command, and cannot
  reach copies already replicated to other peers. It uses
  `cli_admin_auth()` (synthetic Admin) and prints
  `redacted identity_uri for actor <id>`. `oag redact list`
  (`commands.rs:627-639`) includes `actor_redactions` alongside
  `redactions` and `suppressed_nodes`. The `--force` flag is a
  human/muscle-memory guard, not the security boundary; `admin` is.
- REST: `POST /api/v1/actors/{id}/redact-identity-uri`
  (`oag-api/src/lib.rs:104-107`, handler
  `oag-api/src/redaction.rs:56-66`) requires `admin`; it calls the
  same service and returns `{status:"accepted"}` on success. There
  is no `--force` step on the API/MCP path; the spec/17 says admin
  is the deliberate single-call boundary. The repeat call returns
  the typed `ActorAlreadyRedacted` (the spec/17 documents a 409 for
  a repeat; the service error is the typed enum), an unknown actor
  returns `NotFound`, and a non-admin key returns `PermissionDenied`.
  The spec/17 tests include the API repeat/409, unknown, and
  non-admin cases and the MCP equivalents.
- `GET /api/v1/redactions` (`oag-api/src/redaction.rs:41-54`) and
  `oag redact list` return the combined
  `{redactions, suppressed_nodes, actor_redactions}` view. The MCP
  `graph_redact_actor_identity_uri`/`graph_list_redactions` surface
  is documented in spec/17:117-131 and its tests; the shared business
  logic is the `GraphService` method above.
- Local-only: the service touches only this peer's SQLite database.
  It does not write a redaction event, broadcast a tombstone, or
  tell peers to stop relaying. The original URI remains in the
  `ACTOR_DECLARE` event log and in other peers' copies; the CLI
  warning says an immutable distributed log cannot promise removal
  from replicated copies. The spec/17 says the same and notes that
  backups contain everything not redacted; redacting after taking a
  backup does not retroactively redact the backup.
- Repeat: the tombstone makes a second redaction a typed
  `ActorAlreadyRedacted`, not a silent no-op and not a second
  tombstone. There is no unredact command. The actor's URI stays
  NULL and the tombstone/reason/time remain. The spec/17 calls the
  actor redaction permanent, like evidence redaction.
- Unknown/non-admin: unknown actor -> `NotFound` before any tombstone
  (the update affects 0 rows); non-admin -> `PermissionDenied` before
  the transaction; both leave the database unchanged.
- Actor with an already-NULL URI: the code has no explicit
  "already blank" branch; it relies on the update's rows-affected
  for existence and does not pre-read the URI. The named tests use a
  non-NULL URI. Whether an existing NULL-URI row yields an affected
  row (and a tombstone) or a zero-row update (and `NotFound`) is a
  SQLite rows-affected detail not covered by the named tests; do not
  assume the redaction succeeds without executing it. This is an
  `Unknown`/small edge, not a documented guarantee.
- Later same-key declaration with a new URI: the actor row exists
  (with URI NULL after redaction). A later `ACTOR_DECLARE` with the
  same public key derives the same key-based actor id and the
  projector's `INSERT OR IGNORE` ignores the new row, so the new
  URI is not applied; the redacted actor row and tombstone remain.
  The new declaration event commits, but the projection does not
  restore the URI. This follows from the key-derived id, the
  `INSERT OR IGNORE` projector, and the permanent tombstone; it is
  `Inferred` from those code facts (no synthetic redaction-plus-
  redeclaration test was executed). A new actor id (different key or
  no key) is a different actor and is not affected.
- Rebuild with a missing actor row: the tombstone remains, the
  `UPDATE` affects 0 rows, and the summary still counts
  `actor_redactions_reapplied`. There is no FK to enforce the actor
  at rebuild; the service's existence check only applies at redaction
  time. This is an edge of the no-FK design; normal redaction
  requires the actor to exist.

## What is durable, rejected, and left behind

Durable:

- The local actor row's `identity_uri` is NULL; the tombstone
  `(actor_id, redacted_at, reason)` is committed. The public key,
  name, actor type, actor id, API keys, assertions, and evidence
  remain. The event log still contains the original URI in the
  `ACTOR_DECLARE` payload. The tombstone is excluded from the
  projection wipe and is reapplied after every rebuild, so the
  projection stays redacted. The count `actor_redactions_reapplied`
  reports the tombstone count.
- A backup taken before the redaction contains the original URI and
  the pre-redaction actor row; a backup taken after contains the
  redacted row and the tombstone. Redacting after a backup does not
  alter the backup. Other peers that received the `ACTOR_DECLARE`
  event retain the URI; there is no distributed redaction.

Rejected / left behind:

- Repeat redaction -> `ActorAlreadyRedacted`; no second tombstone,
  no unredact. Unknown actor -> `NotFound`; no tombstone. Non-admin
  -> `PermissionDenied`; no change. Actor exists but URI is NULL ->
  the redaction still succeeds and creates a tombstone (the code
  does not require a non-null URI). Actor missing at rebuild -> the
  tombstone remains and the update affects 0 rows, but the summary
  counts the tombstone; the actor table is already missing it.
- The original event-log URI and other peers' copies remain; the
  local projection is redacted. A later same-key declaration with a
  new URI is ignored at the actor row (`INSERT OR IGNORE`), so it
  does not restore the URI; the new event commits but the redacted
  actor/tombstone remains. A new actor id is a different actor.

## Evidence labels

- `Implemented`: the Admin/reason-limit/`BEGIN IMMEDIATE`/exists-
  then-blank/then-insert-then-commit service flow, the typed repeat/
  unknown/non-admin errors, the no-FK tombstone table and exclusion
  from `clear_projection_tables`, the rebuild replay + reapplication
  and `actor_redactions_reapplied` count, the post-redaction
  assurance tiers/mean, the local-only/no-event-log/no-other-peer
  scope, and the CLI/API/CLI-list surfaces. Source-level facts only;
  no target test, server, migration, or client was run.
- `Inferred`: that a later same-key declaration with a new URI is
  ignored and does not restore the redacted actor row (the
  key-derived id, `INSERT OR IGNORE`, and permanent tombstone
  imply it; no redaction-plus-redeclaration test was executed); and
  that the rebuild's blind reapplication counts a tombstone even if
  the actor row is missing (the code lists all tombstones and calls
  the update without an existence check; the normal redaction path
  required the actor). The spec/17's assurance-drop prediction is
  `Documented intent`/consistent with the implemented
  read-time score.
- `Unknown`: whether an actor whose URI is already NULL should be
  rejected or still tombstoned (the named tests do not cover the
  already-NULL case; the service has no explicit blank-URI branch);
  whether a later same-key declaration
  should be rejected or allowed to conflict with the redaction;
  whether the no-FK/blind-rebuild behavior is intended for a missing
  actor; and whether the local-only scope is the intended privacy
  boundary (the spec/17 says it is, and the CLI warning states it).

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0375a | Admin/redaction service flow, blank-only update, tombstone insert, atomic commit, typed errors | `oag-graph/src/redaction.rs:98-148`; `oag-storage/src/repo/actors.rs:68-80`; `oag-storage/src/repo/actor_redactions.rs:1-59`; `0014_actor_identity_uri_redactions.sql:1-23` |
| B-0375b | Rebuild wipe/replay and reapplication, no FK/durable-table exclusion, summary count | `oag-graph/src/rebuild.rs:15-82`; `oag-storage/src/repo/rebuild.rs:1-43` |
| B-0375c | Presence-based assurance tiers/mean and the spec/17 predicted side effect | `oag-graph/src/corroboration.rs:144-157,198-203,351-363`; `spec/17-redaction-and-suppression.md:52-95`; `oag-core/src/actor.rs:53-65` |
| B-0375d | CLI/API/list surfaces, --force/local-only warning, repeat/unknown/admin tests | `oag-cli/src/commands.rs:606-639`; `oag-api/src/lib.rs:95-107`; `oag-api/src/redaction.rs:41-66`; `spec/17-redaction-and-suppression.md:102-155`; `oag-graph/src/redaction.rs:501-595` |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0374 documented the actor declaration/proof and the
presence-based `identity_assurance` signal. This finding closes the
actor identity-URI redaction path: the Admin/local tombstone, the
blank-only update and no-FK durable table, the rebuild reapplication
after replay, the original URI remaining in the event log/other
peers/backups, the post-redaction assurance drop (1.0 -> 0.7 or
0.3 -> 0.0), the repeat/unknown/admin behavior, and the later
same-key declaration/INSERT OR IGNORE edge. No source head moved;
the revision table is unchanged.

## Next investigation

Named next file/symbol: the evidence redaction and search-suppression
path — `GraphService::redact_evidence`, `redactions_repo`,
`suppress_node_from_search`/`unsuppress_node_from_search`,
`search_suppressions_repo`, and how redacted evidence still contributes
to `evidence_strength`/corroboration and how suppression is applied as
a live search filter, including the rebuild reapplication counts.
