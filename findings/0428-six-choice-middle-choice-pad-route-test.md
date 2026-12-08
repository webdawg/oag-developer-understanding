# 0428 — Proposed six-choice / middle-choice multi-hop pad/route test

## Claim

0427 documents a proposed five-choice chain and a proposed
middle-choice classification at D: D's chosen E is a dead forwarder, so
D observes `Failed` on E while C/B/A see `Forwarded`, and the response
stops at D (A/B/C/D, no answer, no E/F). The next gap is a six-choice chain
with a classification at a different position: A chooses B/X1, B
chooses C/X2, C chooses D/X3, D chooses E/X4, E chooses F/X5, and F
chooses G/X6, with G the leaf. The new cases are a **middle-choice
Failed at C** (C's chosen D is a dead forwarder, so C observes `Failed`
and the response stops at C) and a **middle-choice Forwarded at E**
(E is a genuine forwarder whose chosen F is a live refusing leaf, so E
observes `Forwarded` and the response stops at F). A full six-choice
Answered chain would prove the longer chain. The source has no such
test; the design is Proposed and the source repo is not modified.

## Why it matters

0427 places a proposed middle-choice Failed at D, the fourth of five
choices, in a five-choice chain. That design would show the
classification is not tied to the last choice, but it does not test the
same classification at a different position or with a genuine forwarder
whose downstream refuses. A six-choice chain with a Failed at C (the third choice, two
hops before the last) and a Forwarded at E (the fifth choice, with E
choosing a live leaf F) would show:

- The `Failed` classification is not a property of being the fourth of
  five or the last choice. C attempts the forward to D, observes
  `Failed`, penalizes D's slot, and stops the chain; B and A see only
  `Forwarded`. The response has C as the last contribution and no
  D/E/F/G.
- The `Forwarded` classification can occur at a genuine forwarder whose
  chosen neighbor is a live leaf that refuses. E chooses F; F returns
  `NoRoute`; E observes `Forwarded` (1.0), not `Failed`; D/C/B/A see
  `Forwarded`. The response includes F (the refuser) but not G (the
  leaf behind F). This distinguishes a live forwarder's downstream
  refusal from a dead forwarder's failed connect: the first stops at
  the refuser with the refuser in the contributions; the second stops
  before the dead node with no E/F/G.
- The full six-choice Answered chain would prove the chosen-slot
  updates at A–F and the non-chosen non-contact across six choices,
  not just four or five. It would show the mechanism does not depend on the chain
  length being five or fewer.

The multi-choice designs (0420/0421/0423/0425) place the
failed-forward observation at the last choice, and the proposed 0427
design places it at D. A six-choice test would add a classification at
C and a genuine-forwarder Forwarded at E, and would prove the longer
chain. It would not prove a
seventh-choice or longer chain, convergence/recovery (0407), pad
persistence, the client policy (0417/0419/0422/0424/0426), or
`Forwarded` propagation beyond the tested hops.

## The six-choice path

Topology:

- A (origin) has neighbors B and X1; its pad favors B.
- B has neighbors C and X2; its pad favors C.
- C has neighbors D and X3; its pad favors D.
- D has neighbors E and X4; its pad favors E.
- E has neighbors F and X5; its pad favors F.
- F has neighbors G and X6; its pad favors G.
- G is the chosen leaf; X1–X6 are non-chosen answerers (or leaves)
  that must not appear in the response when the choices are correct.

The pads at A–F are independent 32-slot pads; only the first two slots
are routing slots at each node. The test keeps the relevant
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts the servers. The observations happen before the
responses are relayed, so all relevant pads are visible after the final
response in the normal path.

The expected choices are computed with `route` from the pre-forward pads
and the relevant contribution chain values:

- A's seed is the chain value of A's own contribution (first in the
  response).
- B's seed is the chain value of B's own contribution (second).
- C's seed is the chain value of C's own contribution (third).
- D's seed is the chain value of D's own contribution (fourth).
- E's seed is the chain value of E's own contribution (fifth).
- F's seed is the chain value of F's own contribution (sixth) for the
  cases that reach F.

Fixed `RandomSource` values make the seeds reproducible; the test can
also keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B, D at
C, E at D, F at E, and G at F. The test should not assume the first
neighbor is chosen; it should assert the computed choice. In the
middle-choice Failed at C, C's computed choice must be D, not X3. In
the middle-choice Forwarded at E, E's computed choice must be F, not
X5. If `route` says X3 or X5, the pad/fixed source is wrong and the
case would not test the chosen-path classification.

### Base six-choice scenarios (0427 pattern extended)

- **Answered:** A chooses B, B chooses C, C chooses D, D chooses E, E
  chooses F, F chooses G; G answers `"answer-from-g"`; X1–X6 answer
  but are not chosen. Response A/B/C/D/E/F/G with `answer ==
  "answer-from-g"`. A observes B `Answered`, B observes C `Answered`,
  C observes D `Answered`, D observes E `Answered`, E observes F
  `Answered`, and F observes G `Answered`; A's B slot, B's C slot, C's
  D slot, D's E slot, E's F slot, and F's G slot each gain
  `exp(0.1)`. X1–X6 are not contacted. Chosen/other ratios at A–F are
  ~`exp(0.1)`; means ~1.0. X1–X6 slots are not multiplied, though
  normalization may rescale them.
