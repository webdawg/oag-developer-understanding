# 0418 — Proposed pad-inspection test: keeping the engine handle and asserting the TCP observation

**Claim.** The source has no test that reads `engine.pad` after a real TCP
forward. The existing TCP tests move the `Arc<Mutex<Engine>>` into the
spawned `serve_on` task and keep only the response, so they cannot see the
pad; 0416 derives the one-hop values but marks them unasserted. A
Proposed, test-only addition would keep `Arc<Mutex<Engine>>` clones
outside the spawned task, snapshot the pad, send one request, read the pad
after the response, and assert the observation for `Answered`, `Failed`,
and `Forwarded`. The expected values are the 0416 arithmetic: an
`Answered` hop gives a chosen/other ratio of `exp(0.1)` (chosen ~1.10155,
others ~0.99672 from a uniform 32-slot pad of 1.0); a `Failed` hop gives
`exp(-0.1)` (chosen ~0.90754, others ~1.00298); a `Forwarded` hop has a
1.0 multiplier and, on an already normalized/floored pad, is effectively a
no-op. The 3-node test must show A and B gaining and C unchanged; the
`Forwarded` test needs a downstream that refuses (empty neighbors/`None`
resolver) so the upstream observes `Forwarded`, not a dead connect. This
is a Proposed test design, not source behavior; the source repo is not
modified and no test was run. The existing 0407 unit tests/convergence
example cover the pad arithmetic and recovery directly; this would cover
the TCP relay's choice of outcome and the observation node.

## Why it matters

The current TCP tests prove the path and the answer/contributions, but not
that the relay's `Answered`/`Forwarded`/`Failed` classification reaches
`observe_hop` and changes the correct node's pad. 0416 documents the
arithmetic and the scenarios, but the values are derived, not asserted.
A pad-inspection test would close that gap without changing production
behavior: it would verify that A (and B in the 3-node case) gain, that the
terminal C is not updated by its own answer, that a refused connect
penalizes the dead neighbor, and that a relayed unanswered response is a
`Forwarded` no-op rather than a `Failed` penalty. It would also catch an
observation applied to the wrong node or twice. The test is Proposed
because adding it would modify the source repo, which this
documentation pass does not do; the finding records the design and the
exact assertions a developer could add.

## Why the current tests cannot inspect the pad

The 2-node test (`socket.rs:679-711`) builds `engine_a`/`engine_b` as
`Arc<Mutex<Engine>>`, moves each `Arc` into `tokio::spawn(async move {
serve_on(engine_a, ...).await })`, sleeps 50 ms, sends one request, asserts
the answer and 2 contributions, and aborts the handles. The 3-node test
(`integration.rs:70-139`) does the same for `engine_c`/`engine_b`/`engine_a`.
The unreachable test (`socket.rs:798-837`) moves its single `engine` into
the spawned `serve_on`. In each case the outer test has no handle to the
engine after the move; it only sees the `Request` returned by `send`.
The pad is inside the engine, so the test cannot read it without keeping an
`Arc` clone or a callback. The 0407 unit tests/convergence example exercise
`observe_hop`/`reinforce` directly on a local engine and cover the
multipliers/floor/recovery; they do not exercise the TCP relay's choice
of outcome. The 0416 finding derives the
TCP values from the same `observe_hop` code but does not add a pad read.

The `serve_on` signature takes `Arc<Mutex<Engine>>` by value
(`socket.rs:488-494`), and the task moves it; cloning the `Arc` before the
move is what preserves an outer handle. The engine's pad is shared through
the `Arc<Mutex<_>>`, so an outer clone sees the same updates. The pad is
updated before the client-relay write (`socket.rs:646-653`), so by the time
the response is received the pad should reflect the observation (subject to
the relay write, which is after the observation).

## Proposed test design

The design is test-only; the source repo is not modified in this
documentation pass. The pattern is to keep the `Arc` clone, snapshot the
pad, send, read the pad after the response, then abort the server:

```text
let engine = Arc::new(Mutex::new(Engine::new(...)));
let engine_task = Arc::clone(&engine);
let handle = tokio::spawn(async move { serve_on(engine_task, listener, resolver).await });
let before = engine.lock().await.pad.clone();
let response = send(&addr, &request("...")).await.unwrap();
let after = engine.lock().await.pad.clone();
// assert on before/after; then handle.abort()
```

