# 0440 — Proposed middle dead non-chosen neighbor vs live chosen forwarder

## Claim

0439 put a dead non-chosen neighbor at the origin: A neighbors a live
chosen forwarder B (which forwards to answering C) and a dead X1, and
A chooses B, never contacts X1, and observes B `Answered`. The next
gap is the **same distinction at a middle position**: in an A->B->C->D
chain, B neighbors a live chosen forwarder C (which forwards to
answering D) and a dead X2, and B chooses C, never contacts X2, and
observes C `Answered`, while A observes B `Answered` and C observes D
`Answered`. The response is A/B/C/D with D's answer and no X2. The
design is Proposed; the source repo is not modified.

## Why it matters

0439 proved the origin can avoid a dead non-chosen neighbor entirely:
no `Failed` observation for X1, the chosen live B gains, and the
response includes the full A/B/C chain. It did not show the same
avoidance deeper in the chain, where the dead non-chosen is at a node
whose upstream and downstream observations must both be correct. The
middle position is the interesting one: B's chosen C is `Answered`,
B's dead X2 is never contacted and must not be penalized, A sees B
`Answered`, and C sees D `Answered`. The pad's chosen/other ratio
should move on C at B and on the upstream chosen slots; X2's slot
should not be multiplied (normalization may still rescale it). This
proves the dead non-chosen avoidance is a property of the choice, not
only of the origin, and that a dead non-chosen does not break the
chain or the pad learning.

It also distinguishes the case from 0415's dead **chosen** neighbor
(a middle chosen dead is covered by the 0429–0437 middle-`Failed`
scenarios, where the response stops at the chosen dead) and from the
0420–0438 chain/cycle designs, where non-chosen neighbors were live
answerers or forwarder subtrees. Here the non-chosen neighbor is
dead, which is the stronger form of avoidance.

## The path

Topology:

- A (origin) has neighbors B and XA; A's pad favors B.
- B has neighbors C and X2; B's pad favors C.
- C has one neighbor D; C's pad favors D.
- D is a live leaf with a resolver returning `"answer-from-d"`.
- XA is a dead address, not an engine; it is A's non-chosen neighbor.
- X2 is a dead address, not an engine; it is B's non-chosen neighbor.

The pads at A/B/C are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A/B/C/D
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A/B/C
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. D's pad can be snapshotted too, but D has no
neighbors and answers, so its pad is not routing-relevant. XA and X2
are dead addresses, not engines; they appear only as neighbor-list
entries.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is A's own
contribution (first in the response), B's is B's own (second), and C's
is C's own (third). Fixed `RandomSource` values make the seeds
reproducible; the test can also keep the real source and compute the
choices from the response's contribution chain values. The pads/fixed
sources should be chosen (or verified with `route`) so the expected
choices are B at A, C at B, and D at C. The test should not assume
the first neighbor is chosen; it should assert the computed choice. If
`route` says XA at A or X2 at B, the pad/fixed source is wrong and the
case would not be a dead non-chosen avoidance.

### Hop order

- A appends A (1), resolves to `None`, checks `1 >= 64` (false),
  routes to B (computed), and returns `RouteTo(B)`.
- B appends B (2), resolves to `None`, checks `2 >= 64` (false),
  routes to C (computed, not X2), and returns `RouteTo(C)`. B's
  `forward_and_observe` to C reads C's response, which after C relays
  D's answer carries `answer == "answer-from-d"`; it classifies C as
  `Answered`, calls `observe_hop(C, Answered)`, and relays. B's X2
  slot is not multiplied because X2 was never contacted.
- C appends C (3), resolves to `None`, checks `3 >= 64` (false),
  routes to D (computed), and returns `RouteTo(D)`. C's forward to D
  reads D's response, which carries the answer, classifies it as
  `Answered`, calls `observe_hop(D, Answered)`, and relays the answer
  back to B.
- D appends D (4), resolves to `Some("answer-from-d")`, sets the
  answer, records the dream, and returns `Answered`. D does not call
  `observe_hop` for itself.
