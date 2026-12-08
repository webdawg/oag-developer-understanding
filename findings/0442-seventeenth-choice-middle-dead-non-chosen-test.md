# 0442 — Proposed seventeenth-choice chain with a middle dead non-chosen at O

## Claim

0441 put a dead non-chosen neighbor at M (the thirteenth choice) in a
sixteen-choice chain A->B->...->P->Q. The next gap is the same
distinction at a later position in a longer chain: a seventeenth-choice
chain A->B->...->Q->R, with R the leaf and X1–X17 non-chosen
answerers, where **O (the fifteenth choice)** neighbors P (the chosen
live forwarder to Q) and X15 (a dead non-chosen). O's pad favors P;
O never contacts X15; the chosen path A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R
is active and R answers. The response is A..Q/R with R's answer and
no X15. The design is Proposed; the source repo is not modified.

## Why it matters

0439 and 0440 proved the dead non-chosen avoidance at the origin and
at a middle position in a short chain; 0441 proved it at M (the
thirteenth choice) in a sixteen-choice chain. They did not show the
avoidance at a later position in a longer chain. A seventeenth-choice
chain with a dead non-chosen at O would prove the avoidance is stable
as the chain lengthens and as the dead non-chosen moves deeper: the
origin and every upstream/downstream node observe the chosen `Answered`
hops, O observes P `Answered` and does not contact X15, and the
response includes the full A..Q/R chain and R's answer.

It also distinguishes the case from 0415's dead **chosen** neighbor
and from the 0429–0437 middle-`Failed` scenarios, where the chosen
dead forwarder stops the chain. Here X15 is non-chosen and dead, so
the chain does not stop; it continues through P/Q/R. The 0420–0437
chain designs used live non-chosen answerers or forwarder subtrees;
0441 used a dead non-chosen at M in a sixteen-choice chain; this is
the later-position dead non-chosen in a seventeen-choice chain.

## The seventeenth-choice path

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
- O has neighbors P and **X15 (dead)**; O's pad favors P.
- P has neighbors Q and X16; P's pad favors Q.
- Q has neighbors R and X17; Q's pad favors R.
- R is the live leaf and answers `"answer-from-r"`.
- X1–X14 and X16–X17 are non-chosen live answerers/leaves as
  applicable; X15 is a dead address, not an engine.

The pads at A..Q are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..R
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..Q
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. R's pad can be snapshotted too, but R has no
neighbors and answers, so its pad is not routing-relevant. X15 is not
an engine; it is only a dead address in O's neighbor list.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is A's own
contribution (first in the response), B's is B's own (second), ...,
O's is O's own (fifteenth), P's is P's own (sixteenth), Q's is Q's own
(seventeenth). Fixed `RandomSource` values make the seeds reproducible;
the test can also keep the real source and compute the choices from the
response's contribution chain values. The pads/fixed sources should be
chosen (or verified with `route`) so the expected choices are B at A,
C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at
J, L at K, M at L, N at M, O at N, P at O, Q at P, and R at Q. The
test should not assume the first neighbor is chosen; it should assert
the computed choice. If `route` says X15 at O, the pad/fixed source is
wrong and the case would not be a dead non-chosen avoidance.

### Base seventeenth-choice scenarios (0441 pattern extended)

The base cases are the 0441 sixteenth-choice pattern extended by
Q->R: the Answered chain A->...->R with R answering and X1–X17 not
chosen; the last-choice Forwarded chain with R having no
neighbors/`None` resolver and returning `NoRoute`, so R is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with R dead, so Q observes `Failed` on R, penalizes R's
slot, writes the local A..Q request back, and the response stops at Q
with no R. The base chosen/other ratios are ~exp(0.1) for Answered,
~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with
the upstream ~1.0. The base assertions are the response answer, the
contribution sequence, and the absence of X1–X17 and unreachable
targets. These base scenarios would prove the seventeen choices, the
chosen-slot updates at A..Q, and the last-choice classification plus
the upstream `Forwarded` no-ops; they do not close the middle dead
non-chosen at O.

### Scenario 4 — seventeenth-choice middle dead non-chosen at O (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O; **O chooses P,
  not X15**; P chooses Q, Q chooses R. X1–X14 and X16–X17 are
  non-chosen live answerers/leaves; X15 is dead and is not contacted.
- The expected choices are ... N chooses O, and O chooses P. O's
  computed choice must be P, not X15.
