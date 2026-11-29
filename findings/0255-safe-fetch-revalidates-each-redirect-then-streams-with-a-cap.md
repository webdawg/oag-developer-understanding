# 0255 — `safe_fetch` revalidates every redirect, then streams with a byte cap

Claim `B-0255`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag_crawler::fetch::safe_fetch` does not let `reqwest` follow redirects. It
performs up to five manual redirect hops, repeating scheme/SSRF/DNS/pin checks
on each target URL, then rejects non-success final statuses, six-content-type
allowlist misses, and bodies over the configured byte cap. The returned hash is
BLAKE3 over the accepted bytes, not a validation of the URL's claimed content.

## Order of behavior

1. The loop runs for hop values `0..=5`. Each iteration requires `http` or
   `https`, a host, and a port or known default port.
2. It calls `resolve_and_validate`, applies `prefer_ipv4`, builds a
   no-redirect client pinned to the first remaining address, and issues a GET.
3. A redirection status consumes the hop: the next URL is `current.join(Location)`,
   a missing `Location` is an error, and hop 6's redirect is `TooManyRedirects`.
   The next iteration starts the full validation sequence again.
4. A final response is passed to `error_for_status_ref`, so `4xx`/`5xx` statuses
   fail before body acceptance.
5. `Content-Type` is taken before `;`, trimmed, lowercased, and compared exactly
   against `text/html`, `application/xhtml+xml`, `application/json`,
   `application/ld+json`, `text/plain`, and `text/markdown`. A missing header
   becomes the empty string and fails.
6. `Content-Length` is rejected when larger than `max_response_bytes`. The body
   is then streamed into a vector and rejected as soon as accumulated bytes
   exceed the same cap.
7. On success it returns `final_url` from the response, the normalized content
   type, the body, and `blake3:<hex>` of those bytes.

## What is durable, rejected, and left behind

Durable inside this function: only the in-memory `FetchedPage`; no file or graph
write occurs here. Callers use the hash and body for their own evidence or
assertion paths.

Rejected: unsupported schemes, missing host/port, DNS failure or empty result,
any blocked address when private networks are disallowed, missing redirect
location, more than five redirects, unsuccessful final HTTP status, a content
type outside the six-entry list, declared or streamed oversize bodies, and
stream errors. There is no retry after a rejected hop; the caller receives a
typed `CrawlError`.

A redirect target gets the same safety checks as the original URL, so a
redirect into a blocked address cannot bypass the SSRF rule. A hash is computed
only after the body passed the cap; the source does not compare it against any
CID or claimed digest here. No fetch or redirect was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0255a | Implemented redirect loop and scheme/host/port checks | `crates/oag-crawler/src/fetch.rs:127-164`, `209-210` |
| B-0255b | Implemented per-hop validation and pin | `crates/oag-crawler/src/fetch.rs:49-125`, `139-146` |
| B-0255c | Implemented status and content-type gates | `crates/oag-crawler/src/fetch.rs:167-181`, `12-19` |
| B-0255d | Implemented declared and streamed byte caps | `crates/oag-crawler/src/fetch.rs:183-198` |
| B-0255e | Implemented final URL and BLAKE3 result | `crates/oag-crawler/src/fetch.rs:200-206` |
| B-0255f | Changed call order since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-crawler/src/fetch.rs` (only the `prefer_ipv4` insertion in `safe_fetch` plus helper/tests) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No crawler
request was run.

## Change since the previously explained commit

The redirect loop, content-type allowlist, byte cap, and hash are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. Finding 0254 records the one
behavioral change: `prefer_ipv4` now runs before the client is pinned. Findings
0140 and 0030 still describe the narrow type gate and the hash's meaning.

## Next investigation

Trace `oag_crawler::robots::RobotsRules::parse` and `check_robots` at the current
head: which directives are honored, what user-agent matching means, and what an
unfetchable `robots.txt` permits.
