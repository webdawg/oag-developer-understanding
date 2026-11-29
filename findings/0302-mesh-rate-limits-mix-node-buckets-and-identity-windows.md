# 0302 — Mesh rate limits mix node buckets and identity windows

Claim `B-0302`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`oag_mesh::rate_limit` provides two different limiters. Anonymous endpoints
that can trigger fan-out use a node-wide token bucket; signed responder and
membership submissions use a bounded fixed-window map keyed by the verified
peer ID. Both return `429` with `Retry-After`.

## Order of behavior

1. `TokenBucket::new(capacity, refill_per_sec)` starts full and clamps refill
   at capacity. `try_take` consumes one token only when at least one is present;
   `retry_after` computes the wait from current tokens and refill rate, with a
   60-second fallback when the rate is zero.
2. Route search uses capacity 8 at 2 tokens/second. Onion uses capacity 16 at
   0.5 tokens/second. Neither endpoint has a requester identity, so the bucket
   is node-wide and unauthenticated.
3. `RateLimiter::new(window, max_requests)` keeps fixed windows keyed by an
   arbitrary string. It sweeps expired entries when the map reaches 10,000 and
   refuses a new key if the map is still full.
4. Responder acknowledgments use a 60-second window and max 60 per ID;
   membership attestations use 60 seconds and max 30 per attester. Both checks
   run after signature verification, so invalid signatures cost no token.
5. A rejected request returns `429`, a `Retry-After` header of at least one
   second, and a JSON error for the identity-keyed cases.
6. All limiters are in memory: restart resets them, and no configuration
   surface is shown in this module.

## What is durable, rejected, and left behind

Durable: nothing. These are process-local anti-abuse counters. A rejected
request has no other effect; in particular, invalid signatures are rejected
before identity-keyed rate limiting.

Rejected: requests with no token in the relevant bucket, requests beyond an
identity's window cap, and new identity keys when the tracking map is full of
live windows. The node-wide bucket bounds volume, not per-source fairness; the
module says so explicitly.

The route-search bucket is separate from the per-search fan-out budget: the
former limits inbound requests to this node, the latter limits outbound work a
single search can cause. No mesh request was sent.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0302a | Implemented token bucket | `crates/oag-mesh/src/rate_limit.rs:17-80` |
| B-0302b | Implemented bounded fixed-window limiter | `crates/oag-mesh/src/rate_limit.rs:82-133` |
| B-0302c | Implemented defaults and state wiring | `crates/oag-mesh/src/transport.rs:84-114`, `296-314`, `426-445` |
| B-0302d | Implemented route/onion bucket checks | `crates/oag-mesh/src/transport.rs:615-632`, `1023-1040` |
| B-0302e | Implemented post-verification identity checks | `crates/oag-mesh/src/transport.rs:808-822`, `865-880` |
| B-0302f | New since explained commit | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/rate_limit.rs` |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show` and a scoped diff. No request
was executed.

## Change since the previously explained commit

`rate_limit.rs` did not exist at
`9f5d89e9fcf944dc16eff61f17543e83fc6ad20c`; it is new at
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Finding 0165 describes the
separate route-search fan-out budget; this finding records the inbound limiters.

## Next investigation

Trace `oag_mesh::link_quality::LinkQualityLedger` at the current head: how
success/failure records update the EMA, what ordering it produces, and whether
the ledger is persisted.
