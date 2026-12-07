# 0416 — Pad learning under TCP forwarding: the one-hop arithmetic and the unasserted observations

**Claim.** The TCP forwarding path's only pad mutation is
`forward_and_observe` -> `Engine::observe_hop`. For the one-neighbor
tests, the arithmetic is deterministic: an `Answered` hop multiplies the
chosen slot by `exp(0.1)` and a `Failed` hop by `exp(-0.1)`, then the pad
is normalized to mean 1.0 and the first `neighbors.len()` slots are floored
at 1% of the mean. Starting from the tests' uniform 32-slot pad of 1.0,
one Answered hop leaves the chosen slot at about 1.10155 and the other 31
at about 0.99672 (the ratio is exactly `exp(0.1)`); one Failed hop leaves
the chosen slot at about 0.90754 and the other 31 at about 1.00298 (the
ratio is exactly `exp(-0.1)`). The floor (0.01) does not bind at these
values. In the 3-node chain, A observes B as Answered and B observes C as
Answered; C does not observe its own answer, and its zero pad is not
updated. In the unreachable-next-hop test, A observes the refused connect
as Failed for the dead neighbor. The tests assert only the final
answer/contributions, not the pads; the engines are moved into spawned
tasks (or the test has no pad handle), so these observations are code
behavior, not asserted. The 0407 unit tests/convergence example cover the
math and recovery, not the TCP relay's choice of outcome.

## Why it matters

A developer needs to know that the TCP chain is not just a path:
every forwarded hop that returns a response changes the forwarder's pad,
and the terminal answerer does not change its own pad by answering. The
tests prove the path and the answer, but not the learned weights. The
one-hop arithmetic is useful for predicting the next request's route: with
one neighbor, the pad's relative advantage is exactly the gain/penalty
ratio; with more neighbors, the normalize/floor keeps the weights comparable
and bounds the ratio. The unasserted observation is a real gap: a future
test could keep the engine handle and read `engine.pad`, or send a second
request and observe the route, without changing source behavior.

## The only mutation point

`Engine::handle` (`engine.rs:510-558`) deliberately does not change the
pad: it routes with the current pad and returns `RouteTo`/`NoRoute`. In the
TCP path, the caller that changes the pad is `forward_and_observe`
(`socket.rs:610-654`), which calls `Engine::observe_hop` (`:561-585`) after
it classifies the upstream response; the convergence example and some tests
also call `observe_hop` directly (0407). The outcome mapping is:

- `Answered` (the upstream response has `answer.is_some()`):
  `pad[index] *= hop_answered_gain()` = `exp(HOP_STEP)` = `exp(0.1)`
  (`engine.rs:328-338`).
- `Forwarded` (a relayed response with no answer, e.g. a `NoRoute`/
  `TooManyHops` dead end): no multiplier; the code still calls `normalize`
  and `floor_routing_slots`, so an already normalized/floored pad is
  effectively unchanged.
- `Failed` (connect/write/read/non-Request failure in
  `forward_and_observe`): `pad[index] *= hop_failed_penalty()` =
  `exp(-HOP_STEP)` = `exp(-0.1)`.

Then `observe_hop` always does `normalize` (mean to `PAD_MEAN` = 1.0,
`engine.rs:353-361`) and `floor_routing_slots(&mut pad,
self.neighbors.len())` (each of the first `neighbors.len()` slots is
raised to at least `mean * PAD_FLOOR_FRAC`, `PAD_FLOOR_FRAC = 0.01`,
`engine.rs:257`, then renormalizes if changed). The index is
`self.neighbors.iter().position(|n| n == neighbour)`; an unknown neighbor
is ignored. The pad length is `PAD_DIM` = 32 (`engine.rs:29`); `with_source`
resizes it to at least the neighbor count and seeds/normalizes/floors it.

The pad is updated **before** the response is relayed to the client:
`forward_and_observe` observes the hop, then writes the response to the
client with `let _ = write_message(...)`. If the client-relay write fails,
the observation has already happened and is not rolled back; the server
still returns/`Some(())` and the connection drops. The 0414 finding noted
the ignored client-relay write; 0416 adds that the pad learning is not
atomic with the client delivery.

## The one-neighbor arithmetic

