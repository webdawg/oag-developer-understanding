# 0313 — Mesh node adapter reads base identity and peers

Claim `B-0313`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`MeshNodeAdapter` is the implemented bridge from an `oag` data directory to a
`MeshState`. It shares the base peer's `identity.key`, converts the base peer
list into dialable mesh URLs, and writes only the mesh's own `<data-dir>/mesh/`
snapshots. It does not write base graph or peer rows.

## Order of behavior

1. `load(data_dir)` calls `PeerIdentity::load_or_generate` on
   `<data-dir>/identity.key`, so the mesh and base peer use one cryptographic
   identity. A missing file is created as a side effect.
2. `dialable_peers` opens `<data-dir>/oag.sqlite` through base `open_pool`,
   which can create/migrate the database. It reads base `peers` and takes the
   first stored address for each peer.
3. `dial_address` prepends `http://` to scheme-less addresses and leaves
   `http://`/`https://` values unchanged. Only the first address per peer is
   used.
4. `MeshState::load_from_dir` then loads seven mesh stores from
   `<data-dir>/mesh/`, starting empty on a first run when files are absent.
5. `save(state, data_dir)` creates `<data-dir>/mesh/` and calls `save_to_dir`,
   which writes the mesh snapshot and commit marker. Base files are not
   replaced.
6. Identity and peer writes remain with base `oag-sync`; this adapter is a
   reader of those sources. The mesh's own stores are written only here.

## What is durable, rejected, and left behind

Durable: the shared identity file, any database created by `open_pool`, and
mesh snapshots under `mesh/`. A `save` persists mesh subscriptions, inboxes,
acks, bridge tree, and other mesh stores but not base graph rows.

Rejected: identity/IO errors, storage/pool errors, persistence errors, and
filesystem errors from creating the mesh directory. A missing mesh directory on
load is treated as empty state rather than an error by `load_from_dir`.

The sharing is deliberate: a bridge declaration signed by this mesh node is
attributable to the base peer ID. No other cross-repository runtime connection
is established by this module. No adapter load or save was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0313a | Implemented adapter load/save and boundary comments | `crates/oag-mesh/src/node.rs:1-13`, `43-64`, `88-102` |
| B-0313b | Implemented base peer read and address conversion | `crates/oag-mesh/src/node.rs:66-86`, `104-111` |
| B-0313c | Implemented mesh snapshot load/write | `crates/oag-mesh/src/node.rs:59-63`, `88-101`; finding 0158 |
| B-0313d | Implemented errors | `crates/oag-mesh/src/node.rs:27-41` |
| B-0313e | New since explained commit | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/node.rs`; connection C-005 |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show` and a scoped diff. No load or
save was executed.

## Change since the previously explained commit

`node.rs` did not exist at
`9f5d89e9fcf944dc16eff61f17543e83fc6ad20c`; it is new at
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Finding 0168 introduced C-005;
this finding records the exact read/write boundary at the current head.

## Next investigation

Re-fetch all branches and choose the next largest gap, likely in `oag-listend`,
`oag-collisions`, or `oag-imagination`, whose explained commits remain behind
their latest heads.
