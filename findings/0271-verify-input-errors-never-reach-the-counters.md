# 0271 — Verify input errors never reach the counters

Claim `B-0271`: at core `fb54e431332a030a566099c76fb2558084765422`,
REST and MCP both authenticate, parse the assertion ID, and parse the result
string before calling `GraphService::verify_assertion`. Those pre-service
rejections do not increment `verification_jobs` or `verification_failures`.
Once the typed call happens, permission and commit errors are counted (finding
0270).

## Order of behavior

1. REST `verify_assertion` authenticates the bearer key, parses the path ID,
   converts optional RFC3339 `observed_at` to Unix seconds, and calls
   `VerifyResult::parse` on the raw string.
2. An unrecognized result returns `InvalidInput` listing the six accepted
   strings. A bad ID or timestamp also returns an API error before the graph
   service call.
3. MCP `graph_verify_assertion` authenticates, parses `assertion_id`, sets
   `observed_at` from the current system clock (it accepts no timestamp
   parameter), and parses the result string.
4. MCP returns `invalid_params` for a bad ID or result. Only a successful parse
   reaches `self.graph.verify_assertion`.
5. `VerifyResult` is a closed six-value vocabulary: `confirmed`,
   `not_confirmed`, `changed`, `contradicted`, `unreachable`, and `unknown`.

## What is durable, rejected, and left behind

Durable: nothing for a pre-service rejection—no event, no observation, and no
counter increment. The client receives an error response. A successful
service call may leave a signed `VerifyAssertion` event and observation; any
`Err` from that call leaves the process-lifetime failure count.

This narrows the metric help text: "verification jobs" counts calls that reach
`GraphService::verify_assertion`, not every HTTP request aimed at a verification
route. Authentication failures, malformed IDs, malformed timestamps, and bad
result strings are outside the counter. The field comment's "bad result string"
case applies only if a caller passes an already-invalid typed value directly to
the service; normal REST/MCP parsing prevents that.

REST can choose an observation time; MCP cannot. Both surfaces share the same
service, so a successful MCP verification is visible through REST reads. No
request was sent.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0271a | Implemented REST parse order | `crates/oag-api/src/handlers.rs:211-231`; `crates/oag-api/src/dto.rs:102-106`, `7-11` |
| B-0271b | Implemented MCP parse order | `crates/oag-mcp/src/server.rs:469-494` |
| B-0271c | Implemented closed result vocabulary | `crates/oag-core/src/assertion.rs:78-114` |
| B-0271d | Implemented counted service boundary | `crates/oag-graph/src/assert.rs:250-282`; `crates/oag-graph/src/service.rs:141-148` |
| B-0271e | Unchanged parse paths since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/handlers.rs crates/oag-mcp/src/server.rs` (no verification hunk) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and scoped diffs. No verification
request was executed.

## Change since the previously explained commit

The REST and MCP verification parsers are unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. The compared diff adds counters in
`oag-graph`; this finding locates the pre-service boundary those counters do
not see.

## Next investigation

Trace `oag_api::handlers::authenticate` and `GraphService::authenticate` at the
current head: key lookup, revocation filtering, actor binding, and which
permission errors arise after a valid bearer key.
