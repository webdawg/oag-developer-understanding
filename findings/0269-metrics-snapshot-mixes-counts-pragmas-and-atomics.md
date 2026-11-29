# 0269 — MetricsSnapshot mixes SQL counts, PRAGMAs, and process atomics

Claim `B-0269`: at core `fb54e431332a030a566099c76fb2558084765422`,
`GraphService::metrics_snapshot` acquires one pooled SQLite connection and
combines table counts, a `PRAGMA` size calculation, a missing-predecessor
self-join, process-lifetime atomic counters, and a latency snapshot. It is a
point-in-time API result, not a transactional view.

## Order of behavior

1. `metrics_snapshot` acquires one connection from the pool and executes a
   `COUNT(*)` against `events`, `nodes`, `edges`, `assertions`, `evidence`, and
   `peers` in sequence.
2. SQLite size is computed by `PRAGMA page_count * PRAGMA page_size`. The
   storage comment says this avoids undercounting committed WAL state by
   stat-ing only the main file.
3. `events_pending_chain` counts events whose `previous_event_id` is set but
   has no matching row via a left self-join on the primary key. It counts
   dangling predecessors, not forks or all disconnected events.
4. It loads `verification_jobs` and `verification_failures` from atomic fields
   on `GraphService`. Those count `verify_assertion` attempts in this process,
   including rejected inputs that never become events.
5. It snapshots `search_latency` from the shared histogram and returns the
   assembled struct to the REST metrics renderer.

## What is durable, rejected, and left behind

Durable source data: the tables and process counters themselves. The snapshot
is transient; `/metrics` renders it and discards it. No writes occur during a
snapshot.

Rejected: a pool-acquire or query failure maps through `StorageError` to
`GraphError` and fails the whole scrape. There is no per-field fallback in
`metrics_snapshot`; the separate best-effort behavior for replication status
lives in the REST handler (finding 0267).

The queries are not wrapped in a transaction, so concurrent graph writes during
a scrape can make the returned fields reflect different instants. That is
inferred from the sequence of independent reads, not measured. The documentation
also says event-origin breakdowns remain deferred because of label
cardinality; this finding does not treat absent labels as zero counts. No query
was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0269a | Implemented snapshot assembly | `crates/oag-graph/src/metrics.rs:21-67` |
| B-0269b | Implemented table count queries | `crates/oag-storage/src/repo/stats.rs:11-38` |
| B-0269c | Implemented dangling-predecessor self-join | `crates/oag-storage/src/repo/stats.rs:46-63` |
| B-0269d | Implemented PRAGMA size calculation | `crates/oag-storage/src/repo/stats.rs:40-45`, `65-69` |
| B-0269e | Added fields since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/metrics.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No SQLite
query or metrics scrape was executed.

## Change since the previously explained commit

At `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`, the snapshot lacked the newer
verification counters, search-latency snapshot, and dangling-chain gauge; all
three are present at `fb54e431332a030a566099c76fb2558084765422`. Findings
0169 and 0171 describe two of those metrics; this finding records the current
assembly boundary.

## Next investigation

Trace `GraphService::record_verification` and `verify_assertion` at the current
head: exactly which attempts increment `verification_jobs` and
`verification_failures`, and whether a failed permission check is counted.
