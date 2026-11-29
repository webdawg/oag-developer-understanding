# 0268 — Latency histograms use fixed inclusive buckets

Claim `B-0268`: at core `fb54e431332a030a566099c76fb2558084765422`,
`LatencyHistogram` shares atomic counters across clones, records milliseconds
into one of 13 fixed buckets, and renders cumulative counts. `api_latency` is
recorded by a REST HTTP middleware; `search_latency` is recorded inside
`GraphService` for keyword, cursor, and semantic searches.

## Order of behavior

1. The 12 finite upper bounds are `1, 5, 10, 25, 50, 100, 250, 500, 1000,
   2500, 5000, 10000` ms; a final `+Inf` bucket catches everything larger.
2. `record` clamps negative values to zero, finds the first bound where
   `ms <= upper`, increments only that raw bucket, adds `(ms * 1000) as u64`
   microseconds to the sum, and increments the count. Boundaries are included
   in the lower bucket.
3. `snapshot` reads raw buckets with relaxed atomics, accumulates them into
   cumulative `le` counts, appends the total as `+Inf`, converts stored
   microseconds back to milliseconds, and copies the count.
4. `mean_ms` divides sum by count, returning `0.0` for an empty histogram.
   `quantile_ms(q)` targets `ceil(count * q)`, clamped to at least one, and
   returns the upper bound of the first cumulative bucket that reaches it.
5. REST middleware records elapsed whole-request time after `next.run`, so
   error responses are included. Search methods record elapsed query time;
   semantic search starts before embedding and includes the provider call.
6. `metrics::render` emits the snapshot as `_bucket`, `_sum`, and `_count`
   lines. It does not call `mean_ms` or `quantile_ms`.

## What is durable, rejected, and left behind

Durable: only process-local atomic counters. Clones share them; restart resets
them. There is no persistence, labeling, or runtime bucket configuration.

Rejected or normalized: negative observations are clamped to zero; fractional
microseconds are truncated by the `as u64` cast. Values above 10 seconds fall
into `+Inf` but still contribute their full truncated sum. A snapshot is a
point-in-time copy, but its separate relaxed loads are not a single atomic
transaction; concurrent records during a scrape can produce a set that would
not correspond to one instant. That is an inference from the load pattern, not
a measured inconsistency. No requests were timed.

The two histograms intentionally overlap for a search request: `api_latency`
measures the HTTP request, while `search_latency` measures only the search
operation. No MCP router latency layer is shown in `build_app` (finding 0265).

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0268a | Implemented fixed bounds and record path | `crates/oag-graph/src/latency.rs:25-68` |
| B-0268b | Implemented cumulative snapshot and derived statistics | `crates/oag-graph/src/latency.rs:70-132` |
| B-0268c | Implemented REST whole-request recording | `crates/oag-api/src/latency.rs:1-33` |
| B-0268d | Implemented keyword/cursor/semantic recording | `crates/oag-graph/src/search.rs:64-67`, `136-138`; `crates/oag-graph/src/semantic_search.rs:105-116` |
| B-0268e | Implemented exposition rendering | `crates/oag-api/src/metrics.rs:234-252` |
| B-0268f | New since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/latency.rs` (new file) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No timing,
scrape, or test was run.

## Change since the previously explained commit

`crates/oag-graph/src/latency.rs` did not exist at
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`; both histogram series and the
exposition helper were added by
`fb54e431332a030a566099c76fb2558084765422`. Finding 0170 predates this new
implementation; this finding records the current file exactly.

## Next investigation

Trace `oag_graph::metrics::MetricsSnapshot` at the current head: which values
are SQL-derived, how SQLite size is computed, and when the snapshot is
materialized for `/metrics`.
