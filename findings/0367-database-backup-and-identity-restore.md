# 0367 — Database backup has one CLI caller and no restore command; identity restore is key-only

Claim `B-0367`: at `open-agent-graph` `fb54e431332a030a566099c76fb2558084765422`,
`oag backup <out>` is the only production caller of
`oag_storage::backup_to`. It opens the pool for `data_dir/oag.sqlite`,
runs `VACUUM INTO` to write a consistent, compacted whole-database
snapshot, prints a warning that full peers replicate graph events so
losing the database is usually not catastrophic but the snapshot is the
only copy for a lone/first peer and faster to restore than a full
re-sync, and optionally pins the snapshot. With `--pin`, it resolves the
pinning provider, reads the snapshot, pins it, prints the CID, and
best-effort records the CID in the graph's pin index with source
`backup-pin`; a pin failure is propagated loudly, while a failure to
record the pin index is only a warning. The CID is documented as an
unverified retrieval pointer, not a trust signal. There is no
database-restore command or function in the repo. The only restore is
`oag identity restore`, which copies a backup to `identity.key`, refuses
to overwrite an existing identity without `--force`, sets `0600` on Unix,
and prints the restored peer id; it does not restore `oag.sqlite` or any
graph data. The `backup_to` test opens the snapshot with `open_pool` and
queries it, proving the snapshot is a complete database, but that is
validation, not a repo-provided restore path. The operational restore
implied by the warning (stop the peer, replace the database files,
start) is not encoded in the crate.

## Why it matters

A developer may see `oag backup` and assume there is a matching `oag
restore` for the database. There is not: the command family has
`identity backup`/`identity restore` for the peer key and `oag backup`
for the SQLite snapshot, but no `oag restore <db>` or
`restore_to` function. The backup is a consistent SQLite snapshot
(`VACUUM INTO`), not a file copy, and it is a complete database; the
test opens it and queries it. The warning says the snapshot is faster
to restore than a full re-sync and is the only copy for a lone/first
peer, but the actual replacement procedure is an operator action outside
the code. The `--pin` path is opt-in and has a split failure policy:
pin failure is fatal to the command, pin-index failure is best-effort.
The pin is an unverified retrieval pointer, not evidence that the
snapshot is intact or authoritative. The identity restore is not a full
peer rollback: it only replaces `identity.key`, and its own error
message warns that overwriting an existing identity would desync the
peer id from events already signed under the old key. The backup and
identity restore are different scopes; restoring one does not restore
the other.

## Order of behavior

### `oag backup`

`backup` (`crates/oag-cli/src/commands.rs:518-554`) takes `data_dir`,
`out`, `pin`, and an optional pinning config path. It opens
`data_dir/oag.sqlite` with `oag_storage::open_pool` (which runs the
embedded migrations), calls `oag_storage::backup_to(&pool, out)`
(`oag-storage/src/backup.rs:13-17`), which executes
`VACUUM INTO ?` on the pool, and prints the output path. It prints the
warning that full peers replicate graph events, so losing the database
is usually not catastrophic, but the snapshot is much faster to restore
than a full re-sync and is the only copy for a lone/first peer. It does
not verify the snapshot beyond the SQLite operation; the backup test
(`backup.rs:35-57`) opens the output with `open_pool`, queries a node,
and confirms the data is present. The backup is a whole-database
snapshot, not incremental, encrypted, or pinned unless `--pin` is passed.

If `pin` is true, the command resolves the pinning provider
(`resolve_pinning_provider`), reads the snapshot bytes, calls
`pinning_provider.pin(&bytes)`, and prints the CID. A pin error is
propagated with a hint about `[ipfs].pinning_provider`; there is no
“continue without pinning” fallback. It then best-effort opens the graph
and calls `graph.record_pin(&cid, "backup-pin")`; if that fails, it prints
a warning and continues, because a failure to index must not un-pin
content the user just pinned. It prints that the CID is an unverified
retrieval pointer only, not independently confirmed and never a trust
signal. The pin index is part of the graph database; recording it does
not change the backup file.

### `oag identity restore`

`identity_restore` (`commands.rs:490-516`) takes `data_dir`,
`backup_path`, and `force`. It bails if the backup file does not exist,
creates the data directory, and refuses to overwrite an existing
`identity.key` unless `force` is true; the error explains that
overwriting would desync the peer id from events already signed under
the current key. It copies the backup to `identity.key`, sets mode
`0600` on Unix, loads/generates the identity from the file, and prints
the restored path and peer id. The tests (`commands.rs:1093-1133`)
cover the round-trip (same peer id), the no-overwrite refusal without
`--force`, and the overwrite-with-force behavior. It does not restore
`oag.sqlite`, the projection tables, events, or any graph data; it is a
key-only restore. Restoring a new identity does not rewrite the event
log or the database's peer identity assumptions, so it is not a full
rollback.

### What the backup contains and does not contain

The backup is the SQLite database file produced by `VACUUM INTO`, which
includes the database schema, the event log, the projection tables, the
pin index, and any other tables in that database. It is not the
`identity.key` (that is a separate `oag identity backup`/`restore`
file) and it is not a snapshot of external pinning state or the
pinning provider configuration. Pins made after the backup are not in
the snapshot; a backup taken before a new pin will not include that
pin. The backup command opens the pool and runs migrations before
taking the snapshot, so the snapshot is at the current schema as of
the open. The `VACUUM INTO` snapshot is consistent with other
connections at the time of the operation, but it is not a
point-in-time archive with a timestamp or a manifest; the
filename/operator supplies that. The command prints no checksum or
backup id.

