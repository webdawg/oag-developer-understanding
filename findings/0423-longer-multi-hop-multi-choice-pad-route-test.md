# 0423 — Proposed longer multi-hop multi-choice TCP pad/route test

## Claim

0420 covered one multi-choice origin and 0421 covered two choices in a
2x2 (A chooses B/D, B chooses C/E). The remaining gap is a chain with a
choice at every node: A chooses B/D, B chooses C/E, and C chooses F/G,
with F/G leaves and D/E non-chosen neighbors. No current test asserts
the chosen path and the pad observations at three choice points in one
request. A three-choice test would prove the route choice and the
correct slot update at A, B, and C, the non-chosen neighbors' non-contact,
and the `Answered`/`Forwarded`/`Failed` classification at the last choice
and the upstream `Forwarded` no-ops. The source has no such test; the
design is Proposed and the source repo is not modified.

## Why it matters

The pad is learned per node and the route is chosen per node from that
node's pad and the last chain value. A 2x2 test proves two choices; a
three-choice chain proves the mechanism does not depend on the chain
length and that a downstream refusal/failure is observed by the node
that attempted the forward, while the upstream nodes see `Forwarded`
(no pad change) rather than `Failed`. The last-choice `Failed` case is
the important asymmetry: C attempts F, observes `Failed`, and penalizes
F's slot; B and A only see a forwarded unanswered response and leave
their chosen slots unchanged (1.0). The 2x2 test already showed this
for the second hop; a three-choice test extends it to the end of a short
chain and checks the contribution sequence stops at C (F is dead and is
not in the response), unlike the `Forwarded` case where the refusing F
is in the response.

## The three-choice path

Topology:

- A (origin) has neighbors B and D; its pad favors B.
- B has neighbors C and E; its pad favors C.
- C has neighbors F and G; its pad favors F.
- F and G are leaves; F answers (or refuses, depending on the scenario);
  G is a non-chosen answerer.
- D and E are non-chosen answerers at A and B.

The pads at A/B/C are independent 32-slot pads; only the first two slots
are routing slots at each node. The test keeps A/B/C `Arc<Mutex<Engine>>`
clones outside `serve_on`, snapshots all three pre-forward pads, sends one
request, reads all three pads after `send` returns, then aborts the
servers. The observations happen before the responses are relayed, so
all three are visible after the final response in the normal path.

The expected choices are computed with `route` from the pre-forward pads
and the relevant contribution chain values:

- A's seed is the chain value of A's own contribution (first in the
  response).
- B's seed is the chain value of B's own contribution (second).
- C's seed is the chain value of C's own contribution (third).

Fixed `RandomSource` values make the seeds reproducible; the test can
also keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B, and F
at C. The test should not assume the first neighbor is chosen; it should
assert the computed choice.

### Scenario 1 — three-choice Answered

A chooses B, B chooses C, C chooses F; F answers
`"answer-from-f"`; G answers `"answer-from-g"` but is not chosen; D and E
are non-chosen answerers. The response is A/B/C/F with
`answer == "answer-from-f"`. A observes B `Answered`, B observes C
`Answered`, and C observes F `Answered`; A's B slot, B's C slot, and C's
F slot each gain `exp(0.1)`. D/E/G are not contacted and are not in the
contributions. The chosen/other ratios at A/B/C are ~`exp(0.1)`; the
whole-pad means are ~1.0; D/E/G slots at A/B/C are not multiplied by the
outcome, though normalization may rescale them. This is the three-hop
extension of the 0421 2x2 Answered case.

### Scenario 2 — three-choice Forwarded at the last choice

A chooses B, B chooses C, C chooses F; F has no neighbors and a `None`
resolver, so F returns `NoRoute` with `answer: None`; G answers but is
not chosen; D/E are non-chosen. F relays the unanswered request back to
C; C observes F `Forwarded` (1.0, effectively unchanged on the already
normalized/floored pad); C relays to B; B observes C `Forwarded` (1.0);
B relays to A; A observes B `Forwarded` (1.0). The response is A/B/C/F
with `answer: None` (F's refusal is in the response as an unanswered
request). D/E/G are not contacted. The chosen/other ratios at A/B/C are
~1.0; the pads are effectively unchanged on the already normalized/floored
pad. This is the three-hop extension of the 0421 2x2 Forwarded case, and
it shows the refusing F is in the response while every upstream hop is
`Forwarded` (no pad change).

### Scenario 3 — three-choice Failed at the last choice

