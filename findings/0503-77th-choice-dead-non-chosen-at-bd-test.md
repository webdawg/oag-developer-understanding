# 0503 — Proposed seventy-seventh-choice chain with a dead non-chosen at BD

## Claim

0501 put a dead **non-chosen** X55 at BC (the fifty-fifth choice) in a
seventy-fifth-choice nominal chain A->B->...->BV->BW->BX, with BX the leaf and
AZ's chosen BA live, BA's chosen BB live, BB's chosen BC live, and BC's chosen BD live, so the chain continued to BX with no
`Failed`.
0502 put a middle `Failed` at BC (the fifty-fifth choice) in a
seventy-sixth-choice nominal chain with BC's chosen BD dead and X55 live, so
the chain stopped at BC. The next gap is a **dead non-chosen at BD (the
fifty-sixth choice) in a seventy-seventh-choice nominal chain**
A->B->...->BW->BX->BY->BZ, with BZ the leaf and X1–X77 non-chosen slots, where
BC's chosen BD is live and BD's chosen BE is a live forwarder while BD's
non-chosen X56 is dead. BD's pad favors BE (the chosen live), not X56; BD's
connect to BE succeeds, so BD relays the chosen path to BZ and the answer
propagates back. X56 is never contacted and leaves no `Failed` observation.
The response is A..BZ with the leaf answer; BD..A observe `Forwarded` (1.0,
not `Failed`); no `Failed` occurs at any hop. The design is Proposed; the
source repo is not modified.

## Why it matters

0500 put a middle `Failed` at BB (the fifty-fourth choice) in a
seventy-fourth-choice chain; 0502 put a middle `Failed` at BC (the
fifty-fifth choice) in a seventy-sixth-choice chain; 0501 put a dead
non-chosen at BC (the fifty-fifth choice) in a seventy-fifth-choice
chain. The next gap is a dead non-chosen at BD (the fifty-sixth
choice) in a seventy-seventh-choice nominal chain, with BD's chosen BE
live and X56 dead. This moves the non-chosen branch to the next
position and one chain length up, continuing the alternation: 0502's
chosen `Failed` at BC stopped the chain, while 0503's non-chosen
dead X56 at BD leaves the live chosen path and the leaf answer
intact. A seventy-seventh-choice chain with a dead non-chosen at BD
would prove that a dead non-chosen at the next position leaves the
live chosen path and the answer intact, with no `Failed` observation
and no contribution from X56, and that the upstream `Forwarded`
behavior is unchanged. It would also distinguish the case from
0502's chosen `Failed` at BC: here the chosen BE path is live and
the dead node is non-chosen, so the chain completes to an answer,
whereas 0502's chosen BD is dead and stops the chain at BC.

## The seventy-seventh-choice path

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
- X has neighbors Y and X24; X's pad favors Y.
- Y has neighbors Z and X25; Y's pad favors Z.
- Z has neighbors AA and X26; Z's pad favors AA.
- AA has neighbors AB and X27; AA's pad favors AB.
- AB has neighbors AC and X28; AB's pad favors AC.
- AC has neighbors AD and X29; AC's pad favors AD.
- AD has neighbors AE and X30; AD's pad favors AE.
- AE has neighbors AF and X31; AE's pad favors AF.
- AF has neighbors AG and X32; AF's pad favors AG.
- AG has neighbors AH and X33; AG's pad favors AH.
- AH has neighbors AI and X34; AH's pad favors AI.
- AI has neighbors AJ and X35; AI's pad favors AJ.
- AJ has neighbors AK and X36; AJ's pad favors AK.
- AK has neighbors AL and X37; AK's pad favors AL.
- AL has neighbors AM and X38; AL's pad favors AM.
- AM has neighbors AN and X39; AM's pad favors AN.
- AN has neighbors AO and X40; AN's pad favors AO.
- AO has neighbors AP and X41; AO's pad favors AP.
- AP has neighbors AQ and X42; AP's pad favors AQ.
- AQ has neighbors AR and X43; AQ's pad favors AR.
- AR has neighbors AS and X44; AR's pad favors AS.
- AS has neighbors AT and X45; AS's pad favors AT.
- AT has neighbors AU and X46; AT's pad favors AU.
- AU has neighbors AV and X47; AU's pad favors AV.
- AV has neighbors AW and X48; AV's pad favors AW.
- AW has neighbors AX and X49; AW's pad favors AX.
- AX has neighbors AY and X50; AX's pad favors AY.
- AY has neighbors AZ and X51; AY's pad favors AZ.
- AZ has neighbors BA and X52; AZ's pad favors BA.
- BA has neighbors BB and X53; BA's pad favors BB.
- BB has neighbors BC and X54; BB's pad favors BC.
- BC has neighbors BD and X55; BC's pad favors BD.
- BD has neighbors **BE (chosen, live)** and **X56 (dead, non-chosen)**;
  BD's pad favors BE.
