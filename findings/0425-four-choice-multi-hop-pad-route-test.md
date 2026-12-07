# 0425 — Proposed four-choice multi-hop multi-choice TCP pad/route test

## Claim

0420 covered one choice, 0421 a 2x2 (two choices), and 0423 a
three-choice chain (A, B, and C each choosing). The next gap is a
four-choice chain: A chooses B/X1, B chooses C/X2, C chooses D/X3, and
D chooses E/X4, with E the chosen leaf and X1–X4 non-chosen
answerers. No current test asserts the chosen path and the pad
observations at four choice points in one request. A four-choice test
would prove the route choice and the correct slot update at A, B, C,
and D, the non-chosen neighbors' non-contact, and the
`Answered`/`Forwarded`/`Failed` classification at the last choice plus
the upstream `Forwarded` no-ops. The source has no such test; the design
is Proposed and the source repo is not modified.

## Why it matters

The pad is learned per node and the route is chosen per node from that
node's pad and the last chain value. A four-choice chain is the smallest
extension that keeps a choice at every hop through four nodes and a
terminal leaf. It would show that the mechanism does not depend on the
chain length being three, that a downstream refusal/failure is observed
by the node that attempted the forward (D), while the upstream nodes see
`Forwarded` (no pad change) rather than `Failed`, and that the
contribution sequence stops at D in the Failed case while including the
refusing E in the Forwarded case. The last-choice `Failed` asymmetry is
the point: D attempts E, observes `Failed`, and penalizes E's slot; C,
B, and A only see a forwarded unanswered response and leave their chosen
slots unchanged (1.0).

## The four-choice path

Topology:

- A (origin) has neighbors B and X1; its pad favors B.
- B has neighbors C and X2; its pad favors C.
- C has neighbors D and X3; its pad favors D.
- D has neighbors E and X4; its pad favors E.
- E is the chosen leaf; X1–X4 are non-chosen answerers (or leaves) that
  must not appear in the response when the choices are correct.

The pads at A/B/C/D are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps A/B/C/D
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots all four
pre-forward pads, sends one request, reads all four pads after `send`
returns, then aborts the servers. The observations happen before the
responses are relayed, so all four are visible after the final response
in the normal path.

The expected choices are computed with `route` from the pre-forward pads
and the relevant contribution chain values:

- A's seed is the chain value of A's own contribution (first in the
  response).
- B's seed is the chain value of B's own contribution (second).
- C's seed is the chain value of C's own contribution (third).
- D's seed is the chain value of D's own contribution (fourth).

Fixed `RandomSource` values make the seeds reproducible; the test can
also keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B, D at
C, and E at D. The test should not assume the first neighbor is chosen;
it should assert the computed choice.

### Scenario 1 — four-choice Answered

A chooses B, B chooses C, C chooses D, D chooses E; E answers
`"answer-from-e"`; X1–X4 answer but are not chosen. The response is
A/B/C/D/E with `answer == "answer-from-e"`. A observes B `Answered`, B
observes C `Answered`, C observes D `Answered`, and D observes E
`Answered`; A's B slot, B's C slot, C's D slot, and D's E slot each gain
`exp(0.1)`. X1–X4 are not contacted and are not in the contributions.
The chosen/other ratios at A/B/C/D are ~`exp(0.1)`; the whole-pad means
are ~1.0; X1–X4 slots at A/B/C/D are not multiplied by the outcome,
though normalization may rescale them. This is the four-hop extension of
the 0423 three-choice Answered case.

### Scenario 2 — four-choice Forwarded at the last choice

A chooses B, B chooses C, C chooses D, D chooses E; E has no neighbors
and a `None` resolver, so E returns `NoRoute` with `answer: None`; X4
answers but is not chosen; X1–X3 are non-chosen. E relays the
unanswered request back to D; D observes E `Forwarded` (1.0, effectively
unchanged on the already normalized/floored pad); D relays to C; C
observes D `Forwarded` (1.0); C relays to B; B observes C `Forwarded`
(1.0); B relays to A; A observes B `Forwarded` (1.0). The response is
A/B/C/D/E with `answer: None` (E's contribution is present because E
refused). X1–X4 are not contacted. The chosen/other ratios at A/B/C/D
are ~1.0; the pads are effectively unchanged on the already
normalized/floored pad. This is the four-hop extension of the 0423
three-choice Forwarded case, and it shows the refusing E is in the
response while every upstream hop is `Forwarded` (no pad change).

### Scenario 3 — four-choice Failed at the last choice

