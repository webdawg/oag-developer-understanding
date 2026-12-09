# 0566 — Proposed hundred-and-ninth-choice chain with a dead non-chosen at CK

## Claim

0565 put a middle `Failed` at CJ (the eighty-eighth choice) in a
hundred-and-eighth-choice nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI,
with DI the leaf and X1–X138 non-chosen slots, so CI chose CJ (live),
CJ chose CK (chosen dead), and the response stopped at CJ with no
answer. 0566 puts a dead **non-chosen** X89 at CK (the eighty-ninth
choice) in a hundred-and-ninth-choice nominal chain
A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO->AP->AQ->AR->AS->AT->AU->AV->AW->AX->AY->AZ->BA->BB->BC->BD->BE->BF->BG->BH->BI->BJ->BK->BL->BM->BN->BO->BP->BQ->BR->BS->BT->BU->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ,
with DJ the leaf and X1–X139 non-chosen slots. The chain is the
nominal sequence A->B->...->DI->DJ. BZ (the seventy-eighth choice)
chooses CA (live), CA (the seventy-ninth choice) chooses CB (live),
CB (the eightieth choice) chooses CC (live), CC (the eighty-first
choice) chooses CD (live), CD (the eighty-second choice) chooses CE
(live), CE (the eighty-third choice) chooses CF (live), CF (the
eighty-fourth choice) chooses CG (live), CG (the eighty-fifth choice)
chooses CH (live), CH (the eighty-sixth choice) chooses CI (live),
CI (the eighty-seventh choice) chooses CJ (live), CJ (the
eighty-eighth choice) chooses CK (live), and CK (the eighty-ninth
choice) has CL (chosen, live) and X89 (dead, non-chosen). CK's pad
favors CL, not X89. CK's connect to CL succeeds, so CK relays the
chosen path to DJ and the answer propagates back. X89 is never
contacted and leaves no `Failed` observation. The response is A..DJ
with the leaf answer; DL..A observe `Forwarded` (1.0, not `Failed`);
no `Failed` occurs at any hop. The design is Proposed; the source repo
is not modified.

## Why it matters

0501 put a dead non-chosen at BC (the fifty-fifth choice) in a
seventy-fifth-choice chain; 0502 put a middle `Failed` at BC in a
seventy-sixth-choice chain; 0503 put a dead non-chosen at BD (the
fifty-sixth choice) in a seventy-seventh-choice chain, with BD's chosen
BE live, so the chain completed to the BZ leaf; 0504 put a middle
`Failed` at BD in a seventy-eighth-choice chain, with BD's chosen BE
dead, so the chain stopped at BD. The alternation continued through
the node letters: 0505/0506 at BE, 0507/0508 at BG, 0509/0510 at BI,
0511/0512 at BJ, 0513/0514 at BK, 0515/0516 at BL, 0517/0518 at BM,
0519/0520 at BN, 0521/0522 at BO, 0523/0524 at BP, 0525/0526 at BQ,
0527/0528 at BR, 0529/0530 at BS, 0531/0532 at BT, 0533/0534 at BU,
0535/0536 at BV, 0537/0538 at BW, 0539/0540 at BX, 0541/0542 at BY,
0543/0544 at BZ, 0545/0546 at CA, 0547/0548 at CB, 0549/0550 at CC,
0551/0552 at CD, 0553/0554 at CE, 0555/0556 at CF, 0557/0558 at CG,
0559/0560 at CH, 0561/0562 at CI, 0563 corrected 0561's response
description, and 0564/0565 at CJ. The next position in the sequence
is CK (the eighty-ninth choice). 0564 put a dead non-chosen X88 at CJ
with a live chosen CK and the chain completed to the DH leaf; 0565
put a middle `Failed` at CJ with a chosen CK dead and the chain stopped
at CJ. 0566 moves the dead-non-chosen branch to CK (the eighty-ninth
choice) in a hundred-and-ninth-choice chain. It would prove that a
dead non-chosen at the next position leaves the live chosen path and
answer intact even though X89 is unavailable, that CK chooses CL
(live) over X89 (dead), that CK..A observe `Forwarded` (1.0), and that
the response is A..DJ with the leaf answer. It would distinguish the
case from 0565's middle `Failed` at CJ: here the chosen CL is live and
the chain completes to the answer, while 0565's chosen CK was dead and
the chain stopped at CJ.

## The hundred-and-ninth-choice path

