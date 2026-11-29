# 0308 — Bridge tree counts distinct declarers and walks edges both ways

Claim `B-0308`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`MeshTree` stores each declared `(mesh_group, member)` edge as a set of distinct
declaring peer IDs. Corroboration is that set's size. `shortest_path` treats
the directed declaration as traversable in either direction and filters by a
caller-selected minimum corroboration.

## Order of behavior

1. `add` verifies a signed `BridgeDeclaration` and its proof-of-work, then
   inserts the declaring peer ID into the edge's `HashSet`. A repeat declaration
   by the same peer changes nothing; a new distinct declarer bumps `sequence`.
2. `corroboration_for(group, member)` returns the set length. `members_of`
   returns direct members whose set meets a minimum.
3. `is_attested_base_cluster(name, min)` says some `BaseCluster(name)` edge
   anywhere in the tree has enough declarers. It confirms a cluster *name* is
   nested somewhere, not that a particular reporting peer belongs to it.
4. `base_clusters_under` recursively follows `MeshGroup` members to collect
   cluster names, with a visited set so cycles terminate.
5. `neighbors` treats each edge symmetrically: from a mesh group it yields the
   member; from a member it yields the containing mesh group. Edges below the
   corroboration threshold are ignored.
6. `shortest_path` runs BFS over those neighbors, rebuilding paths from the
   edge map on every call. It returns the fewest-hop path or `None`;
   `degrees_of_separation` is path length minus one.
7. `snapshot` serializes edges as peer-ID strings. `merge_snapshot` unions each
   edge's peer sets, drops unparsable IDs with warnings, and bumps sequence only
   when the set grows. It does not re-verify signatures or proof-of-work.

## What is durable, rejected, and left behind

Durable: edge sets and sequence in the seven-store snapshot; merge is additive
and idempotent. A snapshot merge trusts the source peer's prior verification,
unlike `add`'s independent checks.

Rejected: invalid declarations/proofs on `add`; unparsable peer IDs on snapshot
load are skipped with a warning. A path can be absent either because the mesh
is truly disconnected or because this node has not seen enough declarations;
the return value does not distinguish those cases.

The corroboration count is distinct identities, not truth. The module's own
documents leave attester standing and root-of-trust bootstrapping outside this
layer. No declaration or path query was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0308a | Implemented verified add and distinct-set edge model | `crates/oag-mesh/src/bridge.rs:280-304` |
| B-0308b | Implemented cluster-name attestation and recursive flattening | `crates/oag-mesh/src/bridge.rs:306-363` |
| B-0308c | Implemented symmetric neighbors and BFS | `crates/oag-mesh/src/bridge.rs:365-435` |
| B-0308d | Implemented snapshot union and trust note | `crates/oag-mesh/src/bridge.rs:437-501` |
| B-0308e | Unchanged since explained commit in its core shape | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/bridge.rs` |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show` and a scoped diff. No query was
executed.

## Change since the previously explained commit

`bridge.rs` changed substantially between
`9f5d89e9fcf944dc16eff61f17543e83fc6ad20c` and
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`; the current set-based corroboration,
snapshot merge, and membership cross-check are described at the new head.
Finding 0163 records a related transport-level boundary; this finding records
the tree's data model and traversal.

## Next investigation

Trace `oag_mesh::corroboration::ClaimCorroboration` at the current head: how
reports are grouped by claim/cluster, what distinctness is counted, and what
the two cross-check levels add.
