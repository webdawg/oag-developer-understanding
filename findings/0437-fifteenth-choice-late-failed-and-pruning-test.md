# 0437 — Proposed fifteenth-choice / late middle-choice Failed and pruning test

## Claim

0436 documented the fourteenth-choice chain with a middle-choice
`Failed` at M and M/N pruning (non-chosen X13->Z13 and X14->Z14).
The next gap is a **late middle-choice classification plus pruning**:
a fifteenth-choice chain A chooses B/X1, B chooses C/X2, C chooses
D/X3, D chooses E/X4, E chooses F/X5, F chooses G/X6, G chooses
H/X7, H chooses I/X8, I chooses J/X9, J chooses K/X10, K chooses
L/X11, L chooses M/X12, M chooses N/X13, N chooses O/X14, and O
chooses P/X15, with P the leaf. The new cases are a **middle-choice
`Failed` at N** (N's chosen O is a dead forwarder, so N observes
`Failed` and the response stops at N: A/B/C/D/E/F/G/H/I/J/K/L/M/N,
no answer, no O/P) and **pruning at N and O** (N's chosen O is the
live path, while N's non-chosen X14 is a forwarder to answerer Z14;
O's chosen P is the live path, while O's non-chosen X15 is a forwarder
to answerer Z15). The chosen path
A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P is active and P answers. A full
fifteenth-choice Answered chain proves the chosen-slot updates at
A–O. The source has no such test; the design is Proposed and the
source repo is not modified.

## Why it matters

0436 covered a middle-choice `Failed` at M and M/N pruning. The next
positions are N (the twelfth choice) for the `Failed` classification
and N/O for pruning. A `Failed` at N would prove the classification
remains correct deeper in the chain, with the response stopping at N
before O; pruning at N/O would prove the route choice still prunes
viable forwarder subtrees at late positions, with the chosen path
reaching P.

The full fifteenth-choice Answered chain would prove the chosen-slot
updates at A–O and the non-chosen non-contact across fifteen choices,
not just fourteen or fewer. It would not prove a sixteenth-choice or
longer chain, convergence/recovery (0407), pad persistence, the client
policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
the tested hops.

## The fifteenth-choice path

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
- M has neighbors N and X13; its pad favors N.
- N has neighbors O and X14; its pad favors O.
- O has neighbors P and X15; its pad favors P.
- P is the chosen leaf; X1–X15 are non-chosen answerers (or leaves)
  that must not appear in the response when the choices are correct.
  In the pruning case, X14 is a forwarder to Z14 and X15 is a
  forwarder to Z15; Z14 and Z15 answer.

The pads at A–O are independent 32-slot pads; only the first two slots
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
- L's seed is the chain value of L's own contribution (twelfth).
- M's seed is the chain value of M's own contribution (thirteenth).
- N's seed is the chain value of N's own contribution (fourteenth).
- O's seed is the chain value of O's own contribution (fifteenth)
  for the cases that reach O.

Fixed `RandomSource` values make the seeds reproducible; the test can
also keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B, D at
C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K,
M at L, N at M, O at N, and P at O. The test should not assume the
first neighbor is chosen; it should assert the computed choice. In the
middle-choice Failed at N, N's computed choice must be O, not X14. In
the pruning case, N's computed choice must be O, not X14, and O's
computed choice must be P, not X15. If `route` says X14 or X15, the
pad/fixed source is wrong and the case would not test the classification
or the pruning.

### Base fifteenth-choice scenarios (0436 pattern extended)

The base cases are the 0436 pattern extended by O->P: the Answered
chain A->...->P with P answering and X1–X15 not chosen; the
last-choice Forwarded chain with P having no neighbors/`None` resolver
and returning `NoRoute`, so P is in the response and every upstream
hop is `Forwarded`; and the last-choice Failed chain with P dead, so
O observes `Failed` on P, penalizes P's slot, writes the local
A/B/C/D/E/F/G/H/I/J/K/L/M/N/O request back, and the response stops at
O with no P. The base chosen/other ratios are ~exp(0.1) for Answered,
~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with
the upstream ~1.0. The base assertions are the response answer, the
contribution sequence, and the absence of X1–X15 and unreachable
targets. These base scenarios would prove the fifteen choices, the
chosen-slot updates at A–O, and the last-choice classification plus
the upstream `Forwarded` no-ops; they do not close the late
middle-choice `Failed` at N or the N/O pruning.