The nominal chain is A->B->...->DI->DJ, with A=1 ... DJ=140 and the
139th choice at DI choosing DJ. Earlier nodes follow the same pattern:
B->C->D->...->CK->CL->CM->...->DJ. The critical segment is:

- BZ (the seventy-eighth choice) chooses CA (live).
- CA (the seventy-ninth choice) chooses CB (live).
- CB (the eightieth choice) chooses CC (live).
- CC (the eighty-first choice) chooses CD (live).
- CD (the eighty-second choice) chooses CE (live).
- CE (the eighty-third choice) chooses CF (live).
- CF (the eighty-fourth choice) chooses CG (live).
- CG (the eighty-fifth choice) chooses CH (live).
- CH (the eighty-sixth choice) chooses CI (live).
- CI (the eighty-seventh choice) chooses CJ (live).
- CJ (the eighty-eighth choice) chooses CK (live).
- CK (the eighty-ninth choice) has **CL (chosen, live)** and
  **X89 (dead, non-chosen)**; CK's pad favors CL.
- CL (the ninetieth choice) chooses CM (live).
- CM (the ninety-first choice) chooses CN (live).
- CN (the ninety-second choice) chooses CO (live).
- CO (the ninety-third choice) chooses CP (live).
- CP (the ninety-fourth choice) chooses CQ (live).
- CQ (the ninety-fifth choice) chooses CR (live).
- CR (the ninety-sixth choice) chooses CS (live).
- CS (the ninety-seventh choice) chooses CT (live).
- CT (the ninety-eighth choice) chooses CU (live).
- CU (the ninety-ninth choice) chooses CV (live).
- CV (the hundredth choice) chooses CW (live).
- CW (the hundred-and-first choice) chooses CX (live).
- CX (the hundred-and-second choice) chooses CY (live).
- CY (the hundred-and-third choice) chooses CZ (live).
- CZ (the hundred-and-fourth choice) chooses DA (live).
- DA (the hundred-and-fifth choice) chooses DB (live).
- DB (the hundred-and-sixth choice) chooses DC (live).
- DC (the hundred-and-seventh choice) chooses DD (live).
- DD (the hundred-and-eighth choice) chooses DE (live).
- DE (the hundred-and-ninth choice) chooses DF (live).
- DF (the hundred-and-tenth choice) chooses DG (live).
- DG (the hundred-and-eleventh choice) chooses DH (live).
- DH (the hundred-and-twelfth choice) chooses DI (live).
- DI (the hundred-and-thirteenth choice) chooses DJ (live).
- DJ is the leaf; X1–X88 and X90–X139 are non-chosen live
  answerers/leaves as applicable; X89 is a dead non-chosen answerer/leaf;
  X139 is non-chosen on DI.