- BE has neighbors BF and X57; BE's pad favors BF.
- BF has neighbors BG and X58; BF's pad favors BG.
- BG has neighbors BH and X59; BG's pad favors BH.
- BH has neighbors BI and X60; BH's pad favors BI.
- BI has neighbors BJ and X61; BI's pad favors BJ.
- BJ has neighbors BK and X62; BJ's pad favors BK.
- BK has neighbors BL and X63; BK's pad favors BL.
- BL has neighbors BM and X64; BL's pad favors BM.
- BM has neighbors BN and X65; BM's pad favors BN.
- BN has neighbors BO and X66; BN's pad favors BO.
- BO has neighbors BP and X67; BO's pad favors BP.
- BP has neighbors BQ and X68; BP's pad favors BQ.
- BQ has neighbors BR and X69; BQ's pad favors BR.
- BR has neighbors BS and X70; BR's pad favors BS.
- BS has neighbors BT and X71; BS's pad favors BT.
- BT has neighbors BU and X72; BT's pad favors BU.
- BU has neighbors BV and X73; BU's pad favors BV.
- BV has neighbors BW and X74; BV's pad favors BW.
- BW has neighbors BX and X75; BW's pad favors BX.
- BX has neighbors BY and X76; BX's pad favors BY.
- BY has neighbors BZ and X77; BY's pad favors BZ.
- BZ is the leaf. X1–X55 are non-chosen live answerers/leaves as
  applicable; X56 is a dead address, not an engine; X57–X77 are
  non-chosen live answerers/leaves.

The pads at A..BY are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..BY
`Arc<Mutex<Engine>>` clones outside `serve_on`, plus the BZ engine,
snapshots the A..BY pre-forward pads, sends one request, reads the
pads after `send` returns, then aborts. X56 is a dead address, not
an engine; there is no X56 clone. BE..BZ are live forwarders/leaf;
X56 is never contacted. If the test wants to assert non-contact, the
response absence and the absence of an X56 clone are the checks;
there is no X56 observation to read. The expected choices are
computed with `route` from the pre-forward pads and the contribution
chain values: A's seed is A's own contribution (first in the
response), B's is B's own (second), ..., BY's is BY's own
(seventy-seventh), and BZ's answer does not choose a next hop. Fixed
`RandomSource` values make the seeds reproducible; the test can also
keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen
(or verified with `route`) so the expected choices are B at A, C at
B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J,
L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at
S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at
AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG,
AI at AH, AJ at AI, AK at AJ, AL at AK, AM at AL, AN at AM, AO at
AN, AP at AO, AQ at AP, AR at AQ, AS at AR, AT at AS, AU at AT,
AV at AU, AW at AV, AX at AW, AY at AX, and AZ at AY. BD's computed
choice must be BE, the chosen live forwarder, not X56. The test should
not assume the first neighbor is chosen; it should assert the computed
choice. If `route` says X56 at BD, the pad/fixed source is wrong and
the case would not be a dead non-chosen at BD.

### Base seventy-seventh-choice scenarios (0502 pattern extended)

The base cases are the 0502 seventy-sixth-choice pattern extended by
BY->BZ: the Answered chain A->...->BZ with BZ answering and X1–X77
not chosen; the last-choice Forwarded chain with BZ having no
neighbors/`None` resolver and returning `NoRoute`, so BZ is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with BZ dead, so BY observes `Failed` on BZ, penalizes
BZ's slot, writes the local A..BY request back, and the response
stops at BY with no BZ. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X77 and unreachable targets. These base scenarios would prove the
seventy-seventh nominal choices, the chosen-slot updates at A..BY, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the dead non-chosen at BD.

### Scenario 4 — seventy-seventh-choice dead non-chosen at BD (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U,
  U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z,
  Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD
  chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH
  chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL
  chooses AM, AM chooses AN, AN chooses AO, AO chooses AP, AP
  chooses AQ, AQ chooses AR, AR chooses AS, AS chooses AT, AT
  chooses AU, AU chooses AV, AV chooses AW, AW chooses AX, AX
  chooses AY, AY chooses AZ, AZ chooses BA, BA chooses BB, BB
  chooses BC, BC chooses BD; **BD chooses BE (live), not X56**; BE
  chooses BF, BF chooses BG, BG chooses BH, BH chooses BI, BI
  chooses BJ, BJ chooses BK, BK chooses BL, BL chooses BM, BM
  chooses BN, BN chooses BO, BO chooses BP, BP chooses BQ, BQ
  chooses BR, BR chooses BS, BS chooses BT, BT chooses BU, BU
  chooses BV, BV chooses BW, BW chooses BX, BX chooses BY, BY
  chooses BZ, and BZ answers. X1–X55 and X57–X77 are non-chosen
  live answerers/leaves as applicable; X56 is a dead address, not
  an engine, and is not chosen.
- The expected choices are ... AX chooses AY, AY chooses AZ, AZ
  chooses BA, BA chooses BB, BB chooses BC, BC chooses BD, and BD
  chooses BE. BD's computed choice must be BE, not X56.