A chooses B, B chooses C, C chooses D, D chooses E; E is a dead address
(bind-then-drop); X4 answers but is not chosen; X1–X3 are non-chosen.
D's connect to E fails, so D observes `Failed` on E and applies the
`exp(-0.1)` penalty to E's slot; D writes the local A/B/C/D request back
unanswered. C observes D `Forwarded` (1.0, not `Failed`), B observes C
`Forwarded` (1.0), and A observes B `Forwarded` (1.0). The response is
A/B/C/D with `answer: None`; E is not in the contributions because the
connection failed. X1–X4 are not contacted. D's chosen/other ratio is
~`exp(-0.1)`; C/B/A's chosen/other ratios are ~1.0. This is the
four-hop extension of the 0423 three-choice Failed case, and it shows
the failure is observed by D, the node that attempted the forward,
while C/B/A only see forwarded unanswered responses. The contribution
sequence stops at D, unlike the Forwarded scenario where E is present.

## Assertion boundaries

- Keep the A/B/C/D `Arc<Mutex<Engine>>` clones outside `serve_on`;
  snapshot all four pre-forward pads; after `send` returns, read all
  four pads; then abort the servers. Do not abort before the reads.
- Each pad is 32 slots; the first two are routing slots and the rest are
  normalization padding. Assert the chosen/other ratio and the whole-pad
  mean at each choosing node, not the non-chosen slot's absolute
  pre-send value (normalization can rescale it). Use f32-relative
  tolerance; the 0416 values are f64 derivations and the code stores
  `f32`.
- The `Answered`/`Failed` ratios are `exp(0.1)`/`exp(-0.1)`; the
  `Forwarded` case is ~1.0 on an already normalized/floored pad. The
  floor (0.01) should not bind in these one-hop-per-node cases; floor/
  recovery belongs to 0407.
- Assert the response answer, the contribution node sequence, and the
  absence of X1–X4. For the Answered case, the sequence is A/B/C/D/E
  with answer E; for the Forwarded case, A/B/C/D/E with no answer; for
  the Failed case, A/B/C/D with no answer and no E. The non-chosen
  X1–X4 must not appear.
- The existing 50ms sleep is not a readiness barrier. The proposed test
  can use the existing pattern but should not depend on the sleep as a
  guarantee; note the flakiness risk. The source has no readiness API in
  the inspected path.
- The test would prove the four choices, the chosen-slot updates at
  A/B/C/D, the non-chosen non-contact/non-multiplication, and the
  `Answered`/`Forwarded`/`Failed` classification at the last choice plus
  the upstream `Forwarded` no-ops. It would not prove a longer chain
  with a choice at every node (five or more), the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424), or `Forwarded` propagation beyond the
  tested hops. It would not replace 0407's unit tests/convergence or
  0420/0421/0423's one-/two-/three-choice scenarios.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the
  `forward_and_observe` classification, the one-/two-/three-choice
  current tests, and the absence of a four-choice multi-hop test.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe`
  comments about weighted preference, the floor/exploration guarantee,
  and the carrier being the only learning signal.
- **Proposed:** the four-choice topology, the fixed-source/expected-route
  control, the four-engine snapshot/read-after-response pattern, and the
  assertions. None of this is present in the source repository; the
  source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the four seeds reproducible; that the
  non-chosen slots are not multiplied by the outcome (normalization may
  rescale them); that the expected choices can be computed from the
  pre-forward pads and the contribution chain values; that the last-choice
  failure is observed by D while A/B/C see `Forwarded`; that the
  Forwarded response includes E while the Failed response stops at D;
  and that the scenarios are deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact
  pads/fixed sources; whether to assert only the first two slots or all
  32; whether to add a fifth choice or a longer chain; whether the
  `Forwarded` scenario should use `NoRoute` or `TooManyHops` (both
  produce an unanswered request; `NoRoute` is simpler); and whether the
  source repo should adopt the pattern. No test/engine/server/client/
  database was run.

## Change since 0424

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0425 documents the
four-choice/longer multi-hop/multi-choice pad/route test named by 0424's
next investigation as a Proposed, test-only design and does not
supersede 0413/0416/0418/0420/0421/0422/0423/0424. The source
repository is not modified; no test/engine/server/client/database was
run.

## Next investigation

Named next file/symbol: a concrete client-policy implementation/test run
for the proposed `decide`/`Action` design from 0424, using
`oag_api::transfer::fetch_and_verify`/`TransferError`/`peer_fetch` for
the base error/status contrast and the engine's
`Engine::handle`/`HandleOutcome`/`socket::send_with` for the response
envelope. The second mechanism is a fifth-choice or longer multi-hop
multi-choice pad/route test, using `Engine::route`/`Engine::handle`/
`Engine::observe_hop` and `socket::forward_and_observe`. The four-choice
design is closed as documentation; the next mechanism is the
client-policy implementation/test run or a longer chain.