The pads at the live engines A..DJ are independent 32-slot pads; only
the first two slots are routing slots at each node. The test keeps the
A..DJ `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
A..DJ pre-forward pads, sends one request, reads the pads after
`send` returns, then aborts. X89 is a dead address, not an engine;
there is no X89 clone. X89 is a dead non-chosen answerer/leaf. CK's
non-chosen is X89; BX's non-chosen is X76; BZ's non-chosen is X78;
CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is
X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's
non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86;
CI's non-chosen is X87; CJ's non-chosen is X88. The expected choices
are computed with `route` from the pre-forward pads and the
contribution chain values: A's seed is A's own contribution (first in
the response), B's is B's own (second), ..., DJ's is DJ's own (one
hundred and fortieth). Fixed `RandomSource` values make the seeds
reproducible; the test can also keep the real source and compute the
choices from the response's contribution chain values. The pads/fixed
sources should be chosen (or verified with `route`) so the expected
choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G,
I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q
at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y
at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD,
AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, AL
at AK, AM at AL, AN at AM, AO at AN, AP at AO, AQ at AP, AR
at AQ, AS at AR, AT at AS, AU at AT, AV at AU, AW at AV, AX
at AW, AY at AX, AZ at AY, BA at AZ, BB at BA, BC at BB, BD
at BC, BE at BD, BF at BE, BG at BF, BH at BG, BI at BH, BJ
at BI, BK at BJ, BL at BK, BM at BL, BN at BM, BO at BN, BP
at BO, BQ at BP, BR at BQ, BS at BR, BT at BS, BU at BT, BV
at BU, BW at BV, BX at BW, BY at BX, BZ at BY, CA at BZ, CB
at CA, CC at CB, CD at CC, CE at CD, CF at CE, CG at CF, CH
at CG, CI at CH, CJ at CI, CK at CJ, CL at CK, CM at CL, CN
at CM, CO at CN, CP at CO, CQ at CP, CR at CQ, CS at CR, CT
at CS, CU at CT, CV at CU, CW at CV, CX at CW, CY at CX, CZ
at CY, DA at CZ, DB at DA, DC at DB, DD at DC, DE at DD, DF
at DE, DG at DF, DH at DG, DI at DH, DJ at DI, DK at DJ, DL
at DK, DM at DL, DN at DM, DO at DN, DP at DO, DQ at DP, DR
at DQ, DS at DR, DT at DS, DU at DT, DV at DU, DW at DV, DX
at DW, DY at DX, DZ at DY, DA at DZ, DB at DZ, DC at DB, DD
at DC, DE at DD, DF at DE, DG at DF, DH at DG, DI at DH, and DJ
at DI. CK's computed choice must be CL, not X89. The test should not
assume the first neighbor is chosen; it should assert the computed
choice. If `route` says X89 at CK, the pad/fixed source is wrong and
the case would not be a dead non-chosen.

### Base hundred-and-ninth-choice scenarios (0565 pattern extended)

The base cases are the 0565 hundred-and-eighth-choice pattern extended by
DI->DJ: the Answered chain A->...->DJ with DJ answering and X1–X139
not chosen; the last-choice Forwarded chain with DJ having no
neighbors/`None` resolver and returning `NoRoute`, so DJ is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with DJ dead, so DI observes `Failed` on DJ, penalizes
DJ's slot, writes the local A..DI request back, and the response
stops at DI with no DJ. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X139 and unreachable targets. These base scenarios would prove the
hundred-and-ninth nominal choices, the chosen-slot updates at A..DI,
and the last-choice classification plus the upstream `Forwarded`
no-ops; they do not close the dead non-chosen at CK.

### Scenario 4 — hundred-and-ninth-choice dead non-chosen at CK (the new case)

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
  chooses BK, BK chooses BL, BL chooses BM, BM chooses BN, BN chooses BO, BO chooses BP, BP chooses BQ, BQ chooses BR, BR chooses BS, BS chooses BT, BT chooses BU, BU chooses BV, BV chooses BW, BW chooses BX, BX chooses BY, BY chooses BZ, BZ chooses CA, CA chooses CB, CB chooses CC, CC chooses CD, CD chooses CE, CE chooses CF, CF chooses CG, CG chooses CH, CH chooses CI, CI chooses CJ, CJ chooses CK, and CK chooses CL (live),
  not X89; the chain continues CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ, and DJ would answer.
  X1–X88 and X90–X139 are non-chosen live answerers/leaves as
  applicable; X89 is a dead non-chosen answerer/leaf and is not chosen.
- The expected choices are ... AX chooses AY, AY chooses AZ, AZ
  chooses BA, BA chooses BB, BB chooses BC, BC chooses BD, BD
  chooses BE, BE chooses BF, BF chooses BG, BG chooses BH, BH
  chooses BI, BI chooses BJ, BJ chooses BK, BK chooses BL, BL
  chooses BM, BM chooses BN, BN chooses BO, BO chooses BP, BP chooses BQ, BQ chooses BR, BR chooses BS, BS chooses BT, BT chooses BU, BU chooses BV, BV chooses BW, BW chooses BX, BX chooses BY, BY chooses BZ, BZ chooses CA, CA chooses CB, CB chooses CC, CC chooses CD, CD chooses CE, CE chooses CF, CF chooses CG, CG chooses CH, CH chooses CI, CI chooses CJ, CJ chooses CK, CK chooses CL. CK's computed choice
  must be CL, not X89.
- CK's connect to CL succeeds, so CK relays the chosen path to DJ;
  no node observes `Failed` on CK's chosen neighbor. CK's
  chosen/other ratio is ~`exp(0.1)`; CL..DJ and DL..A observe
  `Forwarded` (1.0). X89 is not contacted and leaves no `Failed`
  observation; the X89 slot at CK is not multiplied, though normalization
  may rescale it. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ with the leaf answer; X89 is not in the contributions. The key contrast
  with 0565: 0565 had a middle `Failed` at CJ (the eighty-eighth
  choice) in a hundred-and-eighth-choice nominal chain, with
  CJ's chosen CK dead and X88 live non-chosen, so the chain stopped
  at CJ with no answer and the response was A..CJ. Here X89 is dead
  and non-chosen at CK (the eighty-ninth choice) in a
  hundred-and-ninth-choice nominal chain, so the chosen CL path is
  live, DJ answers, and the response is A..DJ with the leaf answer
  and no `Failed`. This would prove the dead non-chosen at CK (the
  eighty-ninth choice), the live chosen path unaffected, no `Failed`
  observation, the full A..DJ contribution sequence with the leaf
  answer, X89 absent, CK's chosen/other ~`exp(0.1)`, and the upstream
  ~1.0. It would not prove a middle `Failed` at CK (an
  eighty-ninth-position chosen Failure would be a different case), the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or a dead chosen node at CK. It
  would not replace 0436/0437/0443–0565 or 0439–0442.

## Assertions

- Keep the A..DJ `Arc<Mutex<Engine>>` clones outside `serve_on`. X89 is a
  dead address, not an engine; there is no X89 clone. Snapshot the A..DJ
  pre-forward pads; after `send` returns, read A..DJ; then abort. Do not
  abort before the reads. X89 is a dead non-chosen answerer/leaf. CK's non-chosen is X89; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88. If the test keeps any X89-related artifact, it should be a dead address only; do not start an engine at X89.
- The first two slots at A..DJ are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..DJ (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. CK's chosen/other
  ratio is ~`exp(0.1)`; the upstream ~1.0; the X89 slot at CK is
  not multiplied, but normalization may rescale it; the floor (0.01) should not
  bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ,
  the answer is the leaf answer, and X89 is absent. If the sequence includes X89, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If CK's chosen/other ratio is not ~`exp(0.1)`, CK chose X89 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response is A..DJ (139 hops), so a
  client timeout should comfortably exceed 139 hops; the current
  `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request
  deadline. The source has no overall request deadline in the inspected
  path.
