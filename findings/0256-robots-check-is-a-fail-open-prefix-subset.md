# 0256 — The robots check is a fail-open prefix subset

Claim `B-0256`: at core `fb54e431332a030a566099c76fb2558084765422`,
the crawler evaluates only `User-agent` and `Disallow` from `robots.txt`,
chooses an exact user-agent group or `*`, and denies a target when its path
starts with any stored disallow prefix. An unfetchable or unparseable-for-use
`robots.txt` allows everything, and the caller passes only `url.path()`, not the
query string.

## Order of behavior

1. `CrawlerService::crawl_inner` calls `check_robots` before `safe_fetch` for
   the main page. A false `is_allowed` returns `CrawlError::RobotsDisallowed`
   without fetching the page or asserting anything from it.
2. `check_robots` joins `/robots.txt` against the target, removes its query, and
   calls the same bounded `safe_fetch` used for pages. Any error—DNS/SSRF,
   redirect, status, content type, size, disabled provider is irrelevant here
   but fetch errors are—returns `RobotsRules::allow_all()`.
3. `RobotsRules::parse` strips comments from `#`, trims lines, splits on the
   first colon, lowercases keys and user-agent values, and ignores unrecognized
   keys. Consecutive user-agent lines accumulate; a new user-agent after
   disallow lines starts a new group.
4. Empty `Disallow` values are ignored. The selected group is the first one
   containing the exact configured user-agent string, otherwise the first `*`
   group, otherwise no rules.
5. `is_allowed` returns false when the given string starts with any stored
   disallow value. The caller supplies `url.path()` only, so a query string on
   the target is not part of the comparison.

## What is durable, rejected, and left behind

Durable: no robots state is stored. The parsed rules and fetched `robots.txt`
body are in-memory for one crawl. A disallowed target leaves no page fetch and
no page evidence; `crawl` still counted the attempt in its failure counter if
the caller used the public method (finding 0255's call context).

Rejected by this gate: a path prefix match in the selected group. Missing files,
HTTP errors, unsupported `robots.txt` content types, oversized bodies, and
other `safe_fetch` failures are not rejected—they are converted to allow-all.
`Allow`, `Crawl-delay`, and `Sitemap` are explicitly outside this evaluator, so
they neither grant nor deny access.

Prefix matching is lexical and can be broader than a path-segment rule: a
disallow of `/private` also rejects `/privateer`. The source comment says
`is_allowed` expects path plus query, while the shown caller passes only the
path; this is a current code-boundary discrepancy, not an executed test result.
No crawl or `robots.txt` fetch was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0256a | Implemented caller gate and omitted query | `crates/oag-crawler/src/crawler.rs:165-177` |
| B-0256b | Implemented fail-open robots fetch | `crates/oag-crawler/src/fetch.rs:212-224` |
| B-0256c | Implemented parse subset and group choice | `crates/oag-crawler/src/robots.rs:1-63` |
| B-0256d | Implemented prefix check and path/query doc | `crates/oag-crawler/src/robots.rs:65-72` |
| B-0256e | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-crawler/src/robots.rs` (no output) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No crawl,
DNS lookup, or HTTP request was executed.

## Change since the previously explained commit

`robots.rs` and the `check_robots` call site are unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. The newer crawler diff changes DNS
pinning only. This finding records the exact gate behavior and the path/query
caller boundary rather than claiming a recent change.

## Next investigation

Trace `oag_crawler::crawler::CrawlerService::crawler_auth` at the current head:
how the crawler declares its actor, what proof and permissions it uses, and
which assertion failures stop a crawl.
