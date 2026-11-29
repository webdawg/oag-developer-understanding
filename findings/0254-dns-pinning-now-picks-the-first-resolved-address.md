# 0254 — DNS pinning now picks one deterministic address, preferring IPv4

Claim `B-0254`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag_crawler::fetch` validates every resolved address, reduces the set with
`prefer_ipv4`, and pins the client to exactly the first remaining address. This
is a change from the explained baseline: `build_pinned_client` used to loop over
all addresses, but `reqwest`'s `resolve` overwrote each call and silently kept
the last one. The crawler and the gateway now call the same shared helpers.

## Order of behavior

1. `resolve_and_validate(host, port, allow_private_networks)` resolves with
   `lookup_host`, rejects an empty result, and, unless private networks are
   allowed, rejects the whole set if any resolved IP is blocked.
2. `safe_fetch` passes the set through `prefer_ipv4`. That function returns the
   first IPv4 address when one exists; otherwise it leaves the set unchanged,
   so IPv6-only hosts remain reachable.
3. `build_pinned_client` disables automatic redirects, sets timeout and user
   agent, then calls `builder.resolve(host, addrs.first())` once. TLS SNI and
   certificate validation still use the original hostname; only the socket
   target is pinned.
4. The gateway's HTTP upstream path calls the same three helpers in the same
   order. It builds a gateway-specific `CrawlerConfig` with a 15-second timeout
   and `oag-gateway` user agent, then runs its own manual redirect loop. Each
   redirect repeats scheme, host, port, DNS validation, IPv4 preference, and
   pinning.
5. A blocked address prevents any pinning or connection. A pin to an unusable
   first address fails without trying another resolved address; the
   determinism comes from the earlier choice rather than a connection retry.

## What is durable, rejected, and left behind

Durable: no files or graph state. The client is rebuilt per fetch/redirect hop
and discarded after the request. A successful fetch yields a body and BLAKE3
hash to the crawler or gateway.

Rejected: DNS failure, empty address set, any blocked IP when private networks
are not allowed, unsupported scheme, missing host/port, client build failure,
and connection failure to the single pinned address. Private-network allowance
skips the IP blocklist but does not change the one-address pin.

The `prefer_ipv4` helper is a reachability bias, not a security expansion: all
resolved addresses were already validated before reduction. An operator-allowed
private-network fetch still pins one address, not the whole validated set. No
DNS lookup or HTTP request was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0254a | Implemented resolution and validation of every address | `crates/oag-crawler/src/fetch.rs:49-85` |
| B-0254b | Implemented IPv4 preference | `crates/oag-crawler/src/fetch.rs:112-125` |
| B-0254c | Implemented single-address pin and preserved TLS host | `crates/oag-crawler/src/fetch.rs:87-110` |
| B-0254d | Implemented crawler call order | `crates/oag-crawler/src/fetch.rs:127-149` |
| B-0254e | Implemented gateway reuse | `crates/oag-api/src/gateway.rs:537-572` |
| B-0254f | Changed behavior since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-crawler/src/fetch.rs`; `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/gateway.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and scoped diffs. No request,
DNS lookup, or test was run.

## Change since the previously explained commit

At `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`, `build_pinned_client` looped
over the address set and `safe_fetch` did not call `prefer_ipv4`; the effective
pin was the last resolved address. At
`fb54e431332a030a566099c76fb2558084765422`, `prefer_ipv4` lives in the crawler,
`safe_fetch` calls it, and `build_pinned_client` pins only the first address.
The gateway's private copy of the helper was removed and replaced with the
shared crawler call. Findings 0138 and 0139 still describe validation and the
blocklist; this finding records the new address-selection behavior.

## Next investigation

Re-audit `oag_crawler::fetch::safe_fetch` at the current head as a whole: the
manual redirect loop, content-type gate, byte cap, final URL, and hash it
returns after the new pinning order.
