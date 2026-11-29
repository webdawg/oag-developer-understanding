# 0283 — Subgraph `max_nodes` is checked before each edge, not each node

Claim `B-0283`: at core `fb54e431332a030a566099c76fb2558084765422`,
`get_subgraph` checks its node cap at the start of each hop and each edge,
then inserts both endpoints of an edge without another cap check. The cap is
therefore a soft bound: a two-new-node edge can take the visited set from
`max_nodes - 1` to `max_nodes + 1`. REST defaults are depth 1 and 200 nodes.

## Order of behavior

1. REST requires `graph:read`, parses `node`, and calls
   `get_subgraph(node, depth ?? 1, max_nodes ?? 200)`.
2. The root must exist; otherwise `NotFound` is returned before traversal.
3. Each hop checks `visited_nodes.len() >= max_nodes` before processing the
   frontier. Each edge check uses the same condition before inserting that
   edge into the visited-edge map.
4. For an accepted edge, both endpoint nodes are considered. Each absent node
   is fetched and inserted with the current hop as distance; there is no cap
   check between the two endpoints.
5. After traversal, all assertions for visited edges are collected. Nodes and
   edges are then sorted; assertions remain in the earlier HashMap-key order,
   as finding 0176 records.
6. The returned struct contains distance-tagged nodes, edges, and assertions.

## What is durable, rejected, and left behind

Durable: nothing. This is a derived read over projected graph tables.

Rejected: a missing root, malformed node ID, failed authentication, and SQL
errors. A node endpoint that no longer has a row is silently skipped even
though its edge was already added.

The cap bounds traversal work but not returned edge or assertion counts: edges
that add no new node still count toward `visited_edges`, and every assertion on
each visited edge is appended without a cap. The exact one-node overshoot
follows from the check placement, not from an executed traversal. No HTTP
request was sent.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0283a | Implemented BFS and cap checks | `crates/oag-graph/src/subgraph.rs:26-78` |
| B-0283b | Implemented assertion collection and sorted outputs | `crates/oag-graph/src/subgraph.rs:80-100` |
| B-0283c | Implemented REST defaults | `crates/oag-api/src/handlers.rs:294-306`; `crates/oag-api/src/dto.rs:172-177` |
| B-0283d | Implemented touching-edge SQL | `crates/oag-storage/src/repo/edges.rs:111-124` |
| B-0283e | Changed sorting since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/subgraph.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No traversal
or request was executed.

## Change since the previously explained commit

At `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`, the BFS and cap placement were
the same but all three output arrays came from unordered maps. The current
commit sorts nodes and edges; finding 0176 records that assertions were not
sorted. Finding 0063's soft-cap observation still holds; this finding records
the exact check granularity and REST defaults.

## Next investigation

Trace `oag_graph::resolve` at the current head: which candidate node fields
are compared, how candidates are ordered, and what `confidence` means on a
`Found` outcome.
