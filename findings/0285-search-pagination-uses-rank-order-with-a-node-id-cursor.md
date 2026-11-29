# 0285 — Search pagination uses rank order with a node-ID cursor

Claim `B-0285`: at core `fb54e431332a030a566099c76fb2558084765422`,
keyword search has two pagination paths. `search` uses SQLite `LIMIT/OFFSET`;
`search_after` uses a keyset cursor naming the last node ID and resolves that
node's current FTS rank for the same query. Both exclude suppressed nodes in
SQL and order by `(rank, node_id)`.

## Order of behavior

1. `nodes::search` sanitized query is passed to FTS5 `MATCH`, joined to `nodes`,
   filtered with `NOT IN (SELECT node_id FROM search_suppressions)`, and ordered
   `rank, node_id`.
2. `GraphService::search` clamps limit to `[0,1000]` and offset to at least
   zero, records search latency, and returns nodes.
3. `search_page` uses the cursor when present; otherwise it uses offset search
   and offers a cursor from the last row when the returned page is full.
4. `search_after` decodes a hexadecimal `NodeId` cursor. `current_rank`
   recomputes that row's rank for the current query; a stale cursor that no
   longer matches gives `NULL`, which makes the outer filter start over.
5. The keyset SQL selects rows after the boundary by
   `rank > boundary OR (rank = boundary AND node_id > boundary_id)`, fetches
   `limit + 1` rows, trims to the limit, and sets `next_cursor` from the last
   returned node when an extra row existed.
6. Malformed cursors are treated as no cursor rather than errors. A cursor from
   a different query is accepted but semantically unreliable because rank is
   query-specific.

## What is durable, rejected, and left behind

Durable: no pagination state is stored. The cursor is a 64-hex-digit node ID
carried by the caller; suppression is a live database filter, so a suppressed
row disappears without a rebuild.

Rejected: the service clamps absurd limits/offsets rather than rejecting them;
storage errors propagate. A malformed or stale cursor degrades to a fresh walk,
not an error. A full offset page can emit a cursor even when it is the last
page; the source treats fullness as the cheapest available signal.

The cursor deliberately stores row identity, not numeric rank, because FTS5
bm25 ranks shift as the corpus changes. It still cannot survive a true
reordering across the boundary. No SQL query or HTTP request was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0285a | Implemented offset SQL and live suppression | `crates/oag-storage/src/repo/nodes.rs:157-188` |
| B-0285b | Implemented cursor type and rationale | `crates/oag-storage/src/repo/nodes.rs:190-220` |
| B-0285c | Implemented current-rank and keyset SQL | `crates/oag-storage/src/repo/nodes.rs:222-311` |
| B-0285d | Implemented service paging contracts | `crates/oag-graph/src/search.rs:42-150` |
| B-0285e | Added keyset path since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-storage/src/repo/nodes.rs crates/oag-graph/src/search.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No query was
run.

## Change since the previously explained commit

At `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`, search used offset-only paging.
The current commit adds `SearchCursor`, `current_rank`, `search_after`,
`search_page`, and REST/MCP offset/cursor parameters. Findings 0173 and 0223
still describe the older contract; this finding records the current two-path
implementation.

## Next investigation

Trace the FTS5 trigger/maintenance SQL in the migrations at the current head:
which node fields are indexed, whether aliases are included, and how updates
and deletes are synchronized.
