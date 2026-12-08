# 0435 — Proposed thirteenth-choice / late middle-choice Failed and pruning test

## Claim

0434 documented the twelfth-choice chain with a middle-choice
`Failed` at I and I/J pruning (non-chosen X9->Z9 and X10->Z10). The
next gap is a **late middle-choice classification plus pruning**: a
thirteenth-choice chain A chooses B/X1, B chooses C/X2, C chooses
D/X3, D chooses E/X4, E chooses F/X5, F chooses G/X6, G chooses
H/X7, H chooses I/X8, I chooses J/X9, J chooses K/X10, K chooses
L/X11, L chooses M/X12, and M chooses N/X13, with N the leaf. The
new cases are a **middle-choice `Failed` at K** (K's chosen L is a
dead forwarder, so K observes `Failed` and the response stops at K:
A/B/C/D/E/F/G/H/I/J/K, no answer, no L/N) and **pruning at K and L**
(K's chosen L is the live path, while K's non-chosen X11 is a
forwarder to answerer Z11; L's chosen M is the live path, while L's
non-chosen X12 is a forwarder to answerer Z12). The chosen path
A/B/C/D/E/F/G/H/I/J/K/L/M/N is active and N answers. A full
thirteenth-choice Answered chain proves the chosen-slot updates at
A–M. The source has no such test; the design is Proposed and the
source repo is not modified.

## Why it matters

0434 covered a middle-choice `Failed` at I and I/J pruning. The next
positions are K (the tenth choice) for the `Failed` classification and
K/L for pruning. A `Failed` at K would prove the classification remains
correct deeper in the chain, with the response stopping at K before L;
pruning at K/L would prove the route choice still prunes viable
forwarder subtrees at late positions, with the chosen path reaching N.

The full thirteenth-choice Answered chain would prove the chosen-slot
updates at A–M and the non-chosen non-contact across thirteen choices,
not just twelve or fewer. It would not prove a fourteenth-choice or
longer chain, convergence/recovery (0407), pad persistence, the client
policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
the tested hops.

## The thirteenth-choice path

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
- N is the chosen leaf; X1–X13 are non-chosen answerers (or leaves)
  that must not appear in the response when the choices are correct.
  In the pruning case, X11 is a forwarder to Z11 and X12 is a forwarder
  to Z12; Z11 and Z12 answer.

The pads at A–M are independent 32-slot pads; only the first two slots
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
- M's seed is the chain value of M's own contribution (thirteenth)
  for the cases that reach M.

Fixed `RandomSource` values make the seeds reproducible; the test can
also keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B, D at
C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K,
M at L, and N at M. The test should not assume the first neighbor is
chosen; it should assert the computed choice. In the middle-choice
Failed at K, K's computed choice must be L, not X11. In the pruning
case, K's computed choice must be L, not X11, and L's computed choice
must be M, not X12. If `route` says X11 or X12, the pad/fixed source
is wrong and the case would not test the classification or the pruning.

### Base thirteenth-choice scenarios (0434 pattern extended)

The base cases are the 0434 pattern extended by M->N: the Answered
chain A->...->N with N answering and X1–X13 not chosen; the
last-choice Forwarded chain with N having no neighbors/`None` resolver
and returning `NoRoute`, so N is in the response and every upstream
hop is `Forwarded`; and the last-choice Failed chain with N dead, so
M observes `Failed` on N, penalizes N's slot, writes the local
A/B/C/D/E/F/G/H/I/J/K/L/M request back, and the response stops at M
with no N. The base chosen/other ratios are ~exp(0.1) for Answered,
~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with
the upstream ~1.0. The base assertions are the response answer, the
contribution sequence, and the absence of X1–X13 and unreachable
targets. These base scenarios would prove the thirteen choices, the
chosen-slot updates at A–M, and the last-choice classification plus
the upstream `Forwarded` no-ops; they do not close the late
middle-choice `Failed` at K or the K/L pruning.

### Scenario 4 — thirteenth-choice middle-choice Failed at K (the new late case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K;
  **L is a dead forwarder** (bind-then-drop), and L's intended M is
  not started. M/N are not reached. X1–X10 are non-chosen answerers;
  X11 is K's non-chosen neighbor and is not contacted; X12–X13 are
  not contacted because L/M/N are not reached.