### Scenario 4 — fifteenth-choice middle-choice Failed at N (the new late case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N; **O is a dead forwarder**
  (bind-then-drop), and O's intended P is not started. P is not
  reached. X1–X13 are non-chosen answerers; X14 is N's non-chosen
  neighbor and is not contacted; X15 is not contacted because O/P
  are not reached.
- The expected choices are ... M chooses N, and N chooses O. N's
  computed choice must be O, not X14.
- N's connect to O fails, so N observes `Failed` on O and applies
  `exp(-0.1)` to O's slot; N writes the local
  A/B/C/D/E/F/G/H/I/J/K/L/M/N request back unanswered.
- M observes N `Forwarded` (1.0, not `Failed`); L/K/J/I/H/G/F/E/D/C/B/A
  observe `Forwarded` (1.0).
- The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N with `answer: None`;
  O/P are not in the contributions because N's connect to O failed.
  X1–X13 are not contacted. N's chosen/other ratio is ~`exp(-0.1)`;
  M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0.
- The asymmetry is the point: the failure is observed by N, the twelfth
  choice, while M/L/K/J/I/H/G/F/E/D/C/B/A only see `Forwarded`; the
  Failed response stops at N, before O. This is the fifteenth-choice
  counterpart of 0436's late middle-choice Failed at M, 0435's Failed
  at K, 0434's Failed at I, 0429's Failed at B, 0428's Failed at C,
  and 0415's unreachable-next-hop test. It would prove the `Failed`
  classification at a late non-final choice, the chosen-slot penalty
  at N, the upstream `Forwarded` no-ops, the contribution sequence
  stopping at N, and the non-chosen non-contact/non-multiplication. It
  would not prove a sixteenth-choice or longer chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation
  beyond the tested hops.

### Scenario 5 — fifteenth-choice N/O non-chosen forwarder subtrees (the new pruning case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F,
  F chooses G, G chooses H, H chooses I, I chooses J, J chooses K,
  K chooses L, L chooses M, M chooses N, N chooses O, O chooses P;
  **P answers `"answer-from-p"`**. N's non-chosen **X14 is a
  forwarder to Z14**, and Z14 answers `"answer-from-z14"`; O's
  non-chosen **X15 is a forwarder to Z15**, and Z15 answers
  `"answer-from-z15"`. X1–X13 are non-chosen answerers/leaves as
  applicable.
- N's computed choice must be O, not X14. O's computed choice must be
  P, not X15. The chosen path is active:
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P.
- X14/Z14 and X15/Z15 are viable alternatives: if chosen, the request
  could have gone through X14/Z14 or X15/Z15. They must not appear in
  the contributions and must not be contacted. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P with
  `answer == "answer-from-p"`; X14/Z14 and X15/Z15 are absent.
- N's chosen/other ratio is ~`exp(0.1)` after O is `Answered`; O's is
  ~`exp(0.1)` after P is `Answered`; the upstream A/B/C/D/E/F/G/H/I/J/K/L/M/
  P chosen/other ratios are ~`exp(0.1)` as the chosen path is answered.
  The test proves the route choice prunes viable forwarder subtrees at
  N and O: N chose O over X14, O chose P over X15, the chosen path
  reached P, and X14/Z14/X15/Z15 were never contacted. It would not
  prove a sixteenth-choice or longer chain, the convergence/recovery
  horizon (0407), pad persistence, the client policy (0417/0419/
  0422/0424/0426), or `Forwarded` propagation beyond the tested hops.

## Assertion boundaries

- For the middle-choice Failed at N, keep the A–N
  `Arc<Mutex<Engine>>` clones outside `serve_on` (O is dead, so there
  is no O engine); snapshot the fourteen pre-forward pads A–N; after
  `send` returns, read all fourteen; then abort. Do not abort before
  the reads.
- For the N/O pruning case, keep the chosen-path engines A–P outside
  `serve_on`; X14/Z14 and X15/Z15 are served but not contacted. If
  their pads are asserted, keep their clones outside too, but the core
  assertion is the absence of X14/Z14 and X15/Z15 from the contributions
  and the presence of the chosen path. Snapshot the chosen-path
  pre-forward pads A–P; after `send` returns, read them; then abort.
  Do not abort before the reads.