- The response to the client is the original request with four
  contributions (A/B/C/D), `answer == "answer-from-d"`, and no X2.
  A observed B `Answered` (B's response carried D's answer), so A's B
  slot gains `exp(HOP_STEP)`. B observed C `Answered` (C's response
  carried D's answer), so B's C slot gains `exp(HOP_STEP)`. C observed
  D `Answered` (D's response carried the answer), so C's D slot gains
  `exp(HOP_STEP)`. B's X2 slot is not multiplied (not contacted);
  normalization may rescale it. C's non-chosen padding is not
  multiplied; normalization may rescale it. The floor (0.01) should
  not bind in these one-hop-per-node cases; floor/recovery belongs to
  0407.

The key contrast with 0439: 0439's dead non-chosen was at the origin,
and the origin observed the chosen forwarder `Answered`. Here the dead
non-chosen is at B, a middle node; B observes C `Answered`, A observes
B `Answered`, and C observes D `Answered`. The response includes the
full A/B/C/D chain and D's answer; X2 is absent. The dead non-chosen
does not break the chain, and no node observes `Failed` for it.

## Assertions

- Keep the A/B/C/D `Arc<Mutex<Engine>>` clones outside `serve_on`.
  Snapshot the A/B/C pre-forward pads; after `send` returns, read A/B/C
  (and D if the test wants to assert D's unchanged pad); then abort.
  Do not abort before the reads. XA and X2 are dead addresses, not
  engines; there are no XA/X2 clones.
- The first two slots at A/B/C are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A (B vs XA), B (C vs X2), and C (D vs padding),
  not the non-chosen slot's absolute pre-send value (normalization
  can rescale it). Use f32-relative tolerance; the code stores `f32`
  and 0416's values are f64 derivations. The `Answered` ratios are
  `exp(0.1)`; the floor (0.01) should not bind; floor/recovery belongs
  to 0407.
- Assert the response's contribution sequence is A/B/C/D, the answer
  is `"answer-from-d"`, and X2 is absent. If the sequence includes X2
  or the answer is absent, the pad/fixed source did not choose C or D
  and the case is invalid. If B's chosen/other ratio is not
  ~`exp(0.1)`, the dead X2 was contacted or the pad logic differs from
  the inspected source; stop and re-check the source, not the test's
  arithmetic. The same check applies at A and C for their chosen
  slots.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path.
- The test would prove B chooses C over dead X2, X2 is not contacted
  and receives no `Failed` observation, A/B/C observe the chosen
  `Answered` hops, the response is A/B/C/D with D's answer and no X2,
  and the chosen/other ratios move on the chosen live hops. It would
  not prove a longer chain, convergence/recovery (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or a
  dead chosen neighbor (0415/0429–0437 cover that). It would not
  replace 0439 or the 0420–0438 chain/cycle designs.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0439 origin dead non-chosen case, the
  0415 single-dead-neighbor test (`socket.rs:798-837`), and the
  absence of a middle dead non-chosen vs live chosen forwarder
  multi-choice test. The 0420–0438 chain/cycle designs are Proposed,
  not current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the topology, the fixed-source/expected-route control,
  the four-engine snapshot/read-after-response pattern, the middle
  dead non-chosen case, and the assertions. None of this is present
  in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A/B/C seeds reproducible; that the
  non-chosen X2 slot is not multiplied (normalization may rescale it);
  that the expected choices can be computed from the pre-forward pads
  and contribution chain values; that A chooses B, B chooses C, and C
  chooses D; that A/B/C observe the chosen `Answered` hops; that the
  response is A/B/C/D with D's answer and X2 absent; and that the
  scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a dead non-chosen neighbor at a middle
  position only or at multiple positions; and whether the source repo
  should adopt the pattern. No test/engine/server/client/database was
  run.

## Change since 0439

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0440 documents the
middle dead non-chosen neighbor vs live chosen forwarder multi-choice
pad/route test, extending 0439 from the origin to a middle position.
0439's next investigation named a longer chain, another classification
at another position, or an adopted client-policy implementation; this
takes the another-classification branch. It does not supersede
0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/
0430/0431/0432/0433/0434/0435/0436/0437/0438/0439. The source
repository is not modified; no test/engine/server/client/database was
run.

## Next investigation

Named next file/symbol: a sixteenth-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
a dead non-chosen neighbor at another position, or a client-policy
implementation if the source team adopts the proposed 0426 harness,
using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and
`socket::forward_and_observe` for the chain/classification cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
middle dead non-chosen design is closed as documentation; the next
mechanism is a longer chain, another classification at another
position, or an adopted client-policy implementation.