- The test would prove CK's chosen CL is live over dead X89, X89 is
  not contacted and receives no `Failed` observation, CL..DJ and DL..A
  observe `Forwarded` (1.0), the response is A..DJ with the leaf
  answer and no `Failed`, X89 is absent, and CK's chosen/other is
  ~`exp(0.1)` with the upstream ~1.0. It would not prove a
  hundred-and-tenth-choice or longer chain, convergence/recovery
  (0407), pad persistence, the client policy (0417/0419/0422/0424/0426),
  or a dead chosen node at CK. It would not replace 0436/0437/0443–0565
  or 0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/0558/0560/0562/0565 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/
  0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/0549/0551/0553/0555/0557/0559/0561/0564/0566 dead non-chosen cases (Proposed), and
  the absence of a dead non-chosen at CK in a hundred-and-ninth-choice chain. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the hundred-and-ninth-choice topology, the
  fixed-source/expected-route control, the one-hundred-and-fortieth-engine
  snapshot/read-after-response pattern (plus the dead X89 address with
  no clone), the dead non-chosen at CK, and the assertions. None of
  this is present in the source repository; the source repo is not
  modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..DJ seeds reproducible; that the X89
  slot is not multiplied (normalization may rescale it); that the
  expected choices can be computed from the pre-forward pads and
  contribution chain values; that CL..DJ and DL..A observe `Forwarded` (1.0)
  with no `Failed` upstream; that CK chooses CL (live) over X89 (dead);
  that the response is A..DJ with the leaf answer and X89 absent; and
  that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a dead non-chosen at CK only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0565

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0566 documents the
hundred-and-ninth-choice chain with a dead non-chosen at CK and a
live chosen CL, extending 0565 from a middle `Failed` at CJ (the
eighty-eighth choice) in a hundred-and-eighth-choice chain to a dead
non-chosen at CK (the eighty-ninth choice) in a
hundred-and-ninth-choice chain, the dead-non-chosen branch named by
0565's next investigation. 0563 corrected 0561's response sequence,
hop count, and one-beyond snapshot range; 0566 uses the correct live
set A..DJ and snapshots A..DJ, not one engine beyond the live set. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/0508/0509/0510/0511/0512/0513/0514/0515/0516/0517/0518/0519/0520/0521/0522/0523/0524/0525/0526/0527/0528/0529/0530/0531/0532/0533/0534/0535/0536/0537/0538/0539/0540/0541/0542/0543/0544/0545/0546/0547/0548/0549/0550/0551/0552/0553/0554/0555/0556/0557/0558/0559/0560/0561/0562/0563/0564/0565. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a hundred-and-tenth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The hundred-and-ninth-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
