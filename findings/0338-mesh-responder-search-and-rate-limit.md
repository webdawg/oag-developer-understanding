# 0338 — Mesh responder search pagination and per-identity acknowledgment rate limit

Claim `OAG-MESH-ACK-001`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`GET /oag-mesh/v1/anonymous-event/search` paginates with `limit`/`offset` (default
100, clamp 1000, return `total`), and `POST /oag-mesh/v1/responder-acknowledgment`
caps acknowledgments per `PeerId` at 60 per 60 seconds via a fixed-window
`RateLimiter`.

## Why it matters

spec/11 named "no pagination or result limits" as a real cost once a log grows
large; spec/12 named per-Identity acknowledgment abuse as a griefing vector.
Together they cap two failure modes of the anonymous-event subsystem: unbounded
response bodies from a huge local log, and a single identity flooding the
responder-acknowledgment log to suppress genuine responders.

## What changed since the explained commit

The jump from `9f5d89e9` to `45f9fa8a` (44 commits) added both features in the
same batch (commit `ee0302a` for the search pagination, commit `9a7b45e` for
the responder-acknowledgment rate limit). Both are new routes in
`transport.rs`.

## The mechanism

### Search pagination (GET /oag-mesh/v1/anonymous-event/search)

`search_anonymous_events` does, per request:

1. Acquires `state.event_log` (read lock) and calls `log.search(&query.filter)`
   to get all matching events.
2. Computes `total` as the number of matching events.
3. Applies `offset` (defaults to 0, clamped to `total`) and `limit`
   (defaults to `DEFAULT_EVENT_SEARCH_LIMIT` = 100, clamped to
   `MAX_EVENT_SEARCH_LIMIT` = 1000).
4. Returns a JSON object: `{"events": [...], "total": N, "limit": L, "offset":
   O}`.

Bounds:

- Default limit 100 (one response never exceeds 100 events).
- Hard cap 1000 (a caller who asks for more gets at most 1000).
- Offset is applied after the limit, so a page fetch of `total + 1` returns up
  to 100 events plus a `total` that tells the caller there is one more.

The search itself is node-local, no-auth, and unauthenticated. The cap is on
one response, not on total access: a caller can still page through the entire
log one page at a time.

### Responder-acknowledgment rate limit (POST /oag-mesh/v1/responder-acknowledgment)

`receive_responder_acknowledgment` does, per request:

1. Verifies the `ResponderAcknowledgmentSubmission` with
   `crate::responder::verify()`, recovering the `peer_id`.
2. Acquires the `responder_ack_limiter` (a node-wide `RateLimiter`
   keyed by `peer_id.to_string()`).
3. If `limiter.check(&peer_id)` returns `Err(retry_after)`, the window is
   full. The handler returns `429 Too Many Requests` with a `Retry-After`
   header (at least 1 second) and an error body.
4. Otherwise, records the acknowledgment in `state.responder_acknowledgments`
   and logs the event.

The rate limit is applied **after** verification, so an invalid signature does
not consume a token. The response on success is `204 No Content`.

The per-identity limit defaults are:

- `RESPONDER_ACK_RATE_LIMIT_WINDOW` = 60 seconds
- `RESPONDER_ACK_RATE_LIMIT_MAX` = 60 acknowledgments per window per PeerId

The fixed-window `RateLimiter` (matching the base project's pattern in
spec/18) uses a bounded map of 10,000 live entries: when the map is full of
live windows, new keys are refused rather than growing without bound.

## State and failure boundaries

- Search: the `total` field lets a caller walk the log in pages. A page fetch
  that lands past `total` returns an empty `events` array but still echoes the
  `total`.
- Acknowledgment: a rate-limited client gets `429` with `Retry-After`, not a
  `5xx` error. The error is retryable.
- Both endpoints are node-local and no-auth, matching the rest of the mesh
  transport surface.

## Evidence

Source: `crates/oag-mesh/src/transport.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Key lines shown:

- `search_anonymous_events` (lines ~682-710): filter, total count, offset clamp,
  default limit, clamp, slice, JSON response.
- `receive_responder_acknowledgment` (lines ~860-885): verify, then
  `responder_ack_limiter.check`, then record.
- `receiver_ack_limiter` field in `MeshState` (line ~261): the
  `Arc<RwLock<RateLimiter>>` used for per-identity limiting.
- `RateLimiter` (crate `oag_mesh::rate_limit`, same commit): fixed-window map,
  10k-entry cap, `check()` returns `Err(window)` on cap.

## Bearing on the original claim

Together these two mechanisms close the two open questions spec/11 and spec/12
named: a large-log cost ceiling on one response, and per-identity throttling of
the acknowledgment signal.

## Open items

- "Total" is the number of in-memory matches; if the log is later pruned or
  merged, a cached `total` becomes stale.
- The per-identity window is only 60 seconds: a caller that observes bursts can
  still get through if they spread calls across windows. The doc comment in
  `responder.rs` says the window is a starting point.
- The search is node-local; there is no cross-node search, even after
  anti-entropy merges.
