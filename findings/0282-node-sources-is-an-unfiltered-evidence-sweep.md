# 0282 — Node sources is an unfiltered evidence sweep

Claim `B-0282`: at core `fb54e431332a030a566099c76fb2558084765422`,
`GraphService::find_sources` returns every evidence row attached to every
assertion on every edge touching a node. It does not filter by assertion
status, deduplicate evidence, sort, cap the result, or check that the node
exists first.

## Order of behavior

1. `find_sources` acquires one SQLite connection and calls
   `edges::list_touching(node)`.
2. That SQL selects edges where the node is either `subject_node_id` or
   `object_node_id`; an unknown node simply has no matching edges.
3. For each touching edge, the service calls `list_by_edge`, which returns all
   assertions regardless of active/disputed/retracted status.
4. For each assertion, it calls `list_evidence` and extends one flat vector
   with the returned `oag_core::Evidence` values.
5. REST wraps that vector as `{"sources": [...]}` after `graph:read` auth and
   node-ID parsing. MCP's `graph_find_sources` calls the same service.

## What is durable, rejected, and left behind

Durable: nothing is written. The response is a derived read over projected
rows.

Rejected: missing/invalid bearer keys, malformed node IDs, and storage errors.
An absent node is not a distinct error; it yields no touching edges and an
empty source list.

The same evidence item can appear more than once if it supports several
assertions or several touching edges. Full `Evidence` objects are returned,
including URI, title, excerpt, content hash, times, and merged metadata. No
corroboration scoring or confidence ordering is applied; callers must interpret
the evidence themselves. No query or request was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0282a | Implemented service sweep | `crates/oag-graph/src/sources.rs:7-27` |
| B-0282b | Implemented touching-edge SQL | `crates/oag-storage/src/repo/edges.rs:111-124` |
| B-0282c | Implemented authenticated REST wrapper | `crates/oag-api/src/handlers.rs:89-103` |
| B-0282d | Implemented MCP sharing | `crates/oag-mcp/src/server.rs:333-345` |
| B-0282e | Implemented evidence shape | `crates/oag-core/src/evidence.rs:65-87` |
| B-0282f | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/sources.rs crates/oag-api/src/handlers.rs` (no source-sweep hunk) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No database
query or HTTP request was run.

## Change since the previously explained commit

`find_sources`, its REST handler, and its MCP caller are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. Finding 0196 described this sweep
at the older head; this finding re-confirms it at the current commit and records
the exact absence of filters and deduplication.

## Next investigation

Trace `oag_api::subgraph` and `GraphService::get_subgraph` at the current head:
edge/node selection, depth bounds, assertion ordering, and how it differs from
`find_sources`.