The test should read the pad **after** `send` returns, because the
observation happens before the response is relayed; it should not abort
the server before the read. It should assert with f32-relative tolerance
(or ratio/mean) rather than exact f64 equality, because the code stores
`f32` and the 0416 values are f64 derivations. It should not depend on the
random contribution values; the pad gain is independent of the source
value for a single observation. It should use the existing `request`/
`send`/`serve_on` helpers and the existing engine setups, adding only the
outer `Arc` clone and pad reads.

### Test 1 — `Answered`, 2 nodes

Setup: A `Engine::new("node-a", vec![1.0; PAD_DIM], vec![addr_b])`,
resolver `None`; B `Engine::new("node-b", vec![0.0; PAD_DIM], vec![])`,
resolver `Some("answer-from-b")`. A routes to B; B answers; A observes
B as `Answered`. Expected: A's chosen slot 0 ~1.101550571671602 and the
other 31 ~0.9967241751073675 in f64 (f32 last bits differ); the
chosen/other ratio ~`exp(0.1)` = 1.1051709180756477; the mean ~1.0; the
floor (0.01) does not bind. B's pad is unchanged (it answered and did not
forward; its zero pad with no neighbors stays zero). Response: answer
`Some("answer-from-b")`, 2 contributions A/B. The test asserts A's ratio/
mean and B's pad unchanged, plus the existing answer/contribution
assertions.

### Test 2 — `Answered`, 3 nodes

Setup: A `[1.0;32]` neighbor B, resolver `None`; B `[1.0;32]` neighbor C,
resolver `None`; C `[0.0;32]` no neighbors, resolver
`Some("answer-from-c")`. A routes to B, B routes to C, C answers. B's
`forward_and_observe` observes C as `Answered` (B slot 0 *
`exp(0.1)`); A's observes B as `Answered` (A slot 0 * `exp(0.1)`); C does
not observe a hop and its zero pad is not updated. Expected: A and B each
chosen/other ratio ~`exp(0.1)`, mean ~1.0; C unchanged (zeros). Response:
answer `Some("answer-from-c")`, 3 contributions A/B/C. This test verifies
the observation node and the terminal behavior; if the observation were
applied to C or twice, the assertion would fail.

### Test 3 — `Failed`, refused next hop

Setup: A `[1.0;32]` neighbor `dead_addr` (bind/drop a listener), resolver
`None`. A routes to the dead neighbor; the connect is refused; A observes
`Failed`. Expected: A chosen slot 0 ~0.9075362772662937, other 31
~1.0029827007333454 in f64; chosen/other ratio ~`exp(-0.1)` =
0.9048374180359595; mean ~1.0; floor does not bind. Response: answer
`None`, 1 contribution `node-a` (0415). This verifies the `Failed`
branch and the client-visible unanswered form; it complements 0415's
response-only assertions with the pad assertion.

### Test 4 — `Forwarded`, downstream refuses

Setup: A `[1.0;32]` neighbor B, resolver `None`; B `[0.0;32]` **no
neighbors**, resolver `None`. A routes to B; B appends its contribution,
resolves `None`, checks the budget (2 < 64), calls `route` with no
neighbors -> `NoRoute`, and writes the mutated A/B request back with no
answer. A's `forward_and_observe` reads a `Message::Request` with
`answer: None`, classifies it `Forwarded` (not `Failed`), relays it, and
A's `observe_hop` applies a 1.0 multiplier, then normalize/floor. Expected:
A's pad is effectively unchanged (ratio 1.0, mean 1.0) because the pad was
already normalized/floored and the multiplier is 1.0; B's pad is unchanged
(no observation at B; it refused). Response: answer `None`, 2 contributions
A/B. This is the new scenario that covers the `Forwarded` branch; the
current tests do not exercise it. It needs a downstream that refuses rather
than a dead connect (a dead connect would be `Failed`, not `Forwarded`).

### Test 5 (optional) — client-relay failure leaves the pad updated

