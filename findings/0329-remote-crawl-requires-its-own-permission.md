# 0329 — Remote crawl requires its own permission

Claim `B-0329`: at core `fb54e431332a030a566099c76fb2558084765422`,
REST and MCP expose crawling only to callers holding `graph:crawl`, not merely
`graph:assert`. The request body contains only a URL; no caller can override the
server's SSRF/private-network policy. Both surfaces call the same crawler, but
their error mappings differ.

## Order of behavior

1. `Permission` is a closed enum containing `graph:crawl`, separate from
   `graph:assert` and `admin`. `AuthContext::require` accepts the exact
   permission or admin bypass.
2. REST `POST /api/v1/crawl` authenticates the bearer key, requires
   `GraphCrawl`, parses `CrawlRequest.url`, and calls `state.crawler.crawl`.
3. MCP `graph_crawl` authenticates, requires `GraphCrawl`, parses
   `CrawlParams.url`, and calls `self.crawler.crawl`.
4. Neither request DTO carries `allow_private_networks` or crawler config; the
   server's configured SSRF/private-network policy is the only policy used.
5. REST maps unsupported scheme/no host to `400`, blocked address/robots to
   `403`, DNS/redirect/size/content-type/HTTP failures to `502`, and client
   build/graph failures to `500`.
6. MCP's `map_crawl_err` collapses unsupported scheme, no host, blocked
   address, and robots into `invalid_params`; graph errors reuse `map_err`; all
   other crawl errors become MCP internal errors.
7. A successful crawl can assert facts and evidence and pin content through the
   shared `CrawlerService`; the tool itself does not add a separate write path.

## What is durable, rejected, and left behind

Durable: the crawler's normal graph/pinning side effects from a permitted call.
The crawl endpoint itself does not grant extra permissions or store the caller's
URL policy override.

Rejected: invalid keys, missing `graph:crawl` (unless admin), malformed URLs,
and every SSRF/robots/fetch/content-type failure. The two transports report
those rejections with different status/error shapes.

The separation exists because a crawl directs this peer's outbound network
egress to a caller-supplied URL; the source treats that risk as distinct from
authoring an assertion. No crawl request was sent.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0329a | Implemented permission vocabulary | `crates/oag-core/src/actor.rs:71-113` |
| B-0329b | Implemented REST crawl handler and mapping | `crates/oag-api/src/crawl.rs:1-8`, `46-87` |
| B-0329c | Implemented MCP crawl tool and mapping | `crates/oag-mcp/src/server.rs:35-43`, `577-592`; `crates/oag-mcp/src/params.rs:137-139` |
| B-0329d | Implemented shared crawler effects | `crates/oag-crawler/src/crawler.rs`; finding 0257 |
| B-0329e | Unchanged since explained commit | `git diff 87f9e8c1..fb54e431 -- crates/oag-core/src/actor.rs crates/oag-api/src/crawl.rs` (no output) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No crawl was
executed.

## Change since the previously explained commit

Remote crawl and `graph:crawl` are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. Finding 0059 records the shared
permission; this finding records the exact request DTOs, policy boundary, and
different error mappings.

## Next investigation

Re-fetch and choose the next gap; the MCP streamable-HTTP session config and
REST router mounting were covered earlier, so consider event payload validation
or actor-state projection next.
