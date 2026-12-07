# 0364 — Persistence is a host-driven seven-file set with marker validation, no fsync, and no automatic save

Claim `B-0364`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
the persistence layer saves seven in-memory stores to JSON files plus a
`commit.json` marker. Each store file is written to a unique sibling
temp file and renamed over the destination (atomic on Unix; Windows
removes the destination first, which is not atomic), and the marker is
written last with each file's BLAKE3. `load_from_dir` verifies the
marker before trusting the set: no marker is `Legacy` and the loader
loads whatever files exist (missing files default empty); a present
marker with a missing, unreadable, hash-mismatched, or unsupported-version
file is `TornSet` and the loader refuses the whole set. The save/load is
host-driven: `MeshState::save_to_dir`/`load_from_dir` and
`MeshNodeAdapter::load`/`save` are explicit calls; nothing saves
automatically on a write, a timer, shutdown, or drop, and the adapter has
no runnable in-repo caller (finding 0362). There is no fsync, no WAL, no
cross-process locking beyond unique temp names, no incremental write, no
store schema version/migration (the marker version is 1), and no atomic
multi-store write. The commit marker makes a torn set visible and
refusable; it does not preserve the previous set or make the save
atomic. A crash after some new store files are written but before the
new marker can leave the old marker mismatched and the loader refusing
the set, with the old versions partially overwritten. A power loss can
lose the rename or file data even after a successful save returns. The
host must choose save frequency, handle `TornSet`/parse errors, and
decide whether to start empty, retry, or restore from backup.

## Why it matters

A developer may see the commit marker and assume the save is a
transaction. The marker is a read-side consistency check: it records the
hashes of the seven files at the moment the marker was written, and the
loader refuses to load a set that no longer matches. It does not roll
back partially written files, does not write the previous set anywhere,
and does not fsync. The seven files are individually atomic, but a set
is not atomic: the marker is written after all seven, and until it is
replaced the old marker is still there. If the process crashes after
overwriting some store files and before replacing the marker, the old
marker no longer matches the new files; the loader sees a torn set and
refuses, rather than silently mixing old and new stores or falling back
to the old set. The old files that were overwritten are gone; the marker
does not contain them. The spec/OPEN_QUESTIONS says the marker closed
the torn-set detection gap, not the write-side atomicity or durability
gap. The persistence is also not automatic: a host that never calls
`save_to_dir` loses the stores on restart, and a host that saves only on
a clean shutdown can lose everything on a crash or power loss. There is
no fsync, so even a successful save return does not guarantee the data
survives a power loss. The host owns the durability policy.

## Order of behavior

### The save path

`MeshState::save_to_dir` (`transport.rs:321-377`) snapshots the seven
stores and writes them in `persistence::STORE_FILES` order
(`bridge_tree.json`, `claim_corroboration.json`,
`anonymous_events.json`, `membership_registry.json`,
`responder_acknowledgments.json`, `responder_subscriptions.json`,
`responder_inbox.json`). The `save_store!` macro calls
`persistence::save_json` for each file, then records the file name and
BLAKE3 hash in a `CommitEntry`; after all seven it calls
`write_commit_marker`, which writes `commit.json` with
`{version: 1, files: [...]}` via `save_json`. `save_json`
(`persistence.rs:165-183`) serializes to a `Vec<u8>`, writes a unique
sibling temp path (`<name>.<pid>.<counter>.tmp`), renames the temp over
the destination on Unix, and on Windows removes the destination first
because its rename does not replace an existing file. There is no
`fsync`/`sync_all` on the temp file, the destination, or the directory;
there is no WAL, no incremental write, and no cross-process locking
beyond the unique temp name. The marker is written last, but the marker
write itself is a temp+rename without fsync.

A save that fails partway returns a `PersistenceError` from
`save_json`/`write_commit_marker`; some new files may already have been
renamed, and the old marker may still be present. The function does not
roll back the files or the marker. The caller sees an error and must
decide what to do.

### The load path