A chooses B, B chooses C, C chooses F; F is a dead address
(bind-then-drop); G answers but is not chosen; D/E are non-chosen. C's
connect to F fails, so C observes `Failed` on F and applies the
`exp(-0.1)` penalty to F's slot; C writes the local A/B/C request back
unanswered. B observes C `Forwarded` (1.0, not `Failed`), and A observes
B `Forwarded` (1.0). The response is A/B/C with `answer: None`; F is not
in the contributions because the connection failed. D/E/G are not
contacted. C's chosen/other ratio is ~`exp(-0.1)`; A/B's chosen/other
ratios are ~1.0. This is the three-hop extension of the 0421 second-hop
Failed case, and it shows the failure is observed by C, the node that
attempted the forward, while B/A only see a forwarded unanswered
response. The contribution sequence stops at C, unlike the Forwarded
scenario where F is present.

## Assertion boundaries

- Keep the A/B/C `Arc<Mutex<Engine>>` clones outside `serve_on`; snapshot
  all three pre-forward pads; after `send` returns, read all three pads;
  then abort the servers. Do not abort before the reads.
- Each pad is 32 slots; the first two are routing slots and the rest are
  normalization padding. Assert the chosen/other ratio and the whole-pad
  mean at each node, not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the 0416
  values are f64 derivations and the code stores `f32`.
- The `Answered`/`Failed` ratios are `exp(0.1)`/`exp(-0.1)`; the
  `Forwarded` case is ~1.0 on an already normalized/floored pad. The
  floor (0.01) should not bind in these one-hop-per-node cases; floor/
  recovery belongs to 0407.
- Assert the response answer, the contribution node sequence, and the
  absence of the non-chosen leaves. For the Answered case, the sequence
  is A/B/C/F with answer F; for the Forwarded case, A/B/C/F with no
  answer; for the Failed case, A/B/C with no answer (F is not present).
  The non-chosen D/E/G must not appear.
- The existing 50ms sleep is not a readiness barrier. The proposed test
  can use the existing pattern but should not depend on the sleep as a
  guarantee; note the flakiness risk. The source has no readiness API in
  the inspected path.
- The test would prove the three choices, the chosen-slot updates at
  A/B/C, the non-chosen non-contact/non-multiplication, and the
  `Answered`/`Forwarded`/`Failed` classification at the last choice plus
  the upstream `Forwarded` no-ops. It would not prove a longer chain
  with a choice at every node (four or more), the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422), or `Forwarded` propagation beyond the tested
  hops. It would not replace 0407's unit tests/convergence or 0420/0421's
  one-/two-choice scenarios.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the
  `forward_and_observe` classification, the one-/two-choice current
  tests, and the absence of a three-choice multi-hop test.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe`
  comments about weighted preference, the floor/exploration guarantee,
  and the carrier being the only learning signal.
- **Proposed:** the three-choice topology, the fixed-source/expected-route
  control, the three-engine snapshot/read-after-response pattern, and the
  assertions. None of this is present in the source repository; the
  source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the three seeds reproducible; that the
  non-chosen slots are not multiplied by the outcome (normalization may
  rescale them); that the expected choices can be computed from the
  pre-forward pads and the contribution chain values; that the last-choice
  failure is observed by C while A/B see `Forwarded`; that the Forwarded
  response includes F (the refusing leaf) while the Failed response stops
  at C; and that the scenarios are deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact
  pads/fixed sources; whether to assert only the first two slots or all
  32; whether to add a fourth choice or a longer chain; whether the
  `Forwarded` scenario should use `NoRoute` or `TooManyHops` (both
  produce an unanswered request; `NoRoute` is simpler); and whether the
  source repo should adopt the pattern. No test/engine/server/client/
  database was run.

## Change since 0422

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0423 documents the longer
multi-hop/multi-choice pad/route test named by 0422's next investigation
as a Proposed, test-only design and does not supersede 0413/0416/0418/
0420/0421/0422. The source repository is not modified; no
test/engine/server/client/database was run.

## Next investigation

Named next file/symbol: the client-side `answer: None` policy/test matrix
for the typed-refusal design from 0422, using
`oag_api::transfer::fetch_and_verify`/`TransferError`/`peer_fetch` for
the base error/status contrast and the engine's
`Engine::handle`/`HandleOutcome`/`socket::send_with` for the response
envelope. The second mechanism is a four-choice or longer multi-hop
multi-choice pad/route test, using `Engine::route`/`Engine::handle`/
`Engine::observe_hop` and `socket::forward_and_observe`. The three-choice
design is closed as documentation; the next mechanism is the
client-policy test matrix or a longer chain.
