# 0365 — SQLite pool/migrations and the graph rebuild boundary: derived projections, atomic replay, durable operator state

Claim `B-0365`: at `open-agent-graph` `fb54e431332a030a566099c76fb2558084765422`,
`oag-storage` opens a SQLite database at the given path with `create_if_missing`,
WAL journaling, foreign keys enforced, a 5-second busy timeout, and a maximum of
8 connections, then runs the embedded migrations `0001`–`0015` before returning.
The schema treats `events` (with `canonical_payload`, `event_refs`, and
`event_origins`) as the immutable source of truth and the rest as thin,
rebuildable projections. `clear_projection_tables` deletes exactly eleven
projection tables in children-before-parents order; it does not touch the event
log, peer tables, `node_authority`, redactions/search suppressions/actor
identity-URI redactions, `tensor_pads`, `pinned_cids`, or the other tables
outside that list. The actual rebuild is `oag_graph::rebuild::rebuild_projection`:
one `BEGIN IMMEDIATE` transaction that wipes the projections, replays every
event in `rowid` order through `oag_events::projector::project`, reapplies
outstanding evidence and actor identity-URI redactions, and commits. The event
log is never modified; the rebuild can only reproduce what is already in the
local event log, not fetch missing events. It is atomic at the graph level
because the wipe/replay/redaction are inside the transaction, even though
`clear_projection_tables` alone is not transactional. It holds a large write
transaction and can stall a live server (the busy timeout serializes rather
than corrupts). The storage crate also offers `backup_to` via `VACUUM INTO`
for a consistent whole-database snapshot, and a separate pure row-level
`schema_version` shim; the SQL migrations and the row-level shim are different
mechanisms. The mesh's host-driven JSON persistence (0362/0364) is a separate
system; this finding is the core SQLite graph storage and rebuild, not the
mesh's JSON stores.

## Why it matters

A developer may see a single SQLite file and a `rebuild` command and assume
rebuild is a generic table wipe or a migration. It is neither: it is a
projection rebuild from an immutable event log, with an explicit whitelist of
wiped tables and an explicit set of durable/external tables that must survive.
The rebuild is atomic because the graph service wraps the wipe, replay, and
redaction reapplication in one `BEGIN IMMEDIATE` transaction; the storage
crate's wipe helper by itself is only a sequence of deletes. The rebuild can
lose the projection if it crashes mid-way only by rolling back the transaction;
it cannot lose events because it never writes the event log. It also cannot
recover events that are not in the local event log: a peer with more history
must sync first. The rebuild is a long write transaction and can block or be
blocked by other writers; the busy timeout and `BEGIN IMMEDIATE` are what keep
that safe, and the tests pin the concurrent-rebuild/no-locking behavior. The
row-level `schema_version` shim is not the SQL migration runner: the SQL
migrations add columns/tables, while the shim walks an in-memory migration
chain for a projected artifact row and is currently a no-op for the real
shapes. The backup path is a SQLite `VACUUM INTO` snapshot, not a file copy,
so it is consistent with other connections but still subject to the
database/filesystem durability rules.

## Order of behavior

### Opening and migrating the database

`open_pool` (`crates/oag-storage/src/pool.rs:13-29`) builds
`SqliteConnectOptions` with `filename(path)`, `create_if_missing(true)`,
`journal_mode(Wal)`, `foreign_keys(true)`, and `busy_timeout(5 seconds)`,
creates a `SqlitePoolOptions` pool with `max_connections(8)`, and runs
`sqlx::migrate!("./migrations").run(&pool)` before returning the pool. The
migration set is `0001_init.sql` through `0015_pinned_cids.sql`. The 0001
schema creates the event log (`events` with `event_id`, `origin_peer_id`,
`sequence`, `previous_event_id`, `event_type`, `canonical_payload`,
`created_at`, `signature`, `received_at`, and a unique
`(origin_peer_id, sequence)`), `event_refs`, `event_origins`, and the thin
projections (`nodes`, `node_aliases`, `edges`, `actors`, `actor_keys`,
`assertions`, `evidence`, `observations`, and the dispute/retraction/
supersession tables), plus FTS5 indexes/triggers over node and evidence
text. The 0002–0015 migrations add the peer tables, replication tracking,
node authority, node embeddings, redactions/search suppressions, fork
evidence, tensor pads, peer presence/address-offline, node gravity, peer
cluster claims, `schema_version` columns on projected artifacts, actor
identity-URI redactions, and pinned CIDs (with a backfill from evidence
metadata). The pool does not set an explicit SQLite `synchronous` mode or additional
pragmas beyond the WAL/foreign-keys/busy-timeout settings above;
SQLite's defaults apply otherwise.

