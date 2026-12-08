# 0427 — Proposed five-choice / middle-choice multi-hop pad/route test

## Claim

0425 closed the four-choice chain and classified the last choice: A
chooses B/X1, B chooses C/X2, C chooses D/X3, and D chooses E/X4, with
E the leaf. The next gap is a five-choice chain with a choice at a
non-final node: A chooses B/X1, B chooses C/X2, C chooses D/X3, D
chooses E/X4, and E chooses F/X5, with F the leaf. The new case is not
another last-choice classification: it is a **middle-choice
failure**. D's chosen neighbor E is a dead forwarder (not the leaf F),
so D attempts the forward to E and observes `Failed` on E; C, B, and A
only see `Forwarded`. The response stops at D; E and F are not in the
contributions. The source has no such test; the design is Proposed and
the source repo is not modified.

## Why it matters

The pad is learned per node and the route is chosen per node from that
node's pad and the last chain value. 0425's last-choice `Failed` case
had the failure observed by D, which was the last choice because D chose
the leaf E. In a five-choice chain, D is no longer the last choice: D
chooses the forwarder E, and E chooses the leaf F. If D's connect to E
fails, the failure is observed by D, a non-final choice, while the
upstream nodes see only a forwarded unanswered response. That is the
classification gap: it would prove the `Failed` observation belongs to
the node that attempted the failed forward, even when that node is not
the last choice, and it would prove the contribution sequence stops at
the node that attempted the forward, before the dead forwarder and
anything behind it. The companion middle-choice `Forwarded` case would
prove the same classification when the dead node is replaced by a live
leaf that refuses: D observes E `Forwarded` (1.0), not `Failed`,
and the response includes E but not F.

This matters because the current multi-choice tests all have a choice at
every hop but the failed-forward observation is always at the last
choice. The one-neighbor 0415 source test (and the proposed 0418
pad-inspection design) has a failed forward at the only node, but no
multi-choice chain. A middle-choice test would close
the distinction between "the last choice saw a failed forward" and
"some choice in the chain saw a failed forward and stopped the chain
there." It would also test that a dead forwarder is not treated like a
leaf refusal: a leaf refusal includes the refusing node and stops there;
a dead forwarder stops before the node, so the response has D as the
last contribution and no E/F.

## The five-choice path

Topology:

- A (origin) has neighbors B and X1; its pad favors B.
- B has neighbors C and X2; its pad favors C.
- C has neighbors D and X3; its pad favors D.
- D has neighbors E and X4; its pad favors E.
- E has neighbors F and X5; its pad favors F.
- F is the chosen leaf; X1–X5 are non-chosen answerers (or leaves)
  that must not appear in the response when the choices are correct.

The pads at A/B/C/D/E are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the relevant
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots all
pre-forward pads, sends one request, reads all pads after `send`
returns, then aborts the servers. The observations happen before the
responses are relayed, so all pads are visible after the final response
in the normal path.

The expected choices are computed with `route` from the pre-forward pads
and the relevant contribution chain values:

- A's seed is the chain value of A's own contribution (first in the
  response).
- B's seed is the chain value of B's own contribution (second).
- C's seed is the chain value of C's own contribution (third).
- D's seed is the chain value of D's own contribution (fourth).
- E's seed is the chain value of E's own contribution (fifth) for the
  cases that reach E.

Fixed `RandomSource` values make the seeds reproducible; the test can
also keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B, D at
C, E at D, and F at E. The test should not assume the first neighbor is
chosen; it should assert the computed choice. In the middle-choice
Failed case, D's computed choice must be E, not X4; if `route` says
X4, the pad/fixed source is wrong and the failure would be on the
non-chosen path, which would not test the middle-choice failure.

For the middle-choice Failed case, D's chosen neighbor E is a dead
forwarder: bind a listener for E's address, drop it, and use that
address. E's own choice of F is never reached, so F is not started.
For the middle-choice Forwarded case, E is a live leaf with no
neighbors and a `None` resolver, so E returns `NoRoute` with
`answer: None`; F/X5 are not started. The base five-choice scenarios
use the 0425 pattern extended by E->F: F is the leaf; in the
Forwarded-at-the-last-choice case F has no neighbors and a `None`
resolver; in the Failed-at-the-last-choice case F is a dead address
(bind-then-drop).

### Base five-choice scenarios (0425 pattern extended)

- **Answered:** A chooses B, B chooses C, C chooses D, D chooses E, E
  chooses F; F answers `"answer-from-f"`; X1–X5 answer but are not
  chosen. Response A/B/C/D/E/F with `answer == "answer-from-f"`. A
  observes B `Answered`, B observes C `Answered`, C observes D
  `Answered`, D observes E `Answered`, and E observes F `Answered`;
  A's B slot, B's C slot, C's D slot, D's E slot, and E's F slot each
  gain `exp(0.1)`. X1–X5 are not contacted. Chosen/other ratios at
  A–E are ~`exp(0.1)`; means ~1.0. X1–X5 slots are not multiplied,
  though normalization may rescale them.
