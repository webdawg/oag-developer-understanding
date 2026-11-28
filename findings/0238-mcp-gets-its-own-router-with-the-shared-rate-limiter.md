# 0238 — MCP gets its own router with the shared rate limiter

Claim `B-0238`: at core `fb54e431332a030a566099c76fb2558084765422`, when MCP
is enabled, `build_app` mounts it as a separate one-route Axum router with its
own `rate_limit_middleware` layer. The state passed to that layer is a clone of
the REST `AppState`, so MCP and REST share the same `Arc<RateLimiter>` and
120-request-per-minute budget per raw Authorization header.

## Order of behavior

1. `run` builds `rest_router` from `oag_api::build_router(state.clone())` merged
   with the sync router, then optionally calls
   `oag_mcp::streamable_http_service(graph, embedding_provider, crawler)`.
2. `build_app` creates `Router::new().route_service("/mcp", mcp_service)` and
   applies `rate_limit_middleware` with a cloned `rate_limit_state`.
3. It merges that MCP router into the REST router and serves the combined app.
   With MCP disabled, it returns the REST router unchanged.
4. The middleware keys on the raw `Authorization` header or `"anonymous"`, the
   same key as REST. `AppState` clones share the rate limiter arc.
5. MCP tool handlers still authenticate internally; the middleware only limits
   volume before the tool runs.

## What is durable, rejected, and left behind

Durable: no rate-limit state is persisted. Rejected: an over-limit MCP call gets
HTTP 429 with `Retry-After` before tool dispatch. Because the limiter is shared,
REST and MCP calls using the same key draw down the same window.

The source comment says a previous layering let `/mcp` exceed 130 consecutive
calls while REST was already rate-limited. That measurement is Documented
intent in the comment, not reproduced here. The separate router avoids relying
on Axum layer ordering. No app or MCP call was started.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0238a | Implemented MCP router and layer | `crates/oag-cli/src/serve.rs:258-277` |
| B-0238b | Implemented call site | `crates/oag-cli/src/serve.rs:119-123` |
| B-0238c | Implemented shared AppState limiter | `crates/oag-api/src/state.rs:21-24`, `111-150` |
| B-0238d | Implemented rate-limit keying | `crates/oag-api/src/rate_limit.rs:94-116` |
| B-0238e | Unchanged since explained commit | `git diff 87f9e8c1..fb54e431 -- crates/oag-cli/src/serve.rs` (no `build_app` change) |

Verification: source inspection via `git show origin/main:<path>` and a scoped
diff. No app server or MCP call was executed.

## Change since the previously explained commit

`build_app` and its MCP-layer rationale are unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`; the serve diff only adds
replication-byte counter wiring (finding 0237). Finding 0235 records the REST
router limiter; this finding records MCP's separate mount and shared budget.

## Next investigation

Re-fetch on the next invocation, then choose the largest remaining gap from
the journal and revision table.
