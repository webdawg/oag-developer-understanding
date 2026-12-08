# 0445 — Proposed twentieth-choice chain with a middle Failed at S

## Claim

0444 put a middle-choice `Failed` at Q (the seventeenth choice) in a
nineteenth-choice nominal chain A->B->...->S->T. 0443 put one at O (the
fifteenth choice) in an eighteen-choice chain. The next gap is a
**middle-choice `Failed` at S (the nineteenth choice) in a
twentieth-choice nominal chain** A->B->...->T->U, with U the leaf and
X1–X20 non-chosen answerers, where S's chosen T is a dead forwarder
and S's non-chosen X19 is a live answerer. S's pad favors T (the
chosen dead), not X19; S's connect to T fails, so S observes `Failed`
on T, penalizes T's slot, and writes the local A..S request back. R
observes S `Forwarded` (1.0, not `Failed`), and the upstream nodes
observe `Forwarded`. The response is A..S with no answer; T/U are not
in the contributions; X19 is not contacted. The design is Proposed;
the source repo is not modified.

## Why it matters

0436/0437/0443/0444 documented middle-choice `Failed` classifications
at M (the eleventh choice), N (the twelfth choice), O (the fifteenth
choice), and Q (the seventeenth choice) in fourteen/fifteen/eighteen/
nineteenth-choice nominal chains. They did not show the classification
at the nineteenth choice in a twentieth-choice nominal chain. A
twentieth-choice chain with a middle `Failed` at S would prove the
`Failed` classification at a later position in a longer chain, with
the response stopping at S, the chosen dead T absent, the live
non-chosen X19 never contacted and not penalized, and the upstream
nodes seeing only `Forwarded`. It would show the classification is
stable as the chain lengthens and as the failure moves deeper, not just
at M/N/O/Q.

It also distinguishes the case from 0415's dead **chosen** neighbor at
the origin, from 0429–0444's middle-`Failed` scenarios (where the
chosen dead stops the chain), and from 0439–0442's dead **non-chosen**
cases (where the chain does not stop). Here the chosen T is dead and
stops the chain at S, while X19 is live and non-chosen; the chain stops
because of the chosen failure, not because of the non-chosen neighbor.

## The twentieth-choice path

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
- S has neighbors **T (dead)** and X19 (live); S's pad favors T.
- T would have neighbors U and X20; T is a dead forwarder, and U is not started.
- U is the leaf. These are nominal only because T is dead.
- X1–X18 and X20 are non-chosen live answerers/leaves as applicable;
  X19 is S's live non-chosen, not contacted; T is a dead address, not
  an engine; X20 is nominal on T, which is not started.

The pads at A..S are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..S
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..S
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. T is a dead address, not an engine. X19 is a live
non-chosen answerer; if the test wants to assert non-contact, it can
keep an X19 clone outside and assert no contribution, but the response
absence is the main check. U is not started because T is dead.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is A's own
contribution (first in the response), B's is B's own (second), ...,
R's is R's own (eighteenth), and S's is S's own (nineteenth). Fixed
`RandomSource` values make the seeds reproducible; the test can also
keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B,
D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J,
L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, and S at R.
S's computed choice must be T, the chosen dead forwarder, not X19. The
test should not assume the first neighbor is chosen; it should assert
the computed choice. If `route` says X19 at S, the pad/fixed source is
wrong and the case would not be a middle `Failed` on the chosen T.

### Base twentieth-choice scenarios (0444 pattern extended)

The base cases are the 0444 nineteenth-choice pattern extended by
T->U: the Answered chain A->...->U with U answering and X1–X20 not
chosen; the last-choice Forwarded chain with U having no
neighbors/`None` resolver and returning `NoRoute`, so U is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with U dead, so T observes `Failed` on U, penalizes U's
slot, writes the local A..T request back, and the response stops at T
with no U. The base chosen/other ratios are ~exp(0.1) for Answered,
~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with
the upstream ~1.0. The base assertions are the response answer, the
contribution sequence, and the absence of X1–X20 and unreachable
targets. These base scenarios would prove the twenty nominal choices,
the chosen-slot updates at A..T, and the last-choice classification
plus the upstream `Forwarded` no-ops; they do not close the middle
`Failed` at S.

### Scenario 4 — twentieth-choice middle Failed at S (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S; **S chooses T (dead), not X19**;
  T's intended U is not started; U is not reached. X1–X18 and X20 are
  non-chosen live answerers/leaves as applicable; X19 is a live
  answerer but is not chosen and is not contacted. T is a dead address,
  not an engine; X20 is nominal on T, which is not started.
- The expected choices are ... R chooses S, and S chooses T. S's
  computed choice must be T, not X19.
- S's connect to T fails, so S observes `Failed` on T and applies
  `exp(-0.1)` to T's slot; S writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S
  request back unanswered. R observes S `Forwarded` (1.0, not
  `Failed`); Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe `Forwarded`
  (1.0).