- **Forwarded at the last choice:** A/B/C/D choose B/C/D/E; E chooses
  F; F has no neighbors and a `None` resolver, so F returns `NoRoute`
  with `answer: None`; X5 answers but is not chosen; X1–X4 are
  non-chosen. F relays unanswered to E; E observes F `Forwarded`
  (1.0, effectively unchanged on the already normalized/floored pad);
  E relays to D; D observes E `Forwarded` (1.0); D relays to C; C
  observes D `Forwarded` (1.0); C relays to B; B observes C `Forwarded`
  (1.0); B relays to A; A observes B `Forwarded` (1.0). Response
  A/B/C/D/E/F with `answer: None` (F's contribution is present because
  F refused). X1–X5 are not contacted. Chosen/other ratios at A–E are
  ~1.0; the pads are effectively unchanged on the already
  normalized/floored pad. The refusing F is in the response; every
  upstream hop is `Forwarded`.
- **Failed at the last choice:** A/B/C/D choose B/C/D/E; E chooses F;
  F is a dead address (bind-then-drop); X5 answers but is not chosen;
  X1–X4 are non-chosen. E's connect to F fails, so E observes `Failed`
  on F and applies `exp(-0.1)` to F's slot; E writes the local
  A/B/C/D/E request back unanswered. D observes E `Forwarded` (1.0, not
  `Failed`); C/B/A observe D/E `Forwarded` (1.0). Response
  A/B/C/D/E with `answer: None`; F is not in the contributions because
  the connection failed. X1–X5 are not contacted. E's chosen/other
  ratio is ~`exp(-0.1)`; D/C/B/A's chosen/other ratios are ~1.0. The
  failure is observed by E, the last choice, while D/C/B/A see
  `Forwarded`; the Failed response stops at E, unlike the Forwarded
  scenario where F is present.

These base scenarios are the 0425 pattern extended by E->F. They would
prove the five choices, the chosen-slot updates at A–E, the non-chosen
non-contact/non-multiplication, and the classification at the last
choice plus the upstream `Forwarded` no-ops. They do not close the
middle-choice classification.

### Scenario 4 — five-choice middle-choice Failed (the new gap)

- A chooses B, B chooses C, C chooses D, D chooses E; **E is a dead
  forwarder** (bind-then-drop), and E's intended chosen leaf is F (F
  is not started). X1–X4 are non-chosen answerers; X5 is E's
  non-chosen neighbor but E is never reached, so X5 is not contacted
  either.
- The expected choices are B at A, C at B, D at C, and E at D. D's
  computed choice must be E, not X4.
- D's connect to E fails, so D observes `Failed` on E and applies
  `exp(-0.1)` to E's slot; D writes the local A/B/C/D request back
  unanswered.
- C observes D `Forwarded` (1.0, not `Failed`); B observes C
  `Forwarded` (1.0); A observes B `Forwarded` (1.0).
- The response is A/B/C/D with `answer: None`; E and F are not in the
  contributions because D's connect to E failed. X1–X4 are not
  contacted. D's chosen/other ratio is ~`exp(-0.1)`; C/B/A's
  chosen/other ratios are ~1.0.
- The asymmetry is the point: the failure is observed by D, a
  non-final choice, while C/B/A only see forwarded unanswered
  responses; the Failed response stops at D, before E/F. A leaf
  refusal would include the refusing node and stop there (the
  Forwarded base scenario); a dead forwarder stops before the node, so
  the response has D as the last contribution and no E/F.
