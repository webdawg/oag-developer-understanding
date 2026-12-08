# 0448 — Proposed twenty-third-choice chain with a middle Failed at V

## Claim

0447 put a middle-choice `Failed` at U (the twenty-first choice) in a
twenty-second-choice nominal chain A->B->...->X->Y. 0446 put one at T
(the twentieth choice) in a twenty-first-choice chain. The next gap is a
**middle-choice `Failed` at V (the twenty-second choice) in a
twenty-third-choice nominal chain** A->B->...->Y->Z, with Z the leaf
and X1–X23 non-chosen answerers, where V's chosen W is a dead forwarder
and V's non-chosen X22 is a live answerer. V's pad favors W (the
chosen dead), not X22; V's connect to W fails, so V observes `Failed`
on W, penalizes W's slot, and writes the local A..V request back. U
observes V `Forwarded` (1.0, not `Failed`), and the upstream nodes
observe `Forwarded`. The response is A..V with no answer; W/X/Y are
not in the contributions; X22 is not contacted. The design is Proposed;
the source repo is not modified.

## Why it matters

0436/0437/0443/0444/0445/0446/0447 documented middle-choice `Failed`
classifications at M (the eleventh choice), N (the twelfth choice), O
(the fifteenth choice), Q (the seventeenth choice), S (the nineteenth
choice), T (the twentieth choice), and U (the twenty-first choice) in
fourteen/fifteen/eighteen/nineteenth/twentieth/twenty-first/twenty-second-
choice nominal chains. They did not show the classification at the
twenty-second choice in a twenty-third-choice nominal chain. A
twenty-third-choice chain with a middle `Failed` at V would prove the
`Failed` classification at a later position in a longer chain, with
the response stopping at V, the chosen dead W absent, the live
non-chosen X22 never contacted and not penalized, and the upstream
nodes seeing only `Forwarded`. It would show the classification is
stable as the chain lengthens and as the failure moves deeper, not just
at M/N/O/Q/S/T/U.

It also distinguishes the case from 0415's dead **chosen** neighbor at
the origin, from 0429–0447's middle-`Failed` scenarios (where the
chosen dead stops the chain), and from 0439–0442's dead **non-chosen**
cases (where the chain does not stop). Here the chosen W is dead and
stops the chain at V, while X22 is live and non-chosen; the chain stops
because of the chosen failure, not because of the non-chosen neighbor.

## The twenty-third-choice path

Topology:

- A (origin) has neighbors B and X1; A's pad favors B.
- B has neighbors C and X2; B's pad favors C.
- C has neighbors D and X3; C's pad favors D.
- D has neighbors E and X4; D's pad favors E.
- E has neighbors F and X5; E's pad favors F.
- F has neighbors G and X6; F's pad favors G.
- G has neighbors H and X7; G's pad favors H.
- H has neighbors I and X8; H's pad favors I.
- I has neighbors J and X9; I's pad favors J.
- J has neighbors K and X10; J's pad favors K.
- K has neighbors L and X11; K's pad favors L.
- L has neighbors M and X12; L's pad favors M.
- M has neighbors N and X13; M's pad favors N.
- N has neighbors O and X14; N's pad favors O.
- O has neighbors P and X15; O's pad favors P.
- P has neighbors Q and X16; P's pad favors Q.
- Q has neighbors R and X17; Q's pad favors R.
- R has neighbors S and X18; R's pad favors S.
- S has neighbors T and X19; S's pad favors T.
- T has neighbors U and X20; T's pad favors U.
- U has neighbors V and X21; U's pad favors V.
- V has neighbors **W (dead)** and X22 (live); V's pad favors W.
- W would have neighbors X and X23; W is a dead forwarder, and X/Y are not started.
- Y is the leaf. These are nominal only because W is dead.
- X1–X21 and X23 are non-chosen live answerers/leaves as applicable;
  X22 is V's live non-chosen, not contacted; W is a dead address, not
  an engine; X23 is nominal on W, which is not started.

The pads at A..V are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..V
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..V
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. W is a dead address, not an engine. X22 is a live
non-chosen answerer; if the test wants to assert non-contact, it can
keep an X22 clone outside and assert no contribution, but the response
absence is the main check. X/Y are not started because W is dead.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is A's own
contribution (first in the response), B's is B's own (second), ...,
U's is U's own (twenty-first), and V's is V's own (twenty-second). Fixed
`RandomSource` values make the seeds reproducible; the test can also
keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B,
D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J,
L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R,
T at S, U at T, and V at U. V's computed choice must be W, the chosen
dead forwarder, not X22. The test should not assume the first neighbor
is chosen; it should assert the computed choice. If `route` says X22
at V, the pad/fixed source is wrong and the case would not be a middle
`Failed` on the chosen W.

### Base twenty-third-choice scenarios (0447 pattern extended)

The base cases are the 0447 twenty-second-choice pattern extended by
W->X: the Answered chain A->...->Y with Y answering and X1–X23 not
chosen; the last-choice Forwarded chain with Y having no
neighbors/`None` resolver and returning `NoRoute`, so Y is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with Y dead, so X observes `Failed` on Y, penalizes Y's
slot, writes the local A..X request back, and the response stops at X
with no Y. The base chosen/other ratios are ~exp(0.1) for Answered,
~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with
the upstream ~1.0. The base assertions are the response answer, the
contribution sequence, and the absence of X1–X23 and unreachable
targets. These base scenarios would prove the twenty-three nominal
choices, the chosen-slot updates at A..X, and the last-choice
classification plus the upstream `Forwarded` no-ops; they do not close
the middle `Failed` at V.

