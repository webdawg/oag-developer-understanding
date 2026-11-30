# 0331 — Mesh onion endpoint HTTP handling and rate-limit enforcement

Claim `OAG-MESH-ONION-002`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
the `POST /oag-mesh/v1/onion` endpoint peels one onion layer per request and
forwards the inner payload. A node-wide token bucket limits inbound onion
requests to 16 tokens and 0.5 tokens/second, returning `429` with a `Retry-After`
header when the bucket is empty. The relay-side `POST /oag-mesh/v1/anonymous-event`
endpoint is separate and records verified events without an onion-layer rate
limit.

## Why it matters

The onion endpoint is the one endpoint in the mesh crate that makes the node send
traffic to an address chosen by the caller: after peeling, a relay forwards the
next layer to `next_hop`, which could be another relay or the final target. The
doc comments in `transport.rs` say this is "inherent to the feature -- an exit
relay must be able to reach an arbitrary target" but also "without a bound it
also makes the relay a constrained proxy for directing anonymous-event pushes at
third parties." The endpoint therefore carries a token-bucket volume cap: the
limit is a public capability, not an authenticated one.

## What changed since the explained commit

The 44 commits between `9f5d89e9` and `45f9fa8a` (including `286c5a6` for the
onion module and `0b21f3c` for responder-dispatch persistence) added the
`POST /oag-mesh/v1/onion` route, its handler, and the `onion_limiter` field in
`MeshState`. The rate-limit constants live in `transport.rs`:
`ONION_RATE_LIMIT_CAPACITY` (16 tokens) and `ONION_RATE_LIMIT_PER_SEC` (0.5/s).

## The mechanism

### Route table

`router(state)` wires the onion endpoints:

- `POST /oag-mesh/v1/onion` → `receive_onion_layer`
- `POST /oag-mesh/v1/anonymous-event` → `receive_anonymous_event`
- `GET /oag-mesh/v1/onion-key` → `get_onion_key`

### Rate limiting

`receive_onion_layer` does, for each request:

1. Acquires `state.onion_limiter` (an `Arc<RwLock<TokenBucket>>`).
2. Calls `limiter.try_take()`.
   - If `None`, the token was acquired and the request proceeds.
   - If `Some(retry_after)`, the bucket is empty. The handler returns
     `StatusCode::TOO_MANY_REQUESTS` with a `Retry-After` header set to
     `retry_after.as_secs().max(1)`, plus an error JSON body.
3. If the request is accepted, it peels the layer with
   `crate::onion::peel_layer(&layer, &state.identity)`.

The token bucket uses a fixed window (`TokenBucket` from
`oag_mesh::rate_limit`). The handler says the bound is "on volume, not on who may
use the feature -- the feature is deliberately unauthenticated, and the target
still enforces its own proof-of-work."

### Peeling and forwarding

After the rate check passes:

1. `peel_layer(&layer, &state.identity)` is called with the relay's own identity.
   If peeling fails (bad hex, wrong nonce length, truncated ciphertext, wrong
   identity), a `400` is returned with the error message.
2. The `OnionInner` payload is matched:
   - `OnionPayload::Layer(next_layer)` → call `push_onion_layer(...)` to forward
     the inner layer to `inner.next_hop`. Success → `204 No Content`.
   - `OnionPayload::Submission { event, pow }` → call `push_anonymous_event(...)`
     to deliver the event to the target. Success → `204 No Content`.
   - Any send error → `502 Bad Gateway`.

### Relay-side recording

`receive_anonymous_event` (for the direct endpoint) does:

1. Acquires the `event_log` write lock and calls `log.record(...)`, which
   enforces the escalating proof-of-work difficulty for the event's nonce.
2. On success: dispatches to matching blinded responder inboxes (best-effort,
   synchronous), then forwards to the configured one-hop anonymity relay if set.
3. Failure → `400` with the error.

### Key derivation

A relay's X25519 static secret is the Ed25519 signing key scalar;
`x25519_public_key` is the Montgomery u-coordinate of the Ed25519 verifying key.
Peeling a layer with the wrong identity fails with `Decrypt`.

## State and failure boundaries

- A rejected rate-limit request leaves the node's state unchanged and returns
  `429` immediately (no peeling, no forwarding).
- A failed push to a forward target returns `502` and does not retry or log
  further here; the relay's own error handling is out of scope.
- The rate limit is node-wide and shared with other endpoints using the same
  bucket? No -- this is a dedicated `onion_limiter`, not a shared one.
- The rate limiter is in memory, reset on restart.

## Evidence

Source: `crates/oag-mesh/src/transport.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Key lines shown:

- `ONION_RATE_LIMIT_CAPACITY` = 16 (const at line ~86)
- `ONION_RATE_LIMIT_PER_SEC` = 0.5 (const at line ~96)
- `receive_onion_layer` (lines ~613-655): rate check, peel, match on payload,
  forward or deliver
- `router` (lines ~454-485): route definitions
- `MeshState` struct (lines ~234-250): `onion_limiter` field

The unit tests in `onion.rs` at the same commit cover the key derivation,
onion round-trip, empty-path rejection, mismatched key count, malformed-layer
rejection, and wrong-identity rejection; the transport rate-limit behavior is
documented by the token-bucket constants and the handler code.

## Bearing on the original claim

The onion endpoint is the relay-facing API that implements
`spec/15-onion-routing.md`'s multi-layer submission. It does not hide the
submitter's IP from the node it runs on (the relay still sees the connection),
and the rate limit is a volume cap, not an authorization boundary.

## Open items

- No default relay path exists: callers must supply the path at request time.
- The token bucket does not record which caller exceeded the limit (no
  per-IP, per-peer, or per-source aggregation is visible in this function).
- The endpoint does not authenticate the caller, matching the "unauthenticated
  amplification endpoint" posture of `route-search`.
