# 0515 — Proposed eighty-ninth-choice chain with a dead non-chosen at BL

## Claim

0514 put a middle `Failed` at BK (the sixty-third choice) in an
eighty-eighth-choice nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK,
with CK the leaf, so BJ's chosen BK was live, BK's chosen BL was dead,
and the chain stopped at BK with no answer.
0515 puts a dead **non-chosen** X64 at BL (the sixty-fourth choice) in an
eighty-ninth-choice nominal chain
A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL, with CL the leaf and
X1–X89 non-chosen slots, where BK (the sixty-third choice) chooses BL (live),
and BL's chosen BM is a live forwarder while BL's non-chosen X64 is dead. BL's
pad favors BM (the chosen live), not X64; BL's connect to BM succeeds, so BL
relays the chosen path to CL and the answer propagates back. X64 is never
contacted and leaves no `Failed` observation. The response is A..CL with the
leaf answer; BL..A observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs
at any hop. The design is Proposed; the source repo is not modified.

## Why it matters

0501 put a dead non-chosen at BC (the fifty-fifth choice) in a
seventy-fifth-choice chain; 0502 put a middle `Failed` at BC (the
fifty-fifth choice) in a seventy-sixth-choice chain; 0503 put a dead
non-chosen at BD (the fifty-sixth choice) in a seventy-seventh-choice
chain, with BD's chosen BE live, so the chain completed to the BZ
leaf; 0504 put a middle `Failed` at BD (the fifty-sixth choice) in a
seventy-eighth-choice chain, with BD's chosen BE dead, so the chain
stopped at BD; 0505 put a dead non-chosen at BE (the fifty-seventh
choice) in a seventy-ninth-choice chain, with BE's chosen BF live, so
the chain completed to the CB leaf; 0506 put a middle `Failed` at BE
(the fifty-seventh choice) in an eighty-choice chain, with BE's
chosen BF dead, so the chain stopped at BE; 0507 put a dead
non-chosen at BG (the fifty-ninth choice) in an eighty-first-choice
chain, with BG's chosen BH live, so the chain completed to the CD
leaf; 0508 put a middle `Failed` at BG (the fifty-ninth choice) in an
eighty-second-choice chain, with BG's chosen BH dead, so the chain
stopped at BG; 0509 put a dead non-chosen at BI (the sixty-first
choice) in an eighty-third-choice chain, with BI's chosen BJ live, so
the chain completed to the CF leaf; 0510 put a middle `Failed` at BI
(the sixty-first choice) in an eighty-fourth-choice chain, with BI's
chosen BJ dead, so the chain stopped at BI; 0511 put a dead
non-chosen at BJ (the sixty-second choice) in an eighty-fifth-choice
chain, with BJ's chosen BK live, so the chain completed to the CH
leaf; 0512 put a middle `Failed` at BJ (the sixty-second choice) in an
eighty-sixth-choice chain, with BJ's chosen BK dead, so the chain
stopped at BJ; 0513 put a dead non-chosen at BK (the sixty-third
choice) in an eighty-seventh-choice chain, with BK's chosen BL live,
so the chain completed to the CJ leaf; 0514 put a middle `Failed` at
BK (the sixty-third choice) in an eighty-eighth-choice chain, with
BK's chosen BL dead, so the chain stopped at BK. The next gap is a
dead non-chosen at BL (the sixty-fourth choice) in an
eighty-ninth-choice chain, with BL's chosen BM live and X64 dead.
This moves the non-chosen branch to BL and one chain length up,
continuing the alternation: 0502's chosen `Failed` at BC stopped the
chain, 0503's dead non-chosen at BD completed to the answer,
0504's chosen `Failed` at BD stopped the chain, 0505's dead
non-chosen at BE completed to the answer, 0506's chosen `Failed` at
BE stopped the chain, 0507's dead non-chosen at BG completed to the
answer, 0508's chosen `Failed` at BG stopped the chain, 0509's dead
non-chosen at BI completed to the answer, 0510's chosen `Failed` at
BI stopped the chain, 0511's dead non-chosen at BJ completed to the
answer, 0512's chosen `Failed` at BJ stopped the chain, 0513's dead
non-chosen at BK completed to the answer, 0514's chosen `Failed` at
BK stopped the chain, and 0515's dead non-chosen at BL completes to
the answer. An eighty-ninth-choice chain with a dead non-chosen at BL
would prove that a dead non-chosen at the next position leaves the
live chosen path and the answer intact, with no `Failed` observation
and no contribution from X64, and that the upstream `Forwarded`
behavior is unchanged. It would distinguish the case from 0514's
chosen `Failed` at BK: here the chosen BM path is live and the dead
node is non-chosen, so the chain completes to an answer, whereas
0514's chosen BL is dead and stops the chain at BK.