### Scenario 4 — twenty-third-choice middle Failed at V (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U,
  U chooses V; **V chooses W (dead), not X22**; W's intended X is not
  started; X/Y are not reached. X1–X21 and X23 are non-chosen live
  answerers/leaves as applicable; X22 is a live answerer but is not
  chosen and is not contacted. W is a dead address, not an engine; X23
  is nominal on W, which is not started.
- The expected choices are ... U chooses V, and V chooses W. V's
  computed choice must be W, not X22.
- V's connect to W fails, so V observes `Failed` on W and applies
  `exp(-0.1)` to W's slot; V writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V
  request back unanswered. U observes V `Forwarded` (1.0, not
  `Failed`); T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe `Forwarded`
  (1.0).
- The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V with `answer: None`;
  W/X/Y are not in the contributions because V's connect to W failed.
  X22 is not contacted. V's chosen/other ratio is ~`exp(-0.1)`;
  U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0.
- The key contrast with 0447: 0447 had the `Failed` at U (the
  twenty-first choice) in a twenty-second-choice nominal chain. Here
  the `Failed` is at V (the twenty-second choice) in a twenty-third-
  choice nominal chain. The response stops at V, before W; the live
  non-chosen X22 is not contacted and not penalized. The failure is
  observed by V, the twenty-second choice, while U..A only see
  `Forwarded`; the `Failed` response stops at V. This would prove the
  `Failed` classification at a later non-final choice, the chosen-slot
  penalty at V, the upstream `Forwarded` no-ops, the contribution
  sequence stopping at V, and the non-chosen live X22
  non-contact/non-multiplication. It would not prove a
  twenty-fourth-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy
  (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond the
  tested hops.

## Assertions

- Keep the A..V `Arc<Mutex<Engine>>` clones outside `serve_on`. W is a
  dead address, not an engine; there is no W clone. Snapshot the A..V
  pre-forward pads; after `send` returns, read A..V; then abort. Do not
  abort before the reads. X22 is a live non-chosen answerer; if the
  test keeps an X22 clone outside, it can assert no X22 contribution
  and no `Failed` observation for X22, but the response absence is the
  main check. X/Y are not started because W is dead.
- The first two slots at A..V are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..V (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Failed` ratio
  at V is `exp(-0.1)`; the `Forwarded` upstream ratios are ~1.0; the
  floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V, the answer is `None`, and
  W/X/Y and X22 are absent. If the sequence includes W or X22, the
  pad/fixed source did not choose the intended dead W or the test did
  not isolate the intended non-chosen; the case is invalid. If V's
  chosen/other ratio is not ~`exp(-0.1)`, the dead W was not the chosen
  neighbor or the pad logic differs from the inspected source; stop and
  re-check the source, not the test's arithmetic. The upstream ~1.0
  ratios should hold; if an upstream ratio is not ~1.0, the upstream
  observed `Failed` instead of `Forwarded`, which would mean the
  failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response stops at V (22 hops), so a
  client timeout should comfortably exceed 22 hops; the current
  `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request
  deadline. The source has no overall request deadline in the inspected
  path.
- The test would prove V chooses dead W over live X22, W is not
  contacted successfully and receives a `Failed` observation, X22 is
  not contacted and receives no `Failed` observation, U..A observe
  `Forwarded` (1.0), the response is A..V with no answer, W/X/Y and X22
  are absent, and V's chosen/other ratio is ~`exp(-0.1)` with the
  upstream ~1.0. It would not prove a twenty-fourth-choice or longer
  chain, convergence/recovery (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or a dead **non-chosen** at V
  (0442 covers dead non-chosen at O; a dead non-chosen at V would be
  a different case). It would not replace 0436/0437/0443–0447 or
  0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0447 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442 dead
  non-chosen cases (Proposed), and the absence of a twenty-third-choice
  middle `Failed` at V with a live non-chosen. The 0420–0437
  chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the twenty-third-choice topology, the
  fixed-source/expected-route control, the twenty-two-engine
  snapshot/read-after-response pattern (plus an optional X22 clone to
  assert non-contact), the middle `Failed` at V, and the assertions.
  None of this is present in the source repository; the source repo
  is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..V seeds reproducible; that the
  non-chosen X22 slot is not multiplied (normalization may rescale it);
  that the expected choices can be computed from the pre-forward pads
  and contribution chain values; that U..V choose the chosen path and
  V chooses W (dead) over X22; that V observes `Failed` on W and U..A
  observe `Forwarded`; that the response is A..V with no answer and
  W/X/Y and X22 absent; and that the scenario is deterministic with
  fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a middle `Failed` at V only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0447

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0448 documents the
twenty-third-choice chain with a middle `Failed` at V and a live
non-chosen X22, extending 0447 from twenty-two choices/U middle Failed
to twenty-three choices/V middle Failed. 0447's next investigation named a
twenty-third-choice or longer chain with pruning at another position,
a middle-choice classification at another position, a dead non-chosen at
another position, or an adopted client-policy implementation; this
takes the middle-choice classification branch. It does not supersede
0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/
0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/
0443/0444/0445/0446/0447. The source repository is not modified; no test/engine/server/
database was run.

## Next investigation

Named next file/symbol: a twenty-fourth-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, a dead non-chosen neighbor at another position, or a
client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain/
classification cases and the test-only `decide`/`Action`/stub transport
for the policy case. The twenty-third-choice middle `Failed` design is
closed as documentation; the next mechanism is a longer chain, another
classification at another position, or an adopted client-policy
implementation.
