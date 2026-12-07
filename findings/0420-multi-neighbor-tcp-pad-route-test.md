# 0420 — Proposed multi-neighbor TCP pad/route test

## Claim

The route mechanism is deterministic and single-choice: `Engine::handle`
appends its own contribution and computes the seed from that contribution
(the last one after appending), calls
`route(&self.pad, &self.neighbors, &seed)`, forwards to the one returned
neighbor, and `forward_and_observe` observes that same neighbor
(`Answered`, `Forwarded`, or `Failed`). The pad's non-chosen slots are not
multiplied by that hop, though normalization can still rescale them. No current test has two neighbors or asserts which
neighbor was chosen: the 2-node test (`socket.rs:679-711`) gives A one
neighbor, the 3-node integration (`integration.rs:70-139`) gives each node
one neighbor, and the unreachable test (`socket.rs:798-837`) gives A one
dead neighbor. The 0418 pad-inspection design is also one-neighbor. A
multi-neighbor test would close the remaining gap: it would prove the
route choice from the pad/seed, that the observation lands on the chosen
neighbor's slot, and that the non-chosen neighbor is not contacted (its
slot may still be rescaled by normalization).

## Why it matters

The 0418 tests can show a gain or penalty for the only neighbor, but they
cannot show that the pad selected it. A one-neighbor pad has no route
choice to get wrong; the observed slot is the only possible slot. The
multi-neighbor case is where `route`'s weighted walk, the floor, the seed,
and the carrier's observation of the chosen next hop all meet. The source
comments say the pad's weights carry learned preference and that the route
is a weighted choice, but no inspected TCP test asserts the choice. The
3-node test shows a chain and the exact contribution order, but each node
has one neighbor, so it cannot distinguish "the pad chose B" from "B was
the only option." A multi-choice test is the missing mechanism.

## The route and observation order

`route` (`engine.rs:259-294`) is `pub` and takes the pad, the neighbor
list, and a 32-byte seed. It returns `None` only when the neighbor list is
empty. Otherwise it reads the first `neighbors.len()` pad slots as `f64`,
clamps negatives to zero, computes their mean, sets
`floor = max(mean * PAD_FLOOR_FRAC, 1e-12)`, replaces any weight below
the floor with the floor, sums the weights, hashes `ROUTE_DOMAIN || seed`,
takes the first four bytes little-endian divided by `u32::MAX`, multiplies
by the total, and walks the cumulative weights; the last neighbor is the
overflow answer. The slots beyond `neighbors.len()` are not routing slots;
they are pad/normalization padding.