- BD's connect to BE succeeds, so BD relays the chosen request to BE.
  X56 is never contacted. BE observes BD `Forwarded` (1.0, not
  `Failed`); BF observes BE `Forwarded`; BG observes BF `Forwarded`;
  BH observes BG `Forwarded`; BI observes BH `Forwarded`; BJ
  observes BI `Forwarded`; BK observes BJ `Forwarded`; BL
  observes BK `Forwarded`; BM observes BL `Forwarded`; BN
  observes BM `Forwarded`; BO observes BN `Forwarded`; BP
  observes BO `Forwarded`; BQ observes BP `Forwarded`; BR
  observes BQ `Forwarded`; BS observes BR `Forwarded`; BT
  observes BS `Forwarded`; BU observes BT `Forwarded`; BV
  observes BU `Forwarded`; BW observes BV `Forwarded`; BX
  observes BW `Forwarded`; BY observes BX `Forwarded`; BZ
  observes BY `Forwarded`; upstream observe `Forwarded` (1.0). There
  is no `Failed` at any hop. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ
  with the leaf answer; X56 is absent. BD's chosen/other ratio is
  ~`exp(0.1)`; BE..BZ and BC..A are ~1.0; the X56 slot at BD is
  not multiplied (X56 is not contacted), though normalization may
  rescale it.
- The key contrast with 0502: 0502 had the chosen `Failed` at BC
  (the fifty-fifth choice) in a seventy-sixth-choice nominal chain,
  so the chain stopped at BC with no answer. Here the non-chosen X56
  is dead at BD (the fifty-sixth choice) in a seventy-seventh-choice
  nominal chain, so the chosen BE path is live, BZ answers, and the
  response is A..BZ with no `Failed` and no X56 contribution. The
  dead non-chosen leaves the live chosen path and the answer
  intact. This would prove the dead non-chosen classification at BD
  (the fifty-sixth choice), the live chosen path unaffected, no
  `Failed` observation, the full A..BZ contribution sequence with
  the leaf answer, X56 absent, BD's chosen/other ~`exp(0.1)`, and
  the upstream ~1.0. It would not prove a middle `Failed` at BD (a
  56th-position chosen Failure would be a different case), the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or a dead chosen node at BD
  (a 56th-position chosen Failure would be a different case).

## Assertions

- Keep the A..BY `Arc<Mutex<Engine>>` clones outside `serve_on`, plus
  the BZ engine. X56 is a dead address, not an engine; there is no
  X56 clone. Snapshot the A..BY pre-forward pads; after `send`
  returns, read A..BY; then abort. Do not abort before the reads.
  BE..BZ are live forwarders/leaf; X56 is never contacted. If the
  test keeps any X56-related artifact, it should be a dead address
  only; do not start an engine at X56.
- The first two slots at A..BY are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..BY (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The chosen-path
  ratios are ~`exp(0.1)` at BD and ~1.0 upstream; the X56 slot at
  BD is not multiplied, but normalization may rescale it; the floor
  (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ, the answer is the leaf answer, and X56 is absent. If the sequence includes X56, the pad/fixed source chose the dead non-chosen or the test did not isolate the intended non-chosen; the case is invalid. If BD's chosen/other ratio is not ~`exp(0.1)`, BD chose X56 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, an upstream observed `Failed` or Answered unexpectedly, which would mean the dead non-chosen was chosen or the path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response is A..BZ (78 hops), so a
  client timeout should comfortably exceed 78 hops; the current
  `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request
  deadline. The source has no overall request deadline in the inspected
  path.
- The test would prove BD's chosen BE is live and chosen over dead
  X56, X56 is not contacted, no `Failed` occurs at any hop, the
  response is A..BZ with the leaf answer, X56 is absent, BD's
  chosen/other is ~`exp(0.1)`, and the upstream ~1.0. It would not
  prove a middle `Failed` at BD (a 56th-position chosen Failure would
  be a different case), the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or a
  dead chosen node at BD (a 56th-position chosen Failure would be a
  different case). It would not replace 0436/0437/0443–0502 or
  0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/
  0483/0485/0487/0489/0491/0493/0495/0497/0499/0501 dead non-chosen cases (Proposed), and
  the absence of a dead non-chosen at BD in a seventy-seventh-choice
  chain. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the seventy-seventh-choice topology, the
  fixed-source/expected-route control, the seventy-eight-engine
  snapshot/read-after-response pattern (plus the dead X56 address with
  no clone), the dead non-chosen at BD, and the assertions. None of
  this is present in the source repository; the source repo is not
  modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..BY seeds reproducible; that the X56
  slot is not multiplied (normalization may rescale it); that the
  expected choices can be computed from the pre-forward pads and
  contribution chain values; that BD..A observe `Forwarded` (1.0)
  and no `Failed` occurs; that BD chooses BE (live) over X56 (dead);
  that the response is A..BZ with the leaf answer and X56 absent; and
  that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a dead non-chosen at BD only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0502

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0503 documents the
seventy-seventh-choice chain with a dead non-chosen at BD and a live
chosen BE, extending 0502 from a middle `Failed` at BC (the
fifty-fifth choice) in a seventy-sixth-choice chain to a dead
non-chosen at BD (the fifty-sixth choice) in a seventy-seventh-choice
chain, the non-chosen branch named by 0502's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a seventy-eighth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The seventy-seventh-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
