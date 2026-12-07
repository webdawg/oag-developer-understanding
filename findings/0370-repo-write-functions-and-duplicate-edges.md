# 0370 — Repo write functions behind the projector: insert-if-missing vs. plain insert, foreign keys, and duplicate/actor-key edges

Claim `B-0370`: the projector's ten arms do not write SQL directly; they
call `oag-storage::repo` functions whose duplicate behavior is
deliberately different. `nodes`, `edges`, `actors`, `event_refs`, and
`events` use `INSERT OR IGNORE` (or an upsert) so a repeated
identifier is a silent no-op that keeps the existing row. The
assertion, evidence, observation, dispute, retraction, supersession,
and actor-key tables use plain `INSERT` with a primary key; a duplicate
event/key id is a hard error. All of these tables have foreign keys in
`0001_init.sql` (`nodes` for edges/aliases, `edges` and `actors` for
assertions, `assertions` for evidence/observations/disputes/retractions/
supersessions, `actors` for observations/disputes/retractions/
supersessions/actor keys), and the pool enables
`foreign_keys = ON`; the projector only auto-creates nodes, not actors.
The practical consequences: a repeated node/edge/actor is silently
kept old, an assertion/evidence/observation/dispute/retraction/
supersession/actor-key with an already-present id or key hash fails and
rolls back the whole commit/ingest transaction, and an assertion or
other row that names an actor (or observer/disputing/retracting actor)
that has not been declared fails its foreign key. The projector's
`ActorDeclare` insert is also `INSERT OR IGNORE`, so a repeated
declaration with the same derived actor id keeps the first actor row
and does not merge its name/type/key/identity URI. A duplicate
`NodeAlias` with the same `(node_id, alias)` but a different type is
also ignored, not updated.

## Why it matters

A developer reading the projector sees a mix of "insert" and
"insert-if-missing" and may assume the event path is uniformly
idempotent. It is not. The projector is only idempotent where the
underlying repo function is, and the commit/ingest caller's event-id
guard (0368/0369) is the main guard for the tables with plain
inserts. The foreign keys add a dependency the projector does not
mention: it creates subject/object nodes and edges automatically, but
it never creates an actor; an assertion, evidence observer, dispute
actor, retraction actor, or supersession actor must already exist.
Replaying an old assertion before its actor declaration fails, even
though both events are valid individually. The actor-key path is
asymmetric: adding a key is a plain insert, so a duplicate key hash is
a failure rather than a no-op or an update of permissions, while
revoking an unknown or already-revoked key is a silent no-op.

## Order of behavior by table

### Nodes and aliases — `oag-storage/src/repo/nodes.rs:74-155`

- `insert_if_missing` executes
  `INSERT OR IGNORE INTO nodes (node_id, node_type, canonical_identifier,
  canonical_uri, name, description, metadata, created_at) VALUES (...)`.
  The schema (`0001_init.sql:41-50`) makes `node_id` the primary key and
  `canonical_identifier` unique. `INSERT OR IGNORE` suppresses a
  primary-key or unique conflict; the function ignores it and returns
  `Ok(())`. It does not update an existing node's type/identifier/name/
  metadata. The projector's `resolve_or_create_node` computes
  `NodeId::from_canonical_identifier(identifier)`, checks
  `get_by_id`, and inserts the `Node` with `NodeType::new(node_type)`
  only if it is absent; it does not update an existing node's type or
  fields. The `NodeType::new` is constructed from the event's
  `subject_type`/`object_type`; if the node exists with a different
  type, the existing row wins and the event's type is not applied.
- `insert_alias` executes `INSERT OR IGNORE INTO node_aliases
  (node_id, alias, alias_type, source_assertion) VALUES (...)`. The
  schema (`0001_init.sql:54-60`) makes the primary key
  `(node_id, alias)` and has a foreign key to `nodes`. The projector's
  `project_node_alias` checks that the node exists, parses the alias
  type, and always inserts `source_assertion: None`. A duplicate
  `(node_id, alias)` is ignored; if the new alias has a different
  `alias_type`, the old row's type and source remain. A different
  alias on the same node is a new row. `source_assertion` is not
  populated by the `NodeAlias` event arm; it is `None` even though the
  table has the column for other callers.