- **Forwarded at the last choice:** A–F choose B/C/D/E/F/G; G has no
  neighbors and a `None` resolver, so G returns `NoRoute` with
  `answer: None`; X6 answers but is not chosen; X1–X5 are non-chosen.
  G relays unanswered to F; F observes G `Forwarded` (1.0, effectively
  unchanged on the already normalized/floored pad); F relays to E; E
  observes F `Forwarded` (1.0); E relays to D; D observes E
  `Forwarded` (1.0); D relays to C; C observes D `Forwarded` (1.0);
  C relays to B; B observes C `Forwarded` (1.0); B relays to A; A
  observes B `Forwarded` (1.0). Response A/B/C/D/E/F/G with
  `answer: None` (G's contribution is present because G refused).
  X1–X6 are not contacted. Chosen/other ratios at A–F are ~1.0; the
  pads are effectively unchanged on the already normalized/floored
  pad. The refusing G is in the response; every upstream hop is
  `Forwarded`.
- **Failed at the last choice:** A–F choose B/C/D/E/F/G; G is a dead
  address (bind-then-drop); X6 answers but is not chosen; X1–X5 are
  non-chosen. F's connect to G fails, so F observes `Failed` on G and
  applies `exp(-0.1)` to G's slot; F writes the local
  A/B/C/D/E/F request back unanswered. E observes F `Forwarded`
  (1.0, not `Failed`); D/C/B/A observe `Forwarded` (1.0). Response
  A/B/C/D/E/F with `answer: None`; G is not in the contributions
  because the connection failed. X1–X6 are not contacted. F's
  chosen/other ratio is ~`exp(-0.1)`; E/D/C/B/A's chosen/other ratios
  are ~1.0. The last choice observes the failed connect; the upstream
  sees `Forwarded`; the Failed response stops at F, unlike the
  Forwarded scenario where G is present.

These base scenarios are the 0427 pattern extended by one choice. They
would prove the six choices, the chosen-slot updates at A–F, the
non-chosen non-contact/non-multiplication, and the classification at
the last choice plus the upstream `Forwarded` no-ops. They do not close
the middle-choice classification at C or the genuine-forwarder
Forwarded at E.

### Scenario 4 — six-choice middle-choice Failed at C (the key new gap)

- A chooses B, B chooses C, C chooses D; **D is a dead forwarder**
  (bind-then-drop), and D's intended E is not started. E/F/G are not
  reached. X1–X2 are non-chosen answerers; X3 is C's non-chosen
  neighbor and is not contacted; X4–X6 are not contacted because
  D/E/F/G are not reached.
- The expected choices are B at A, C at B, and D at C. C's computed
  choice must be D, not X3.
- C's connect to D fails, so C observes `Failed` on D and applies
  `exp(-0.1)` to D's slot; C writes the local A/B/C request back
  unanswered.
- B observes C `Forwarded` (1.0, not `Failed`); A observes B
  `Forwarded` (1.0).
- The response is A/B/C with `answer: None`; D/E/F/G are not in the
  contributions because C's connect to D failed. X1–X2 are not
  contacted. C's chosen/other ratio is ~`exp(-0.1)`; B/A's
  chosen/other ratios are ~1.0.
- The asymmetry is the point: the failure is observed by C, the third
  choice, two hops before the last choice, while B/A only see forwarded
  unanswered responses; the Failed response stops at C, before D. This
  is the six-choice counterpart of 0427's middle-choice Failed at D and
  of 0415's unreachable-next-hop test. It would prove the `Failed`
  classification at a non-final choice that is not D, the chosen-slot
  penalty at C, the upstream `Forwarded` no-ops, the contribution
  sequence stopping at C, and the non-chosen non-contact/non-multiplication.
  It would not prove a seventh-choice or longer chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
  the tested hops.

### Scenario 5 — six-choice middle-choice Forwarded at E (genuine forwarder)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F;
  **F is a live leaf with no neighbors and a `None` resolver**, so F
  returns `NoRoute` with `answer: None`; G/X6 are not started. F is
  the refuser and is in the contributions; X1–X5 are non-chosen
  answerers and are not contacted.
- The expected choices are B at A, C at B, D at C, E at D, F at E. E's
  computed choice must be F, not X5.
- F relays unanswered to E; E observes F `Forwarded` (1.0, effectively
  unchanged on the already normalized/floored pad); E relays to D; D
  observes E `Forwarded` (1.0); D relays to C; C observes D
  `Forwarded` (1.0); C relays to B; B observes C `Forwarded` (1.0);
  B relays to A; A observes B `Forwarded` (1.0).
- The response is A/B/C/D/E/F with `answer: None` (F's contribution is
  present because F responded); G/X6 are not in the contributions;
  X1–X5 are not contacted. E's chosen/other ratio is ~1.0; D/C/B/A's
  chosen/other ratios are ~1.0. G's pad has no neighbors and is not a
  routing pad; it is not asserted.
- This would prove the `Forwarded` classification at E, a genuine
  forwarder whose chosen leaf F refuses, with the response stopping at
  F (the refuser) rather than at the leaf G. It complements the
  middle-choice Failed at C and shows that a live forwarder's
  downstream refusal is a `Forwarded` hop, not a `Failed` connect. It
  would not prove a seventh-choice or longer chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
  the tested hops.

## Assertion boundaries

- For the middle-choice Failed at C, keep the A/B/C
  `Arc<Mutex<Engine>>` clones outside `serve_on` (D is dead, so there
  is no D engine); snapshot the three pre-forward pads; after `send`
  returns, read all three; then abort the servers. Do not abort before
  the reads.
- For the middle-choice Forwarded at E, keep the A–E `Arc<Mutex<Engine>>`
  clones outside `serve_on` (F is a live leaf, so its engine must
  remain alive to answer/refuse, but F's pad has no neighbors and is
  not a routing pad; it is not asserted). Snapshot the five
  pre-forward pads A–E; after `send` returns, read them; then abort.
- For the base six-choice Answered/Forwarded/Failed scenarios, keep
  A–F clones outside for the Answered/Failed-last-choice cases and
  snapshot A–F; for the last-choice Forwarded, G is alive and its pad
  can be snapshotted too, but G's chosen slot is the `Forwarded` no-op;
  the key assertions are A–F.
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
  absence of X1–X6 and unreachable targets. For the Answered case, the
  sequence is A/B/C/D/E/F/G with answer G. For the last-choice
  Forwarded case, A/B/C/D/E/F/G with no answer. For the last-choice
  Failed case, A/B/C/D/E/F with no answer and no G. For the
  middle-choice Failed at C, A/B/C with no answer and no D/E/F/G. For
  the middle-choice Forwarded at E, A/B/C/D/E/F with no answer and no
  G/X6. The non-chosen X1–X6 must not appear.
- The existing 50ms sleep is not a readiness barrier. The proposed test
  can use the existing pattern but should not depend on the sleep as a
  guarantee; note the flakiness risk. The source has no readiness API in
  the inspected path.
- The test would prove the six choices (base), the chosen-slot updates
  at A–F, the non-chosen non-contact/non-multiplication, the
  last-choice classification plus the upstream `Forwarded` no-ops, and
  the new middle-choice classifications: the `Failed` at C while B/A
  see `Forwarded` and the response stops at C (no D/E/F/G), and the
  `Forwarded` at E with F present and G absent. It would not prove a
  seventh-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops. It would
  not replace 0407's unit tests/convergence or 0420/0421/0423/0425/
  0427's one-/two-/three-/four-/five-choice scenarios.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification, the one-/two-/three-/
  four-/five-choice current tests, and the absence of a six-choice or
  middle-choice-at-C/E multi-hop test.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the six-choice topology, the fixed-source/expected-route
  control, the six-engine (or three-engine for the middle-choice
  Failed at C, or five-engine for the middle-choice Forwarded at E)
  snapshot/read-after-response pattern, the base scenarios, the
  middle-choice Failed at C and Forwarded at E, and the assertions.
  None of this is present in the source repository; the source repo is
  not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the six seeds reproducible; that the
  non-chosen slots are not multiplied by the outcome (normalization may
  rescale them); that the expected choices can be computed from the
  pre-forward pads and the contribution chain values; that the
  middle-choice failure is observed by C while B/A see `Forwarded`; that
  the Failed response stops at C (no D/E/F/G) while the
  middle-choice Forwarded at E includes F but not G; and that the
  scenarios are deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to add a seventh choice or a longer chain; whether
  the `Forwarded` scenario should use `NoRoute` or `TooManyHops` (both
  produce an unanswered request; `NoRoute` is simpler); whether the
  middle-choice Forwarded at E should use a live leaf with no
  neighbors/None or a `TooManyHops` at a leaf; and whether the source
  repo should adopt the pattern. No test/engine/server/client/database
  was run.

## Change since 0427

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0428 documents the
six-choice/middle-choice multi-hop/multi-choice pad/route test named by
0427's next investigation as a Proposed, test-only design and does not
supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427. The
source repository is not modified; no test/engine/server/client/
database was run.

## Next investigation

Named next file/symbol: a seventh-choice or longer chain with a
middle-choice classification, using `Engine::route`/`Engine::handle`/
`Engine::observe_hop` and `socket::forward_and_observe`. The second
mechanism is a concrete client-policy implementation if the source team
adopts the proposed 0426 harness, using the test-only
`decide`/`Action`/stub transport and the base `peer_fetch` contrast.
The six-choice/middle-choice design is closed as documentation; the
next mechanism is a longer chain or an adopted client-policy
implementation.