The SQL migrations are the schema evolution path. The row-level
`versioning` module (`crates/oag-storage/src/versioning.rs:1-54`) is a
separate pure shim: a `HasSchemaVersion` row carries its own
`schema_version`; `Versioned` declares a current version and an optional
`MIGRATIONS` chain; `migrate_to_version` walks the chain forward, stops
rather than panics if a step is missing, and `migrate_to_current` is the
opt-in "convert perm" path. The real artifact chains are empty today, so
`migrate_to_current` is a no-op for the current shapes. The `0012`/`0013`
SQL migrations add `schema_version` columns defaulting to 1 on projected
tables; they are schema migrations, not the row-level shim. `backup_to`
(`backup.rs:1-17`) runs `VACUUM INTO ?` on the pool to produce a
consistent, compacted whole-database snapshot while other connections may
be open; the test opens the snapshot with `open_pool` and queries it. It
is a SQLite snapshot, not a file copy.

### The rebuild wipe boundary

`oag_storage::repo::rebuild::clear_projection_tables`
(`crates/oag-storage/src/repo/rebuild.rs:1-44`) deletes exactly these
tables, in this order:

`evidence`, `observations`, `assertion_disputes`,
`assertion_retractions`, `assertion_supersessions`, `assertions`,
`actor_keys`, `node_aliases`, `edges`, `actors`, `nodes`.

The order is children-before-parents so `foreign_keys=ON` does not reject
a delete against a still-referenced row. The function does not delete
`events`, `event_refs`, `event_origins`, the peer tables
(`peers`, `peer_addresses`, `peer_forks`, `peer_known_heads`),
`node_authority`, `redactions`, `search_suppressions`,
`actor_identity_uri_redactions`, `tensor_pads`, `pinned_cids`, or any
table outside that list. The storage doc explains the categories:

- `events`/`event_refs`/`event_origins` are the event log and its
  bookkeeping, the source of truth; full fidelity lives in
  `events.canonical_payload`.
- The peer tables are unrelated to graph projection.
- `node_authority` is a separately recomputed cache; `edges` reconstructs
  byte-identically, so existing authority scores stay valid without a
  recompute.
- `redactions`, `search_suppressions`, and
  `actor_identity_uri_redactions` are durable operator decisions, not
  caches of the event log; they must survive every rebuild, and the graph
  rebuild reapplies them after replaying.
- `clear_projection_tables` itself executes the deletes sequentially and
  returns on the first error; it does not open a transaction. The graph
  rebuild wraps it in a transaction (below).

Tables not in the wipe list are not asserted to be rebuilt by this
function. In particular, `tensor_pads` and `pinned_cids` are outside the
wipe list; the `tensor_pads` findings (0353/0355) cover that table's
separate persistence/lost-update behavior. The storage doc's named
exclusions are authoritative for the categories it names; the finding
does not claim a rebuild status for every other table.

### The graph rebuild transaction

`oag_graph::rebuild::rebuild_projection`
(`crates/oag-graph/src/rebuild.rs:31-82`) does:

1. Begins `BEGIN IMMEDIATE` on the service pool. The comment explains that
   a deferred `BEGIN` was safe only because `clear_projection_tables` was
   the first writing statement; taking the write lock up front removes
   that ordering dependency and avoids `SQLITE_BUSY_SNAPSHOT` if the order
   changes. It holds one large write transaction for the whole rebuild.