- `get_by_id` reads `SELECT * FROM nodes WHERE node_id = ?` and
  converts the row through the version shim; it does not filter by
  canonical identifier. The projector uses it to decide whether to
  insert.

### Edges — `oag-storage/src/repo/edges.rs:34-51`

- `insert_if_missing` executes
  `INSERT OR IGNORE INTO edges (edge_id, subject_node_id, predicate,
  object_node_id, created_at) VALUES (...)`. The schema
  (`0001_init.sql:62-68`) makes `edge_id` the primary key and has
  foreign keys from `subject_node_id` and `object_node_id` to
  `nodes`. The projector creates subject/object nodes first and then
  inserts the edge, so the foreign keys are satisfied; `EdgeId` is
  deterministic from subject/predicate/object (the projector builds it
  from the resolved `NodeId`s and `Predicate::new`). A duplicate edge
  is ignored; if the existing edge has a different `created_at`, the
  old `created_at` remains and the assertion uses the edge id, not a
  new edge. The projector does not update an existing edge's
  predicate/created_at.
- `get_by_id` reads the edge by id; the projector does not use it for
  the relation path, but the edge is inserted if missing and the
  assertion refers to it.

### Assertions and their child tables —
`oag-storage/src/repo/assertions.rs`

- `insert` (`assertions.rs:87-104`) is a plain
  `INSERT INTO assertions (id, edge_id, actor_id, ...) VALUES (...)`, not
  `OR IGNORE`. The schema (`0001_init.sql:94-107`) makes `id` the
  primary key and has foreign keys `edge_id -> edges` and `actor_id ->
  actors`. The projector's `project_assert_relation` creates the edge
  with `insert_if_missing`, but it parses the actor id and inserts the
  assertion with that actor; it does **not** check or create the actor.
  If the actor is not already in `actors`, the assertion insert fails
  with a foreign-key constraint error and the commit/ingest transaction
  rolls back. The assertion id is the event id; a duplicate event id
  would fail the primary key (the caller's duplicate guard is the
  normal protection, and the projector itself is not idempotent here).
- `insert_evidence` (`assertions.rs:161-184`) is a plain
  `INSERT INTO evidence (...)`; the schema
  (`0001_init.sql:109-122`) makes `id` the primary key and has a foreign
  key `assertion_id -> assertions`. The projector checks that the
  assertion exists before inserting, then inserts evidence whose id is
  the event id. A duplicate event id or a missing assertion is a hard
  failure; the projector's existence check catches the missing
  assertion before the insert.
- `insert_observation` (`assertions.rs:425-442`) is a plain
  `INSERT INTO observations (...)`; the schema
  (`0001_init.sql:124-133`) has `id` primary key and foreign keys
  `assertion_id -> assertions` and `observer_actor_id -> actors`.
  The projector checks the assertion exists but does **not** check the
  observer actor exists. An unknown observer actor fails the foreign
  key and rolls back the transaction.
- `insert_dispute` (`assertions.rs:294-307`), `insert_retraction`
  (`assertions.rs:343-359`), and `insert_supersession`
  (`assertions.rs:381-397`) are plain `INSERT`s into
  `assertion_disputes`, `assertion_retractions`, and
  `assertion_supersessions`, respectively. The schema
  (`0001_init.sql:135-164`) gives each `id` primary key and foreign
  keys from the asserted/retracted/old/new assertions to `assertions`
  and from the disputing/retracting/superseding actor to `actors`.
  The projector checks the relevant assertion(s) exist, but it does not
  check the actor (or, for supersede, that the old/new assertions are
  distinct); an unknown actor fails the foreign key and rolls back. A
  duplicate event id in any of these tables fails the primary key.
