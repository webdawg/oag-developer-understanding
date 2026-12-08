# 0452 — Proposed twenty-sixth-choice chain with a middle dead non-chosen at X

## Claim

0451 proved a middle dead non-chosen at W (the twenty-third choice) in
a twenty-fifth-choice chain A->B->...->Y->Z. 0442 proved one at O (the
fifteenth choice) in a seventeenth-choice chain. The next gap is the
same distinction one position later in a longer chain: a **twenty-sixth-
choice chain** A->B->...->Z->AA, with AA the leaf and X1–X26 non-chosen
answerers, where **X (the twenty-fourth choice)** neighbors Y (the
chosen live forwarder to Z) and X24 (a dead non-chosen). X's pad favors
Y; X never contacts X24; the chosen path
A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA is active and AA
answers. The response is A..AA with AA's answer and no X24. The design
is Proposed; the source repo is not modified.

## Why it matters

0439 and 0440 proved the dead non-chosen avoidance at the origin and
at a middle position in a short chain; 0441 proved it at M (the
thirteenth choice) in a sixteen-choice chain; 0442 proved it at O (the
fifteenth choice) in a seventeen-choice chain; 0451 proved it at W (the
twenty-third choice) in a twenty-fifth-choice chain. They did not show
the avoidance at the twenty-fourth choice in a twenty-sixth-choice
chain. A twenty-sixth-choice chain with a dead non-chosen at X would
prove the avoidance is stable as the chain lengthens and as the dead
non-chosen moves deeper: the origin and every upstream/downstream node
observe the chosen `Answered` hops, X observes Y `Answered` and does
not contact X24, and the response includes the full A..AA chain and
AA's answer.

It also distinguishes the case from 0415's dead **chosen** neighbor
and from the 0429–0450 middle-`Failed` scenarios, where the chosen
dead forwarder stops the chain. Here X24 is non-chosen and dead, so
the chain does not stop; it continues through Y/Z/AA. The 0420–0437
chain designs used live non-chosen answerers or forwarder subtrees;
0441 used a dead non-chosen at M in a sixteen-choice chain; 0442 used
one at O in a seventeen-choice chain; 0451 used one at W in a
twenty-fifth-choice chain; this is the later-position dead non-chosen
in a twenty-sixth-choice chain.

## The twenty-sixth-choice path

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
- V has neighbors W and X22; V's pad favors W.
- W has neighbors X and X23; W's pad favors X.
- X has neighbors **Y (live)** and **X24 (dead)**; X's pad favors Y.
- Y has neighbors Z and X25; Y's pad favors Z.
- Z has neighbors AA and X26; Z's pad favors AA.
- AA is the live leaf and answers `"answer-from-aa"`.
- X1–X23 and X25–X26 are non-chosen live answerers/leaves as
  applicable; X24 is a dead address, not an engine.

The pads at A..Z are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..AA
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..X
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. AA's pad can be snapshotted too, but AA has no
neighbors and answers, so its pad is not routing-relevant. X24 is not
an engine; it is only a dead address in X's neighbor list.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is A's own
contribution (first in the response), B's is B's own (second), ...,
X's is X's own (twenty-fourth), Y's is Y's own (twenty-fifth), Z's is
Z's own (twenty-sixth), and AA has no forwarding choice. Fixed
`RandomSource` values make the seeds reproducible; the test can also
keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B,
D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J,
L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R,
T at S, U at T, V at U, W at V, X at W, Y at X, and AA at Z. The test
should not assume the first neighbor is chosen; it should assert the
computed choice. If `route` says X24 at X, the pad/fixed source is
wrong and the case would not be a dead non-chosen avoidance.

### Base twenty-sixth-choice scenarios (0451 pattern extended)

The base cases are the 0451 twenty-fifth-choice pattern extended by
Z->AA: the Answered chain A->...->AA with AA answering and X1–X26 not
chosen; the last-choice Forwarded chain with AA having no
neighbors/`None` resolver and returning `NoRoute`, so AA is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with AA dead, so Z observes `Failed` on AA, penalizes AA's
slot, writes the local A..Z request back, and the response stops at Z
with no AA. The base chosen/other ratios are ~exp(0.1) for Answered,
~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with
the upstream ~1.0. The base assertions are the response answer, the
contribution sequence, and the absence of X1–X26 and unreachable
targets. These base scenarios would prove the twenty-six choices, the
chosen-slot updates at A..Z, and the last-choice classification plus
the upstream `Forwarded` no-ops; they do not close the middle dead
non-chosen at X.

### Scenario 4 — twenty-sixth-choice middle dead non-chosen at X (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U,
  U chooses V, V chooses W, W chooses X; **X chooses Y, not X24**;
  Y chooses Z, Z chooses AA; AA answers. X1–X23 and X25–X26 are
  non-chosen live answerers/leaves; X24 is dead and is not contacted.
- The expected choices are ... W chooses X, and X chooses Y. X's
  computed choice must be Y, not X24.
- X's `forward_and_observe` to Y reads Y's response, which after Y/Z/AA
  carries `answer == "answer-from-aa"`; it classifies Y as `Answered`,
  calls `observe_hop(Y, Answered)`, and relays. X's X24 slot is not
  multiplied because X24 was never contacted; normalization may
  rescale it. Y's X25 slot is not multiplied (not chosen); Z's X26
  slot is not multiplied (not chosen). The chosen/other ratios at
  A..Z are ~exp(0.1) for their chosen slots; the non-chosen slots are
  not multiplied, though normalization can rescale them.