The tests use `Engine::new("node", vec![1.0; PAD_DIM], vec![one_neighbor])`
(2-node and 3-node A/B) or a zero pad with no neighbors (C and B in the
2-node test). With a uniform 32-slot pad of 1.0 and one neighbor, the
`observe_hop` index is 0 and the other 31 slots are 1.0. In f64 arithmetic
(the code uses f32, so the stored values differ in the last bits):

- Answered: `g = exp(0.1) = 1.1051709180756477`; new sum
  `31 + g = 32.10517091807565`; scale `32 / sum = 0.9967241751073675`;
  chosen `g * scale = 1.101550571671602`; other `scale = 0.9967241751073675`.
  The chosen/other ratio is `g = 1.1051709180756477`; the floor is
  `1.0 * 0.01 = 0.01`, so no slot is raised.
- Failed: `g = exp(-0.1) = 0.9048374180359595`; new sum
  `31 + g = 31.90483741803596`; scale `32 / sum = 1.0029827007333454`;
  chosen `g * scale = 0.9075362772662937`; other `scale = 1.0029827007333454`.
  The ratio is `g = 0.9048374180359595`; the floor is still 0.01, so no
  slot is raised.

For a `Forwarded` observation, the multiplier is 1.0; the normalize/floor
on an already normalized/floored pad leaves the values effectively
unchanged (the floor is already satisfied). For multiple observations, the
multipliers compose per hop and the normalize/floor run after each one; the
ratio between an answered and a failed neighbor is `exp(2 * HOP_STEP)` per
comparative pair, with a half-life of `ln 2 / HOP_STEP` about 6.9 observed
hops (`engine.rs:320-327`). The 0407 finding documents the convergence
example's switch/recovery measurements; 0416 applies the same math to the
TCP chain tests.

## The test scenarios and what they do not assert

- The successful two-node test (`socket.rs:679-711`): A
  `vec![1.0; PAD_DIM]`, neighbor B; B `vec![0.0; PAD_DIM]`, no neighbors,
  resolver Some("answer-from-b"); A resolver None. A routes to B; B
  answers; A's `forward_and_observe` observes B as `Answered` and multiplies
  A's slot 0 by `exp(0.1)` (then normalizes/floors). B's pad is not updated
  by answering. The test asserts the answer and 2 contributions, not the
  pads. A's pad after the one hop is the answered arithmetic above
  (~1.10155 chosen / ~0.99672 others), but the test does not read it; the
  engine is moved into the spawned `serve_on`.
- The unreachable-next-hop test (`socket.rs:798-837`): A
  `vec![1.0; PAD_DIM]`, one dead neighbor, resolver None. A routes to the
  dead neighbor; the connect is refused; A observes `Failed` and multiplies
  slot 0 by `exp(-0.1)` (then normalizes/floors). The test asserts
  `answer: None`, one contribution `node-a`, and no hang; it does not read
  the pad. The expected failed arithmetic above (~0.90754 chosen /
  ~1.00298 others) is derived from the code, not asserted.
- The three-node integration test (`integration.rs:70-139`): A `[1.0;32]`,
  neighbor B; B `[1.0;32]`, neighbor C; C `[0.0;32]`, no neighbors,
  resolver Some("answer-from-c"). A routes to B, B routes to C, C answers.
  B's `forward_and_observe` observes C as `Answered` (B slot 0 *
  `exp(0.1)`); A's observes B as `Answered` (A slot 0 * `exp(0.1)`); C does
  not observe a hop. The pads of A/B each gain one factor; C remains zero.
  The test asserts the answer and the exact A/B/C contribution order, not
  the pads. The engines are moved into spawned tasks; no pad handle exists.
- The engine budget tests (`engine.rs:691-749`) exercise `handle` only
  (the near-limit/at-limit/answerable cases); the convergence example and
  the `observe_hop` unit tests recorded in 0407 exercise the observation
  path directly, not the TCP `forward_and_observe` choice of outcome. The
  convergence example uses a `CounterSource`, a signal/control loop,
  `--switch-at`, and a recovery measurement; it does not run the TCP relay.
  The 0416 finding is the bridge: the TCP relay chooses `Answered`/`Forwarded`/`Failed` and
  calls the same `observe_hop`, but the TCP tests do not read the result.

