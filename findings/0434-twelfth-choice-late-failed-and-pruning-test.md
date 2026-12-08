# 0434 — Proposed twelfth-choice / late middle-choice classification and pruning test

## Claim

0433 documented the eleventh-choice chain with pruning at G and H
(non-chosen X7->Z7 and X8->Z8). The next gap is a **late
middle-choice classification plus pruning**: a twelfth-choice chain A
chooses B/X1, B chooses C/X2, C chooses D/X3, D chooses E/X4, E
chooses F/X5, F chooses G/X6, G chooses H/X7, H chooses I/X8, I
chooses J/X9, J chooses K/X10, K chooses L/X11, and L chooses
M/X12, with M the leaf. The new cases are a **middle-choice
`Failed` at I** (I's chosen J is a dead forwarder, so I observes
`Failed` and the response stops at I: A/B/C/D/E/F/G/H/I, no answer,
no J/M) and **pruning at I and J** (I's chosen J is the live path,
while I's non-chosen X9 is a forwarder to answerer Z9; J's chosen K is
the live path, while J's non-chosen X10 is a forwarder to answerer
Z10). The chosen path A/B/C/D/E/F/G/H/I/J/K/L/M is active and M
answers. A full twelfth-choice Answered chain proves the chosen-slot
updates at A–L. The source has no such test; the design is Proposed
and the source repo is not modified.

## Why it matters

0427/0428/0429 covered middle-choice `Failed` at D, C, and B; 0429–0433
covered pruning at C, A/B, C/D, E/F, and G/H. The next positions are
I (the ninth choice) for the `Failed` classification and I/J for
pruning. A `Failed` at I would prove the classification remains correct
deeper in the chain, with the response stopping at I before J; pruning
at I/J would prove the route choice still prunes viable forwarder
subtrees at late positions, with the chosen path reaching M.

The full twelfth-choice Answered chain would prove the chosen-slot
updates at A–L and the non-chosen non-contact across twelve choices,
not just eleven or fewer. It would not prove a thirteenth-choice or
longer chain, convergence/recovery (0407), pad persistence, the client
policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
the tested hops.

## The twelfth-choice path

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
- L has neighbors M and X12; its pad favors M.
- M is the chosen leaf; X1–X12 are non-chosen answerers (or leaves)
  that must not appear in the response when the choices are correct.
  In the pruning case, X9 is a forwarder to Z9 and X10 is a forwarder
  to Z10; Z9 and Z10 answer.

The pads at A–L are independent 32-slot pads; only the first two slots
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
- K's seed is the chain value of K's own contribution (eleventh).
- L's seed is the chain value of L's own contribution (twelfth) for
  the cases that reach L.

Fixed `RandomSource` values make the seeds reproducible; the test can
also keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B, D at
C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K,
and M at L. The test should not assume the first neighbor is chosen;
it should assert the computed choice. In the middle-choice Failed at
I, I's computed choice must be J, not X9. In the pruning case, I's
computed choice must be J, not X9, and J's computed choice must be K,
not X10. If `route` says X9 or X10, the pad/fixed source is wrong and
the case would not test the classification or the pruning.

### Base twelfth-choice scenarios (0433 pattern extended)

The base cases are the 0433 pattern extended by L->M: the Answered
chain A->...->M with M answering and X1–X12 not chosen; the
last-choice Forwarded chain with M having no neighbors/`None` resolver
and returning `NoRoute`, so M is in the response and every upstream
hop is `Forwarded`; and the last-choice Failed chain with M dead, so
L observes `Failed` on M, penalizes M's slot, writes the local
A/B/C/D/E/F/G/H/I/J/K/L request back, and the response stops at L
with no M. The base chosen/other ratios are ~exp(0.1) for Answered,
~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with
the upstream ~1.0. The base assertions are the response answer, the
contribution sequence, and the absence of X1–X12 and unreachable
targets. These base scenarios would prove the twelve choices, the
chosen-slot updates at A–L, and the last-choice classification plus
the upstream `Forwarded` no-ops; they do not close the late
middle-choice `Failed` at I or the I/J pruning.

