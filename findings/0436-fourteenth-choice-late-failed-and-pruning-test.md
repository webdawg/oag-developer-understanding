# 0436 — Proposed fourteenth-choice / late middle-choice Failed and pruning test

## Claim

0435 documented the thirteenth-choice chain with a middle-choice
`Failed` at K and K/L pruning (non-chosen X11->Z11 and X12->Z12).
The next gap is a **late middle-choice classification plus pruning**:
a fourteenth-choice chain A chooses B/X1, B chooses C/X2, C chooses
D/X3, D chooses E/X4, E chooses F/X5, F chooses G/X6, G chooses
H/X7, H chooses I/X8, I chooses J/X9, J chooses K/X10, K chooses
L/X11, L chooses M/X12, M chooses N/X13, and N chooses O/X14, with O
the leaf. The new cases are a **middle-choice `Failed` at M** (M's
chosen N is a dead forwarder, so M observes `Failed` and the response
stops at M: A/B/C/D/E/F/G/H/I/J/K/L/M, no answer, no N/O) and
**pruning at M and N** (M's chosen N is the live path, while M's
non-chosen X13 is a forwarder to answerer Z13; N's chosen O is the
live path, while N's non-chosen X14 is a forwarder to answerer Z14).
The chosen path A/B/C/D/E/F/G/H/I/J/K/L/M/N/O is active and O
answers. A full fourteenth-choice Answered chain proves the
chosen-slot updates at A–N. The source has no such test; the design is
Proposed and the source repo is not modified.

## Why it matters

0435 covered a middle-choice `Failed` at K and K/L pruning. The next
positions are M (the eleventh choice) for the `Failed` classification
and M/N for pruning. A `Failed` at M would prove the classification
remains correct deeper in the chain, with the response stopping at M
before N; pruning at M/N would prove the route choice still prunes
viable forwarder subtrees at late positions, with the chosen path
reaching O.

The full fourteenth-choice Answered chain would prove the chosen-slot
updates at A–N and the non-chosen non-contact across fourteen choices,
not just thirteen or fewer. It would not prove a fifteenth-choice or
longer chain, convergence/recovery (0407), pad persistence, the client
policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
the tested hops.

## The fourteenth-choice path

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
- O is the chosen leaf; X1–X14 are non-chosen answerers (or leaves)
  that must not appear in the response when the choices are correct.
  In the pruning case, X13 is a forwarder to Z13 and X14 is a
  forwarder to Z14; Z13 and Z14 answer.

The pads at A–N are independent 32-slot pads; only the first two slots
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
- N's seed is the chain value of N's own contribution (fourteenth)
  for the cases that reach N.

Fixed `RandomSource` values make the seeds reproducible; the test can
also keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B, D at
C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K,
M at L, N at M, and O at N. The test should not assume the first
neighbor is chosen; it should assert the computed choice. In the
middle-choice Failed at M, M's computed choice must be N, not X13. In
the pruning case, M's computed choice must be N, not X13, and N's
computed choice must be O, not X14. If `route` says X13 or X14, the
pad/fixed source is wrong and the case would not test the classification
or the pruning.

### Base fourteenth-choice scenarios (0435 pattern extended)

The base cases are the 0435 pattern extended by N->O: the Answered
chain A->...->O with O answering and X1–X14 not chosen; the
last-choice Forwarded chain with O having no neighbors/`None` resolver
and returning `NoRoute`, so O is in the response and every upstream
hop is `Forwarded`; and the last-choice Failed chain with O dead, so
N observes `Failed` on O, penalizes O's slot, writes the local
A/B/C/D/E/F/G/H/I/J/K/L/M/N request back, and the response stops at N
with no O. The base chosen/other ratios are ~exp(0.1) for Answered,
~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with
the upstream ~1.0. The base assertions are the response answer, the
contribution sequence, and the absence of X1–X14 and unreachable
targets. These base scenarios would prove the fourteen choices, the
chosen-slot updates at A–N, and the last-choice classification plus
the upstream `Forwarded` no-ops; they do not close the late
middle-choice `Failed` at M or the M/N pruning.

### Scenario 4 — fourteenth-choice middle-choice Failed at M (the new late case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M; **N is a dead forwarder** (bind-then-drop),
  and N's intended O is not started. O is not reached. X1–X12 are
  non-chosen answerers; X13 is M's non-chosen neighbor and is not
  contacted; X14 is not contacted because N/O are not reached.
- The expected choices are ... L chooses M, and M chooses N. M's
  computed choice must be N, not X13.
- M's connect to N fails, so M observes `Failed` on N and applies
  `exp(-0.1)` to N's slot; M writes the local
  A/B/C/D/E/F/G/H/I/J/K/L/M request back unanswered.
- L observes M `Forwarded` (1.0, not `Failed`); K/J/I/H/G/F/E/D/C/B/A
  observe `Forwarded` (1.0).
- The response is A/B/C/D/E/F/G/H/I/J/K/L/M with `answer: None`;
  N/O are not in the contributions because M's connect to N failed.
  X1–X12 are not contacted. M's chosen/other ratio is ~`exp(-0.1)`;
  L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0.
- The asymmetry is the point: the failure is observed by M, the eleventh
  choice, while L/K/J/I/H/G/F/E/D/C/B/A only see `Forwarded`; the
  Failed response stops at M, before N. This is the fourteenth-choice
  counterpart of 0435's late middle-choice Failed at K, 0434's Failed
  at I, 0429's Failed at B, 0428's Failed at C, and 0415's
  unreachable-next-hop test. It would prove the `Failed` classification
  at a late non-final choice, the chosen-slot penalty at M, the upstream
  `Forwarded` no-ops, the contribution sequence stopping at M, and the
  non-chosen non-contact/non-multiplication. It would not prove a
  fifteenth-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops.

### Scenario 5 — fourteenth-choice M/N non-chosen forwarder subtrees (the new pruning case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F,
  F chooses G, G chooses H, H chooses I, I chooses J, J chooses K,
  K chooses L, L chooses M, M chooses N, N chooses O; **O answers
  `"answer-from-o"`**. M's non-chosen **X13 is a forwarder to Z13**,
  and Z13 answers `"answer-from-z13"`; N's non-chosen **X14 is a
  forwarder to Z14**, and Z14 answers `"answer-from-z14"`. X1–X12 are
  non-chosen answerers/leaves as applicable.
- M's computed choice must be N, not X13. N's computed choice must be
  O, not X14. The chosen path is active:
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O.
- X13/Z13 and X14/Z14 are viable alternatives: if chosen, the request
  could have gone through X13/Z13 or X14/Z14. They must not appear in
  the contributions and must not be contacted. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with `answer == "answer-from-o"`;
  X13/Z13 and X14/Z14 are absent.
- M's chosen/other ratio is ~`exp(0.1)` after N is `Answered`; N's is
  ~`exp(0.1)` after O is `Answered`; the upstream A/B/C/D/E/F/G/H/I/J/K/L/
  O chosen/other ratios are ~`exp(0.1)` as the chosen path is answered.
  The test proves the route choice prunes viable forwarder subtrees at
  M and N: M chose N over X13, N chose O over X14, the chosen path
  reached O, and X13/Z13/X14/Z14 were never contacted. It would not
  prove a fifteenth-choice or longer chain, the convergence/recovery
  horizon (0407), pad persistence, the client policy (0417/0419/
  0422/0424/0426), or `Forwarded` propagation beyond the tested hops.

## Assertion boundaries

- For the middle-choice Failed at M, keep the A–M
  `Arc<Mutex<Engine>>` clones outside `serve_on` (N is dead, so there
  is no N engine); snapshot the thirteen pre-forward pads A–M; after
  `send` returns, read all thirteen; then abort. Do not abort before
  the reads.
- For the M/N pruning case, keep the chosen-path engines A–O outside
  `serve_on`; X13/Z13 and X14/Z14 are served but not contacted. If
  their pads are asserted, keep their clones outside too, but the core
  assertion is the absence of X13/Z13 and X14/Z14 from the contributions
  and the presence of the chosen path. Snapshot the chosen-path
  pre-forward pads A–O; after `send` returns, read them; then abort.
  Do not abort before the reads.
- For the base fourteenth-choice Answered/Forwarded/Failed scenarios,
  keep A–N clones outside for the Answered/Failed-last-choice cases
  and snapshot A–N; for the last-choice Forwarded, O is alive and its
  pad can be snapshotted too, but O's chosen slot is the `Forwarded`
  no-op; the key assertions are A–N.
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
  absence of X1–X14 and unreachable targets. For the Answered case,
  the sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with answer O. For the
  last-choice Forwarded case, A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with no
  answer. For the last-choice Failed case, A/B/C/D/E/F/G/H/I/J/K/L/M/N
  with no answer and no O. For the middle-choice Failed at M,
  A/B/C/D/E/F/G/H/I/J/K/L/M with no answer and no N/O. For the M/N
  pruning case, A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with answer O and no
  X13/Z13/X14/Z14. The non-chosen X1–X14 and the pruning subtrees must
  not appear.
- The existing 50ms sleep is not a readiness barrier. The proposed test
  can use the existing pattern but should not depend on the sleep as a
  guarantee; note the flakiness risk. The source has no readiness API in
  the inspected path.
- The test would prove the fourteen choices (base), the chosen-slot
  updates at A–N, the non-chosen non-contact/non-multiplication, the
  last-choice classification plus the upstream `Forwarded` no-ops, the
  late middle-choice `Failed` at M with the response stopping at M
  (before N), and the M/N pruning of viable forwarder subtrees (X13/Z13
  and X14/Z14 absent) while the chosen path is present. It would not
  prove a fifteenth-choice or longer chain, the convergence/recovery
  horizon (0407), pad persistence, the client policy (0417/0419/
  0422/0424/0426), or `Forwarded` propagation beyond the tested
  hops. It would not replace 0407's unit tests/convergence or 0420/
  0421/0423/0425/0427/0428/0429/0430/0431/0432/0433/0434/0435's one-/two-/
  three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-/twelve-/
  thirteen-choice scenarios.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification, the one-neighbor current
  tests, and the absence of a fourteenth-choice, late middle-choice (M)
  `Failed`, or M/N non-chosen forwarder-subtree multi-hop test. The
  one-/two-/three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-/
  twelve-/thirteenth-choice designs are Proposed, not current source
  tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the fourteenth-choice topology, the
  fixed-source/expected-route control, the fourteenth-engine (or
  eleven-engine for the middle-choice Failed at M, or
  fourteenth-plus-four-engine for the M/N pruning)
  snapshot/read-after-response pattern, the base scenarios, the
  middle-choice Failed at M, the M/N pruning case, and the assertions.
  None of this is present in the source repository; the source repo is
  not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the fourteen seeds reproducible; that the
  non-chosen slots are not multiplied by the outcome (normalization may
  rescale them); that the expected choices can be computed from the
  pre-forward pads and the contribution chain values; that M chooses N
  over X13 and N chooses O over X14; that the middle-choice failure is
  observed by M while L sees `Forwarded`; that the Failed response
  stops at M (before N) while the M/N pruning response includes the
  chosen path through O and excludes X13/Z13/X14/Z14; and that the
  scenarios are deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to add a fifteenth choice or a longer chain;
  whether the `Forwarded` scenario should use `NoRoute` or
  `TooManyHops` (both produce an unanswered request; `NoRoute` is
  simpler); whether the pruning subtrees should use live answerers
  Z13/Z14 or dead leaves; and whether the source repo should adopt the
  pattern. No test/engine/server/client/database was run.

## Change since 0435

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0436 documents the
fourteenth-choice/late middle-choice `Failed` at M and M/N pruning multi-hop/multi-choice
pad/route test named by 0435's next investigation as a Proposed,
test-only design and does not supersede 0413/0416/0418/0420/0421/
0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435.
The source repository is not modified; no test/engine/server/client/
database was run.

## Next investigation

Named next file/symbol: a fifteenth-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
or a client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
fourteenth-choice/late middle-choice and M/N pruning design is closed as
documentation; the next mechanism is a longer chain, another pruning
position, or an adopted client-policy implementation.
