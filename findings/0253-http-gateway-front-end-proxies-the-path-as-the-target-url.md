# 0253 — The HTTP gateway front end treats the request path as the target URL

Claim `B-0253`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag gateway`'s HTTP listener exposes one GET catch-all route. The request path,
with its query string reattached, is interpreted as the URL to resolve through
the normal gateway engine. On success the external client receives the selected
result's status and body; upstream `Cache-Control` is not forwarded. Resolution
failures become gateway error statuses, and an impossible NTP result becomes
`500`.

## Order of behavior

1. `serve` requires enough configured query peers before binding the separate
   HTTP listener. It prints the address, then binds a TCP listener in the main
   task. A bind error therefore aborts `serve`, unlike the NTP front end's
   post-bind log.
2. `http_front_end_router` contains only
   `GET /{*target} -> http_front_end_handler`. No bearer auth, rate-limit, or
   body-limit layer is shown on this router; it is a separate listener from the
   main REST router.
3. The handler rebuilds the target as the captured path plus `?` and the raw
   query string when one exists. It passes that string as
   `GatewayService::Http { url: target }` to `resolve_for_front_end`.
4. Resolution follows cache, signed peer quorum, direct upstream GET, then
   relay. Direct upstream GET is disabled by default and, when enabled, uses an
   SSRF-guarded DNS-pinned client with a response byte cap.
5. An `Http` result is returned as `(status, body)`. `StatusCode::from_u16`
   falls back to `200` if the upstream status number is not representable.
   `content_hash` and `cache_control` from the result are discarded here.
6. An `Ntp` result from this service would be `500`. A `GatewayError` is mapped
   by `IntoResponse`: signature/nonce/peer-ID/clock errors to `401`, rate limits
   to `429`, no-quorum/cannot-resolve/upstream failures to `502`, and internal
   errors to `500`.

## What is durable, rejected, and left behind

Durable: only an in-memory cache entry if the resolution path produced a
quorum result; the front end writes no graph event, file, or receipt. The body
is streamed back to the external client from the selected result.

Rejected: non-GET methods have no matching route. A malformed target URL, an
unsupported scheme, a blocked private address when upstream fetching is not
allowed, an oversized response, failed peer verification, no quorum, and no
origin/relay all produce an error response. An upstream HTTP error status is
not itself rejected by the direct-fetch loop: it is part of the result and can
be propagated to the outside client if peers agree on it.

The source comment notes that a target URL containing its own unencoded `?`
is split early by this path/query convention and must be percent-encoded. The
handler does not expose the selected result's `served_from` or `content_hash`
to the outside client. No listener was started and no request was sent.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0253a | Implemented listener guard and TCP bind | `crates/oag-cli/src/serve.rs:160-170` |
| B-0253b | Implemented catch-all GET router | `crates/oag-api/src/gateway.rs:810-820` |
| B-0253c | Implemented target reconstruction and response mapping | `crates/oag-api/src/gateway.rs:822-838` |
| B-0253d | Implemented resolution engine | `crates/oag-api/src/gateway.rs:445-488` |
| B-0253e | Implemented SSRF-guarded bounded upstream fetch | `crates/oag-api/src/gateway.rs:537-615` |
| B-0253f | Implemented gateway error statuses | `crates/oag-api/src/gateway.rs:184-204` |
| B-0253g | Documented GET-only scope and URL convention | `crates/oag-api/src/gateway.rs:67-75`, `810-815` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show`. No listener, HTTP request, or
upstream fetch was executed.

## Change since the previously explained commit

The HTTP front-end handler and router are unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. The only gateway change in that
range is the `prefer_ipv4` helper moving into `oag-crawler`; the called helper
now comes from the crawler module. Earlier gateway findings still describe the
resolver; this finding records the outside-facing adapter's URL and response
boundaries.

## Next investigation

Trace `oag_crawler::fetch::resolve_and_validate`, `build_pinned_client`, and
`prefer_ipv4` at the current head: the SSRF checks, DNS address choice, and
redirect policy shared by crawler and gateway upstream fetches.