`Engine::handle` (`:517-558`) does, in order: draw the source value;
compute `previous` from the last incoming contribution (or genesis); append
this node's contribution; compute the seed from the last contribution
(this node's own); check the 64-contribution budget after the resolver;
call `route` with the current pad and neighbor list; return
`RouteTo(next)`, `NoRoute`, or (after the resolver answered)
`Answered`. It does not change the pad. The route decision therefore uses
the pre-forward pad.

`forward_and_observe` (`socket.rs:617-654`) connects to the returned
`next`, writes the request, reads one response, and classifies:

- connect/write/read/non-`Message::Request` failure: `Failed`, return
  `None` (the caller writes the local request back unanswered);
- a `Message::Request` with `answer.is_some()`: `Answered`;
- a `Message::Request` with `answer: None`: `Forwarded` (including a
  relayed `NoRoute`/`TooManyHops`).

It calls `observe_hop(next, outcome)` (`:651`) and then writes the response
to the client (`:652`). `observe_hop` (`:571-584`) finds the neighbor by
name, applies the answered gain, the failed penalty, or the `Forwarded`
no-op, then normalizes and floors the first `neighbors.len()` slots. The
chosen neighbor's slot is the one that changes; the other neighbor's slot
should not, and the non-routing slots only change through normalization.

The current tests:

- `socket.rs:679-711` (2-node): A has one neighbor B; B has no neighbors
  and answers. The test asserts the answer and two contributions, not the
  chosen neighbor or the pad.
- `integration.rs:70-139` (3-node): A -> B -> C, each with one neighbor;
  C answers. The test asserts the answer and the exact A/B/C contribution
  order, not the route choice or the pads.
- `socket.rs:798-837` (unreachable): A has one dead neighbor B and a
  `None` resolver; it asserts `answer: None`, one contribution `node-a`,
  and no hang, not the chosen neighbor or the pad.
- The 0418 design covers one-neighbor `Answered`, `Failed`, and
  `Forwarded`; it does not have a second neighbor whose non-contact can be
checked.

The gap is not the route formula; it is the absence of a test that makes a
choice and observes the choice's consequences.

## Proposed test design (not source behavior; source repo not modified)

Keep the 0418 pattern: keep `Arc<Mutex<Engine>>` clones outside
`serve_on`, snapshot the pads before the request, send one request, read
the pads after `send` returns (the observation happens before the response
is relayed), then abort the servers. Add a second neighbor and a
deterministic source so the route choice is computable. The existing test
module has `request`/`send`/`serve_on` and engine setup helpers; the
proposed change is only the extra neighbor, the fixed source, the outer
`Arc` clones, and the pad assertions.

Use a fixed `RandomSource` (the trait is public at `source.rs:15-18`; the
example's `CounterSource` at `examples/convergence.rs:39-52` is the same
idea). A fixed source makes the origin's contribution value and therefore
the route seed reproducible. Alternatively, keep the real source and
compute the expected choice from the actual origin contribution:
`route` is `pub`, and `Contribution::chain_value` (`engine.rs:57-64`) can
derive the seed from the first contribution in the response. The finding
recommends the fixed source for a clear "pad must choose B" scenario, with
a computation of the expected choice before the request.

Use a 32-slot pad with the first two slots as the routing slots and the
remaining slots as normalization padding, e.g. `[4.0, 1.0, 1.0; 30]`,
then normalize/floor via `with_source`. The exact pad/fixed source should
be chosen so the expected `route` is the high-weight neighbor; the test
can compute the choice with `route` before sending and, if the fixed
source picks the other neighbor, adjust the fixed source or pad rather
than weakening the assertion. The point is that the pad has a preference
and the test can tell which neighbor it chose.

### Scenario 1 — chosen neighbor answers, other neighbor not contacted

A has neighbors B and D, with a fixed source and a pad favoring B. B has
no neighbors and a resolver returning `"answer-from-b"`; D has no neighbors
and a resolver returning `"answer-from-d"`. The response should have
`answer == "answer-from-b"` and contributions A/B (not D). A's pad after
the response: B's slot (the chosen slot) multiplied by
`hop_answered_gain()` (`exp(0.1)`), the chosen/other ratio ~`exp(0.1)`,
the whole-pad mean ~1.0, and the floor not binding. D's slot is not
multiplied by the outcome, but normalization can rescale it; assert the
ratio and mean, not D's absolute pre-send value. B and D
have no neighbors, so their pads are not observed/changed. The test can
assert the expected choice with `route` from the pre-send A pad and the
origin's chain value; the response's next contribution after A is B, and
D is absent. This is the two-neighbor version of the 0418 `Answered`
scenario.

### Scenario 2 — chosen neighbor is a forwarder, other neighbor not contacted

A has neighbors B (forwarder) and D (answerer), pad favoring B. B has one
neighbor C and a `None` resolver; C has no neighbors and answers
`"answer-from-c"`. The response should be A/B/C with
`answer == "answer-from-c"`. B observes C as `Answered`, so B's chosen
slot gains; A observes the final answer as `Answered`, so A's chosen slot
(B) gains; D is not contacted, and D's slot is not multiplied by the
outcome (normalization may rescale it). The test asserts the contribution
order A/B/C, the answer, the expected A choice (B, not D) and B choice
(C), the gain on A/B, and that D is absent. C has no neighbors, so C's
pad is not observed/updated. This extends the 0413 chain to a node with a
choice and checks that the non-chosen alternative is not contacted or
reinforced.

### Scenario 3 — chosen neighbor is a forwarder whose downstream refuses

A has neighbors B (forwarder) and D (answerer), pad favoring B. B has no
neighbors and a `None` resolver, so B returns `NoRoute` with
`answer: None`; B relays the unanswered response to A as `Forwarded`.
The response is A/B with `answer: None`. A observes `Forwarded`, so its
chosen slot gets the 1.0 multiplier and is effectively unchanged on the
already normalized/floored pad (the normalize/floor are no-ops there);
D is not contacted; its slot is not multiplied by the outcome, and the
pad is already normalized/floored, so the whole-pad normalization is a
no-op there. The test asserts the expected A choice (B, not D),
the A/B contribution order, the absent answer, and that A's chosen/other
ratio remains ~1.0. This is the
two-neighbor version of the 0418 `Forwarded` scenario, and it proves the
`Forwarded` no-op is applied to the chosen slot rather than some other
slot.

### Scenario 4 — chosen neighbor is dead, other neighbor alive

A has neighbors B (dead address, bind-then-drop) and D (answerer), pad
favoring B. A routes to B, the connect is refused, and A observes
`Failed`, writes the local A request back unanswered. The response has
one contribution A and `answer: None`; D is not contacted. A's chosen B
slot gains the failed penalty (`exp(-0.1)`), D's slot is not multiplied
(normalization may rescale it), the mean stays ~1.0, and the floor does
not bind. This is the two-neighbor
version of the 0415 unreachable test; it proves the failed hop was the
chosen high-weight neighbor and the alive alternative was not used.

## Assertion boundaries

- `pad.len() == PAD_DIM` (32) for each engine; the first
  `neighbors.len()` slots are the routing slots. Do not treat slots
  beyond the first two as routing slots; they are normalization padding.
- Snapshot the pre-send pad; after `send` returns, assert the chosen/other
  ratio and the mean. Use f32-relative tolerance/ratio/mean rather than
  exact f64 equality because the code stores `f32` and the 0416 values are
  f64 derivations. The non-chosen slot is not
  multiplied by the outcome, but normalization can rescale it, so do not
  assert it equals its pre-send value. The `Answered`/`Failed` ratios are
  `exp(0.1)`/`exp(-0.1)`; the `Forwarded` case is ~1.0 on an already
  normalized/floored pad. The floor (0.01) should not bind in these
  one-hop cases; floor/recovery belongs to 0407.
- Assert the response answer, the contribution node sequence, and the
  absence of the non-chosen neighbor's contribution. For the `Failed`
  case, the response should have only the origin's contribution and no
  answer; for the `Forwarded` case, the response should have the origin
  and the chosen forwarder but no answer.
- Keep the `Arc` clones outside and read the pads after `send` returns;
  do not abort the server before the read. The existing 50ms sleep is not
  a readiness barrier; the proposed test can use the existing pattern but
  should not depend on the sleep as a guarantee. If a readiness signal is
  available, use it; otherwise note the flakiness risk.
- The test would prove the route choice, the chosen slot update, the
  non-chosen slot's non-multiplication (normalization may rescale it), and
  the `Answered`/`Forwarded`/
  `Failed` classification for a multi-choice origin. It would not prove
  multi-choice route selection at every node in a long chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419), or `Forwarded` propagation beyond one hop. It would
  not replace the 0407 unit tests/convergence example or the 0418
  one-neighbor scenarios.