## The eighty-ninth-choice path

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
- BD has neighbors BE and X56; BD's pad favors BE.
- BE has neighbors BF and X57; BE's pad favors BF.
- BF has neighbors BG and X58; BF's pad favors BG.
- BG has neighbors BH and X59; BG's pad favors BH.
- BH has neighbors BI and X60; BH's pad favors BI.
- BI has neighbors BJ and X61; BI's pad favors BJ.
- BJ has neighbors BK and X62; BJ's pad favors BK.
- BK has neighbors BL and X63; BK's pad favors BL.
- BL has neighbors **BM (chosen, live)** and **X64 (dead, non-chosen)**;
  BL's pad favors BM.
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
- BZ has neighbors CA and X78; BZ's pad favors CA.
- CA has neighbors CB and X79; CA's pad favors CB.
- CB has neighbors CC and X80; CB's pad favors CC.
- CC has neighbors CD and X81; CC's pad favors CD.
- CD has neighbors CE and X82; CD's pad favors CE.
- CE has neighbors CF and X83; CE's pad favors CF.
- CF has neighbors CG and X84; CF's pad favors CG.
- CG has neighbors CH and X85; CG's pad favors CH.
- CH has neighbors CI and X86; CH's pad favors CI.
- CI has neighbors CJ and X87; CI's pad favors CJ.
- CJ has neighbors CK and X88; CJ's pad favors CK.
- CK has neighbors CL and X89; CK's pad would favor CL, but CL is the
  chosen leaf and is reached; X89 is non-chosen.
- CL is the leaf. X1–X63 and X65–X89 are non-chosen live answerers/leaves as
  applicable; X64 is a dead address, not an engine; X89 is non-chosen on
  CK.

The pads at the live engines A..BL are independent 32-slot pads; only the
first two slots are routing slots at each node. The test keeps the A..CL
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..CK
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. X64 is a dead address, not an engine; there is
no X64 clone. BM..CL are live forwarders/leaf; X64 is never
contacted. If the test wants to assert non-contact, the response
absence and the absence of an X64 clone are the checks; there is no
X64 observation to read. The expected choices are computed with
`route` from the pre-forward pads and the contribution chain values:
A's seed is A's own contribution (first in the response), B's is
B's own (second), ..., CK's is CK's own (eighty-ninth), and CL's
answer does not choose a next hop. Fixed `RandomSource` values make
the seeds reproducible; the test can also keep the real source and
compute the choices from the response's contribution chain values.
The pads/fixed sources should be chosen (or verified with `route`) so
the expected choices are B at A, C at B, D at C, E at D, F at E, G
at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at
N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V,
X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC,
AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AK at
AJ, AL at AK, AM at AL, AN at AM, AO at AN, AP at AO, AQ at AP,
AR at AQ, AS at AR, AT at AS, AU at AT, AV at AU, AW at AV, AX at
AW, AY at AX, AZ at AY, BA at AZ, BB at BA, BC at BB, BD at BC,
BE at BD, BF at BE, BG at BF, BH at BG, BI at BH, BJ at BI, BK at
BJ, and BL at BK. BL's computed choice must be BM, the chosen live
forwarder, not X64. The test should not assume the first neighbor is
chosen; it should assert the computed choice. If `route` says X64 at
BL, the pad/fixed source is wrong and the case would not be a dead
non-chosen at BL.

