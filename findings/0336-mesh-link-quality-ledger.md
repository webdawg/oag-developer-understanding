# 0336 — Mesh link-quality ledger: ordering, never dropping

Claim `OAG-MESH-LQ-001`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`LinkQualityLedger` records one exponential-moving-average score per peer address,
and is the only mechanism that orders which peers route search and anti-entropy
pull ask first. It never drops a peer: an unknown peer scores `0.5`
(neutral), a recorded peer with no successes scores `0.0`, and ordering is a
stable descending sort that preserves configuration order on ties. The ledger is
in-memory only, so a restart re-learns it within a few rounds.

## Why it matters

Before this module, the mesh treated its configured peer list as an unordered set
of equally-good addresses: route search asked them in configuration order, and
anti-entropy pulls each in turn. That spends real fan-out budget on peers that
have been dead for hours, and never learns that one peer is reliably reachable
while another is not. The ledger adds a feedback path: observe whether each
interaction delivered, and use that history to order requests. It is the same
shape as the base project's tensor pad -- a small persistent-in-memory scalar
nudged by an exponential moving average after every observation.

## What changed since the explained commit

The 44 commits between `9f5d89e9` and `45f9fa8a` added the `link_quality` module
and wired it into route search and anti-entropy. Key changes:

- `crates/oag-mesh/src/link_quality.rs`: new module with
  `LinkQualityLedger` (EMA, unknown-peer score, ordering).
- `transport.rs` `MeshState`: added `link_quality` field.
- Route-search and anti-entropy paths call `state.link_quality.ordered(...)` and
  `state.link_quality.record(...)`.

## The mechanism

### Score model

`LinkQuality` holds:
- `attempts`: u64, how many interactions were recorded.
- `successes`: u64, how many got a usable answer.
- `score`: f64, EMA of the outcome (1.0 = delivered, 0.0 = failed).
- `updated_at`: u64, Unix seconds of the most recent observation.

`record(delivered, now, alpha)`:
1. `attempts += 1`; if `delivered`, `successes += 1`.
2. `score = (1.0 - alpha) * score + alpha * (delivered as f64)`.
3. `updated_at = now`.

With `alpha = 0.1`, a peer with no history has `score = 0.5`. After 20
failures, `score ≈ 0.5 * 0.9^20 ≈ 0.061` (near zero but never exactly zero).
After 20 successes, `score ≈ 0.939`. The EMA converges geometrically but never
reaches exactly 0 or 1.

### Ledger operations

- `record(peer, delivered, now)`: records one observation; creates a
  `LinkQuality` with `score = UNKNOWN_PEER_SCORE` if the peer is unseen.
- `quality(peer)`: returns the current `LinkQuality` if the node has
  interacted with the peer, else `None`.
- `snapshot()`: returns a clone of the entire ledger.
- `ordered(peers)`: stable descending sort by score. Peers not in the ledger
  get `UNKNOWN_PEER_SCORE` and therefore sit between proven and disproven.
  Ties preserve configuration order (Rust's `sort_by` is stable).
- **Never drops:** every input address appears exactly once in the output.

### Where it is used

1. **Route-search:** order the peer list by quality, then spend the fan-out
   budget on the best peers. A budget of 1 asks only the best peer.
2. **Anti-entropy:** order peers by quality for periodic pulls.
3. **Relay path:** record relay outcomes (lines 1541, 1547, 1558).

### The "degrade, don't drop" rule

The ledger's standing policy is to order peers, not exclude them. A peer at
score `0.0` is asked last, not dropped. This is the standing "degrade, not drop"
decision from `OPEN_QUESTIONS.md` applied to connectivity. A peer down today may
be the only path tomorrow, and nothing here gives the node a reason to forget it.

### In-memory only

The ledger is in-memory (an `RwLock<HashMap<String, LinkQuality>>`). A restart
forgets every peer's quality and re-learns it within a few rounds. The module
doc comment says this is deliberate and consistent with the crate's posture on
its other limiter state: losing it costs a little wasted fan-out, not
anything irrecoverable. Adding an eighth persisted store would change the
commit-marker set (`spec/08-persistence.md`).

### Not a reputation system

Quality measures whether a request got an answer, not whether the answer was
honest. A peer that replies with garbage scores exactly as well as one that
replies correctly. Honesty is the corroboration layer's job (`spec/05`), and the
ledger must not be read as a trust signal. It is a liveness signal only.

## State and failure boundaries

- `quality()` returns `None` for a peer this node has never interacted with.
- `ordered()` never drops a peer: the output is a permutation of the input.
- The ledger is not part of the six-store snapshot, so it resets on restart.
- `record()` is called with the current Unix timestamp from `now_unix()`.
- The EMA's bounded range (0.0–1.0) means a single observation can shift a
  score by at most `alpha = 0.1`.

## Evidence

Source: `crates/oag-mesh/src/link_quality.rs` and `crates/oag-mesh/src/transport.rs`
at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.

- `link_quality.rs`: the full module, including `LinkQualityLedger`, `LinkQuality`,
  constants, and tests.
- `transport.rs`: `MeshState` struct includes `link_quality`, and route-search
  and anti-entropy paths call `ordered()` and `record()`.
- `link_quality.rs` tests: unseen-peer neutrality, dead/live ordering, no-drop
  guarantee, smoothed score, recovery, and budget-1 behavior.

## Bearing on the original claim

The link-quality ledger is the only mechanism that orders mesh peers by
observed reachability. It spends fan-out budget on proven peers first, but it
never excludes any peer. It is a liveness signal, not a trust signal.

## Open items

- The ledger is in-memory only; a restart re-learns it. The module doc says
  this is deliberate and consistent with other limiter state.
- The EMA's neutral starting point (0.5) means a node with no history asks all
  peers in configuration order, matching the previous behavior.
- No caller totals the ledger to decide whether to query a peer; the ledger is
  used purely for ordering.