- `set_status` (`assertions.rs:128-139`) is an `UPDATE ... WHERE id = ?`
  with no row-count check. The dispute/retract/supersede arms check the
  assertion exists before calling it, so the normal path updates one
  row; a direct call with a missing id would silently affect zero rows.
- `redact_evidence` (`assertions.rs:193-202`) updates
  `evidence.title = NULL, evidence.excerpt = NULL WHERE id = ?` and
  returns whether any row was affected; it leaves the URI, content
  hash, type, and timestamps intact. `redact_identity_uri` in
  `actors.rs:71-80` does the same for `actors.identity_uri`, returning
  whether a row was affected. These are the rebuild/redaction
  reapplication writes (0365/0366), not projector event writes.

### Actors and actor keys —
`oag-storage/src/repo/actors.rs`

- `insert` (`actors.rs:38-55`) is `INSERT OR IGNORE INTO actors
  (actor_id, actor_type, name, public_key, identity_uri, metadata,
  created_at) VALUES (...)`. The schema
  (`0001_init.sql:74-82`) makes `actor_id` the primary key; there is no
  unique constraint on public key, name, or identity URI. The
  projector's `project_actor_declare` derives the actor id from the
  public key (or the event id when there is no key) and inserts the
  actor with `insert`. A repeated declaration with the same derived id
  is ignored: the first row keeps its name/type/public key/identity
  URI/created_at, and the projector still returns `ActorDeclared` with
  the derived id. It does not merge or overwrite the old actor. A
  declaration with no key derives a new id from the event id, so each
  such declaration is a new actor even if the name/type match.
- `create_key` (`actors.rs:135-155`) is a plain
  `INSERT INTO actor_keys (key_hash, actor_id, permissions, created_at)
  VALUES (...)`, with no `OR IGNORE`. The schema
  (`0001_init.sql:84-92`) makes `key_hash` the primary key and has a
  foreign key `actor_id -> actors`. The projector's
  `project_actor_key_add` parses the 32-byte key hash, filters the
  permission strings with `Permission::parse(...).filter_map(...)`
  (unknown permission strings are dropped, not rejected), and calls
  `create_key`. The actor is not checked for existence; an unknown
  actor fails the foreign key and rolls back. If the key hash already
  exists (same key, different event or different permissions), the
  primary key fails and the whole transaction rolls back; the old key
  row and its permissions are kept, and there is no update/merge path.
  A key can be added only once. The raw key is not stored, only the
  hash and a JSON array of permission strings.
- `revoke_key` (`actors.rs:228-239`) is
  `UPDATE actor_keys SET revoked_at = ? WHERE key_hash = ? AND
  revoked_at IS NULL`; it returns whether any row changed. The
  projector's `project_actor_key_revoke` ignores the returned bool and
  returns `Unit`, so an unknown key or an already-revoked key is a
  committed no-op, not an error. There is no actor check because the
  revocation is identified by key hash only.
- `find_active_key` (`actors.rs:162-184`) reads
  `WHERE key_hash = ? AND revoked_at IS NULL` and parses the stored
  permission strings with `filter_map(Permission::parse)`, so an
  unknown permission string in the stored JSON would be dropped at
  authentication time; the normal write path already drops unknown
  permissions before insert. `redact_identity_uri` is the rebuild
  reapplication write, not an event write.

### Events, refs, and origins —
`oag-storage/src/repo/events.rs`

- `insert_event` (`events.rs:20-42`) is
  `INSERT OR IGNORE INTO events (event_id, origin_peer_id, sequence,
  previous_event_id, event_type, canonical_payload, created_at,
  signature, received_at) VALUES (...)`, returning
  `rows_affected() > 0`. The schema (`0001_init.sql:7-18`) makes
  `event_id` the primary key and adds
  `UNIQUE (origin_peer_id, sequence)`. The local commit
  (`commit_local_event`) checks the boolean and returns
  `EventsError::NotFound` if the insert did not happen. The remote
  ingest (`ingest_remote_event`) ignores the boolean; it pre-checks
  `find_event_id_at(origin, sequence)` and returns `AlreadyKnown` or
  records a fork before inserting. That pre-check is load-bearing:
  because the insert is `OR IGNORE`, a same-event-id/different-
  origin/sequence insert would be silently skipped rather than error,
  but the event id is derived from the envelope and the pre-check
  covers the origin/sequence cases the ingest distinguishes.
