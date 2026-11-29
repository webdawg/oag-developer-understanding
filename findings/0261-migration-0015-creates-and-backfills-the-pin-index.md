# 0261 — Migration 0015 creates and backfills the pin index

Claim `B-0261`: at core `fb54e431332a030a566099c76fb2558084765422`,
`0015_pinned_cids.sql` creates the `pinned_cids` table and backfills it from
`evidence.metadata`'s legacy `ipfs_cid` key. It runs inside `open_pool` via
`sqlx::migrate!`, so every command that opens the database applies it before
returning a pool.

## Order of behavior

1. `open_pool` creates a missing database file, enables WAL and foreign keys,
   sets a 5-second busy timeout, opens up to eight connections, then runs the
   migration set with `sqlx::migrate!("./migrations").run`.
2. Migration 0015 creates `pinned_cids(cid TEXT PRIMARY KEY, pinned_at INTEGER
   NOT NULL, source TEXT NOT NULL)`. The primary key is the only visible index;
   there is no foreign key to evidence.
3. It selects rows from `evidence` whose JSON metadata has a non-null
   `$.ipfs_cid`, groups by that CID, and computes `pinned_at` as
   `MAX(COALESCE(retrieved_at, 0))`. Every backfilled row gets source
   `evidence`.
4. `INSERT OR IGNORE` leaves any existing row for the same CID untouched. The
   backfill therefore cannot overwrite a later explicit pin record, and
   repeating the statement does not duplicate rows.
5. Later `record_pin` calls use `ON CONFLICT(cid) DO UPDATE SET pinned_at = ...`,
   which updates only the timestamp, preserving the first source (finding 0260).

## What is durable, rejected, and left behind

Durable: the table and its one row per CID. Backfilled timestamps are the most
recent evidence retrieval times for that CID, not the original pin time; a NULL
or missing `retrieved_at` becomes epoch zero. Operator pins made before this
table existed left no queryable trace and cannot be recovered by this
migration.

Rejected: a migration failure propagates from `open_pool`, so commands needing
that pool do not continue with an unindexed schema. Because the migration is
versioned by sqlx and uses a plain `CREATE TABLE`, it is not written to be
re-applied manually against an existing table. This is an inference from the
SQL and runner, not a migration execution.

The backfill does not inspect the IPFS provider, verify the CID, or compare the
evidence content hash. It only copies a recorded metadata string into the new
discovery index. No migration or database open was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0261a | Implemented migration runner in pool construction | `crates/oag-storage/src/pool.rs:15-28` |
| B-0261b | Implemented table schema | `crates/oag-storage/migrations/0015_pinned_cids.sql:10-14` |
| B-0261c | Implemented backfill query and idempotency | `crates/oag-storage/migrations/0015_pinned_cids.sql:16-25` |
| B-0261d | Implemented later upsert preserving first source | `crates/oag-storage/src/repo/pinned_cids.rs:21-40` |
| B-0261e | New since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-storage/migrations/0015_pinned_cids.sql` (new file) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No migration
was run.

## Change since the previously explained commit

Migration 0015 did not exist at
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`; it is new at
`fb54e431332a030a566099c76fb2558084765422`. Finding 0260 records the resulting
runtime index and REST surface; this finding records the schema transition and
what historical evidence can and cannot restore.

## Next investigation

Trace `oag_events::projector::build_evidence_metadata` at the current head: how
`pinned_cid`, `ipfs_cid`, and caller metadata are merged into the JSON key that
the backfill reads.