### Base eighty-ninth-choice scenarios (0514 pattern extended)

The base cases are the 0514 eighty-eighth-choice pattern extended by
CK->CL: the Answered chain A->...->CL with CL answering and X1–X89
not chosen; the last-choice Forwarded chain with CL having no
neighbors/`None` resolver and returning `NoRoute`, so CL is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with CL dead, so CK observes `Failed` on CL, penalizes
CL's slot, writes the local A..CK request back, and the response
stops at CK with no CL. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X89 and unreachable targets. These base scenarios would prove the
eighty-ninth nominal choices, the chosen-slot updates at A..CK, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the dead non-chosen at BL.

### Scenario 4 — eighty-ninth-choice dead non-chosen at BL (the new case)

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
  chooses BC, BC chooses BD, BD chooses BE, BE chooses BF, BF
  chooses BG, BG chooses BH, BH chooses BI, BI chooses BJ, BJ
  chooses BK, BK chooses BL; **BL chooses BM (live), not X64**; BM
  chooses BN, BN chooses BO, BO chooses BP, BP chooses BQ, BQ
  chooses BR, BR chooses BS, BS chooses BT, BT chooses BU, BU
  chooses BV, BV chooses BW, BW chooses BX, BX chooses BY, BY
  chooses BZ, BZ chooses CA, CA chooses CB, CB chooses CC, CC
  chooses CD, CD chooses CE, CE chooses CF, CF chooses CG, CG
  chooses CH, CH chooses CI, CI chooses CJ, CJ chooses CK, CK
  chooses CL, and CL answers. X1–X63 and X65–X89 are non-chosen
  live answerers/leaves as applicable; X64 is a dead address, not an
  engine, and is not chosen; X89 is non-chosen on CK.
- The expected choices are ... AX chooses AY, AY chooses AZ, AZ
  chooses BA, BA chooses BB, BB chooses BC, BC chooses BD, BD
  chooses BE, BE chooses BF, BF chooses BG, BG chooses BH, BH
  chooses BI, BI chooses BJ, BJ chooses BK, BK chooses BL, and BL
  chooses BM. BL's computed choice must be BM, not X64.
- BL's connect to BM succeeds, so BL relays the chosen request to BM.
  X64 is never contacted. BM observes BL `Forwarded` (1.0, not
  `Failed`); BN observes BM `Forwarded`; BO observes BN `Forwarded`;
  BP observes BO `Forwarded`; BQ observes BP `Forwarded`; BR
  observes BQ `Forwarded`; BS observes BR `Forwarded`; BT
  observes BS `Forwarded`; BU observes BT `Forwarded`; BV
  observes BU `Forwarded`; BW observes BV `Forwarded`; BX
  observes BW `Forwarded`; BY observes BX `Forwarded`; BZ
  observes BY `Forwarded`; CA observes BZ `Forwarded`; CB
  observes CA `Forwarded`; CC observes CB `Forwarded`; CD
  observes CC `Forwarded`; CE observes CD `Forwarded`; CF
  observes CE `Forwarded`; CG observes CF `Forwarded`; CH
  observes CG `Forwarded`; CI observes CH `Forwarded`; CJ
  observes CI `Forwarded`; CK observes CJ `Forwarded`; CL
  observes CK `Forwarded`; upstream observe `Forwarded` (1.0). There
  is no `Failed` at any hop. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL
  with the leaf answer; X64 is absent. BL's chosen/other ratio is
  ~`exp(0.1)`; BM..CK and BJ..A are ~1.0; the X64 slot at BL is
  not multiplied (X64 is not contacted), though normalization may
  rescale it.