Setup: as Test 1 or 3, but close the client connection after the server has
processed the request but before/during the response write. Keep A's handle
and assert A's pad still reflects the observation. The pad is updated
before the client-relay write (`socket.rs:646-653`), and the write result
is ignored, so the observation should remain even if the client never
receives the response. This is timing-sensitive and potentially flaky;
the finding marks it Optional/Unknown rather than a required assertion. A
more deterministic variant would use a custom transport that closes the
client stream after observing the request, but that would be a larger test
change.

## Assertion style and boundaries

The test should assert:

- `pad.len() == PAD_DIM` (32) and `neighbors.len()` is 1 (or 0 for C).
- The mean `pad.iter().sum::<f32>() / PAD_DIM as f32` is ~1.0 (within
  f32 tolerance).
- For a one-neighbor `Answered` test, `pad[0] / pad[1]` is ~`exp(0.1)`
  and the non-chosen slots are equal within tolerance; for `Failed`,
  `~exp(-0.1)`; for `Forwarded`, ~1.0 and equal to the pre-request snapshot.
- The floor does not bind: the first `neighbors.len()` slots are above
  `PAD_MEAN * PAD_FLOOR_FRAC` (0.01) for these values; the assertion is
  meaningful only if the test also checks a heavily penalized pad, which
  these one-hop tests do not. The floor/recovery behavior belongs to the
  0407 unit tests/convergence example.
- The response still has the expected answer/contributions, so the pad
  assertion does not replace the client-visible assertions.
- The terminal/other nodes' pads are unchanged where the design says so
  (B in Test 1; C in Test 2; B in Test 4).

The test would not prove: multi-neighbor route choice, the convergence/
recovery horizon (0407), pad persistence (in-memory only), the client
policy (0417), or the `Forwarded` propagation beyond one hop. It would
prove the TCP relay's outcome classification reaches `observe_hop`, the
correct node is updated, and the `Forwarded` branch is a no-op rather
than a penalty. It would not replace the 0407 unit tests/convergence
example, which cover the arithmetic and recovery directly.

## Labels

- **Implemented:** the source behavior (the gain/penalty/multiplier,
  normalize/floor, the observation-before-relay order, the test setups and
  their response-only assertions, the absence of pad reads in the current
  TCP tests); the 0407 direct `observe_hop` coverage.
- **Documented intent / recorded experiment result:** the engine comments
  (no reinforcement in `handle`, `observe_hop` as the only pad change,
  exponential weights/half-life), the 0407 convergence comments, and the
  source tests' expectations.
- **Proposed:** the pad-inspection test design, the outer `Arc` clone/
  snapshot/read-after-response pattern, the four test scenarios (Answered
  2-node/3-node, Failed, Forwarded), the assertion style/tolerance, and
  the optional client-relay-failure variant. None of this is present in
  the source repo; the source repo is not modified in this documentation
  pass.
- **Inferred:** the f32/f64 tolerance and the exact stored last-bit
  differences; that the observation is visible after `send` returns (the
  code updates before the relay write); that the `Forwarded` pad is
  effectively unchanged on an already normalized/floored pad; that the
  current tests have no pad handle; and that the test would not be
  flaky for the one-neighbor/deterministic setups.
- **Unknown:** whether to add the test (the source repo is read-only here),
  the exact f32 tolerance/assertion helper, whether the `Forwarded`
  scenario should use `NoRoute` or `TooManyHops` (both produce an
  unanswered `Request`; `NoRoute` is simpler), whether the optional
  client-relay-failure variant is worth the flakiness, and whether the
  test should also assert the pad after a second request. No test/engine/
  server/client/database was run.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0417. 0418 documents the pad-inspection test named by
0417's next investigation as a Proposed, test-only design and does not
supersede 0401-0417. The source repo is not modified; the test is not
present and was not run.

## Next investigation

Named next file/symbol: the typed-refusal model based on the base transfer
receipt client's error/outcome handling in `oag-api`/`oag-cli` (0403), or a
multi-neighbor TCP pad/route test (for example two neighbors and a pad
that must choose between them) to extend the pad-inspection design beyond
the one-neighbor cases. The Proposed pad-inspection design is closed as
documentation; the next mechanism is a typed-refusal model or a
multi-neighbor TCP test.
