# 0328 — MCP read tools mirror REST, with one resolve-shape difference

Claim `B-0328`: at core `fb54e431332a030a566099c76fb2558084765422`,
MCP graph read tools call the same `GraphService` methods as REST under
`graph:read`. Search, node, subgraph, corroboration, and roadmap shapes match
REST; `graph_resolve` omits the `canonical_uri` field that REST includes in an
exact match.

## Order of behavior

1. `graph_search` uses `semantic_search` when requested, returning
   `{"results": ranked}` with no cursor. Otherwise it calls `search_page` with
   limit, offset, and cursor, returning `results` plus `next_cursor`.
2. REST `search` uses the same two branches and the same output shapes.
3. `graph_resolve` maps `Found` to node ID, canonical identifier, type, and
   confidence; `Candidates` to the node list; `NotFound` to an empty candidate
   list. REST's `Found` additionally includes `canonical_uri`.
4. `graph_get_node` returns `node`, `aliases`, and `authority`, matching REST.
   `graph_get_actor`, `graph_get_edges`, `graph_get_edge`,
   `graph_get_corroboration`, `graph_list_roadmap_proposals`, and
   `graph_get_subgraph` are thin wrappers around the same service calls.
5. `graph_get_subgraph` defaults to depth 1 and 200 nodes, matching REST.
6. Every tool calls `authenticate_read` first and is wrapped by `traced`, which
   records an actor ID on the span and a completion result.

## What is durable, rejected, and left behind

Durable: nothing from reads. Authority, corroboration, and subgraph outputs are
derived from current graph state; no cache is populated by these tools.

Rejected: missing/invalid bearer keys, missing `graph:read`, malformed IDs, and
graph errors. Semantic search with the default disabled provider returns a typed
embedding error mapped to MCP `ErrorData`.

The resolve difference is in the response DTO, not the resolver: both surfaces
call `GraphService::resolve`. MCP clients needing canonical URI can use
`graph_get_node` after a `Found` result. No tool call was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0328a | Implemented MCP search/resolve/read tools | `crates/oag-mcp/src/server.rs:135-302` |
| B-0328b | Implemented REST search and resolve shapes | `crates/oag-api/src/handlers.rs:15-33`, `270-292` |
| B-0328c | Implemented MCP auth/tracing wrapper | `crates/oag-mcp/src/server.rs:87-134` |
| B-0328d | Added MCP cursor parameters since explained commit | `git diff 87f9e8c1..fb54e431 -- crates/oag-mcp/src/params.rs crates/oag-mcp/src/server.rs` |
| B-0328e | Shared services boundary | finding 0228 |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No MCP tool
was invoked.

## Change since the previously explained commit

At `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`, MCP `graph_search` called
offset-free `graph.search` and returned a bare ranked list. The current commit
adds offset/cursor parameters and `search_page` output. Finding 0173 records
the underlying pagination contract; this finding records the MCP surface and
the remaining resolve DTO difference.

## Next investigation

Trace `oag_mcp::transport` session behavior and the `graph_crawl` tool's
permission boundary at the current head.
