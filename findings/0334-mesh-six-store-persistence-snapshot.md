# 0334 — Mesh six-store persistence snapshot

Claim `OAG-MESH-PERSIST-001`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
the mesh persists seven JSON files (six store files plus a commit marker), one per
store, under `<data-dir>/mesh/`. Each store file is written atomically via a
sibling temp file + rename; a commit marker written last records every file's
BLAKE3. Loading a directory without a marker (or with a legacy marker)
succeeds as before; a marker that does not match the file set yields
`PersistenceError::TornSet`.

## Why it matters

Before this persistence layer, the mesh's in-memory stores were lost on every
restart. Commit `c5c214` (persistence) introduced the store files; the 44-commit
jump to `45f9fa8a` refined the contract (unique temp names, commit marker,
legacy support). The loader is deliberately lenient about missing markers so a
deployment running an older mesh version can upgrade without a full re-sync. The
saver is cluster-wide: `save_to_dir` writes all seven files, then the marker last,
so a crash between individual writes leaves a torn set that the loader refuses to
trust.

## What changed since the explained commit

The jump from `9f5d89e9` to `45f9fa8a` (44 commits) added the persistence
module (`crates/oag-mesh/src/persistence.rs`), refined in `be18343` to give each
save a unique temp name (`<name>.<pid>.<counter>.tmp`), and connected to the
mesh via `MeshNodeAdapter` (`node.rs`, also in the same jump). The six store
files and the commit marker together form the snapshot.

## The mechanism

### Store files

`STORE_FILES` lists the seven store filenames (six stores, plus one for the
response inbox's persistence):

1. `bridge_tree.json` — `bridge::MeshTree` (edge sets per edge, corroboration
   counts, snap-threshold claim sets)
2. `claim_corroboration.json` — `corroboration::ClaimCorroboration`
3. `anonymous_events.json` — `anonymous_event::AnonymousEventLog`
4. `membership_registry.json` — `membership::MembershipRegistry`
5. `responder_acknowledgments.json` — `responder::ResponderAcknowledgmentLog`
6. `responder_subscriptions.json` — `dispatch::ResponderSubscriptionRegistry`
7. `responder_inbox.json` — `dispatch::ResponderInbox`

These correspond to the six in-memory stores (the seventh is a byproduct of the
dispatcher's persistence). `MeshState` loads them by name from `<data-dir>/mesh/`.

### Atomic save

`save_json` writes a sibling temp file (`<name>.<pid>.<counter>.tmp`) and then
renames it over the destination:

- Unix: `rename(2)` replaces the destination in one step (atomic).
- Windows: `rename` does not replace an existing file, so the destination is
  removed first, leaving a non-atomic window.

Unique temp names per save (pid + counter) mean two processes saving the same
file never clobber a partial write. A save rewrites the entire store every time
-- no incremental writes, no WAL, no cross-process locking beyond the file
system.

### Commit marker

After every store file is written, `write_commit_marker` writes `commit.json`
as the last file. The marker contains the schema version (1) and a list of
`CommitEntry` pairs: each store file's name and its BLAKE3 of the exact bytes on
disk. Loading verifies the marker:

1. Read `commit.json`. If absent, return `Legacy` (old version, load as before).
2. If the marker version is unsupported, return `TornSet`.
3. For each `CommitEntry`, hash the store file and compare with the recorded
   BLAKE3. A missing, unreadable, or mismatched file returns `TornSet`.

`verify_commit_marker` returns `CommitState::Legacy` (no marker) or
`CommitState::Consistent` (marker present and all files match).

### Load semantics

`load_json` returns `Ok(None)` for a missing file (fresh node, nothing saved
yet). A store directory with no marker loads the six files as they are; a
directory written by a pre-marker version loads the same way (legacy behavior).
A directory with a marker that does not match the set refuses to load (`TornSet`)
rather than accepting stores that disagree with each other.

### Restore and migration

The module has no automatic save on every write: saves happen on demand by a
caller (`MeshState::save_to_dir` / `MeshNodeAdapter::save`). The doc comment
deliberately leaves "when to save" to the embedder (periodic, on clean shutdown,
after N writes, etc.). There is no incremental backup, no WAL, and no
cross-process locking.

## State and failure boundaries

- A crash between individual store writes leaves a torn set (some stores from
  the new snapshot, some from the old). The loader refuses to trust such a set.
- A directory with a corrupt marker is refused (`Parse`), not ignored: a
  marker that cannot be parsed is a save interrupted at the last step.
- The temp files are orphaned on crash: the loader ignores them, so a crash
  leaves stale `*.tmp` files that are never read.
- A save that fails partway through leaves the previous set intact on the
  destination (atomic rename on Unix), but the temp file is orphaned.
- No automatic save: if a mesh node crashes without a clean save, any in-memory
  changes are lost; on restart, the node relearns from peers.

## Evidence

Source: `crates/oag-mesh/src/persistence.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Key lines shown:

- `STORE_FILES` (lines ~38-44): seven store filenames, in save order
- `save_json` (lines ~56-76): temp file + rename, Windows caveat
- `write_commit_marker` (lines ~86-90): writes marker after all stores
- `verify_commit_marker` (lines ~100-140): loads marker, verifies each entry
- `hash_file` (lines ~45-49): BLAKE3 over exact bytes
- `tmp_path` (lines ~25-32): unique `<name>.<pid>.<counter>.tmp`

The same module's tests cover: save/load round-trip, legacy no-marker
directory, consistent marker, deleted store file (TornSet), modified store file
(TornSet), corrupt marker (Parse), unsupported marker version (TornSet),
duplicate marker (idempotent), temp file cleanup, and missing/malformed JSON.

## Bearing on the original claim

The six-store persistence snapshot is the durable state of the mesh after the
base-to-mesh adapter (`MeshNodeAdapter`) loads the base node's identity and
peer list. The snapshot is the mesh's own state; the base project's state
(identity, peers, sync data) is untouched by the save/load cycle.

## Open items

- No automatic save trigger: the embedder must choose when to call
  `save_to_dir`. A crash between saves loses changes.
- The snapshot includes only seven JSON files: no incremental backup, no WAL,
  no cross-process locking. A future scale increase may need a more robust
  store.
- `verify_commit_marker` does not detect a store file that was deleted and
  then replaced by a different valid file -- it only compares BLAKE3 hashes.
- The marker's `version` field is static: a newer mesh version writing a
  different schema would be refused as `TornSet`, but the code does not yet
  implement version negotiation.
