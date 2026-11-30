# 0333 — Mesh rate-limit state boundary

Claim `OAG-MESH-LIMIT-001`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
the crate's rate limiters are in-memory only and reset on restart. Two families
exist: `TokenBucket` (node-wide, no requester identity) and `RateLimiter` (fixed
window, keyed by a string such as a `PeerId`, bounded map of 10,000 live entries).
The persistence snapshot (`spec/08-persistence.md`) does not store limiter state,
so a restarted mesh node starts with fresh limits.

## Why it matters

The mesh exposes several public endpoints that can be used to drive outbound
traffic: `route-search` (distributed route search), `onion` (anonymous-event
submission), `bridge-declaration`, `claim-report`, and
`responder-acknowledgment`. Each has a different limit:
- `route-search` and `onion` use a node-wide `TokenBucket` because the caller is
  not identifiable;
- `responder-acknowledgment` and `membership-attestation` use a
  per-`PeerId` `RateLimiter` because the caller carries a real identity.

The limits are deliberately not persisted: the six-store snapshot (identity,
peers, limiters, instance ID, link quality, responder maps, and the anonymous
event log) does not include limit state. This is a deliberate capacity decision —
node-wide limits are cheap to reason about; per-identity windows are bounded by
a 10,000-entry cap.

## What changed since the explained commit

The 44 commits between `9f5d89e9` and `45f9fa8a` added the `rate_limit` module
with both limiter types, the `onion_limiter` field in `MeshState`, and the
per-identity limiters for responder and membership endpoints. The limiter
constants live in `transport.rs`:
- `ONION_RATE_LIMIT_CAPACITY` (16) and `ONION_RATE_LIMIT_PER_SEC` (0.5)
- `ROUTE_SEARCH_RATE_LIMIT_CAPACITY` (8) and `ROUTE_SEARCH_RATE_LIMIT_PER_SEC`
  (2.0)
- `RESPONDER_ACK_RATE_LIMIT_WINDOW` (60s) and `RESPONDER_ACK_RATE_LIMIT_MAX` (60)
- `MEMBERSHIP_ATTESTATION_RATE_LIMIT_WINDOW` (60s) and
  `MEMBERSHIP_ATTESTATION_RATE_LIMIT_MAX` (30)

## The mechanism

### TokenBucket (node-wide)

`TokenBucket` has a fixed capacity (in tokens) and a constant refill rate
(tokens/second). `try_take()` returns `true` if a token is available, else
`false`. `retry_after()` reports how long to wait for the next token.

- `route-search` limit: `ROUTE_SEARCH_RATE_LIMIT_CAPACITY` (8) tokens, refilling
  at `ROUTE_SEARCH_RATE_LIMIT_PER_SEC` (2.0) tokens/second.
- `onion` limit: `ONION_RATE_LIMIT_CAPACITY` (16) tokens, refilling at
  `ONION_RATE_LIMIT_PER_SEC` (0.5) tokens/second.

The bucket is node-wide: one bucket per node, shared by all senders. The
`retry_after` value accounts for tokens that would have refilled by the current
instant without mutating the bucket (so concurrent retries can each get a fresh
estimate).

### RateLimiter (fixed window, per identity)

`RateLimiter` is a fixed-window limiter keyed by an arbitrary string (typically
a `PeerId`). Each key gets a count and a start time; when the window has elapsed,
the count resets to 0. A new key is refused when the tracking map exceeds
`max_entries` (10,000) and no expired entry can be swept.

- `responder-acknowledgment`: `RESPONDER_ACK_RATE_LIMIT_WINDOW` (60s),
  `RESPONDER_ACK_RATE_LIMIT_MAX` (60) requests per window per identity.
- `membership-attestation`: `MEMBERSHIP_ATTESTATION_RATE_LIMIT_WINDOW` (60s),
  `MEMBERSHIP_ATTESTATION_RATE_LIMIT_MAX` (30) requests per window per identity.

The map is bounded: when `entries.len() >= max_entries`, the code sweeps expired
entries first. If the map is still full after sweeping, `check()` returns
`Err(window)` instead of growing the map. This is the same lesson as the base
project's `RateLimiter`: an unbounded map can be grown by a griefer who mints
identities, so the map refuses new keys rather than running away.

### Memory-only state

Neither limiter persists. `TokenBucket` is created fresh in `MeshState::load_from_dir`
(identity, peers, limiters, instance ID, link quality reconstructed from the
snapshots). `RateLimiter` state is not part of any snapshot. A restarted mesh node
starts with fresh limits for both families.

## State and failure boundaries

- A `TokenBucket` cannot block indefinitely: `retry_after` returns a finite
  duration (up to the window) if the refill rate is positive.
- A `RateLimiter` returns `Err(window)` when the window is full or the map is
  full of live windows; the handler translates this to a `429` with a
  `Retry-After` header.
- The `max_entries` bound is a safety valve, not a quota: if the map is full of
  live windows, new keys are refused rather than added.
- Rate-limit state is not part of the snapshot: it is reconstructed from
  constants at load time.

## Evidence

Source: `crates/oag-mesh/src/rate_limit.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Key lines shown:

- `TokenBucket::new` (capacity, refill_per_sec, full bucket)
- `TokenBucket::try_take_at` (refill then take)
- `TokenBucket::retry_after_at` (compute wait without mutating)
- `RateLimiter::check` (fixed window, bounded map, `Err(window)` on cap)
- `RateLimiter::new` (max_entries = 10,000)

The same module's tests cover: full-bucket behavior, refilling empty bucket,
`retry_after` reporting, fixed-window cap, window reset, and bounded map.

## Bearing on the original claim

The rate limiters are a deliberate capacity boundary on the mesh's public
endpoints. They are intentionally not persisted: the six-store snapshot covers
identity, peers, limiters (as a field in MeshState), instance ID, link quality,
and responder maps, but no limiter state. A restarted mesh node starts with
fresh limits.

## Open items

- The `TokenBucket` has no requester identity: a malicious caller can consume
  the whole node-wide bucket. The doc comment in `rate_limit.rs` says this
  "does not pretend to authenticate anyone this transport cannot identify."
- `RateLimiter` keys are arbitrary strings: a caller can mint many distinct keys
  to spread across windows, but the 10,000-entry map cap prevents unbounded
  growth.
- The `max_entries` cap is a safety valve; the `check()` function does not
  throttle retryers with a queue, so backlogged requests return `Err` quickly.