### Scenario 4 — twelfth-choice middle-choice Failed at I (the new late case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I; **J is a dead forwarder**
  (bind-then-drop), and J's intended K is not started. K/L/M are not
  reached. X1–X8 are non-chosen answerers; X9 is I's non-chosen
  neighbor and is not contacted; X10–X12 are not contacted because
  J/K/L/M are not reached.
- The expected choices are ... H chooses I, and I chooses J. I's
  computed choice must be J, not X9.
- I's connect to J fails, so I observes `Failed` on J and applies
  `exp(-0.1)` to J's slot; I writes the local A/B/C/D/E/F/G/H/I
  request back unanswered.
- H observes I `Forwarded` (1.0, not `Failed`); G/F/E/D/C/B/A observe
  `Forwarded` (1.0).
- The response is A/B/C/D/E/F/G/H/I with `answer: None`; J/K/L/M are
  not in the contributions because I's connect to J failed. X1–X8 are
  not contacted. I's chosen/other ratio is ~`exp(-0.1)`;
  H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0.
- The asymmetry is the point: the failure is observed by I, the ninth
  choice, while H/G/F/E/D/C/B/A only see `Forwarded`; the Failed
  response stops at I, before J. This is the twelfth-choice
  counterpart of 0429's middle-choice Failed at B and 0428's Failed
  at C, and of 0415's unreachable-next-hop test. It would prove the
  `Failed` classification at a late non-final choice, the chosen-slot
  penalty at I, the upstream `Forwarded` no-ops, the contribution
  sequence stopping at I, and the non-chosen
  non-contact/non-multiplication. It would not prove a thirteenth-choice
  or longer chain, the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or
  `Forwarded` propagation beyond the tested hops.

### Scenario 5 — twelfth-choice I/J non-chosen forwarder subtrees (the new pruning case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F,
  F chooses G, G chooses H, H chooses I, I chooses J, J chooses K,
  K chooses L, L chooses M; **M answers `"answer-from-m"`**. I's
  non-chosen **X9 is a forwarder to Z9**, and Z9 answers
  `"answer-from-z9"`; J's non-chosen **X10 is a forwarder to Z10**,
  and Z10 answers `"answer-from-z10"`. X1–X8 and X11–X12 are
  non-chosen answerers/leaves as applicable.
- I's computed choice must be J, not X9. J's computed choice must be
  K, not X10. The chosen path is active:
  A/B/C/D/E/F/G/H/I/J/K/L/M.
- X9/Z9 and X10/Z10 are viable alternatives: if chosen, the request
  could have gone through X9/Z9 or X10/Z10. They must not appear in
  the contributions and must not be contacted. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M with `answer == "answer-from-m"`;
  X9/Z9 and X10/Z10 are absent.
- I's chosen/other ratio is ~`exp(0.1)` after J is `Answered`; J's is
  ~`exp(0.1)` after K is `Answered`; the upstream A/B/C/D/E/F/G/H/
  K/L/M chosen/other ratios are ~`exp(0.1)` as the chosen path is
  answered. The test proves the route choice prunes viable forwarder
  subtrees at I and J: I chose J over X9, J chose K over X10, the
  chosen path reached M, and X9/Z9/X10/Z10 were never contacted. It
  would not prove a thirteenth-choice or longer chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation
  beyond the tested hops.

## Assertion boundaries

- For the middle-choice Failed at I, keep the A–I
  `Arc<Mutex<Engine>>` clones outside `serve_on` (J is dead, so there
  is no J engine); snapshot the nine pre-forward pads A–I; after
  `send` returns, read all nine; then abort. Do not abort before the
  reads.
- For the I/J pruning case, keep the chosen-path engines A–M outside
  `serve_on`; X9/Z9 and X10/Z10 are served but not contacted. If their
  pads are asserted, keep their clones outside too, but the core
  assertion is the absence of X9/Z9 and X10/Z10 from the contributions
  and the presence of the chosen path. Snapshot the chosen-path
  pre-forward pads A–M; after `send` returns, read them; then abort.
  Do not abort before the reads.