`MeshState::load_from_dir` (`transport.rs:379-451`) first calls
`persistence::verify_commit_marker` (`persistence.rs:115-151`). That
function returns `CommitState::Legacy` when `commit.json` is absent; it
returns `TornSet` when the marker version is not 1, when a recorded file
is missing/unreadable, when a file's BLAKE3 does not match, or (the
marker version check) when the marker is unsupported. If the marker is
`Consistent`, `load_from_dir` loads each store from its file with
`load_json(...).unwrap_or_default()`; a missing file in a marker-verified
set cannot occur because the marker check would have failed, but the
`unwrap_or_default` also covers a missing file in a legacy directory.
A malformed JSON file returns `PersistenceError::Parse`; the loader
propagates it. The `MeshNodeAdapter::load` (`node.rs:59-64`) reads the
base identity and peer list, then calls `load_from_dir`; a persistence
error becomes `MeshNodeError::Persistence`. The adapter does not
auto-recover from `TornSet`; the host must handle it (start empty,
retry, restore from backup, or inspect the files).

The seven stores include the responder subscription registry and inbox
(`responder_subscriptions.json`, `responder_inbox.json`), so the
persistence covers them when a host saves. The base project's identity,
peer table, and `oag.sqlite` are not written by the adapter; the mesh
stores live under `<data-dir>/mesh/`. The adapter creates the mesh
directory before saving. The adapter calls `create_dir_all` on the mesh
directory, which creates the mesh directory and any missing parents, but
it does not fsync.

### The host trigger and durability policy

`save_to_dir` is not called automatically: the persistence module doc
(`persistence.rs:1-30`) says the crate has no opinion on when to save,
and the `save_to_dir` doc says it is not called on a write, a timer, or
shutdown. The `MeshNodeAdapter::save` is an explicit host call. The only
callers in the fetched `oag-mesh` tree are the adapter/tests; there is no
runnable mesh binary and the core repo does not depend on `oag-mesh`
(finding 0362). The host must call `load` at startup if it wants restored
state and choose when to `save` (periodically, on a clean shutdown, after
N writes, or another policy). There is no signal handler, no drop guard,
and no automatic save. A host that never saves loses the mesh stores on
restart; a host that saves periodically can lose up to the last save;
a host that saves only on clean shutdown loses unclean crashes. Even a
successful save is not fsync-durable: a power loss can lose the rename
or file data after the call returns.

The marker version is 1 and is the only version check. There is no store
schema version, no migration or shim, and no `schema_version` field in
the seven store files; an old-shaped file after a breaking change would
fail to parse (the spec/08 "No migration/versioning" note). The marker
version covers the marker format, not the store shapes. The loader
refuses a torn set but does not roll back, recover the old set, or
consult a backup.

## What is durable, rejected, and left behind

Durable:

- A completed `save_to_dir` writes/renames seven store files and then
  `commit.json`; a subsequent `load_from_dir` with a consistent marker
  and matching hashes loads the seven stores. The set is consistent only
  as of the marker write and only as far as the OS/filesystem retains
  the renamed data; there is no fsync guarantee.
- The marker presence means "the files it lists were all written and
  hashed at the time the marker was written" (subject to no-fsync).
  It does not mean the previous set is preserved, that the save is
  atomic across the seven files, or that a power loss cannot lose the
  rename.
- The loader accepts a directory with no marker as legacy and loads
  whatever files exist, defaulting missing store files to empty. It
  refuses a present but inconsistent marker set. It does not
  auto-recover from a torn set.

Rejected:

- A present marker with a missing/unreadable/hash-mismatched file or an
  unsupported marker version is `TornSet`; `load_from_dir` returns the
  error and loads nothing. A malformed JSON store file is `Parse`; a
  malformed marker JSON is also `Parse`, while a marker with an
  unsupported version or mismatched files is `TornSet`. The loader
  does not fall back to the old set or to individual files once the
  marker is present and inconsistent.
- A save that fails mid-way returns an error; it is not silently
  committed. The function does not roll back the partial new files, so
  the resulting directory may be a torn set that the next load refuses.
- A host that never calls save is not rejected; it simply has no
  persistence. The crate does not force a save or fail a shutdown
  because the stores are unsaved.

Left behind / failure scenarios:

- Crash after some new store files are renamed but before the new
  marker is written: the old marker remains and now mismatches the new
  files; the next load returns `TornSet`. The old set is not restored
  because the old files were overwritten. The new files may be a mix of
  new and old stores; the loader refuses rather than using the mix.
