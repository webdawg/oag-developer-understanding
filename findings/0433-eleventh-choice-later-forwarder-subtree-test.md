# 0433 — Proposed eleventh-choice / later-position forwarder-subtree pruning test

## Claim

0432 documented the tenth-choice chain with pruning at E and F
(non-chosen X5->Z5 and X6->Z6). The next gap is **later-position
pruning**: an eleventh-choice chain A chooses B/X1, B chooses C/X2,
C chooses D/X3, D chooses E/X4, E chooses F/X5, F chooses G/X6,
G chooses H/X7, H chooses I/X8, I chooses J/X9, J chooses K/X10,
and K chooses L/X11, with L the leaf. The new pruning cases are at
**G** (G's chosen H is the live path, while G's non-chosen X7 is a
forwarder to answerer Z7) and at **H** (H's chosen I is the live path,
while H's non-chosen X8 is a forwarder to answerer Z8). The chosen
path A/B/C/D/E/F/G/H/I/J/K/L is active and L answers; X7/Z7 and
X8/Z8 are viable alternatives that must not be contacted. A full
eleventh-choice Answered chain proves the chosen-slot updates at A–K.
The source has no such test; the design is Proposed and the source
repo is not modified.

## Why it matters

0429 covered pruning at C; 0430 at A and B; 0431 at C and D; 0432 at
E and F. The next positions are G and H in an eleventh-choice chain.
Pruning at G/H tests that the route choice remains selective deeper in
the chain, where the pad has more history and the non-chosen
forwarders are farther from the origin. It would prove the chosen path
still reaches L while X7/Z7 and X8/Z8 are absent, and that the pad's
choice is not limited to the early, middle, or later-but-not-deepest
positions.

The full eleventh-choice Answered chain would prove the chosen-slot
updates at A–K and the non-chosen non-contact across eleven choices,
not just ten or fewer. It would not prove a twelfth-choice or longer
chain, convergence/recovery (0407), pad persistence, the client policy
(0417/0419/0422/0424/0426), or `Forwarded` propagation beyond the
tested hops.

## The eleventh-choice path

Topology:

- A (origin) has neighbors B and X1; its pad favors B.
- B has neighbors C and X2; its pad favors C.
- C has neighbors D and X3; its pad favors D.
- D has neighbors E and X4; its pad favors E.
- E has neighbors F and X5; its pad favors F.
- F has neighbors G and X6; its pad favors G.
- G has neighbors H and X7; its pad favors H.
- H has neighbors I and X8; its pad favors I.
- I has neighbors J and X9; its pad favors J.
- J has neighbors K and X10; its pad favors K.
- K has neighbors L and X11; its pad favors L.
- L is the chosen leaf; X1–X11 are non-chosen answerers (or leaves)
  that must not appear in the response when the choices are correct.
  In the pruning case, X7 is a forwarder to Z7 and X8 is a forwarder
  to Z8; Z7 and Z8 answer.

The pads at A–K are independent 32-slot pads; only the first two slots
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
- F's seed is the chain value of F's own contribution (sixth).
- G's seed is the chain value of G's own contribution (seventh).
- H's seed is the chain value of H's own contribution (eighth).
- I's seed is the chain value of I's own contribution (ninth).
- J's seed is the chain value of J's own contribution (tenth).
- K's seed is the chain value of K's own contribution (eleventh) for
  the cases that reach K.

Fixed `RandomSource` values make the seeds reproducible; the test can
also keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B, D at
C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, and L at K.
The test should not assume the first neighbor is chosen; it should
assert the computed choice. In the pruning case, G's computed choice
must be H, not X7, and H's computed choice must be I, not X8. If
`route` says X7 or X8, the pad/fixed source is wrong and the case
would not test the pruning.

### Base eleventh-choice scenarios (0432 pattern extended)

- **Answered:** A chooses B, B chooses C, C chooses D, D chooses E,
  E chooses F, F chooses G, G chooses H, H chooses I, I chooses J,
  J chooses K, K chooses L; L answers `"answer-from-l"`; X1–X11 answer
  but are not chosen. Response A/B/C/D/E/F/G/H/I/J/K/L with
  `answer == "answer-from-l"`. A observes B `Answered`, B observes C
  `Answered`, C observes D `Answered`, D observes E `Answered`, E
  observes F `Answered`, F observes G `Answered`, G observes H
  `Answered`, H observes I `Answered`, I observes J `Answered`, J
  observes K `Answered`, and K observes L `Answered`; A's B slot, B's
  C slot, C's D slot, D's E slot, E's F slot, F's G slot, G's H slot,
  H's I slot, I's J slot, J's K slot, and K's L slot each gain
  `exp(0.1)`. X1–X11 are not contacted. Chosen/other ratios at A–K
  are ~`exp(0.1)`; means ~1.0. X1–X11 slots are not multiplied, though
  normalization may rescale them.
- **Forwarded at the last choice:** A–K choose
  B/C/D/E/F/G/H/I/J/K/L; L has no neighbors and a `None` resolver, so
  L returns `NoRoute` with `answer: None`; X11 answers but is not
  chosen; X1–X10 are non-chosen. L relays unanswered to K; K observes
  L `Forwarded` (1.0, effectively unchanged on the already
  normalized/floored pad); K relays to J; J observes K `Forwarded`
  (1.0); J relays to I; I observes J `Forwarded` (1.0); I relays to
  H; H observes I `Forwarded` (1.0); H relays to G; G observes H
  `Forwarded` (1.0); G relays to F; F observes G `Forwarded` (1.0);
  F relays to E; E observes F `Forwarded` (1.0); E relays to D; D
  observes E `Forwarded` (1.0); D relays to C; C observes D
  `Forwarded` (1.0); C relays to B; B observes C `Forwarded` (1.0);
  B relays to A; A observes B `Forwarded` (1.0). Response
  A/B/C/D/E/F/G/H/I/J/K/L with `answer: None` (L's contribution is
  present because L refused). X1–X11 are not contacted. Chosen/other
  ratios at A–K are ~1.0; the pads are effectively unchanged on the
  already normalized/floored pad. The refusing L is in the response;
  every upstream hop is `Forwarded`.
- **Failed at the last choice:** A–K choose
  B/C/D/E/F/G/H/I/J/K/L; L is a dead address (bind-then-drop);
  X11 answers but is not chosen; X1–X10 are non-chosen. K's connect
  to L fails, so K observes `Failed` on L and applies `exp(-0.1)` to
  L's slot; K writes the local A/B/C/D/E/F/G/H/I/J/K request back
  unanswered. J observes K `Forwarded` (1.0, not `Failed`); I/H/G/
  F/E/D/C/B/A observe `Forwarded` (1.0). Response
  A/B/C/D/E/F/G/H/I/J/K with `answer: None`; L is not in the
  contributions because the connection failed. X1–X11 are not
  contacted. K's chosen/other ratio is ~`exp(-0.1)`;
  J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The last choice
  observes the failed connect; the upstream sees `Forwarded`; the
  Failed response stops at K, unlike the Forwarded scenario where L is
  present.

These base scenarios are the 0432 pattern extended by one choice. They
would prove the eleven choices, the chosen-slot updates at A–K, the
non-chosen non-contact/non-multiplication, and the classification at
the last choice plus the upstream `Forwarded` no-ops. They do not close
the G/H pruning of viable forwarder subtrees.

### Scenario 4 — eleventh-choice G/H non-chosen forwarder subtrees (the new pruning case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L; **L answers `"answer-from-l"`**. G's non-chosen **X7 is
  a forwarder to Z7**, and Z7 answers `"answer-from-z7"`; H's
  non-chosen **X8 is a forwarder to Z8**, and Z8 answers
  `"answer-from-z8"`. X1–X6 and X9–X11 are non-chosen
  answerers/leaves as applicable.
- G's computed choice must be H, not X7. H's computed choice must be
  I, not X8. The chosen path is active:
  A/B/C/D/E/F/G/H/I/J/K/L.
- X7/Z7 and X8/Z8 are viable alternatives: if chosen, the request
  could have gone through X7/Z7 or X8/Z8. They must not appear in the
  contributions and must not be contacted. The response is
  A/B/C/D/E/F/G/H/I/J/K/L with `answer == "answer-from-l"`; X7/Z7 and
  X8/Z8 are absent.
- G's chosen/other ratio is ~`exp(0.1)` after H is `Answered`; H's is
  ~`exp(0.1)` after I is `Answered`; the upstream A/B/C/D/E/F/I/J/K/L
  chosen/other ratios are ~`exp(0.1)` as the chosen path is answered.
  The test proves the route choice prunes viable forwarder subtrees at
  G and H: G chose H over X7, H chose I over X8, the chosen path
  reached L, and X7/Z7/X8/Z8 were never contacted. It would not prove
  a twelfth-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops.

## Assertion boundaries

- For the G/H pruning case, keep the chosen-path engines A–L outside
  `serve_on`; X7/Z7 and X8/Z8 are served but not contacted. If their
  pads are asserted, keep their clones outside too, but the core
  assertion is the absence of X7/Z7 and X8/Z8 from the contributions
  and the presence of the chosen path. Snapshot the chosen-path
  pre-forward pads A–L; after `send` returns, read them; then abort.
  Do not abort before the reads.
- For the base eleventh-choice Answered/Forwarded/Failed scenarios,
  keep A–K clones outside for the Answered/Failed-last-choice cases
  and snapshot A–K; for the last-choice Forwarded, L is alive and its
  pad can be snapshotted too, but L's chosen slot is the `Forwarded`
  no-op; the key assertions are A–K.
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
  absence of X1–X11 and unreachable targets. For the Answered case,
  the sequence is A/B/C/D/E/F/G/H/I/J/K/L with answer L. For the
  last-choice Forwarded case, A/B/C/D/E/F/G/H/I/J/K/L with no answer.
  For the last-choice Failed case, A/B/C/D/E/F/G/H/I/J/K with no answer
  and no L. For the G/H pruning case, A/B/C/D/E/F/G/H/I/J/K/L with
  answer L and no X7/Z7/X8/Z8. The non-chosen X1–X11 and the pruning
  subtrees must not appear.
- The existing 50ms sleep is not a readiness barrier. The proposed test
  can use the existing pattern but should not depend on the sleep as a
  guarantee; note the flakiness risk. The source has no readiness API in
  the inspected path.
- The test would prove the eleven choices (base), the chosen-slot
  updates at A–K, the non-chosen non-contact/non-multiplication, the
  last-choice classification plus the upstream `Forwarded` no-ops, and
  the pruning of viable forwarder subtrees at G and H (X7/Z7 and
  X8/Z8 absent) while the chosen path is present. It would not prove a
  twelfth-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops. It would
  not replace 0407's unit tests/convergence or 0420/0421/0423/0425/
  0427/0428/0429/0430/0431/0432's one-/two-/three-/four-/five-/six-/
  seven-/eight-/nine-/ten-choice scenarios.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification, the one-neighbor current
  tests, and the absence of an eleventh-choice or later-position (G/H)
  non-chosen forwarder-subtree multi-hop test. The one-/two-/three-/
  four-/five-/six-/seven-/eight-/nine-/ten-choice designs are Proposed,
  not current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the eleventh-choice topology, the fixed-source/expected-route
  control, the eleven-engine (or eleven-plus-four-engine for the two
  pruning subtrees) snapshot/read-after-response pattern, the base
  scenarios, the G/H pruning case, and the assertions. None of this is
  present in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the eleven seeds reproducible; that the
  non-chosen slots are not multiplied by the outcome (normalization may
  rescale them); that the expected choices can be computed from the
  pre-forward pads and the contribution chain values; that G chooses H
  over X7 and H chooses I over X8; that the chosen path reaches L;
  that X7/Z7 and X8/Z8 are absent while the chosen path is present;
  and that the scenarios are deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to add a twelfth choice or a longer chain; whether
  the `Forwarded` scenario should use `NoRoute` or `TooManyHops` (both
  produce an unanswered request; `NoRoute` is simpler); whether the
  pruning subtrees should use live answerers Z7/Z8 or dead leaves; and
  whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0432

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0433 documents the
eleventh-choice/later-position non-chosen forwarder-subtree multi-hop/multi-choice
pad/route test named by 0432's next investigation as a Proposed,
test-only design and does not supersede 0413/0416/0418/0420/0421/
0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432. The source
repository is not modified; no test/engine/server/client/database was
run.

## Next investigation

Named next file/symbol: a twelfth-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
or a client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
eleventh-choice/later-position forwarder-subtree design is closed as
documentation; the next mechanism is a longer chain, another pruning
position, or an adopted client-policy implementation.