- The expected choices are ... J chooses K, and K chooses L. K's
  computed choice must be L, not X11.
- K's connect to L fails, so K observes `Failed` on L and applies
  `exp(-0.1)` to L's slot; K writes the local
  A/B/C/D/E/F/G/H/I/J/K request back unanswered.
- J observes K `Forwarded` (1.0, not `Failed`); I/H/G/F/E/D/C/B/A
  observe `Forwarded` (1.0).
- The response is A/B/C/D/E/F/G/H/I/J/K with `answer: None`;
  L/M/N are not in the contributions because K's connect to L failed.
  X1–X10 are not contacted. K's chosen/other ratio is ~`exp(-0.1)`;
  J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0.
- The asymmetry is the point: the failure is observed by K, the tenth
  choice, while J/I/H/G/F/E/D/C/B/A only see `Forwarded`; the Failed
  response stops at K, before L. This is the thirteenth-choice
  counterpart of 0434's late middle-choice Failed at I, 0429's Failed
  at B, 0428's Failed at C, and 0415's unreachable-next-hop test. It
  would prove the `Failed` classification at a late non-final choice,
  the chosen-slot penalty at K, the upstream `Forwarded` no-ops, the
  contribution sequence stopping at K, and the non-chosen
  non-contact/non-multiplication. It would not prove a fourteenth-choice
  or longer chain, the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or
  `Forwarded` propagation beyond the tested hops.

### Scenario 5 — thirteenth-choice K/L non-chosen forwarder subtrees (the new pruning case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F,
  F chooses G, G chooses H, H chooses I, I chooses J, J chooses K,
  K chooses L, L chooses M, M chooses N; **N answers
  `"answer-from-n"`**. K's non-chosen **X11 is a forwarder to Z11**,
  and Z11 answers `"answer-from-z11"`; L's non-chosen **X12 is a
  forwarder to Z12**, and Z12 answers `"answer-from-z12"`. X1–X10 and
  X13 are non-chosen answerers/leaves as applicable.
- K's computed choice must be L, not X11. L's computed choice must be
  M, not X12. The chosen path is active:
  A/B/C/D/E/F/G/H/I/J/K/L/M/N.
- X11/Z11 and X12/Z12 are viable alternatives: if chosen, the request
  could have gone through X11/Z11 or X12/Z12. They must not appear in
  the contributions and must not be contacted. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N with `answer == "answer-from-n"`;
  X11/Z11 and X12/Z12 are absent.
- K's chosen/other ratio is ~`exp(0.1)` after L is `Answered`; L's is
  ~`exp(0.1)` after M is `Answered`; the upstream A/B/C/D/E/F/G/H/I/J/
  M/N chosen/other ratios are ~`exp(0.1)` as the chosen path is
  answered. The test proves the route choice prunes viable forwarder
  subtrees at K and L: K chose L over X11, L chose M over X12, the
  chosen path reached N, and X11/Z11/X12/Z12 were never contacted. It
  would not prove a fourteenth-choice or longer chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation
  beyond the tested hops.

## Assertion boundaries

- For the middle-choice Failed at K, keep the A–K
  `Arc<Mutex<Engine>>` clones outside `serve_on` (L is dead, so there
  is no L engine); snapshot the eleven pre-forward pads A–K; after
  `send` returns, read all eleven; then abort. Do not abort before the
  reads.
- For the K/L pruning case, keep the chosen-path engines A–N outside
  `serve_on`; X11/Z11 and X12/Z12 are served but not contacted. If
  their pads are asserted, keep their clones outside too, but the core
  assertion is the absence of X11/Z11 and X12/Z12 from the contributions
  and the presence of the chosen path. Snapshot the chosen-path
  pre-forward pads A–N; after `send` returns, read them; then abort.
  Do not abort before the reads.