2. Calls `rebuild_repo::clear_projection_tables(&mut tx)`, which deletes
   the eleven projection tables (the function itself has no transaction;
   the caller's transaction makes the wipe atomic).
3. Calls `events_repo::list_all_in_insertion_order(&mut tx)`, which is
   `SELECT * FROM events ORDER BY rowid` (`crates/oag-storage/src/repo/events.rs:175-183`).
   Rowid/insertion order is required so cross-event references resolve as
   they did originally; grouping by origin could replay a reference before
   its target.
4. For each event row, deserializes the `canonical_payload` into a
   `SignedEvent`, extracts the event ID, and calls
   `oag_events::projector::project(&mut tx, event_id, row.created_at,
   &signed.unsigned.payload)`. The projector updates the projection
   tables.
5. Lists all `redactions` and calls
   `assertions_repo::redact_evidence` for each, then lists all
   `actor_identity_uri_redactions` and calls
   `actors_repo::redact_identity_uri` for each. This reapplication is
   necessary because the events themselves are immutable and would
   otherwise resurrect the original evidence title/excerpt or actor
   identity URI.
6. Commits and returns `RebuildSummary { events_replayed,
   redactions_reapplied, actor_redactions_reapplied }`.

The event log is never written by the rebuild. The rebuild can only
reproduce what is in the local `events` table; it does not fetch or sync
missing events. The transaction is the atomicity boundary: if any step
fails before `tx.commit`, the wipe/replay/redaction changes are not
committed; the graph service returns the error. The exact rollback-on-error
guarantee is SQLite transaction semantics; the code's structure is a single
transaction with a single commit at the end. The rebuild is safe to run
against a live `oag serve` because the busy timeout serializes writers,
but it holds the write lock for the whole rebuild and will stall other
writers; the comment recommends running it with the server stopped when
possible. The tests pin the concurrent-rebuild/no-locking behavior
(`crates/oag-graph/src/tests.rs:1051-1097`) and that a rebuild reproduces
the pre-rebuild graph state (`1100-1169`).

## What is durable, rejected, and left behind

Durable:

- The event log (`events`, `event_refs`, `event_origins`) is not modified
  by rebuild and is the source of truth. The projection tables are
  durable only as a cache; they can be wiped and reproduced from the
  event log.
- The rebuild transaction is atomic: either the wipe/replay/redaction
  reapplication commits, or the transaction does not commit and the
  projection remains at its prior state (subject to SQLite transaction
  rollback on the connection/error path). The event log is not changed
  either way.
- `redactions`, `search_suppressions`, and `actor_identity_uri_redactions`
  are not wiped and are reapplied after replay; `node_authority` is not
  wiped; the peer tables are not touched. `tensor_pads` and `pinned_cids`
  are not in the wipe list; the rebuild does not reset them.

Rejected:

- A malformed event `canonical_payload` fails deserialization and the
  rebuild returns an error before commit; the transaction rolls back, so
  the projection is not partially replaced. A projector error or a
  redaction error likewise aborts before commit. The rebuild does not
  skip or filter bad events; it fails the whole rebuild.
- The rebuild does not reject a local event log that is missing events
  that another peer has; it faithfully replays the local log. It cannot
  detect or repair that divergence; sync/anti-entropy is separate.
- The rebuild does not modify the peer tables, `node_authority`, the
  redaction tables, `tensor_pads`, or `pinned_cids`; it also does not
  re-run the SQL migrations. `open_pool` runs migrations on open, but the
  rebuild itself does not.
- The backup `VACUUM INTO` can fail if the output path is unusable or the
  snapshot cannot be created; it returns a `StorageError`. The test
  confirms the output opens and contains the source data; the function
  does not itself verify the snapshot beyond the SQLite operation.

Left behind / failure scenarios:

- A crash during the rebuild rolls back the transaction (subject to SQLite
  semantics); the projection is not left half-wiped because the wipe and
  replay are in the same transaction as the commit. The event log is
  untouched. If the process crashes before commit, the next open/connection
  sees the old projection (or the transaction is rolled back); the code
  does not leave a partial rebuild committed.
- A crash after commit but before the caller sees the summary leaves the
  rebuilt projection committed; the summary is only a count. The rebuild
  is expected to produce the same graph state (the test reproduces the
  pre-rebuild state), though the test does not run the rebuild twice.
- A rebuild while local commits are ongoing is serialized by SQLite's
  write lock/busy timeout; the test pins that a rebuild racing local
  commits does not fail with a database locking error, but the live
  server sees a long write stall. The rebuild is not a short operation;
  it replays the entire local event log.
- The row-level `schema_version` shim is not used by the rebuild; the
  rebuild uses the projector and the SQL schema. The shim is for reads of
  projected artifact rows and optional "convert perm" rewrites; with
  empty real migration chains it is currently a no-op. The SQL
  migrations are separate and run by `open_pool`, not by rebuild.
- The mesh's persistence is separate: the mesh has its own seven JSON
  stores and host-driven save/load (0362/0364); the core rebuild is the
  SQLite graph projection. The mesh adapter loads the base identity/peers
  and its own stores; it does not run `rebuild_projection`. Shared names
  like "rebuild" or "persistence" are not integration.

## Evidence labels

- `Implemented`: the pool configuration/migration run, the schema/migration
  set, the wipe list and exclusions, the graph rebuild transaction/replay/
  redaction reapplication/summary, the rowid ordering, the backup
  `VACUUM INTO`, and the row-level versioning shim. Source-level facts
  only; no target test, server, migration, or client was run.
- `Inferred`: the rollback-on-error/atomicity guarantee from the single
  transaction and commit at the end (SQLite transaction semantics), the
  long-write-stall behavior from the transaction and busy timeout, and
  the claim that a rebuild cannot add events outside the local log. These
  follow from the code and the documented scope; no crash/load test was
  run.
- `Unknown`: whether any deployment runs rebuild while live, whether it
  adds backup/fsync/rollback outside the crate, whether the row-level
  migration chains will grow, and whether every table outside the wipe
  list has a separate rebuild path. The storage doc names the categories
  it explains; the finding does not assert a universal rebuild status for
  every table.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0365a | Pool: create-if-missing, WAL, FK, 5s busy timeout, max 8 connections, embedded migrations 0001–0015 | `oag-storage/src/pool.rs:13-29`; `oag-storage/migrations/0001_init.sql:1-179` |
| B-0365b | Rebuild wipe list and exclusions: eleven projection tables, children before parents; event log, peer tables, `node_authority`, redactions/suppressions/actor redactions, `tensor_pads`, `pinned_cids` outside the list | `oag-storage/src/repo/rebuild.rs:1-44`; `oag-storage/migrations/0006_redactions.sql:1-31`; `0014_actor_identity_uri_redactions.sql:1-22` |
| B-0365c | Graph rebuild: `BEGIN IMMEDIATE`, wipe, `ORDER BY rowid` replay, projector, redaction/actor-redaction reapplication, commit, summary; event log never modified; long write transaction | `oag-graph/src/rebuild.rs:1-82`; `oag-storage/src/repo/events.rs:175-183` |
| B-0365d | Backup via `VACUUM INTO`; row-level schema-version shim (pure, no I/O, empty real chains); SQL `schema_version` columns separate | `oag-storage/src/backup.rs:1-17`; `oag-storage/src/versioning.rs:1-54`; `0012_artifact_schema_version.sql:7-10`; `0013_remaining_artifact_schema_version.sql:1-5` |
| B-0365e | Tests: concurrent rebuild with local commits no locking error; rebuild reproduces identical graph state | `oag-graph/src/tests.rs:1051-1097`, `1100-1169` |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0364 covered the mesh's host-driven JSON persistence and its
no-fsync/no-auto-save limits. This finding covers the core SQLite storage
and rebuild boundary: pool/migrations, the event log vs. derived
projections, the exact wipe/exclusion list, the atomic graph rebuild
transaction, the redaction reapplication, the `VACUUM INTO` backup, and
the separate row-level schema-version shim. No source head moved; the
revision table is unchanged.

## Next investigation

Named next file/symbol: the row-level artifact-versioning chains and the
`repo::*::migrate_to_current` call sites, plus the base project's backup
operation (`backup_to` callers and any restore path). If that is closed,
the next candidate is the projection writes/`oag_events::projector`
itself, i.e. how each event type populates the wiped tables.