- `find_event_id_at` (`events.rs:144-160`) reads the event id at
  `(origin_peer_id, sequence)`; it is the ingest fork/duplicate guard.
- `advance_origin` (`events.rs:74-95`) is
  `INSERT ... ON CONFLICT(origin_peer_id) DO UPDATE SET
  highest_contiguous_sequence = excluded..., highest_seen_sequence =
  excluded..., head_event_id = excluded...`. It writes both the
  contiguous and seen sequence to the incoming sequence and the new head.
  The ingest validates that the incoming sequence is the expected next
  sequence before calling this, so the upsert is not used to accept a
  gap or a fork; the local commit uses its own next sequence. It does
  not check that the new head is contiguous with the old head beyond the
  caller's validation.
- `add_ref` (`events.rs:100-113`) is
  `INSERT OR IGNORE INTO event_refs (event_id, ref_type, ref_id)`; the
  schema (`0001_init.sql:25-32`) makes the primary key
  `(ref_type, ref_id, event_id)` and has a foreign key `event_id ->
  events`. Duplicate refs are ignored. The projector adds refs after
  inserting the event/projection; the event row must exist for the FK.
- `list_all_in_insertion_order` (`events.rs:180-183`) is
  `SELECT * FROM events ORDER BY rowid`, the replay order the rebuild
  uses (0365/0368). It is a read, but it is why the commit/ingest paths
  must not reorder cross-origin dependencies: the log order is the
  order in which the projections were first validated.

## Duplicate and failure matrix

| Table / function | Write form | Duplicate behavior | Foreign keys / dependencies |
| --- | --- | --- | --- |
| `nodes` (`insert_if_missing`) | `INSERT OR IGNORE` | Existing `node_id`/`canonical_identifier` wins; no update | none |
| `node_aliases` (`insert_alias`) | `INSERT OR IGNORE` | Existing `(node_id, alias)` wins; a different alias type/source is not merged | `node_id -> nodes` |
| `edges` (`insert_if_missing`) | `INSERT OR IGNORE` | Existing `edge_id` wins; old `created_at` remains | `subject_node_id`, `object_node_id -> nodes` |
| `assertions` (`insert`) | plain `INSERT` | Existing event id is a hard primary-key failure; caller must guard | `edge_id -> edges`, `actor_id -> actors` |
| `evidence` (`insert_evidence`) | plain `INSERT` | Existing event id is a hard failure | `assertion_id -> assertions` |
| `observations` (`insert_observation`) | plain `INSERT` | Existing event id is a hard failure | `assertion_id -> assertions`, `observer_actor_id -> actors` |
| `assertion_disputes` (`insert_dispute`) | plain `INSERT` | Existing event id is a hard failure | `disputed_assertion_id -> assertions`, `disputing_actor_id -> actors` |
| `assertion_retractions` (`insert_retraction`) | plain `INSERT` | Existing event id is a hard failure | `retracted_assertion_id -> assertions`, `actor_id -> actors` |
| `assertion_supersessions` (`insert_supersession`) | plain `INSERT` | Existing event id is a hard failure | `old_assertion_id`, `new_assertion_id -> assertions`, `actor_id -> actors` |
| `actors` (`insert`) | `INSERT OR IGNORE` | Existing derived actor id wins; old name/type/key/URI remains; no merge | none |
| `actor_keys` (`create_key`) | plain `INSERT` | Existing key hash is a hard failure; permissions are not updated/merged | `actor_id -> actors` |
| `events` (`insert_event`) | `INSERT OR IGNORE` | Existing event id or `(origin, sequence)` is skipped; local commit treats false as an error, remote pre-checks before insert | none |
| `event_refs` (`add_ref`) | `INSERT OR IGNORE` | Existing `(ref_type, ref_id, event_id)` is ignored | `event_id -> events` |
| `event_origins` (`advance_origin`) | upsert | New contiguous sequence/head replace the old row | none |
| `actor_keys` (`revoke_key`) | conditional `UPDATE` | Unknown/already-revoked key is a zero-row no-op, not an error | none |
| `assertions` (`set_status`) | `UPDATE` | Missing id is a zero-row no-op; projector checks existence first | none |
| `evidence` (`redact_evidence`) | conditional `UPDATE` | Missing id is a zero-row no-op; returns false | none |
| `actors` (`redact_identity_uri`) | conditional `UPDATE` | Missing id is a zero-row no-op; returns false | none |