## What is durable, rejected, and left behind

Durable:

- A successful `oag backup` writes a new, consistent SQLite snapshot at
  `out`; the test opens it and queries it, so it is a complete database,
  not an empty or partial file. The snapshot is not modified by the
  command after creation (except the optional external pin/index
  recording, which is outside the backup file).
- The optional `--pin` stores the snapshot bytes in an external pinning
  provider and records the CID best-effort in the graph pin index; the
  index record is not part of the backup file. A pin failure aborts the
  command; an index-record failure is warned and does not undo the pin.
- `oag identity restore` replaces `identity.key` with the backup and
  sets `0600` on Unix; it is a key-only restore and refuses to overwrite
  an existing identity without `--force`.

Rejected:

- `oag backup` fails if the pool cannot be opened, if `backup_to`
  fails (for example, an unusable output path), or, with `--pin`, if
  the pinning provider fails. There is no fallback to an unpinned backup
  when `--pin` is requested; the pin failure is propagated.
- `oag identity restore` fails if the backup file does not exist, if the
  destination `identity.key` exists without `--force`, or if the
  identity cannot be loaded/written. It does not touch `oag.sqlite`, so
  it cannot restore a database backup; a user who expects a full peer
  restore from an identity backup will not get one.
- The backup/restore path does not include a checksum, manifest, or
  restore verification in the command; the test verifies the snapshot by
  opening and querying it, but a production restore would need its own
  verification.

Left behind / failure scenarios:

- If `oag backup` is interrupted after `VACUUM INTO` starts, the output
  may be incomplete or the command may fail; the command does not
  write a temporary/complete-then-rename wrapper around `backup_to`
  itself. The `VACUUM INTO` operation is SQLite's consistent-snapshot
  operation, but the CLI does not add a manifest or cleanup. The operator
  should treat an interrupted backup as unusable.
- There is no database-restore command. The warning's “faster to restore
  from than a full re-sync” implies an operational procedure (stop the
  peer, replace the database files with the snapshot, start), but the
  repo does not encode the stop/replace/start steps or the handling of
  `-wal`/`-shm` sidecars. A restore that leaves stale WAL/SHM files next
  to the snapshot is not addressed by the code.
- The pin index is best-effort: if the graph cannot be opened or the
  record fails, the snapshot is still pinned but the graph's `oag ipfs
  pins` listing may not show it. A later pin/index failure does not
  remove the external pin. The pin is an unverified retrieval pointer;
  it is not a guarantee the snapshot is complete or authentic.
- `oag identity restore` is not a database restore and does not roll
  back graph state. Overwriting an identity without `--force` is
  refused; with `--force`, it replaces the key and prints the new peer
  id, but the existing graph/database is not migrated or reset. The
  warning about desyncing the peer id from signed events is the only
  protection.

## Evidence labels

- `Implemented`: the `oag backup` flow, `backup_to`/`VACUUM INTO`, the
  warning, the `--pin`/pin-index behavior and split failure policy, the
  identity restore key-only scope, its force/no-overwrite behavior, and
  the tests. Source-level facts only; no target test, server, backup,
  or restore was run.
- `Inferred`: that the operational restore is a manual file-replacement
  procedure (stop/replace/start) and that stale `-wal`/`-shm` sidecars
  are a risk; that the backup is a complete database because the test
  opens and queries it; and that the pin/index split failure policy has
  the stated consequences. These follow from the code and the warning;
  no actual backup/restore test was run.
- `Unknown`: whether any deployment has an external restore procedure,
  whether the sidecar handling is documented outside the repo, and
  whether the pin index/backup relationship matters to any deployment.
  The repo itself has no database-restore command.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0367a | `oag backup`: open pool, `backup_to`/`VACUUM INTO`, warning, optional `--pin` and best-effort pin-index record, split failure policy, unverified-retrieval-pointer note | `oag-cli/src/commands.rs:518-554`; `oag-storage/src/backup.rs:13-17` |
| B-0367b | Identity restore: key-only copy, no-overwrite without `--force`, `0600` on Unix, prints peer id, tests for round-trip/refusal/force | `oag-cli/src/commands.rs:490-516,1093-1133` |
| B-0367c | Backup test: opens the snapshot with `open_pool` and queries it; no repo database-restore command/function; `identity_restore` is key-only | `oag-storage/src/backup.rs:35-57`; `oag-cli/src/commands.rs:490-516`; `git grep` for `restore` shows only identity restore and warnings |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, server, backup, or restore was run.

## Change since the previously explained commit

Finding 0365 documented the SQLite pool/migrations/rebuild and the
`VACUUM INTO` backup function; finding 0366 documented the row-level
versioning shim and named the backup/restore path as the next gap.
This finding closes the backup/restore surface: one production backup
caller, an opt-in pin with a split failure policy, a key-only identity
restore, and no database-restore command. No source head moved; the
revision table is unchanged.

## Next investigation

Named next file/symbol: the projector's per-event writes —
`oag_events::projector::project` and the repo write functions each event
type calls — to document how the wiped projection tables are populated
and what cross-event ordering/redaction behavior the projector enforces.
