# 0332 — Mesh base-to-mesh adapter (connection to the layer below)

Claim `OAG-MESH-B2M-001`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
a new `MeshNodeAdapter` connects a running `oag` base node to the mesh crate.
`MeshNodeAdapter::load` reads the base node's identity, peer table, and dialable
addresses from the data directory; `MeshNodeAdapter::save` writes the mesh's own
stores under `<data-dir>/mesh/`. The base project's files are untouched.

## Why it matters

Until commit `d4c52a7` (and the adjacent persistence commit `c5c214`), the mesh
crate had `MeshState::load_from_dir` and `save_to_dir` but no caller, so the
persistence layer was correct and tested but unreachable in production. The base
project's writers (`oag-sync`) remained the only writers of identity and peer
state. This adapter is the first implemented base-to-mesh connection: a mesh node
sits beside an existing `oag` peer, reuses its identity and peer list, and keeps
its own state under `<data-dir>/mesh/`.

## What changed since the explained commit

The jump from `9f5d89e9` to `45f9fa8a` (44 commits) added:
- `crates/oag-mesh/src/node.rs` — the new `MeshNodeAdapter`.
- `crates/oag-mesh/src/persistence.rs` — save/load with unique temp names and
  rename-on-success (cleaned in `be18343` to give each save a unique temp name).
- Commit `d4c52a7`: adds the `node.rs` module.
- Commit `c5c214`: adds disk persistence for the three in-memory stores.

## The mechanism

### Loading from the base data directory

`MeshNodeAdapter::load(data_dir)`:

1. Loads the base node's identity from `<data-dir>/identity.key` via
   `PeerIdentity::load_or_generate`. The file is the same one `oag` itself uses;
   if absent, it is generated (mode 0600 on Unix, same as the base project).
2. Opens `<data-dir>/oag.sqlite` and lists peers via
   `oag_storage::repo::peers` (`list_peers` + `list_addresses`).
3. Takes the first address per peer and converts it to a dialable URL:
   `dial_address` prepends `http://` to a scheme-less address, and leaves
   `http://` or `https://` URLs alone.
4. Calls `MeshState::load_from_dir(identity, peers, &data_dir.join("mesh"))` to
   reconstruct the mesh's five in-memory stores from the mesh snapshot files.

The mesh shares the base node's identity: a `BridgeDeclaration` signed by this
node is attributable to a peer that already exists, and the mesh's peer ID
matches the ID the base project already uses.

### Saving the mesh's own stores

`MeshNodeAdapter::save(state, data_dir)`:

1. Creates `<data-dir>/mesh/` if absent (`std::fs::create_dir_all`).
2. Calls `state.save_to_dir(&mesh_dir)`, which writes sibling temp files and
   renames them, then a BLAKE3 commit marker last (per spec/08-persistence.md).
3. The base project's `identity.key` and `oag.sqlite` are not modified.

### What this is not

- Not a writer to the base project's state: the adapter reads identity and peer
  tables, the base project's writers (`oag-sync`) remain the only writers.
- Not a migration: `open_pool` runs `oag`'s embedded migrations, which are
  idempotent, but this crate adds none of its own.
- Not a two-way replication: the base project's sync and the mesh's own stores
  are separate.

## State and failure boundaries

- `load` returns `MeshNodeError` (an enum over `io::Error`, `StorageError`,
  `Sqlx(String)`, `PersistenceError`, `Fs`).
- A missing `identity.key` is not an error: `load_or_generate` creates one.
- A base database without peers yields an empty peer list and an empty
  `MeshState`, which is valid (a standalone mesh node with no base federation).
- Save errors leave the mesh state unchanged on disk (temp-then-rename is atomic,
  so a partial write cannot corrupt an existing snapshot set).
- The mesh snapshot files live only under `<data-dir>/mesh/`; nothing under the
  base data directory is moved or replaced.

## Evidence

Source: `crates/oag-mesh/src/node.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`
and `crates/oag-mesh/src/persistence.rs` (same commit; renamed temp names
added in `be18343`).

Key lines shown:

- `load` (lines ~27-34): identity load-or-generate, SQLite peer read, mesh
  snapshot load via `MeshState::load_from_dir`.
- `dialable_peers` (lines ~40-53): SQL `list_peers` + `list_addresses`, first
  address per peer, scheme prepended.
- `save` (lines ~58-63): `create_dir_all` + `state.save_to_dir(&mesh_dir)`.
- `dial_address` (lines ~66-71): `http://` prepended for scheme-less addresses.

Unit tests at the same commit cover: load from a data dir with identity and
peers, scheme preservation, and save-then-load round-trip that leaves the base
files intact.

## Bearing on the original claim

The mesh now has a concrete connection to a base `oag` node. The bridge
declaration path that previously used a self-signed claim can now instead sign
attestations from a real base peer ID. This does not make the base project's
event log part of the mesh: the mesh's five stores are separate, and the base
project remains the only writer of identity and peer tables.

## Open items

- No caller instantiates `MeshNodeAdapter` besides the tests in `node.rs`.
  A real binary or CLI entry point for a mesh node has not been added in the
  inspected commits.
- `load_or_generate` makes missing identity a generation, not a re-auditable
  decision. The adapter does not verify that an existing identity.key matches
  the base project's stored peer key.
- The adapter does not copy the base project's `oag-sync` state (peers, known
  heads, cluster claims, presence) into the mesh; it only reads the peer list
  and dial addresses at load time.
