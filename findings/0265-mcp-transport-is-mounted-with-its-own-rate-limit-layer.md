# 0265 — MCP transport is mounted with its own rate-limit layer

Claim `B-0265`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag serve` enables MCP only when configured, mounts the Streamable HTTP
service at `/mcp`, and gives that route its own router-level rate-limit layer
before merging it with REST. Each MCP session gets a cloned service over the
same `Arc` graph, embedding provider, and crawler; tool calls still perform
their own bearer authentication.

## Order of behavior

1. `resolve` decides `mcp_enabled`. `serve` builds the REST router, then
   conditionally calls `streamable_http_service` with the same graph,
   embedding provider, and crawler `Arc`s.
2. The transport factory clones those `Arc`s into a new `OagMcpServer` per
   session. It uses `LocalSessionManager::default()` and
   `StreamableHttpServerConfig::default()`; no session persistence or custom
   transport policy is shown.
3. `build_app` puts `route_service("/mcp", ...)` on a small router and applies
   `rate_limit_middleware` with the same `AppState` used by REST. That router
   is merged into the REST router.
4. The source comment records why: adding `/mcp` after REST router layers were
   applied had left it unthrottled; a separate wrapper router makes the layer
   apply regardless of Axum's layer ordering.
5. The whole app listens on one TCP address and uses one graceful-shutdown
   signal. There is no MCP-specific bind or shutdown path in `serve`.
6. Once a tool method runs, `authenticate` extracts the bearer header and
   calls the shared graph authenticator. Read tools additionally require
   `GraphRead` (finding 0264).

## What is durable, rejected, and left behind

Durable: MCP sessions exist in the process-local `LocalSessionManager`; the
shared graph/service state outlives individual sessions. No transport-level
session store, file, or database row is shown.

Rejected: with MCP disabled, `/mcp` is not mounted at all. A request that
passes the router rate limiter still fails individual tool calls without a
valid bearer key. A rate-limited request is rejected before the tool body runs
by the HTTP middleware.

The MCP route shares the rate-limit middleware and state with REST but not
necessarily the REST router's other layers: `build_app` applies only the rate
limit layer to the small `/mcp` router before merging. The source comment's
live observation is historical evidence in the code, not a measurement made
here. No server was started and no request was sent.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0265a | Implemented transport factory and session manager | `crates/oag-mcp/src/transport.rs:10-26` |
| B-0265b | Implemented conditional serve mount | `crates/oag-cli/src/serve.rs:118-123`, `135-139` |
| B-0265c | Implemented separate rate-limited MCP router | `crates/oag-cli/src/serve.rs:248-277` |
| B-0265d | Implemented single listener and graceful shutdown | `crates/oag-cli/src/serve.rs:182-185` |
| B-0265e | Implemented per-tool bearer auth | `crates/oag-mcp/src/server.rs:45-52`, `87-102` |
| B-0265f | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-mcp/src/transport.rs crates/oag-cli/src/serve.rs` (no transport/build_app hunk) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and scoped diffs. No MCP
session or HTTP request was executed.

## Change since the previously explained commit

`streamable_http_service` and `build_app` are unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. The `serve.rs` diff only wires
replication-byte counters into `AppState`. Finding 0228 still describes shared
services/auth; this finding records the transport mount and the exact layer
boundary.

## Next investigation

Trace `oag_api::rate_limit::rate_limit_middleware` at the current head: its
key namespace, fixed window, limits, cleanup threshold, and how the same
`AppState` instance is reached from REST and MCP routes.