- For the base fifteenth-choice Answered/Forwarded/Failed scenarios,
  keep A–O clones outside for the Answered/Failed-last-choice cases
  and snapshot A–O; for the last-choice Forwarded, P is alive and its
  pad can be snapshotted too, but P's chosen slot is the `Forwarded`
  no-op; the key assertions are A–O.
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
  absence of X1–X15 and unreachable targets. For the Answered case,
  the sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P with answer P. For the
  last-choice Forwarded case, A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P with no
  answer. For the last-choice Failed case, A/B/C/D/E/F/G/H/I/J/K/L/M/N/O
  with no answer and no P. For the middle-choice Failed at N,
  A/B/C/D/E/F/G/H/I/J/K/L/M/N with no answer and no O/P. For the N/O
  pruning case, A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P with answer P and no
  X14/Z14/X15/Z15. The non-chosen X1–X15 and the pruning subtrees must
  not appear.
- The existing 50ms sleep is not a readiness barrier. The proposed test
  can use the existing pattern but should not depend on the sleep as a
  guarantee; note the flakiness risk. The source has no readiness API in
  the inspected path.
- The test would prove the fifteenth choices (base), the chosen-slot
  updates at A–O, the non-chosen non-contact/non-multiplication, the
  last-choice classification plus the upstream `Forwarded` no-ops, the
  late middle-choice `Failed` at N with the response stopping at N
  (before O), and the N/O pruning of viable forwarder subtrees (X14/Z14
  and X15/Z15 absent) while the chosen path is present. It would not
  prove a sixteenth-choice or longer chain, the convergence/recovery
  horizon (0407), pad persistence, the client policy (0417/0419/
  0422/0424/0426), or `Forwarded` propagation beyond the tested
  hops. It would not replace 0407's unit tests/convergence or 0420/
  0421/0423/0425/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436's one-/two-/
  three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-/twelve-/
  thirteen-/fourteen-choice scenarios.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification, the one-neighbor current
  tests, and the absence of a fifteenth-choice, late middle-choice (N)
  `Failed`, or N/O non-chosen forwarder-subtree multi-hop test. The
  one-/two-/three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-/
  twelve-/thirteen-/fourteen-choice designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the fifteenth-choice topology, the
  fixed-source/expected-route control, the fifteenth-engine (or
  twelve-engine for the middle-choice Failed at N, or
  fifteenth-plus-four-engine for the N/O pruning)
  snapshot/read-after-response pattern, the base scenarios, the
  middle-choice Failed at N, the N/O pruning case, and the assertions.
  None of this is present in the source repository; the source repo is
  not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the fifteen seeds reproducible; that the
  non-chosen slots are not multiplied by the outcome (normalization may
  rescale them); that the expected choices can be computed from the
  pre-forward pads and the contribution chain values; that N chooses O
  over X14 and O chooses P over X15; that the middle-choice failure is
  observed by N while M sees `Forwarded`; that the Failed response
  stops at N (before O) while the N/O pruning response includes the
  chosen path through P and excludes X14/Z14/X15/Z15; and that the
  scenarios are deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to add a sixteenth choice or a longer chain;
  whether the `Forwarded` scenario should use `NoRoute` or
  `TooManyHops` (both produce an unanswered request; `NoRoute` is
  simpler); whether the pruning subtrees should use live answerers
  Z14/Z15 or dead leaves; and whether the source repo should adopt the
  pattern. No test/engine/server/client/database was run.

## Change since 0436

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0437 documents the
fifteenth-choice/late middle-choice `Failed` at N and N/O pruning multi-hop/multi-choice
pad/route test named by 0436's next investigation as a Proposed,
test-only design and does not supersede 0413/0416/0418/0420/0421/
0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436.
The source repository is not modified; no test/engine/server/client/
database was run.

## Next investigation

Named next file/symbol: a sixteenth-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
or a client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
fifteenth-choice/late middle-choice and N/O pruning design is closed as
documentation; the next mechanism is a longer chain, another pruning
position, or an adopted client-policy implementation.