- This is the five-choice, middle-choice counterpart of 0415's
  unreachable-next-hop test and of 0425's last-choice Failed case. It
  would prove the `Failed` classification at a non-final choice, the
  chosen-slot penalty at D, the upstream `Forwarded` no-ops, the
  contribution sequence stopping at D, and the non-chosen
  non-contact/non-multiplication. It would not prove a longer chain
  with a choice at every node (six or more), the convergence/recovery
  horizon (0407), pad persistence, the client policy
  (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond the
  tested hops.

### Scenario 5 — five-choice middle-choice Forwarded (companion)

- A chooses B, B chooses C, C chooses D, D chooses E; E is a live
  forwarder with no neighbors and a `None` resolver, so E returns
  `NoRoute` with `answer: None`; F/X5 are not started. X1–X4 are
  non-chosen answerers; X5 is not in this setup because E has no
  neighbors/None.
- The expected choices are B at A, C at B, D at C, and E at D. D's
  computed choice must be E, not X4.
- E relays unanswered to D; D observes E `Forwarded` (1.0, effectively
  unchanged on the already normalized/floored pad); D relays to C; C
  observes D `Forwarded` (1.0); C relays to B; B observes C `Forwarded`
  (1.0); B relays to A; A observes B `Forwarded` (1.0).
- The response is A/B/C/D/E with `answer: None` (E's contribution is
  present because E responded); F/X5 are not in the contributions;
  X1–X4 are not contacted. D's chosen/other ratio is ~1.0; C/B/A's
  chosen/other ratios are ~1.0. E's pad has no neighbors and is not a
  routing pad; it is not asserted.
- This proves the `Forwarded` classification at D, a non-final choice,
  with the response stopping at E (the refuser) rather than at a leaf
  F. It complements the middle-choice Failed case and shows that a live
  forwarder's refusal is a `Forwarded` hop, not a `Failed` connect.

## Assertion boundaries

- For the middle-choice Failed case, keep the A/B/C/D
  `Arc<Mutex<Engine>>` clones outside `serve_on` (E is dead, so there is
  no E engine); snapshot the four pre-forward pads; after `send`
  returns, read all four pads; then abort the servers. Do not abort
  before the reads.
- For the middle-choice Forwarded case, keep A/B/C/D/E clones outside
  (E is alive); snapshot all five pre-forward pads; after `send`
  returns, read them; then abort. E's pad has no neighbors and is not a
  routing pad; assert A–D, not E.
- For the base five-choice Answered/Forwarded/Failed scenarios, keep
  A/B/C/D/E clones outside for the Answered/Failed-last-choice cases
  and snapshot A–E; for the last-choice Forwarded, E is alive and its
  pad can be snapshotted too, but E's chosen slot is the Forwarded
  no-op; the key assertions are A–E.
- Each pad is 32 slots; the first two are routing slots and the rest
  are normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at each choosing node, not the non-chosen slot's
  absolute pre-send value (normalization can rescale it). Use
  f32-relative tolerance; the 0416 values are f64 derivations and the
  code stores `f32`.
- The `Answered`/`Failed` ratios are `exp(0.1)`/`exp(-0.1)`; the
  `Forwarded` case is ~1.0 on an already normalized/floored pad. The
  floor (0.01) should not bind in these one-hop-per-node cases;
  floor/recovery belongs to 0407.
- Assert the response answer, the contribution node sequence, and the
  absence of X1–X5 and of unreachable targets. For the Answered case,
  the sequence is A/B/C/D/E/F with answer F. For the last-choice
  Forwarded case, A/B/C/D/E/F with no answer. For the last-choice
  Failed case, A/B/C/D/E with no answer and no F. For the
  middle-choice Failed case, A/B/C/D with no answer and no E/F. For
  the middle-choice Forwarded case, A/B/C/D/E with no answer and no F/
  X5. The non-chosen X1–X5 must not appear.
- The existing 50ms sleep is not a readiness barrier. The proposed test
  can use the existing pattern but should not depend on the sleep as a
  guarantee; note the flakiness risk. The source has no readiness API in
  the inspected path.
- The test would prove the five choices (base), the chosen-slot updates
  at A–E, the non-chosen non-contact/non-multiplication, the
  `Answered`/`Forwarded`/`Failed` classification at the last choice plus
  the upstream `Forwarded` no-ops, and the new middle-choice
  classification: the `Failed` at D while C/B/A see `Forwarded` and the
  response stops at D; the `Forwarded` at D with E present and F absent.
  It would not prove a longer chain with a choice at every node (six or
  more), the convergence/recovery horizon (0407), pad persistence, the
  client policy (0417/0419/0422/0424/0426), or `Forwarded` propagation
  beyond the tested hops. It would not replace 0407's unit tests/
  convergence or 0420/0421/0423/0425's one-/two-/three-/four-choice
  scenarios.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification, the one-/two-/three-/four-
  choice current tests, and the absence of a five-choice or
  middle-choice multi-hop test.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the five-choice topology, the fixed-source/expected-route
  control, the five-engine (or four-engine for the middle-choice
  Failed) snapshot/read-after-response pattern, the base scenarios, the
  middle-choice Failed/Forwarded scenarios, and the assertions. None of
  this is present in the source repository; the source repo is not
  modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the five seeds reproducible; that the
  non-chosen slots are not multiplied by the outcome (normalization may
  rescale them); that the expected choices can be computed from the
  pre-forward pads and the contribution chain values; that the
  middle-choice failure is observed by D while C/B/A see `Forwarded`;
  that the Failed response stops at D (no E/F) while the middle-choice
  Forwarded response includes E but not F; and that the scenarios are
  deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to add a sixth choice or a longer chain; whether
  the `Forwarded` scenario should use `NoRoute` or `TooManyHops` (both
  produce an unanswered request; `NoRoute` is simpler); whether the
  middle-choice Forwarded case should use a live leaf with no
  neighbors/None or a `TooManyHops` at a leaf; and whether the source
  repo should adopt the pattern. No test/engine/server/client/database
  was run.

## Change since 0426

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0427 documents the
five-choice/middle-choice multi-hop/multi-choice pad/route test named by
0426's next investigation as a Proposed, test-only design and does not
supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426. The
source repository is not modified; no test/engine/server/client/
database was run.

## Next investigation

Named next file/symbol: a sixth-choice or longer chain with a
middle-choice classification, using `Engine::route`/`Engine::handle`/
`Engine::observe_hop` and `socket::forward_and_observe`. The second
mechanism is a concrete client-policy implementation if the source team
adopts the proposed 0426 harness, using the test-only
`decide`/`Action`/stub transport and the base `peer_fetch` contrast.
The five-choice/middle-choice design is closed as documentation; the
next mechanism is a longer chain or an adopted client-policy
implementation.
