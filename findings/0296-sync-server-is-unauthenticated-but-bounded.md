# 0296 — Sync server is unauthenticated but bounded

Claim `B-0296`: at core `fb54e431332a030a566099c76fb2558084765422`,
the `/oag/sync/v1/*` router has no HTTP authentication. It relies on signed
events/heartbeats/declarations and limits abuse with a global 600-request
per-60-second window, a 4 MiB body limit, event-count caps, and peer-record caps
elsewhere. A `429` now includes `Retry-After`.

## Order of behavior

1. The router exposes hello, heads, GET/PUSH events, peers, presence, cluster,
   and replication-status. It applies the sync rate limiter and body-size layer
   to all of them.
2. `SyncRateLimiter` keeps one global fixed-window counter. The 601st request
   in 60 seconds gets `429` plus `Retry-After` seconds until rollover (minimum
   one). There is no per-caller key because the endpoints are unauthenticated.
3. `get_events` decodes the 32-byte origin, rejects `to < from`, caps the
   requested range to 1000 events, parses stored canonical payloads, and
   returns them. Parse/storage failures become `500`.
4. `post_events` rejects more than 1000 events with `413`. Each event is
   skipped unless its origin parses, federation allows it, and a known public
   key is available; ingest outcomes become `applied` or `skipped` counts.
5. Presence and cluster POSTs verify their own signatures before recording a
   heartbeat or latest self-declared cluster. `GoingOffline` also marks known
   addresses. Peers and replication-status are read views.
6. Push bodies are bounded before JSON parsing; GET responses are bounded on
   the client side (finding 0295), and `discover_peers` has its own record cap.

## What is durable, rejected, and left behind

Durable: accepted events and their projections, peer/address rows, replication
head claims, presence/cluster rows, and GoingOffline address markers. The rate
window itself is process-local.

Rejected: rate-limited requests, oversized bodies, malformed origin IDs,
inverted ranges, oversized event batches, invalid signatures, denied origins,
and unknown signing keys. Unknown-key pushes are skipped rather than erroring
the batch. A `429` tells the caller when to retry.

The global limiter bounds total work but gives no per-source fairness; the
source comments explain that adding connect-info-based keys was deliberately
out of scope for this hardening pass. No request was sent.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0296a | Implemented router and unauthenticated trust model | `crates/oag-sync/src/server.rs:20-49` |
| B-0296b | Implemented event fetch/push caps | `crates/oag-sync/src/server.rs:74-169` |
| B-0296c | Implemented signed presence/cluster writes | `crates/oag-sync/src/server.rs:171-235` |
| B-0296d | Implemented peer/read views | `crates/oag-sync/src/server.rs:237-263` |
| B-0296e | Implemented global limiter and Retry-After | `crates/oag-sync/src/rate_limit.rs:11-83` |
| B-0296f | Added Retry-After since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-sync/src/rate_limit.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No endpoint
was called.

## Change since the previously explained commit

The sync router is unchanged; the rate limiter now computes and returns
`Retry-After` instead of a bare `429`. Findings 0046 and 0018 remain relevant;
this finding records the current endpoint/boundary set.

## Next investigation

Trace `oag_sync::wire` request/response DTOs at the current head: field shapes,
protocol/version constants, and which claims are signed versus informational.