- Crash after the new marker is written but before the OS durably
  persists the file data/directory entries: without fsync, a power loss
  can leave the marker referencing files that are missing, older, or
  changed; the next load can return `TornSet` or load a partial set
  depending on what the filesystem exposes. The marker is not a
  durability guarantee without fsync.
- Power loss during a single `save_json`: the temp file may remain and
  the destination may be the old file or the new file depending on the
  rename; the temp file is not cleaned up automatically by the loader.
  The unique temp name reduces clobbering but does not fsync or recover
  orphans.
- A host that saves only on clean shutdown loses unclean crashes; a
  host that never saves loses everything on restart. The persistence
  layer does not decide this for the host. The adapter is not called by
  a runnable path in the repo, so the host must embed and call it; the
  spec/OPEN_QUESTIONS say the adapter closes the missing-caller gap and
  the persistence layer runs outside a test, but the repository ships no
  binary that invokes it (finding 0362).
- The seven stores include the responder subscriptions/inbox. A host
  that saves sees them; a host that does not save loses them on restart.
  The inbox is drained on read, so a save after some drains persists the
  remaining inbox, not the drained events; the global event log is
  separate.

## Evidence labels

- `Implemented`: the seven-file save order, per-file temp+rename, the
  marker hash/version, the marker-last write, the `Legacy`/`TornSet`
  load behavior, the no-fsynchronous calls, the host-driven trigger, the
  adapter's load/save, and the round-trip/torn/legacy tests.
  Source-level facts only; no target test or service was run.
- `Inferred`: that a crash after some new files but before the new
  marker leaves the old marker mismatched and the loader refusing the
  set; that the old files may be partially overwritten and not restored;
    that a power loss can lose the rename or file data despite a
  successful save; and that the host's save policy determines the
  loss window. These follow from the code and the absence of fsync/rollback;
  no crash/power-loss test was run.
- `Unknown`: whether any host uses the adapter and when it saves, whether
  a deployment adds fsync/rollback/backup outside the crate, and whether
  the marker/store shapes are expected to change in a way that requires
  migration. The spec/OPEN_QUESTIONS fsync/durability entry remains open.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0364a | Seven stores, save order, per-file temp+rename, marker last with BLAKE3, no fsync/WAL/incremental/cross-process locking | `oag-mesh/src/persistence.rs:1-30,64-197`; `oag-mesh/src/transport.rs:321-377` |
| B-0364b | Marker verification: `Legacy` with no marker, `TornSet` for missing/hash-mismatched/unsupported version, `Consistent` otherwise; loader refuses the set and propagates parse/marker errors | `oag-mesh/src/persistence.rs:115-151`; `oag-mesh/src/transport.rs:379-451` |
| B-0364c | Host-driven trigger: `save_to_dir` not automatic; `MeshNodeAdapter::load`/`save` explicit; adapter has no runnable in-repo caller; the crate is a library | `oag-mesh/src/node.rs:59-101`; `oag-mesh/src/persistence.rs:1-30`; `oag-mesh/src/transport.rs:321-377,379-451`; finding 0362 |
| B-0364d | Tests: save/load round-trip, marker consistent/torn/unsupported version/legacy, no temp file left, seven-store round-trip including subscriptions/inbox | `oag-mesh/src/persistence.rs:199-360`; `oag-mesh/src/transport.rs:2560-2712` |

All source locations are at `oag-mesh`
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Verification: source
inspection only. No target test, server, or service was run.

## Change since the previously explained commit

Finding 0362 covered the persistence caller gap and the optional
save/load round-trip. This finding documents the durability contract:
seven files plus a marker, per-file atomic rename, marker-last
verification, no fsync/WAL/rollback/store schema migration, host-driven
save timing, and the partial-overwrite/`TornSet` and power-loss
failure modes. No source head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the host persistence save policy and the
`OPEN_QUESTIONS.md` fsync/durability entry, including who calls
`MeshNodeAdapter::save`/`MeshState::save_to_dir`, at what cadence, and
whether any deployment adds fsync/rollback/backup outside the crate. If
that is closed, the next candidate is the base project's
`oag-storage` persistence/rebuild boundary and its own crash-recovery
assumptions.
