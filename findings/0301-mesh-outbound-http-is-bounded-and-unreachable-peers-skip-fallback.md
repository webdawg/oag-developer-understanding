# 0301 — Mesh outbound HTTP is bounded and unreachable peers skip fallback

Claim `B-0301`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`MeshState` builds its shared `reqwest::Client` with a 5-second connect timeout
and a 30-second total request timeout instead of the explained commit's
unbounded `Client::new()`. A connect/timeout failure on `/heads` now marks the
peer unreachable and skips the five-store full-pull fallback.

## Order of behavior

1. `HTTP_CONNECT_TIMEOUT = 5s` and `HTTP_REQUEST_TIMEOUT = 30s`.
   `build_http_client(connect, total)` constructs the client with both bounds;
   it is separate from `MeshState::new` so tests can use short values.
2. `MeshState` construction paths store `Arc::new(build_http_client(...))`.
   Push, pull, route-search, and onion helpers all take an `&reqwest::Client`,
   so one bounded client governs outbound mesh traffic.
3. `pull_and_merge` calls `pull_heads` first. A `PullError::Request` whose
   inner reqwest error `is_connect()` or `is_timeout()` is classified as
   unreachable.
4. For an unreachable peer, the loop records `link_quality: false` and returns
   immediately; it does not attempt the five store fetches. An HTTP rejection
   of heads is different: it falls back to pulling all five stores.
5. `sync_with_all_peers` orders configured peers by observed link quality and
   pulls them sequentially, so live peers are attempted before black-holed
   ones. `sync_with_all_peers_bounded` caps the whole tick, because per-request
   timeouts alone cannot bound a tick with many dead peers.

## What is durable, rejected, and left behind

Durable: whatever successful pulls merge into mesh state. A failed/unreachable
pull records a link-quality observation and leaves store heads unchanged. The
source comment says one black-holed peer cost six timeouts before this change;
now heads failure costs one.

Rejected: connect failures, timeouts, and other HTTP failures are distinguished
rather than collapsing into "peer has a broken heads endpoint." A timeout leaves
no store snapshot and no head advance. No request was executed here.

The client timeouts bound each request, not the total fan-out. That is why the
periodic helpers also expose a tick-budget variant. No configuration surface
for changing the 5s/30s defaults is shown in this module.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0301a | Implemented timeout constants and client builder | `crates/oag-mesh/src/transport.rs:50-78` |
| B-0301b | Implemented shared bounded clients in state construction | `crates/oag-mesh/src/transport.rs:295`, `425` |
| B-0301c | Implemented unreachable classification and fallback skip | `crates/oag-mesh/src/transport.rs:1527-1550` |
| B-0301d | Implemented link-quality-ordered sequential loop and tick budget | `crates/oag-mesh/src/transport.rs:1696-1720`, `1781-1798` |
| B-0301e | New since explained commit | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/transport.rs` |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show` and a scoped diff. No mesh
request or test was run.

## Change since the previously explained commit

At `9f5d89e9fcf944dc16eff61f17543e83fc6ad20c`, `MeshState::new` used
`reqwest::Client::new()` and the five-store fallback ran after any heads error.
The current commit adds bounded clients, reachability classification, and
better-first ordering. Findings 0162/0166/0167 describe the surrounding
behavior; this finding records the new client and failure boundary.

## Next investigation

Trace `oag_mesh::rate_limit::TokenBucket` at the current head: capacity/refill
semantics, which endpoints use it, and what a rejected request leaves behind.