The projector's arm-level checks are the only guard for the plain-insert
child rows: it checks the assertion before evidence/observation/
dispute/retract/supersede and checks the node before alias. It does not
check the actor for any assertion/observation/dispute/retraction/
supersession/actor-key row, so the foreign key is the guard. It also
does not check that supersede's old and new assertions are distinct;
the schema allows both to be the same id, and the projector would
insert a supersession row and set the single assertion's status to
Superseded. That is a payload-level oddity, not a foreign-key failure.

## What is durable, rejected, and left behind

Durable and silent:

- A repeated node, edge, or actor insert with the same id is a committed
  no-op at the table level: the event row and origin advance still
  commit, but the old table row remains (old node/edge/actor data). The
  projection may succeed even though the event is new. A repeated alias
  with the same `(node_id, alias)` is likewise a no-op; a different
  type for the same alias is not applied.
- A duplicate actor key is **not** a silent no-op: the plain insert
  fails the primary key, so the commit/ingest rolls back the event and
  does not advance the origin. The old key row and permissions remain.
  A re-add with the same key but different permissions is also a
  failure, not a permission update.
- A repeated assertion/evidence/observation/dispute/retraction/
  supersession event id is a hard primary-key failure in the normal
  projector path; the commit/ingest rolls back. The local commit's
  insert guard should have caught the duplicate event before
  projection; the remote path's pre-check should have returned
  `AlreadyKnown`/`Forked`. The plain insert is the projector's
  non-idempotence backstop.

Rejected and rolled back:

- An assertion, evidence, observation, dispute, retraction, or
  supersession whose named actor (or observer/disputing/retracting/
  superseding actor) has no `actors` row fails the foreign key; the
  projector may have already inserted nodes/edges/dispute/retraction/
  supersession rows, but the transaction rolls back all of them. The
  event and origin advance are not committed. The local commit returns
  the storage error; the ingest returns the error and does not apply the
  event. This is the main cross-event ordering dependency: the actor
  declaration must be present before the assertion (or the actor must
  already exist locally). The projector does not auto-create actors.
- An assertion whose edge cannot be inserted because a subject/object
  node is missing would fail, but the projector creates the nodes first;
  the edge's foreign keys are therefore normally satisfied. A missing
  node would only occur if `resolve_or_create_node` failed, which it
  does not except for an invalid type/identifier path.
- A duplicate actor key with a valid actor but an unknown key hash
  collision or an existing key hash fails the primary key; the
  transaction rolls back. A duplicate assertion/evidence/etc. event id
  fails the primary key; the transaction rolls back.
- An invalid actor type/extraction/alias type/permission parse is
  handled before the repo writes in the projector (unknown extraction
  method or alias type returns an error; actor key permissions are
  filtered, not rejected). A bad key hash length returns
  `BadSignatureLength` before the repo write.

Left behind / no-op:

- A duplicate node/edge/actor/alias is a no-op at the table level; the
  event is still committed, and the old row's data is not updated. The
  projector may return success for a declaration whose actor row was
  ignored, so the caller sees `ActorDeclared` even though the actor
  content came from the first declaration.
- A revoke of an unknown or already-revoked key is a committed no-op:
  the event row/projection/origin advance commit, but the actor key
  table is unchanged. The projector ignores the boolean from
  `revoke_key`.
