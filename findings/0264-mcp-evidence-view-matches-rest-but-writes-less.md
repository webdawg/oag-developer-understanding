# 0264 — MCP evidence reads match REST, but evidence writes are narrower

Claim `B-0264`: at core `fb54e431332a030a566099c76fb2558084765422`,
`graph_get_assertion` in MCP calls the same four graph list methods as the REST
assertion handler and returns the same five top-level keys. MCP evidence writes,
however, accept `pinned_cid` but not arbitrary metadata or timestamps, and the
new `graph_pins` tool exposes the same recorded-CID index as REST.

## Order of behavior

1. Each tool goes through `traced`, which extracts a bearer key, calls
   `GraphService::authenticate`, records the actor ID on the span, and maps
   graph errors to MCP `ErrorData`.
2. `graph_get_assertion` calls `authenticate_read`, parses the assertion ID,
   loads the assertion, then calls `list_evidence`, `list_observations`,
   `list_disputes`, and `list_retractions`.
3. Its JSON result contains `assertion`, `evidence`, `observations`,
   `disputes`, and `retractions`—the same structure as the REST handler
   (finding 0263). Evidence rows still expose CID only through merged metadata.
4. `graph_assert` and `graph_add_evidence` convert `EvidenceParam` through
   `evidence_input`. That maps type, URI, title, excerpt, content hash, and
   `pinned_cid`, but hard-codes `observed_at = None`, `retrieved_at = None`,
   and `metadata = None`.
5. `graph_pins` calls `authenticate_read` and either `holds_pin(cid)` or
   `list_pins`/`pin_count`. Like REST, it echoes the caller's raw `limit` while
   the graph service clamps the actual query.

## What is durable, rejected, and left behind

Durable: only the graph events written by write tools and their projected
rows. Read tools create no state. MCP and REST share the local graph service,
so an assertion written through either surface is visible through the other
after projection.

Rejected: missing/invalid bearer keys, missing `graph:read` for read tools,
invalid IDs, graph errors, and unknown assertions. MCP error text is mapped to
`invalid_params` rather than HTTP status codes.

The write difference is material: REST's `EvidenceRequest` accepts RFC3339
timestamps and arbitrary metadata; MCP's `EvidenceParam` has neither. A CID
sent through MCP is a caller assertion that survives into projected metadata,
but MCP cannot set the receipt metadata used by transfer records or arbitrary
operator annotations. No MCP tool call was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0264a | Implemented shared authentication and tracing | `crates/oag-mcp/src/server.rs:45-66`, `68-120` |
| B-0264b | Implemented assertion read tool | `crates/oag-mcp/src/server.rs:348-379` |
| B-0264c | Implemented evidence write conversion | `crates/oag-mcp/src/server.rs:54-66`, `396-443` |
| B-0264d | Implemented evidence parameter schema | `crates/oag-mcp/src/params.rs:66-96` |
| B-0264e | Implemented pin discovery tool | `crates/oag-mcp/src/server.rs:304-331`; `crates/oag-mcp/src/params.rs:50-57` |
| B-0264f | Added pin tool since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-mcp/src/server.rs crates/oag-mcp/src/params.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No MCP
server or tool call was run.

## Change since the previously explained commit

`graph_get_assertion` and `evidence_input` are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. The compared diff adds
`graph_pins`, `PinsParams`, and pagination/alias-related parameters. Finding
0228 still describes the shared service/auth boundary; this finding records
the exact read/write evidence asymmetry.

## Next investigation

Trace `oag_mcp::transport::streamable_http_service` at the current head: route
mounting, bearer extraction, session behavior, and how it shares or does not
share the REST router's rate limiter.