- For the base thirteenth-choice Answered/Forwarded/Failed scenarios,
  keep A–M clones outside for the Answered/Failed-last-choice cases
  and snapshot A–M; for the last-choice Forwarded, N is alive and its
  pad can be snapshotted too, but N's chosen slot is the `Forwarded`
  no-op; the key assertions are A–M.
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
  absence of X1–X13 and unreachable targets. For the Answered case,
  the sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N with answer N. For the
  last-choice Forwarded case, A/B/C/D/E/F/G/H/I/J/K/L/M/N with no
  answer. For the last-choice Failed case, A/B/C/D/E/F/G/H/I/J/K/L/M
  with no answer and no N. For the middle-choice Failed at K,
  A/B/C/D/E/F/G/H/I/J/K with no answer and no L/M/N. For the K/L
  pruning case, A/B/C/D/E/F/G/H/I/J/K/L/M/N with answer N and no
  X11/Z11/X12/Z12. The non-chosen X1–X13 and the pruning subtrees must
  not appear.
- The existing 50ms sleep is not a readiness barrier. The proposed test
  can use the existing pattern but should not depend on the sleep as a
  guarantee; note the flakiness risk. The source has no readiness API in
  the inspected path.
- The test would prove the thirteen choices (base), the chosen-slot
  updates at A–M, the non-chosen non-contact/non-multiplication, the
  last-choice classification plus the upstream `Forwarded` no-ops, the
  late middle-choice `Failed` at K with the response stopping at K
  (before L), and the K/L pruning of viable forwarder subtrees (X11/Z11
  and X12/Z12 absent) while the chosen path is present. It would not
  prove a fourteenth-choice or longer chain, the convergence/recovery
  horizon (0407), pad persistence, the client policy (0417/0419/
  0422/0424/0426), or `Forwarded` propagation beyond the tested
  hops. It would not replace 0407's unit tests/convergence or 0420/
  0421/0423/0425/0427/0428/0429/0430/0431/0432/0433/0434's one-/two-/
  three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-/twelve-choice
  scenarios.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification, the one-neighbor current
  tests, and the absence of a thirteenth-choice, late middle-choice (K)
  `Failed`, or K/L non-chosen forwarder-subtree multi-hop test. The
  one-/two-/three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-/
  twelve-choice designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the thirteenth-choice topology, the
  fixed-source/expected-route control, the thirteenth-engine (or
  ten-engine for the middle-choice Failed at K, or
  thirteenth-plus-four-engine for the K/L pruning)
  snapshot/read-after-response pattern, the base scenarios, the
  middle-choice Failed at K, the K/L pruning case, and the assertions.
  None of this is present in the source repository; the source repo is
  not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the thirteen seeds reproducible; that the
  non-chosen slots are not multiplied by the outcome (normalization may
  rescale them); that the expected choices can be computed from the
  pre-forward pads and the contribution chain values; that K chooses L
  over X11 and L chooses M over X12; that the middle-choice failure is
  observed by K while J sees `Forwarded`; that the Failed response
  stops at K (before L) while the K/L pruning response includes the
  chosen path through N and excludes X11/Z11/X12/Z12; and that the
  scenarios are deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to add a fourteenth choice or a longer chain;
  whether the `Forwarded` scenario should use `NoRoute` or
  `TooManyHops` (both produce an unanswered request; `NoRoute` is
  simpler); whether the pruning subtrees should use live answerers
  Z11/Z12 or dead leaves; and whether the source repo should adopt the
  pattern. No test/engine/server/client/database was run.

## Change since 0434

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0435 documents the
thirteenth-choice/late middle-choice `Failed` at K and K/L pruning multi-hop/multi-choice
pad/route test named by 0434's next investigation as a Proposed,
test-only design and does not supersede 0413/0416/0418/0420/0421/
0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434.
The source repository is not modified; no test/engine/server/client/
database was run.

## Next investigation

Named next file/symbol: a fourteenth-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, or a client-policy implementation if the source team adopts
the proposed 0426 harness, using `Engine::route`/`Engine::handle`/
`Engine::observe_hop` and `socket::forward_and_observe` for the chain
cases and the test-only `decide`/`Action`/stub transport for the
policy case. The thirteenth-choice/late middle-choice and K/L pruning
design is closed as documentation; the next mechanism is a longer
chain, another pruning position, or an adopted client-policy
implementation.