- `set_status` with a missing id is a zero-row no-op, but the projector
  checks the assertion first for dispute/retract/supersede, so the
  normal path does not reach it in that state. A direct repo caller
  would silently do nothing.
- A failure after some projector writes but before commit rolls back
  the entire transaction; no partial projection and no origin advance
  survive. The raw event row is inserted in the same transaction, so it
  is rolled back too. This is the shared commit/ingest atomicity from
  0369.

## Evidence labels

- `Implemented`: the repo function SQL (`INSERT` vs. `INSERT OR IGNORE`
  vs. upsert/conditional update), the primary keys/unique/FK
  constraints in `0001_init.sql`, the projector's pre-checks and
  missing actor check, the `revoke_key` boolean return and the
  projector's ignored result, the actor-key permission filtering, the
  actor-id derivation, and the event insert boolean/pre-check
  interaction. Source-level facts only; no target test, migration, or
  server was run.
- `Inferred`: that an undeclared actor in an assertion/observation/
  dispute/retraction/supersession/actor-key event fails the foreign
  key and rolls back the whole transaction (the schema has the FK, the
  projector has no actor check, and the pool enables
  `foreign_keys`); that the ingest's ignored insert boolean is safe in
  practice because the event id is derived from the envelope and the
  pre-check covers origin/sequence duplicates (the code path is
  present; a same-id/different-origin/sequence insert was not
  executed); and that the sync layer must order actor declarations
  before dependent assertions or pre-create actors (a consequence of
  the ordering/FK analysis, not a tested sync scenario).
- `Unknown`: whether any real caller pre-creates actors/keys or relies
  on `INSERT OR IGNORE` for actors/nodes/edges; whether the intended
  protocol treats a duplicate actor key as idempotent (the code
  rejects it); whether the projector should check actor existence and
  return a clearer error than a foreign-key failure; and whether the
  `INSERT OR IGNORE` actor/edge/node behavior is intentional
  idempotence or an accidental masking of conflicting data. The
  findings do not claim those intents.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0370a | Node/edge/actor/alias insert-if-missing vs. plain inserts; FKs; duplicate behavior; actor-key insert/revoke; event insert boolean/pre-check; refs/origin upsert | `oag-storage/src/repo/nodes.rs:74-155`; `edges.rs:34-51`; `assertions.rs:87-139,161-202,294-397,425-442`; `actors.rs:38-55,135-155,162-184,228-239`; `events.rs:20-42,74-113,144-183` |
| B-0370b | Schema: PKs/unique/FKs; foreign key enforcement configuration | `oag-storage/migrations/0001_init.sql:7-164`; `oag-storage/src/pool.rs:13-29` |
| B-0370c | Projector arm calls and missing-actor/observer checks | `oag-events/src/projector.rs:78-420` |
| B-0370d | Rebuild/redaction writes and replay order | `oag-graph/src/rebuild.rs:31-82`; `oag-storage/src/repo/rebuild.rs:1-44`; `oag-storage/src/repo/events.rs:180-183` |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, migration, server, or client was run.

## Change since the previously explained commit

Finding 0368 documented the projector's mapping; 0369 documented the
commit/ingest transaction. This finding closes the repo write layer:
which repo functions use `INSERT OR IGNORE`, which use plain `INSERT`,
which use upserts/conditional updates; the foreign keys that make the
projector's missing-actor and duplicate-key behavior fail; and the
duplicate/no-op matrix across nodes, edges, actors, aliases, assertions,
evidence, observations, disputes, retractions, supersessions, actor
keys, events, refs, and origins. No source head moved; the revision
table is unchanged.

## Next investigation

Named next file/symbol: the sync client's fetch/apply order and its
handling of `IngestOutcome::Forked` (and whether it can present an
assertion before the actor declaration that the foreign keys require);
then the spec/protocol text on actor-key re-add and duplicate
semantics, if one exists, to separate the code from any intended
policy.