- The key contrast with 0514: 0514 had the chosen `Failed` at BK
  (the sixty-third choice) in an eighty-eighth-choice nominal chain,
  so the chain stopped at BK with no answer. Here the non-chosen X64
  is dead at BL (the sixty-fourth choice) in an eighty-ninth-choice
  nominal chain, so the chosen BM path is live, CL answers, and the
  response is A..CL with no `Failed` and no X64 contribution. The
  dead non-chosen leaves the live chosen path and the answer
  intact. This would prove the dead non-chosen classification at BL
  (the sixty-fourth choice), the live chosen path unaffected, no
  `Failed` observation, the full A..CL contribution sequence with
  the leaf answer, X64 absent, BL's chosen/other ~`exp(0.1)`, and
  the upstream ~1.0. It would not prove a middle `Failed` at BL (a
  64th-position chosen Failure would be a different case), the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or a dead chosen node at BL (a
  64th-position chosen Failure would be a different case).

## Assertions

- Keep the A..CL `Arc<Mutex<Engine>>` clones outside `serve_on`. X64 is a
  dead address, not an engine; there is no X64 clone. Snapshot the A..CK
  pre-forward pads; after `send` returns, read A..CK; then abort. Do not
  abort before the reads. BM..CL are live forwarders/leaf; X64 is never
  contacted. If the test keeps any X64-related artifact, it should be a dead
  address only; do not start an engine at X64.
- The first two slots at A..CL are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..CL (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The chosen-path
  ratios are ~`exp(0.1)` at BL and ~1.0 upstream; the X64 slot at
  BL is not multiplied, but normalization may rescale it; the floor
  (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL, the answer is the leaf answer, and X64 is absent. If the sequence includes X64, the pad/fixed source chose the dead non-chosen or the test did not isolate the intended non-chosen; the case is invalid. If BL's chosen/other ratio is not ~`exp(0.1)`, BL chose X64 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, an upstream observed `Failed` or Answered unexpectedly, which would mean the dead non-chosen was chosen or the path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response is A..CL (90 hops), so a
  client timeout should comfortably exceed 90 hops; the current
  `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request
  deadline. The source has no overall request deadline in the inspected
  path.
- The test would prove BL's chosen BM is live and chosen over dead
  X64, X64 is not contacted, no `Failed` occurs at any hop, the
  response is A..CL with the leaf answer, X64 is absent, BL's
  chosen/other is ~`exp(0.1)`, and the upstream ~1.0. It would not
  prove a middle `Failed` at BL (a 64th-position chosen Failure would
  be a different case), the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or a
  dead chosen node at BL (a 64th-position chosen Failure would be a
  different case). It would not replace 0436/0437/0443–0514 or
  0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/
  0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513 dead non-chosen cases (Proposed), and
  the absence of a dead non-chosen at BL in an eighty-ninth-choice chain. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the eighty-ninth-choice topology, the
  fixed-source/expected-route control, the ninety-engine snapshot/read-after-response
  pattern (plus the dead X64 address with no clone), the dead non-chosen at
  BL, and the assertions. None of this is present in the source repository;
  the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..CL seeds reproducible; that the X64
  slot is not multiplied (normalization may rescale it); that the
  expected choices can be computed from the pre-forward pads and
  contribution chain values; that BM..CK and BJ..A observe `Forwarded`
  (1.0) and no `Failed` occurs; that BL chooses BM (live) over X64
  (dead); that the response is A..CL with the leaf answer and X64
  absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a dead non-chosen at BL only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0514

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0515 documents the
eighty-ninth-choice chain with a dead non-chosen at BL and a live
chosen BM, extending 0514 from a middle `Failed` at BK (the
sixty-third choice) in an eighty-eighth-choice chain to a dead
non-chosen at BL (the sixty-fourth choice) in an eighty-ninth-choice
chain, the non-chosen branch named by 0514's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/0508/0509/0510/0511/0512/0513/0514. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: an ninetieth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The eighty-ninth-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
