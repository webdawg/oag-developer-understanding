# 0441 — Proposed sixteenth-choice chain with a middle dead non-chosen

## Claim

0439 put a dead non-chosen neighbor at the origin; 0440 put one at a
middle position in a short A->B->C->D chain. The next gap is the same
distinction in a **long chain**: a sixteenth-choice chain
A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q, with Q the leaf
and X1–X16 non-chosen answerers, where **M (the thirteenth choice)**
neighbors N (the chosen live forwarder to O) and X13 (a dead
non-chosen). M's pad favors N; M never contacts X13; the chosen path
A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q is active and Q answers. The
response is A..P/Q with Q's answer and no X13. The design is Proposed;
the source repo is not modified.

## Why it matters

0439 and 0440 proved that a dead non-chosen neighbor is not contacted
and receives no `Failed` observation, at the origin and at a middle
position in a short chain. They did not show the avoidance is stable
in a long chain, where every node's chosen/other ratio and the
non-chosen non-contact must hold at the same time. A sixteenth-choice
chain with a dead non-chosen at M would prove the avoidance is a
property of the choice at M, not an artifact of a short chain: the
origin and every upstream/downstream node observe the chosen `Answered`
hops, M observes N `Answered` and does not contact X13, and the
response includes the full A..P/Q chain and Q's answer.

It also distinguishes the case from 0415's dead **chosen** neighbor
and from the 0429–0437 middle-`Failed` scenarios, where the chosen
dead forwarder stops the chain. Here X13 is non-chosen and dead, so
the chain does not stop; it continues through N/O/P/Q. The 0420–0437
chain designs used live non-chosen answerers or forwarder subtrees;
this is the stronger dead non-chosen form in a long chain.

## The sixteenth-choice path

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
- M has neighbors N and **X13 (dead)**; M's pad favors N.
- N has neighbors O and X14; N's pad favors O.
- O has neighbors P and X15; O's pad favors P.
- P has neighbors Q and X16; P's pad favors Q.
- Q is the live leaf and answers `"answer-from-q"`.
- X1–X12 and X14–X16 are non-chosen live answerers/leaves as
  applicable; X13 is a dead address, not an engine.

The pads at A..P are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..Q
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..P
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. Q's pad can be snapshotted too, but Q has no
neighbors and answers, so its pad is not routing-relevant. X13 is not
an engine; it is only a dead address in M's neighbor list.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is A's own
contribution (first in the response), B's is B's own (second), ..., M's
is M's own (thirteenth), N's is N's own (fourteenth), O's is O's own
(fifteenth), and P's is P's own (sixteenth). Fixed `RandomSource`
values make the seeds reproducible; the test can also keep the real
source and compute the choices from the response's contribution chain
values. The pads/fixed sources should be chosen (or verified with
`route`) so the expected choices are B at A, C at B, D at C, E at D,
F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at
M, O at N, P at O, and Q at P. The test should not assume the first
neighbor is chosen; it should assert the computed choice. If `route`
says X13 at M, the pad/fixed source is wrong and the case would not
be a dead non-chosen avoidance.

### Base sixteenth-choice scenarios (0437 pattern extended)

The base cases are the 0437 fifteenth-choice pattern extended by
P->Q: the Answered chain A->...->Q with Q answering and X1–X16 not
chosen; the last-choice Forwarded chain with Q having no
neighbors/`None` resolver and returning `NoRoute`, so Q is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with Q dead, so P observes `Failed` on Q, penalizes Q's
slot, writes the local A..P request back, and the response stops at P
with no Q. The base chosen/other ratios are ~exp(0.1) for Answered,
~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with
the upstream ~1.0. The base assertions are the response answer, the
contribution sequence, and the absence of X1–X16 and unreachable
targets. These base scenarios would prove the sixteen choices, the
chosen-slot updates at A..P, and the last-choice classification plus
the upstream `Forwarded` no-ops; they do not close the middle dead
non-chosen at M.

### Scenario 4 — sixteenth-choice middle dead non-chosen at M (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M; **M chooses N, not X13**; N chooses O, O
  chooses P, P chooses Q. X1–X12 and X14–X16 are non-chosen live
  answerers/leaves; X13 is a dead address and is not contacted.
- The expected choices are ... L chooses M, and M chooses N. M's
  computed choice must be N, not X13.
- M's `forward_and_observe` to N reads N's response, which after N
  relays O/P/Q's answer carries `answer == "answer-from-q"`; it
  classifies N as `Answered`, calls `observe_hop(N, Answered)`, and
  relays. M's X13 slot is not multiplied because X13 was never
  contacted; normalization may rescale it. N's X14 slot is not
  multiplied (not chosen); O's X15 slot is not multiplied (not chosen);
  P's X16 slot is not multiplied (not chosen). The chosen/other ratios
  at A..P are ~exp(0.1) for their chosen slots; the non-chosen slots
  are not multiplied, though normalization can rescale them.
