# 0267 — `/metrics` combines graph, process, and live-wired sources

Claim `B-0267`: at core `fb54e431332a030a566099c76fb2558084765422`,
`GET /metrics` is unauthenticated and renders a hand-written Prometheus text
response from four sources: a graph-derived snapshot, crawler process counters,
shared `AppState` atomics, and a best-effort replication-status read. Newer
metrics—verification attempts, byte counters, dangling-chain gauge, and two
histograms—were added since the explained commit.

## Order of behavior

1. `handler` calls `state.graph.metrics_snapshot()`. A graph error fails the
   scrape; replication status is wrapped in `.ok()` and becomes `None` on error.
2. It reads crawl totals/failures from the shared `CrawlerService`, sync errors
   from `state.sync_errors`, and replication bytes from
   `state.replication_bytes_in`/`out`.
3. It snapshots `state.api_latency` and passes everything to the pure `render`
   function.
4. `render` emits one `# HELP`, `# TYPE`, and value line per scalar metric.
   Replication gauges are emitted only when the status read succeeded; a
   failure silently omits that whole group.
5. Histograms emit cumulative `_bucket{le="..."}` lines from a snapshot that
   already includes `+Inf`, then `_sum` and `_count`. Values are milliseconds.
6. `serve` injects the real gossip loop's byte counters and sync-error counter
   into `AppState`; an `AppState` built without those injections keeps default
   zero atomics.

## What is durable, rejected, and left behind

Durable: nothing on the metrics scrape path. Counters themselves are
process-local: crawl attempts, sync errors, replication bytes, verification
attempts/failures, and latency observations reset on restart. Graph totals and
the dangling-chain gauge are derived from current local state.

Rejected: any `metrics_snapshot` error returns an API error rather than a
partial response. A replication-status error only omits replication gauges.
There is no bearer authentication on `/metrics`, consistent with the module's
stated convention.

The histogram comment says the millisecond values match REST/MCP span logs,
but the exporter's `api_latency` help text says REST requests, and `build_app`
attaches the latency middleware to the REST router while giving `/mcp` only a
rate-limit layer. This finding does not claim MCP calls are in the histogram.
No scrape was performed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0267a | Implemented unauthenticated intent and handler sources | `crates/oag-api/src/metrics.rs:1-44` |
| B-0267b | Implemented scalar and optional gauge rendering | `crates/oag-api/src/metrics.rs:61-212` |
| B-0267c | Implemented histogram rendering | `crates/oag-api/src/metrics.rs:234-252` |
| B-0267d | Implemented live counter injection | `crates/oag-cli/src/serve.rs:43-52`, `109-115` |
| B-0267e | Implemented REST/MCP layer difference | `crates/oag-cli/src/serve.rs:262-277` |
| B-0267f | Added metrics since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/metrics.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No HTTP
scrape or metrics collection was executed.

## Change since the previously explained commit

The compared diff adds `verification_jobs`, `verification_failures`,
`replication_bytes_in`, `replication_bytes_out`, `events_pending_chain`,
`api_latency`, and `search_latency` to the renderer, plus the histogram helper.
Earlier findings 0169-0171 and 0236-0237 describe individual measurements;
this finding records the current handler's source mix and live wiring.

## Next investigation

Trace `oag_graph::latency::LatencyHistogram` at the current head: bucket
boundaries, overflow handling, snapshot semantics, and which service calls
record `search_latency`.