## Labels

- **Implemented:** the deterministic `route` formula, the
  `handle`/`forward_and_observe`/`observe_hop` order, the one-neighbor
  current tests, and the absence of a two-neighbor route-choice test.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe`
  comments about weighted preference, the floor/exploration guarantee, and
  the carrier being the only learning signal.
- **Proposed:** the multi-neighbor scenarios, the fixed source/pad
  control, the outer `Arc`/snapshot/read-after-response pattern, the
  assertions, and the chosen/other ratio and expected-route checks. None of this
  is present in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that a fixed source makes the seed reproducible; that the non-chosen
  slot is not multiplied by the chosen neighbor's observation (normalization
  may rescale it); that the
  expected route can be computed from the pre-send pad and the origin
  contribution; that the 50ms sleep is not a readiness barrier; and that
  the scenarios are deterministic with a fixed source.
- **Unknown:** whether to add the test (source read-only here); the exact
  pad/fixed-source values; whether to assert only the first two routing
  slots or all 32 (the non-routing slots are padding); whether to add a
  second multi-choice node in the same test; whether the `Forwarded`
  scenario should use `NoRoute` or `TooManyHops` (both produce an
  unanswered request; `NoRoute` is simpler); and whether the source repo
  should adopt the pattern. No test/engine/server/client/database was
  run.

## Change since 0419

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0420 documents the
multi-neighbor TCP pad/route test named by 0419's next investigation as a
Proposed, test-only design and does not supersede 0413/0416/0418. The
source repository is not modified; no test/engine/server/client/database
was run.

## Next investigation

Named next file/symbol: the concrete typed-refusal client design (the
other branch of 0419's next investigation), using
`oag_api::transfer::fetch_and_verify`/`TransferError`/`peer_fetch` for
the base error/status surface and the engine's
`Engine::handle`/`HandleOutcome`/`socket::send_with` for the refusal
envelope. The second mechanism is a multi-hop multi-choice pad/route test
(extend 0420 to two nodes that each choose between two neighbors, with
the chosen path asserted at both choices), using
`Engine::route`/`Engine::handle`/`Engine::observe_hop` and
`socket::forward_and_observe`. The multi-neighbor design is closed as
documentation; the next mechanism is the typed-refusal client design or
the multi-hop multi-choice test.