- The response to the client is the original request with twenty-seven
  contributions (A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA),
  `answer == "answer-from-aa"`, and no X24. The observed hops are the
  chosen path only; X's X24 slot is not multiplied and no X24
  contribution appears. No `Failed` is observed at any hop, because
  the dead X24 was never contacted. The response is the full chain,
  so the chain did not stop at the dead non-chosen.
- The key contrast with 0451: 0451 had a dead non-chosen at W (the
  twenty-third choice) in a twenty-fifth-choice chain. Here the dead
  non-chosen is at X (the twenty-fourth choice) in a twenty-sixth-choice
  chain. The response is the full A..AA chain with AA's answer; X24 is
  absent; there is no `Failed`. This would prove the dead non-chosen
  avoidance at the next position in a longer chain, the chosen path's
  completion, the absence of a `Failed` at any hop, and the X24
  non-contact/non-multiplication. It would not prove a dead
  non-chosen at another position, a middle `Failed`, a twenty-seventh-
  choice or longer chain, convergence/recovery (0407), pad persistence,
  or the client policy (0417/0419/0422/0424/0426). It would not
  replace 0441/0442/0451 or 0443–0450.

## Assertions

- Keep the A..AA `Arc<Mutex<Engine>>` clones outside `serve_on`. X24 is a
  dead address, not an engine; there is no X24 clone. Snapshot the
  A..X pre-forward pads (and optionally AA's pad); after `send` returns,
  read the A..X pads; then abort. Do not abort before the reads. If the
  test wants to assert non-contact, it can keep an X24 clone outside
  only if the dead address is actually an engine; otherwise X24 is
  just an address and the response absence is the main check.
- The first two slots at A..Z are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..Z (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Answered`
  chosen/other ratios are ~exp(0.1); the upstream ratios are ~1.0
  (the chosen path is `Answered` at every hop); the floor (0.01)
  should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA, the answer is
  `"answer-from-aa"`, and X24 is absent. If the sequence includes X24,
  the pad/fixed source did not choose the intended live Y or the test
  did not isolate the intended non-chosen; the case is invalid. If
  X's chosen/other ratio is not ~exp(0.1), the live Y was not the
  chosen neighbor or the pad logic differs from the inspected source;
  stop and re-check the source, not the test's arithmetic. If any
  upstream ratio is not ~1.0, an upstream observed `Failed` or a
  different classification instead of the expected `Answered`, which
  would mean the dead X24 was contacted or the path differs from the
  inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response is a 26-hop answered path,
  so a client timeout should comfortably exceed 26 hops; the current
  `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request
  deadline. The source has no overall request deadline in the inspected
  path.
- The test would prove X chooses live Y over dead X24, X24 is not
  contacted and receives no `Failed` observation, the chosen path
  A..AA answers, the response is A..AA with AA's answer and no X24,
  X's chosen/other is ~exp(0.1) with the X24 slot not multiplied
  (normalization may rescale it), and the upstream ~1.0. It would not
  prove a dead non-chosen at another position, a middle `Failed`, a
  twenty-seventh-choice or longer chain, convergence/recovery (0407),
  pad persistence, the client policy (0417/0419/0422/0424/0426), or a
  dead **chosen** neighbor (0415 covers the origin; the 0429–0450
  middle-`Failed` designs cover chosen dead forwarders at later
  positions). It would not replace 0441/0442/0451 or 0443–0450.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0441/0442/0451 dead non-chosen cases
  (Proposed, not current source tests), and the absence of a
  twenty-sixth-choice middle dead non-chosen at X. The 0420–0437
  chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the twenty-sixth-choice topology, the
  fixed-source/expected-route control, the twenty-six-engine
  snapshot/read-after-response pattern (the A..AA clones outside; X24
  is a dead address, not an engine), the dead non-chosen at X, and
  the assertions. None of this is present in the source repository;
  the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..AA seeds reproducible; that the
  non-chosen X24 slot is not multiplied (normalization may rescale it);
  that the expected choices can be computed from the pre-forward pads
  and contribution chain values; that W..Z choose the chosen path and
  X chooses Y (live) over X24 (dead); that X observes `Answered` on Y
  and every upstream observes `Answered`; that the response is A..AA
  with AA's answer and no X24; and that the scenario is deterministic
  with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a dead non-chosen at X only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0451

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0452 documents the
twenty-sixth-choice chain with a middle dead non-chosen at X (X24
dead; the chosen path Y/Z/AA live). It extends 0451 from a dead
non-chosen at W (the twenty-third choice) in a twenty-fifth-choice
chain to a dead non-chosen at X (the twenty-fourth choice) in a
twenty-sixth-choice chain, the later-position dead non-chosen branch
named by 0451's next investigation. It does not supersede 0413/0416/
0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/
0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/
0445/0446/0447/0448/0449/0450/0451. The source repository is not
modified; no test/engine/server/client/database was run.

## Next investigation

Named next file/symbol: a twenty-seventh-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, a dead non-chosen neighbor at another position, or a
client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain/
classification cases and the test-only `decide`/`Action`/stub transport
for the policy case. The twenty-sixth-choice dead non-chosen design is
closed as documentation; the next mechanism is a longer chain, another
classification at another position, or an adopted client-policy
implementation.