- The response to the client is the original request with seventeen
  contributions (A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q),
  `answer == "answer-from-q"`, and no X13. The observed hops are
  A->B, B->C, ..., L->M, M->N, N->O, O->P, P->Q, all `Answered`.
  M observed N `Answered`, so M's N slot gains `exp(HOP_STEP)`; M's
  X13 slot is not multiplied. The upstream A..L and downstream N/P
  chosen slots also gain `exp(HOP_STEP)` as the chosen path is
  answered. The floor (0.01) should not bind in these
  one-hop-per-node cases; floor/recovery belongs to 0407.
- The key contrast with 0439/0440: those cases had a dead non-chosen
  at the origin or at B in a short chain. Here the dead non-chosen is
  at M in a sixteenth-choice chain, and the chain continues through
  N/O/P/Q. The response has the full seventeen contributions and Q's
  answer; X13 is absent. The dead non-chosen does not stop the chain,
  and no node observes `Failed` for it.

## Assertions

- Keep the A..Q `Arc<Mutex<Engine>>` clones outside `serve_on`.
  Snapshot the A..P pre-forward pads; after `send` returns, read A..P
  (and Q if the test wants to assert Q's unchanged pad); then abort.
  Do not abort before the reads. X13 is a dead address, not an engine;
  there is no X13 clone.
- The first two slots at A..P are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..P (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Answered`
  ratios are `exp(0.1)`; the floor (0.01) should not bind; floor/
  recovery belongs to 0407.
- Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q,
  the answer is `"answer-from-q"`, and X13 is absent. If the sequence
  includes X13 or the answer is absent, the pad/fixed source did not
  choose N at M or Q at P and the case is invalid. If M's chosen/other
  ratio is not ~`exp(0.1)`, the dead X13 was contacted or the pad logic
  differs from the inspected source; stop and re-check the source, not
  the test's arithmetic. The same check applies at the other nodes for
  their chosen slots.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The chain is 16 choices deep, so a test
  timeout should be generous; the current `UPSTREAM_TIMEOUT` is 30s per
  connection/hop, not an overall request deadline. The source has no
  overall request deadline in the inspected path; the test should use a
  client timeout that comfortably exceeds 16 hops.
- The test would prove M chooses N over dead X13, X13 is not contacted
  and receives no `Failed` observation, the full A..P/Q chain is
  answered, the response has seventeen contributions and Q's answer,
  and the chosen/other ratios move on the chosen live hops. It would
  not prove a seventeenth-choice or longer chain, convergence/recovery
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or a dead chosen neighbor (0415/0429–0437 cover that). It
  would not replace 0439/0440 or the 0420–0437 chain designs.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0439/0440 dead non-chosen cases, the
  0415 single-dead-neighbor test (`socket.rs:798-837`), and the
  absence of a long-chain dead non-chosen vs live chosen forwarder
  test. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the sixteenth-choice topology, the
  fixed-source/expected-route control, the seventeen-engine
  snapshot/read-after-response pattern, the middle dead non-chosen
  case, and the assertions. None of this is present in the source
  repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..P seeds reproducible; that the
  non-chosen X13 slot is not multiplied (normalization may rescale it);
  that the expected choices can be computed from the pre-forward pads
  and contribution chain values; that A..P choose the chosen path and
  M chooses N over X13; that A..Q observe the chosen `Answered` hops;
  that the response is seventeen contributions with Q's answer and X13
  absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a dead non-chosen at M only or at multiple
  positions in the long chain; and whether the source repo should adopt
  the pattern. No test/engine/server/client/database was run.

## Change since 0440

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0441 documents the
sixteenth-choice chain with a middle dead non-chosen at M, extending
0440 from a short chain to a long chain. 0440's next investigation
named a longer chain, another classification at another position, or an
adopted client-policy implementation; this takes the longer-chain branch
with the dead non-chosen classification. It does not supersede
0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/
0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440. The source
repository is not modified; no test/engine/server/client/database was
run.

## Next investigation

Named next file/symbol: a seventeenth-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, a dead non-chosen neighbor at another position, or a
client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain/
classification cases and the test-only `decide`/`Action`/stub transport
for the policy case. The sixteenth-choice dead non-chosen design is
closed as documentation; the next mechanism is a longer chain, another
classification at another position, or an adopted client-policy
implementation.