## What a pad-inspection test would need

To assert the observations, a test would need to keep the engine (or a
clone/handle) after spawning `serve_on` — for example an
`Arc<Mutex<Engine>>` that is cloned into the task and kept outside, or a
callback that records the pad after each request — then read `engine.pad`
and `engine.neighbors` after the response and assert the chosen slot and
the floor. Alternatively, it could send a second request and observe the
route/choice, but that is indirect and depends on the pad's other slots.
The current tests move the engine into the spawned task and keep only the
response, so they cannot inspect it without a source/test change. The
finding does not propose a source change; it records the gap and the exact
values a test would assert.

The `Forwarded` branch (a relayed unanswered `NoRoute`/`TooManyHops`) is
not exercised by the three tests above; a pad-inspection test would also
need a downstream that refuses rather than answers, and would assert no
multiplier (only normalize/floor). The client-relay write failure is not
exercised; the pad is still updated before the failed relay, which a test
could observe only by keeping the engine and simulating a client write
failure.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0416a | The gain/penalty constants, `PAD_MEAN`/`PAD_FLOOR_FRAC`/`PAD_DIM`, `observe_hop`, and the no-reinforcement-in-`handle` rule | `crates/oag-imagination/src/engine.rs:29`, `:257`, `:320-361`, `:510-585` |
| B-0416b | The TCP `forward_and_observe` classification and the observation-before-relay order, including the ignored client-relay write | `crates/oag-imagination/src/socket.rs:610-654` |
| B-0416c | The 2-node successful chain, the unreachable-next-hop test, and the 3-node integration test: their engines/resolvers/assertions and the absence of pad reads | `crates/oag-imagination/src/socket.rs:679-711`, `:798-837`; `crates/oag-imagination/src/integration.rs:70-139` |
| B-0416d | The 0407 pad-learning/convergence documentation and the `observe_hop` unit tests it records; the engine budget tests exercise `handle` directly, not `observe_hop` | finding 0407; `crates/oag-imagination/src/engine.rs:691-749`; `crates/oag-imagination/examples/convergence.rs` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep` against the commit. No engine, test, server, client, or
database was run; the arithmetic above is derived from the source, not
executed. The imagination head is unchanged from 0415.

## Labels

- **Implemented:** the `Answered`/`Forwarded`/`Failed` mapping, the
  gain/penalty multipliers, the normalize/floor, the observation-before-
  relay order, the index lookup/unknown-neighbor ignore, the no-
  reinforcement-in-`handle` rule, and the test scenarios' engines/
  resolvers/assertions.
- **Documented intent / recorded experiment result:** the engine comments
  that `handle` does not reinforce and `observe_hop` is the only pad
  change, the exponential-weights/half-life/ratio comments, the 0407
  convergence comments, and the source tests' expectations.
- **Inferred:** the exact f64 one-hop values and the f32 last-bit
  differences; that the 2-node/3-node/unreachable tests do not inspect the
  pads (they assert only responses/contributions and move the engines); that
  the `Forwarded` normalize/floor is effectively a no-op on an already
  normalized pad; that the client-relay failure still leaves the pad
  updated; and that a pad-inspection test would need a kept engine handle
  or a second request.
- **Unknown:** whether the TCP tests should inspect the pad/observations;
  whether a second-request route test is preferable; whether the
  `Forwarded` branch should be covered by a downstream-refusal test; whether
  the client-relay failure should roll back the observation; and whether
  the convergence example's recovery applies to the TCP relay's one-hop
  gains. The finding does not propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0415. 0416 documents the pad-learning effect under TCP
forwarding named by 0415's next investigation and does not supersede
0401-0415. The tests are source-inspected, not executed.

## Next investigation

Named next file/symbol: a pad-inspection test that keeps the
`Arc<Mutex<Engine>>`/engine handle (or a callback) and reads `engine.pad`
after a real TCP forward, asserting the one-hop gain/penalty and floor for
`Answered`/`Failed`/`Forwarded`, or a client-side `answer: None` policy in
a real client (retry, fallback, or typed refusal). The TCP pad arithmetic
is closed; the next mechanism is the observation assertion or the client's
unanswered-request policy.