- The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S with `answer: None`;
  T/U are not in the contributions because S's connect to T failed.
  X19 is not contacted. S's chosen/other ratio is ~`exp(-0.1)`;
  R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0.
- The key contrast with 0444: 0444 had the `Failed` at Q (the
  seventeenth choice) in a nineteenth-choice nominal chain. Here the
  `Failed` is at S (the nineteenth choice) in a twentieth-choice
  nominal chain. The response stops at S, before T; the live
  non-chosen X19 is not contacted and not penalized. The failure is
  observed by S, the nineteenth choice, while R..A only see
  `Forwarded`; the `Failed` response stops at S. This would prove the
  `Failed` classification at a later non-final choice, the chosen-slot
  penalty at S, the upstream `Forwarded` no-ops, the contribution
  sequence stopping at S, and the non-chosen live X19
  non-contact/non-multiplication. It would not prove a
  twenty-first-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy
  (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond the
  tested hops.

## Assertions

- Keep the A..S `Arc<Mutex<Engine>>` clones outside `serve_on`. T is a
  dead address, not an engine; there is no T clone. Snapshot the A..S
  pre-forward pads; after `send` returns, read A..S; then abort. Do not
  abort before the reads. X19 is a live non-chosen answerer; if the
  test keeps an X19 clone outside, it can assert no X19 contribution
  and no `Failed` observation for X19, but the response absence is the
  main check. U is not started because T is dead.
- The first two slots at A..S are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..S (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Failed` ratio
  at S is `exp(-0.1)`; the `Forwarded` upstream ratios are ~1.0; the
  floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S, the answer is `None`, and
  T/U and X19 are absent. If the sequence includes T or X19, the
  pad/fixed source did not choose the intended dead T or the test did
  not isolate the intended non-chosen; the case is invalid. If S's
  chosen/other ratio is not ~`exp(-0.1)`, the dead T was not the chosen
  neighbor or the pad logic differs from the inspected source; stop and
  re-check the source, not the test's arithmetic. The upstream ~1.0
  ratios should hold; if an upstream ratio is not ~1.0, the upstream
  observed `Failed` instead of `Forwarded`, which would mean the
  failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response stops at S (19 hops), so a
  client timeout should comfortably exceed 19 hops; the current
  `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request
  deadline. The source has no overall request deadline in the inspected
  path.
- The test would prove S chooses dead T over live X19, T is not
  contacted successfully and receives a `Failed` observation, X19 is
  not contacted and receives no `Failed` observation, R..A observe
  `Forwarded` (1.0), the response is A..S with no answer, T/U and X19
  are absent, and S's chosen/other ratio is ~`exp(-0.1)` with the
  upstream ~1.0. It would not prove a twenty-first-choice or longer
  chain, convergence/recovery (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or a dead **non-chosen** at S
  (0442 covers dead non-chosen at O; a dead non-chosen at S would be
  a different case). It would not replace 0436/0437/0443/0444 or
  0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443/0444 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442 dead
  non-chosen cases (Proposed), and the absence of a twentieth-choice
  middle `Failed` at S with a live non-chosen. The 0420–0437
  chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the twentieth-choice topology, the
  fixed-source/expected-route control, the nineteen-engine
  snapshot/read-after-response pattern (plus an optional X19 clone to
  assert non-contact), the middle `Failed` at S, and the assertions.
  None of this is present in the source repository; the source repo
  is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..S seeds reproducible; that the
  non-chosen X19 slot is not multiplied (normalization may rescale it);
  that the expected choices can be computed from the pre-forward pads
  and contribution chain values; that R..S choose the chosen path and
  S chooses T (dead) over X19; that S observes `Failed` on T and R..A
  observe `Forwarded`; that the response is A..S with no answer and
  T/U and X19 absent; and that the scenario is deterministic with
  fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a middle `Failed` at S only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0444

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0445 documents the
twentieth-choice chain with a middle `Failed` at S and a live
non-chosen X19, extending 0444 from nineteen choices/Q middle Failed
to twenty choices/S middle Failed. 0444's next investigation named a
twentieth-choice or longer chain with pruning at another position, a
middle-choice classification at another position, a dead non-chosen at
another position, or an adopted client-policy implementation; this
takes the middle-choice classification branch. It does not supersede
0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/
0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/
0443/0444. The source repository is not modified; no test/engine/server/
database was run.

## Next investigation

Named next file/symbol: a twenty-first-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, a dead non-chosen neighbor at another position, or a
client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain/
classification cases and the test-only `decide`/`Action`/stub transport
for the policy case. The twentieth-choice middle `Failed` design is
closed as documentation; the next mechanism is a longer chain, another
classification at another position, or an adopted client-policy
implementation.