- O's `forward_and_observe` to P reads P's response, which after P
  relays Q/R's answer carries `answer == "answer-from-r"`; it
  classifies P as `Answered`, calls `observe_hop(P, Answered)`, and
  relays. O's X15 slot is not multiplied because X15 was never
  contacted; normalization may rescale it. P's X16 slot is not
  multiplied (not chosen); Q's X17 slot is not multiplied (not
  chosen). The chosen/other ratios at A..Q are ~exp(0.1) for their
  chosen slots; the non-chosen slots are not multiplied, though
  normalization can rescale them.
- The response to the client is the original request with eighteen
  contributions (A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R),
  `answer == "answer-from-r"`, and no X15. The observed hops are
  A->B, B->C, ..., N->O, O->P, P->Q, Q->R, all `Answered`. O observed
  P `Answered`, so O's P slot gains `exp(HOP_STEP)`; O's X15 slot is
  not multiplied. The upstream A..N and downstream P/Q chosen slots
  also gain `exp(HOP_STEP)` as the chosen path is answered. The floor
  (0.01) should not bind in these one-hop-per-node cases;
  floor/recovery belongs to 0407.
- The key contrast with 0441: 0441's dead non-chosen was at M in a
  sixteen-choice chain. Here it is at O in a seventeenth-choice chain.
  The response has the full eighteen contributions and R's answer;
  X15 is absent. The dead non-chosen does not stop the chain, and no
  node observes `Failed` for it.

## Assertions

- Keep the A..R `Arc<Mutex<Engine>>` clones outside `serve_on`.
  Snapshot the A..Q pre-forward pads; after `send` returns, read A..Q
  (and R if the test wants to assert R's unchanged pad); then abort.
  Do not abort before the reads. X15 is a dead address, not an engine;
  there is no X15 clone.
- The first two slots at A..Q are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..Q (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Answered`
  ratios are `exp(0.1)`; the floor (0.01) should not bind; floor/
  recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R, the answer is
  `"answer-from-r"`, and X15 is absent. If the sequence includes X15
  or the answer is absent, the pad/fixed source did not choose P at O
  or R at Q and the case is invalid. If O's chosen/other ratio is not
  ~`exp(0.1)`, the dead X15 was contacted or the pad logic differs
  from the inspected source; stop and re-check the source, not the
  test's arithmetic. The same check applies at the other nodes for
  their chosen slots.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The chain is 17 choices deep, so a test
  timeout should be generous; the current `UPSTREAM_TIMEOUT` is 30s per
  connection/hop, not an overall request deadline. The source has no
  overall request deadline in the inspected path; the test should use a
  client timeout that comfortably exceeds 17 hops.
- The test would prove O chooses P over dead X15, X15 is not contacted
  and receives no `Failed` observation, the full A..Q/R chain is
  answered, the response has eighteen contributions and R's answer,
  and the chosen/other ratios move on the chosen live hops. It would
  not prove an eighteenth-choice or longer chain, convergence/recovery
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or a dead chosen neighbor (0415/0429–0437 cover that). It
  would not replace 0441 or 0439/0440.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0439/0440/0441 dead non-chosen cases, the
  0415 single-dead-neighbor test (`socket.rs:798-837`), and the
  absence of a long-chain dead non-chosen vs live chosen forwarder
  test. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the seventeenth-choice topology, the
  fixed-source/expected-route control, the eighteen-engine
  snapshot/read-after-response pattern, the middle dead non-chosen
  at O, and the assertions. None of this is present in the source
  repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..Q seeds reproducible; that the
  non-chosen X15 slot is not multiplied (normalization may rescale it);
  that the expected choices can be computed from the pre-forward pads
  and contribution chain values; that A..Q choose the chosen path and
  O chooses P over X15; that A..R observe the chosen `Answered` hops;
  that the response is eighteen contributions with R's answer and X15
  absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a dead non-chosen at O only or at multiple
  positions in the long chain; and whether the source repo should adopt
  the pattern. No test/engine/server/client/database was run.

## Change since 0441

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0442 documents the
seventeenth-choice chain with a middle dead non-chosen at O, extending
0441 from sixteen choices/M to seventeen choices/O. 0441's next
investigation named a longer chain, another classification at another
position, or an adopted client-policy implementation; this takes the
longer-chain/dead-non-chosen branch. It does not supersede
0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/
0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441. The
source repository is not modified; no test/engine/server/client/
database was run.

## Next investigation

Named next file/symbol: an eighteenth-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, a dead non-chosen neighbor at another position, or a
client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain/
classification cases and the test-only `decide`/`Action`/stub transport
for the policy case. The seventeenth-choice dead non-chosen design is
closed as documentation; the next mechanism is a longer chain, another
classification at another position, or an adopted client-policy
implementation.
