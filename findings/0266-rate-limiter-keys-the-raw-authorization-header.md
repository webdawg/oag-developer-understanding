# 0266 — The HTTP rate limiter keys the raw Authorization header

Claim `B-0266`: at core `fb54e431332a030a566099c76fb2558084765422`,
`rate_limit_middleware` buckets REST and `/mcp` requests by the complete
`Authorization` header string—or the literal `anonymous`—before any handler
validates that key. A rejected request now gets a `429` with a computed
`Retry-After` header instead of a bare status.

## Order of behavior

1. The middleware reads `Authorization` as a string and uses it as the key.
   There is no parse, hash, or authentication step at this point.
2. `check` locks a `Mutex<HashMap<String, (Instant, u32)>>`. If the map has
   more than 10,000 keys, it first removes entries whose window has expired.
3. It creates a key at the current `Instant` with count zero if absent, resets
   it if more than 60 seconds have elapsed, increments the count, and accepts
   while the count is at most 120. The 120th request passes; the 121st fails.
4. On rejection, `retry_after_secs` computes `60s - elapsed`, floors it to
   whole seconds, and returns at least one second even for an unseen key. The
   response is `429` with `Retry-After`.
5. The same `AppState.rate_limiter` `Arc` is used by the REST router and the
   separately mounted MCP router. Transfer and gateway requests use distinct
   limiter instances in `AppState`, keyed by verified peer IDs rather than
   bearer strings.

## What is durable, rejected, and left behind

Durable: only in-memory counters for the process lifetime. A restart clears all
windows. There is no persistence or distributed coordination across peers.

Rejected: the request beyond a key's 120-request fixed-window budget. It does
not reach the handler. A `Retry-After` value is derived from the same in-memory
window; it is a hint, not a reservation.

The map sweep is reactive: it runs only when the tracked-key count exceeds
10,000. Distinct invalid bearer strings each create a bucket before
authentication, so an attacker can create many keys; the source comment says
this sweep bounds steady-state growth to keys active in the last window. The
raw header is used as a map key, so two syntactically different headers are
different budgets even if a later authenticator would treat them identically.
No HTTP requests were sent.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0266a | Implemented fixed window and sweep | `crates/oag-api/src/rate_limit.rs:12-36`, `44-74` |
| B-0266b | Implemented key extraction and 429 response | `crates/oag-api/src/rate_limit.rs:94-116` |
| B-0266c | Implemented Retry-After calculation | `crates/oag-api/src/rate_limit.rs:76-86` |
| B-0266d | Implemented shared REST/MCP limiter and separate peer limiters | `crates/oag-api/src/state.rs:21-26`, `125-150`; `crates/oag-cli/src/serve.rs:119`, `262-277` |
| B-0266e | Implemented transfer/gateway peer-ID keying | `crates/oag-api/src/transfer.rs:560-566`; `crates/oag-api/src/gateway.rs:796-801` |
| B-0266f | Added Retry-After since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/rate_limit.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No request
or timer measurement was executed.

## Change since the previously explained commit

At `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`, rejection returned a bare
`StatusCode::TOO_MANY_REQUESTS`. At
`fb54e431332a030a566099c76fb2558084765422`, `retry_after_secs` computes a
minimum-one-second value and the middleware returns `429` with `Retry-After`.
Finding 0018's window and keying summary still holds; this finding records the
new response and the exact namespace boundaries.

## Next investigation

Trace `oag_api::metrics` at the current head: which counters and histograms
are exported, whether rate-limited requests are counted, and how the live
sync/replication counters are injected into `AppState`.