- For the base twelfth-choice Answered/Forwarded/Failed scenarios,
  keep A–L clones outside for the Answered/Failed-last-choice cases
  and snapshot A–L; for the last-choice Forwarded, M is alive and its
  pad can be snapshotted too, but M's chosen slot is the `Forwarded`
  no-op; the key assertions are A–L.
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
  absence of X1–X12 and unreachable targets. For the Answered case,
  the sequence is A/B/C/D/E/F/G/H/I/J/K/L/M with answer M. For the
  last-choice Forwarded case, A/B/C/D/E/F/G/H/I/J/K/L/M with no
  answer. For the last-choice Failed case, A/B/C/D/E/F/G/H/I/J/K/L
  with no answer and no M. For the middle-choice Failed at I,
  A/B/C/D/E/F/G/H/I with no answer and no J/K/L/M. For the I/J
  pruning case, A/B/C/D/E/F/G/H/I/J/K/L/M with answer M and no
  X9/Z9/X10/Z10. The non-chosen X1–X12 and the pruning subtrees must
  not appear.
- The existing 50ms sleep is not a readiness barrier. The proposed test
  can use the existing pattern but should not depend on the sleep as a
  guarantee; note the flakiness risk. The source has no readiness API in
  the inspected path.
- The test would prove the twelve choices (base), the chosen-slot
  updates at A–L, the non-chosen non-contact/non-multiplication, the
  last-choice classification plus the upstream `Forwarded` no-ops, the
  late middle-choice `Failed` at I with the response stopping at I
  (before J), and the I/J pruning of viable forwarder subtrees (X9/Z9
  and X10/Z10 absent) while the chosen path is present. It would not
  prove a thirteenth-choice or longer chain, the convergence/recovery
  horizon (0407), pad persistence, the client policy (0417/0419/
  0422/0424/0426), or `Forwarded` propagation beyond the tested
  hops. It would not replace 0407's unit tests/convergence or 0420/
  0421/0423/0425/0427/0428/0429/0430/0431/0432/0433's one-/two-/
  three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-choice
  scenarios.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification, the one-neighbor current
  tests, and the absence of a twelfth-choice, late middle-choice (I)
  `Failed`, or I/J non-chosen forwarder-subtree multi-hop test. The
  one-/two-/three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-choice
  designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the twelfth-choice topology, the fixed-source/expected-route
  control, the twelfth-engine (or nine-engine for the middle-choice
  Failed at I, or twelve-plus-four-engine for the I/J pruning)
  snapshot/read-after-response pattern, the base scenarios, the
  middle-choice Failed at I, the I/J pruning case, and the assertions.
  None of this is present in the source repository; the source repo is
  not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the twelve seeds reproducible; that the
  non-chosen slots are not multiplied by the outcome (normalization may
  rescale them); that the expected choices can be computed from the
  pre-forward pads and the contribution chain values; that I chooses J
  over X9 and J chooses K over X10; that the middle-choice failure is
  observed by I while H sees `Forwarded`; that the Failed response
  stops at I (before J) while the I/J pruning response includes the
  chosen path through M and excludes X9/Z9/X10/Z10; and that the
  scenarios are deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to add a thirteenth choice or a longer chain;
  whether the `Forwarded` scenario should use `NoRoute` or
  `TooManyHops` (both produce an unanswered request; `NoRoute` is
  simpler); whether the pruning subtrees should use live answerers
  Z9/Z10 or dead leaves; and whether the source repo should adopt the
  pattern. No test/engine/server/client/database was run.

## Change since 0433

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0434 documents the
twelfth-choice/late middle-choice `Failed` at I and I/J pruning multi-hop/multi-choice
pad/route test named by 0433's next investigation as a Proposed,
test-only design and does not supersede 0413/0416/0418/0420/0421/
0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433. The
source repository is not modified; no test/engine/server/client/
database was run.

## Next investigation

Named next file/symbol: a thirteenth-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, or a client-policy implementation if the source team adopts
the proposed 0426 harness, using `Engine::route`/`Engine::handle`/
`Engine::observe_hop` and `socket::forward_and_observe` for the chain
cases and the test-only `decide`/`Action`/stub transport for the
policy case. The twelfth-choice/late middle-choice and I/J pruning
design is closed as documentation; the next mechanism is a longer
chain, another pruning position, or an adopted client-policy
implementation.
