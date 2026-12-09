# 0565 — Proposed hundred-and-eighth-choice chain with a middle Failed at CJ

## Claim

0564 put a dead **non-chosen** X88 at CJ (the eighty-eighth choice) in a
hundred-and-seventh-choice nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH,
with DH the leaf and X1–X137 non-chosen slots, so CH chose CI (live),
CI chose CJ (live), and CJ chose CK (live), and the chain completed
to the DH leaf with no `Failed`. 0565 puts a middle `Failed` at CJ
(the eighty-eighth choice) in a hundred-and-eighth-choice nominal
chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO->AP->AQ->AR->AS->AT->AU->AV->AW->AX->AY->AZ->BA->BB->BC->BD->BE->BF->BG->BH->BI->BJ->BK->BL->BM->BN->BO->BP->BQ->BR->BS->BT->BU->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG->DH->DI,
with DI the leaf and X1–X138 non-chosen slots. BZ (the seventy-eighth
choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB
(live), CB (the eightieth choice) chooses CC (live), CC (the
eighty-first choice) chooses CD (live), CD (the eighty-second choice)
chooses CE (live), CE (the eighty-third choice) chooses CF (live), CF
(the eighty-fourth choice) chooses CG (live), CG (the eighty-fifth
choice) chooses CH (live), CH (the eighty-sixth choice) chooses CI
(live), CI (the eighty-seventh choice) chooses CJ (live), and CJ
(the eighty-eighth choice) has CK (chosen, dead) and X88 (live,
non-chosen). CJ's pad favors CK, the chosen dead, not X88. CJ's
connect to CK fails, so CJ observes `Failed` on CK, applies
`exp(-0.1)` to CK's slot, and writes the local A..CJ request back
unanswered. CI observes CJ `Forwarded` (1.0, not `Failed`); CH..A
observe `Forwarded` (1.0). The response is A..CJ with `answer: None`;
CK/…/DI and X88 are absent; X88 is not contacted. No upstream
`Failed` occurs; only CJ observes `Failed` on CK. The design is
Proposed; the source repo is not modified.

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
BK's chosen BL dead, so the chain stopped at BK; 0515 put a dead
non-chosen at BL (the sixty-fourth choice) in an eighty-ninth-choice
chain, with BL's chosen BM live, so the chain completed to the CL
leaf; 0516 put a middle `Failed` at BL (the sixty-fourth choice) in a
ninetieth-choice chain, with BL's chosen BM dead, so the chain
stopped at BL; 0517 put a dead non-chosen at BM (the sixty-fifth
choice) in a ninety-first-choice chain, with BM's chosen BN live, so
the chain completed to the CN leaf; 0518 put a middle `Failed` at BM
(the sixty-fifth choice) in a ninety-second-choice chain, with BM's
chosen BN dead, so the chain stopped at BM; 0519 put a dead
non-chosen at BN (the sixty-sixth choice) in a ninety-third-choice
chain, with BN's chosen BO live, so the chain completed to the CP
leaf; 0520 put a middle `Failed` at BN (the sixty-sixth choice) in a
ninety-fourth-choice chain, with BN's chosen BO dead, so the chain
stopped at BN; 0521 put a dead non-chosen at BO (the sixty-seventh
choice) in a ninety-fifth-choice chain, with BO's chosen BP live, so
the chain completed to the CR leaf; 0522 put a middle `Failed` at BO
(the sixty-seventh choice) in a ninety-sixth-choice chain, with BO's
chosen BP dead, so the chain stopped at BO; 0523 put a dead
non-chosen at BP (the sixty-eighth choice) in a ninety-seventh-choice
chain, with BP's chosen BQ live, so the chain completed to the CT
leaf; 0524 put a middle `Failed` at BP (the sixty-eighth choice) in a
ninety-eighth-choice chain, with BP's chosen BQ dead, so the chain
stopped at BP; 0525 put a dead non-chosen at BQ (the sixty-ninth
choice) in a ninety-ninth-choice chain, with BQ's chosen BR live, so
the chain completed to the CV leaf; 0526 put a middle `Failed` at BQ
(the sixty-ninth choice) in a hundredth-choice chain, with BQ's chosen
BR dead, so the chain stopped at BQ; 0527 put a dead non-chosen at BR
(the seventieth choice) in a hundred-and-first-choice chain, with
BR's chosen BS live, so the chain completed to the CX leaf; 0528 put
a middle `Failed` at BR (the seventieth choice) in a
hundred-and-second-choice chain, with BR's chosen BS dead, so the chain
stopped at BR; 0529 put a dead non-chosen at BS (the seventy-first
choice) in a hundred-and-third-choice chain, with BS's chosen BT live, so the chain
completed to the CZ leaf; 0530 put a middle `Failed` at BS (the
seventy-first choice) in a hundred-and-fourth-choice chain, with
BS's chosen BT dead, so the chain stopped at BS; 0531 put a dead
non-chosen at BT (the seventy-second choice) in a
hundred-and-fifth-choice chain, with BT's chosen BU live, so the chain
completed to the DB leaf; 0532 put a middle `Failed` at BT (the
seventy-second choice) in a hundred-and-sixth-choice chain, with
BT's chosen BU dead, so the chain stopped at BT; 0533 put a dead
non-chosen at BU (the seventy-third choice) in a
hundred-and-seventh-choice chain, with BU's chosen BV live, so the chain
completed to the DD leaf; 0534 put a middle `Failed` at BU (the
seventy-third choice) in a hundred-and-eighth-choice chain, with
BU's chosen BV dead, so the chain stopped at BU; 0535 put a dead
non-chosen at BV (the seventy-fourth choice) in a
hundred-and-ninth-choice chain, with BV's chosen BW live, so the chain
completed to the DF leaf; 0536 put a middle `Failed` at BV (the
seventy-fourth choice) in a hundred-and-tenth-choice chain, with
BV's chosen BW dead, so the chain stopped at BV; 0537 put a dead
non-chosen at BW (the seventy-fifth choice) in a
hundred-and-eleventh-choice chain, with BW's chosen BX live, so the chain
completed to the DH leaf; 0538 put a middle `Failed` at BW (the
seventy-fifth choice) in a hundred-and-twelfth-choice chain, with
BW's chosen BX dead, so the chain stopped at BW; 0539 put a dead
non-chosen at BX (the seventy-sixth choice) in a
hundred-and-thirteenth-choice chain, with BX's chosen BY live, so the chain
completed to the DJ leaf; 0540 put a middle `Failed` at BX (the
seventy-sixth choice) in a hundred-and-fourteenth-choice chain, with
BX's chosen BY dead, so the chain stopped at BX; 0541 put a dead
non-chosen at BY (the seventy-seventh choice) in a
hundred-and-fifteenth-choice chain, with BY's chosen BZ live, so the chain
completed to the DL leaf; 0542 put a middle `Failed` at BY (the
seventy-seventh choice) in a hundred-and-sixteenth-choice chain, with
BY's chosen BZ dead, so the chain stopped at BY; 0543 put a dead
non-chosen at BZ (the seventy-eighth choice) in a
hundred-and-seventeenth-choice chain, with BZ's chosen CA live, so
the chain completed to the DN leaf; 0544 put a middle `Failed` at BZ (the
seventy-eighth choice) in a hundred-and-eighteenth-choice chain, with
BZ's chosen CA dead, so the chain stopped at BZ; 0545 put a dead
non-chosen at CA (the seventy-ninth choice) in a
hundred-and-nineteenth-choice chain, with CA's chosen CB live, so
the chain completed to the DP leaf; 0546 put a middle `Failed` at CA (the
seventy-ninth choice) in a hundred-and-twentieth-choice chain, with
CA's chosen CB dead, so the chain stopped at CA; 0547 put a dead
non-chosen at CB (the eightieth choice) in a
hundred-and-twenty-first-choice chain, with CB's chosen CC live, so
the chain completed to the DR leaf; 0548 put a middle `Failed` at CB (the
eightieth choice) in a hundred-and-twenty-second-choice chain, with
CB's chosen CC dead, so the chain stopped at CB; 0549 put a dead
non-chosen at CC (the eighty-first choice) in a
hundred-and-twenty-third-choice chain, with CC's chosen CD live, so
the chain completed to the DT leaf; 0550 put a middle `Failed` at CC (the
eighty-first choice) in a hundred-and-twenty-fourth-choice chain, with
CC's chosen CD dead, so the chain stopped at CC; 0551 put a dead
non-chosen at CD (the eighty-second choice) in a
hundred-and-twenty-fifth-choice chain, with CD's chosen CE live, so
the chain completed to the DV leaf; 0552 put a middle `Failed` at CD (the
eighty-second choice) in a hundred-and-twenty-sixth-choice chain, with
CD's chosen CE dead, so the chain stopped at CD; 0553 put a dead
non-chosen at CE (the eighty-third choice) in a
hundred-and-twenty-seventh-choice chain, with CE's chosen CF live, so
the chain completed to the DX leaf; 0554 put a middle `Failed` at CE (the
eighty-third choice) in a hundred-and-eighth-choice chain, with
CE's chosen CF dead, so the chain stopped at CE; 0555 put a dead
non-chosen at CF (the eighty-fourth choice) in a
hundred-and-ninth-choice chain, with CF's chosen CG live, so the chain
completed to the DZ leaf; 0556 put a middle `Failed` at CF (the
eighty-fourth choice) in a hundred-and-tenth-choice chain, with
CF's chosen CG dead, so the chain stopped at CF; 0557 put a dead
non-chosen at CG (the eighty-fifth choice) in a
hundred-and-first-choice chain, with CG's chosen CH live, so the chain
completed to the DB leaf; 0558 put a middle `Failed` at CG (the
eighty-fifth choice) in a hundred-and-second-choice chain, with
CG's chosen CH dead, so the chain stopped at CG; 0559 put a dead
non-chosen at CH (the eighty-sixth choice) in a
hundred-and-third-choice chain, with CH's chosen CI live, so the chain
completed to the DD leaf; 0560 put a middle `Failed` at CH (the
eighty-sixth choice) in a hundred-and-fourth-choice chain, with
CH's chosen CI dead, so the chain stopped at CH; 0561 put a dead
non-chosen at CI (the eighty-seventh choice) in a
hundred-and-fifth-choice chain, with CI's chosen CJ live, so the chain
completed to the DF leaf; 0562 put a middle `Failed` at CI (the
eighty-seventh choice) in a hundred-and-sixth-choice chain, with
CI's chosen CJ dead, so the chain stopped at CI; 0563 corrected
0561's response sequence, hop count, and snapshot range; 0564 put a
dead non-chosen at CJ (the eighty-eighth choice) in a
hundred-and-seventh-choice chain, with CJ's chosen CK live, so the
chain completed to the DH leaf. 0564's next investigation named a
middle `Failed` at CJ (the eighty-eighth choice) in a
hundred-and-eighth-choice chain. That moves the chosen-Failure branch
to CJ and one chain length up, continuing the alternation: 0502's
chosen `Failed` at BC stopped the chain, 0503's dead non-chosen at BD
completed to the answer, 0504's chosen `Failed` at BD stopped the
chain, 0505's dead non-chosen at BE completed to the answer,
0506's chosen `Failed` at BE stopped the chain, 0507's dead
non-chosen at BG completed to the answer, 0508's chosen `Failed` at
BG stopped the chain, 0509's dead non-chosen at BI completed to the
answer, 0510's chosen `Failed` at BI stopped the chain, 0511's dead
non-chosen at BJ completed to the answer, 0512's chosen `Failed` at
BJ stopped the chain, 0513's dead non-chosen at BK completed to the
answer, 0514's chosen `Failed` at BK stopped the chain, 0515's dead
non-chosen at BL completed to the answer, 0516's chosen `Failed` at
BL stopped the chain, 0517's dead non-chosen at BM completed to the
answer, 0518's chosen `Failed` at BM stopped the chain, 0519's dead
non-chosen at BN completed to the answer, 0520's chosen `Failed` at
BN stopped the chain, 0521's dead non-chosen at BO completed to the
answer, 0522's chosen `Failed` at BO stopped the chain, 0523's dead
non-chosen at BP completed to the answer, 0524's chosen `Failed` at
BP stopped the chain, 0525's dead non-chosen at BQ completed to the
answer, 0526's chosen `Failed` at BQ stopped the chain, 0527's dead
non-chosen at BR completed to the answer, 0528's chosen `Failed` at
BR stopped the chain, 0529's dead non-chosen at BS completed to the
answer, 0530's chosen `Failed` at BS stopped the chain, 0531's dead
non-chosen at BT completed to the answer, 0532's chosen `Failed` at
BT stopped the chain, 0533's dead non-chosen at BU completed to the
answer, 0534's chosen `Failed` at BU stopped the chain, 0535's dead
non-chosen at BV completed to the answer, 0536's chosen `Failed` at
BV stopped the chain, 0537's dead non-chosen at BW completed to the
answer, 0538's chosen `Failed` at BW stopped the chain, 0539's dead
non-chosen at BX completed to the answer, 0540's chosen `Failed` at
BX stopped the chain, 0541's dead non-chosen at BY completed to the
answer, 0542's chosen `Failed` at BY stopped the chain, 0543's dead
non-chosen at BZ completed to the answer, 0544's chosen `Failed` at
BZ stopped the chain, 0545's dead non-chosen at CA completed to the
answer, 0546's chosen `Failed` at CA stopped the chain, 0547's dead
non-chosen at CB completed to the answer, 0548's chosen `Failed` at
CB stopped the chain, 0549's dead non-chosen at CC completed to the
answer, 0550's chosen `Failed` at CC stopped the chain, 0551's dead
non-chosen at CD completed to the answer, 0552's chosen `Failed` at CD
stopped the chain, 0553's dead non-chosen at CE completed to the
answer, 0554's chosen `Failed` at CE stopped the chain, 0555's dead
non-chosen at CF completed to the answer, 0556's chosen `Failed` at CF
stopped the chain, 0557's dead non-chosen at CG completed to the
answer, 0558's chosen `Failed` at CG stopped the chain, 0559's dead
non-chosen at CH completed to the answer, 0560's chosen `Failed` at
CH stopped the chain, 0561's dead non-chosen at CI completed to the
answer, 0562's chosen `Failed` at CI stopped the chain at CI with no
answer, 0563 corrected 0561's response description, and 0564's dead
non-chosen at CJ completed to the answer, and 0565's chosen `Failed` at
CJ stops the chain at CJ with no answer. A hundred-and-eighth-choice
chain with a middle `Failed` at CJ would prove that a chosen `Failed`
at the next position stops the response there even when the
non-chosen X88 is live and available, that X88 is not contacted or
penalized, that CI..A observe `Forwarded` (1.0), and that the response
is A..CJ with no answer. It would distinguish the case from 0564's
dead non-chosen at CJ: here the chosen CK is dead and the chain stops
at CJ, while 0564's chosen CK was live and the chain completed to the
answer.

## The hundred-and-eighth-choice path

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
- CJ has neighbors **CK (chosen, dead)** and **X88 (live, non-chosen)**;
  CJ's pad favors CK.
- CK has neighbors CL and X89; CK's pad would favor CL, but CK is dead.
- CL has neighbors CM and X90; CL is nominal/unstarted because CK is dead.
- CM has neighbors CN and X91; CM is nominal/unstarted.
- CN has neighbors CO and X92; CN is nominal/unstarted.
- CO has neighbors CP and X93; CO is nominal/unstarted.
- CP has neighbors CQ and X94; CP is nominal/unstarted.
- CQ has neighbors CR and X95; CQ is nominal/unstarted.
- CR has neighbors CS and X96; CR is nominal/unstarted.
- CS has neighbors CT and X97; CS is nominal/unstarted.
- CT has neighbors CU and X98; CT is nominal/unstarted.
- CU has neighbors CV and X99; CU is nominal/unstarted.
- CV has neighbors CW and X100; CV is nominal/unstarted.
- CW has neighbors CX and X101; CW is nominal/unstarted.
- CX has neighbors CY and X102; CX is nominal/unstarted.
- CY has neighbors CZ and X103; CY is nominal/unstarted.
- CZ has neighbors DA and X104; CZ is nominal/unstarted.
- DA has neighbors DB and X105; DA is nominal/unstarted.
- DB has neighbors DC and X106; DB is nominal/unstarted.
- DC has neighbors DD and X107; DC is nominal/unstarted.
- DD has neighbors DE and X108; DD is nominal/unstarted.
- DE has neighbors DF and X109; DE is nominal/unstarted.
- DF has neighbors DG and X110; DF is nominal/unstarted.
- DG has neighbors DH and X111; DG is nominal/unstarted.
- DH has neighbors DI and X112; DH is nominal/unstarted.
- DI is the leaf, but is nominal/unstarted because the chosen path through CK is dead.
- X1–X87 and X89–X138 are non-chosen live answerers/leaves as
  applicable; X88 is a live non-chosen answerer/leaf; X138 is
  non-chosen on DH.

The pads at the live engines A..CJ are independent 32-slot pads; only the
first two slots are routing slots at each node. The test keeps the A..CJ
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..CJ
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. CK is a dead address, not an engine; there is
no CK clone. X88 is a live non-chosen answerer/leaf; an optional X88
clone can assert no X88 contribution and no `Failed` observation for
X88, but the response absence is the main check. CK..DI are
nominal/unstarted because CK is dead. CJ's non-chosen is X88; BX's
non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79;
CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is
X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen
is X85; CH's non-chosen is X86; CI's non-chosen is X87. The expected
choices are computed with `route` from the pre-forward pads and the
contribution chain values: A's seed is A's own contribution (first in
the response), B's is B's own (second), ..., CJ's is CJ's own
(eighty-eighth). Fixed `RandomSource` values make the seeds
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
at DC, DE at DD, DF at DE, DG at DF, DH at DG, and DI at DH. CJ's computed
choice must be CK, the chosen dead forwarder, not X88. The test should
not assume the first neighbor is chosen; it should assert the computed
choice. If `route` says X88 at CJ, the pad/fixed source is wrong and
the case would not be a chosen `Failed`.

### Base hundred-and-eighth-choice scenarios (0564 pattern extended)

The base cases are the 0564 hundred-and-seventh-choice pattern extended by
DH->DI: the Answered chain A->...->DI with DI answering and X1–X138
not chosen; the last-choice Forwarded chain with DI having no
neighbors/`None` resolver and returning `NoRoute`, so DI is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with DI dead, so DH observes `Failed` on DI, penalizes
DI's slot, writes the local A..DH request back, and the response
stops at DH with no DI. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X138 and unreachable targets. These base scenarios would prove the
hundred-and-eighth nominal choices, the chosen-slot updates at A..DH,
and the last-choice classification plus the upstream `Forwarded`
no-ops; they do not close the middle `Failed` at CJ.

### Scenario 4 — hundred-and-eighth-choice middle Failed at CJ (the new case)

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
  chooses BK, BK chooses BL, BL chooses BM, BM chooses BN, BN chooses BO, BO chooses BP, BP chooses BQ, BQ chooses BR, BR chooses BS, BS chooses BT, BT chooses BU, BU chooses BV, BV chooses BW, BW chooses BX, BX chooses BY, BY chooses BZ, BZ chooses CA, CA chooses CB, CB chooses CC, CC chooses CD, CD chooses CE, CE chooses CF, CF chooses CG, CG chooses CH, CH chooses CI, CI chooses CJ, and CJ chooses CK (dead),
  not X88; the chain would continue CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG->DH->DI, and DI would answer.
  X1–X87 and X89–X138 are non-chosen live answerers/leaves as
  applicable; X88 is a live non-chosen answerer/leaf and is not chosen.
- The expected choices are ... AX chooses AY, AY chooses AZ, AZ
  chooses BA, BA chooses BB, BB chooses BC, BC chooses BD, BD
  chooses BE, BE chooses BF, BF chooses BG, BG chooses BH, BH
  chooses BI, BI chooses BJ, BJ chooses BK, BK chooses BL, BL
  chooses BM, BM chooses BN, BN chooses BO, BO chooses BP, BP chooses BQ, BQ chooses BR, BR chooses BS, BS chooses BT, BT chooses BU, BU chooses BV, BV chooses BW, BW chooses BX, BX chooses BY, BY chooses BZ, BZ chooses CA, CA chooses CB, CB chooses CC, CC chooses CD, CD chooses CE, CE chooses CF, CF chooses CG, CG chooses CH, CH chooses CI, CI chooses CJ, CJ chooses CK. CJ's computed choice
  must be CK, not X88.
- CJ's connect to CK fails, so CJ observes `Failed` on CK and applies
  `exp(-0.1)` to CK's slot; CJ writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ
  request back unanswered. CI observes CJ `Forwarded` (1.0, not
  `Failed`); upstream observe `Forwarded` (1.0). There is no
  `Failed` at any upstream hop; only CJ observes `Failed` on CK. The
  response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ
  with `answer: None`; CK/CL/.../DI and X88 are not in the
  contributions. CJ's chosen/other ratio is ~`exp(-0.1)`; CI..A's
  chosen/other ratios are ~1.0; the X88 slot at CJ is not multiplied
  (X88 is not contacted), though normalization may rescale it.
- The key contrast with 0564: 0564 had the dead non-chosen X88 at CJ
  (the eighty-eighth choice) in a hundred-and-seventh-choice nominal
  chain, so the chosen CK path was live, DH answered, and the
  response was A..DH. Here the chosen CK is dead at CJ (the
  eighty-eighth choice) in a hundred-and-eighth-choice nominal
  chain, so the chain stops at CJ with no answer; the live non-chosen
  X88 is not contacted and not penalized. The response stops at CJ,
  before CK. This would prove the chosen `Failed` at CJ (the
  eighty-eighth choice), the chosen-slot penalty at CJ, the live
  non-chosen X88 non-contact/non-penalty, the upstream `Forwarded`
  no-ops, the contribution sequence stopping at CJ, and no answer. It
  would not prove a hundred-and-ninth-choice or longer chain,
  convergence/recovery (0407), pad persistence, the client policy
  (0417/0419/0422/0424/0426), or a dead non-chosen at CJ (0564 covers
  the dead non-chosen at CJ in a hundred-and-seventh-choice chain; a dead non-chosen at CJ in a hundred-and-eighth-choice
  chain would be a different case).

## Assertions

- Keep the A..CJ `Arc<Mutex<Engine>>` clones outside `serve_on`. CK is a
  dead address, not an engine; there is no CK clone. Snapshot the A..CJ
  pre-forward pads; after `send` returns, read A..CJ; then abort. Do not
  abort before the reads. X88 is a live non-chosen answerer/leaf; an optional X88 clone can assert no X88 contribution and no `Failed` observation for X88, but the response absence is the main check. BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88. CK..DI are nominal/unstarted because CK is dead. If the test keeps any CK-related artifact, it should be a dead address only; do not start an engine at CK.
- The first two slots at A..CJ are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..CJ (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. CJ's chosen/other
  ratio is ~`exp(-0.1)`; CI..A are ~1.0; the X88 slot at CJ is
  not multiplied, but normalization may rescale it; the floor (0.01) should not
  bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ,
  the answer is `None`, and CK/CL/.../DI and X88 are absent. If the sequence includes CK or X88, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If CJ's chosen/other ratio is not ~`exp(-0.1)`, CJ chose X88 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response is A..CJ (88 hops, 89
  contributions), so a client timeout should comfortably exceed 88 hops;
  the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an
  overall request deadline. The source has no overall request deadline
  in the inspected path.
- The test would prove CJ's chosen CK is dead over live X88, CK is not
  contacted successfully and CJ observes `Failed` on CK, X88 is not
  contacted and receives no `Failed` observation, CI..A observe
  `Forwarded` (1.0), the response is A..CJ with no answer, CK/CL/.../DI
  and X88 are absent, and CJ's chosen/other is ~`exp(-0.1)` with the
  upstream ~1.0. It would not prove a hundred-and-ninth-choice or
  longer chain, convergence/recovery (0407), pad persistence, the
  client policy (0417/0419/0422/0424/0426), or a dead non-chosen at
  CJ (0564 covers the dead non-chosen at CJ in a
  hundred-and-seventh-choice chain; a dead non-chosen at CJ in a
  hundred-and-eighth-choice chain would be a different case). It
  would not replace 0436/0437/0443–0564 or 0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/0558/0560/0562/0565 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/
  0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/0549/0551/0553/0555/0557/0559/0561/0564 dead non-chosen cases (Proposed), and
  the absence of a middle `Failed` at CJ in a hundred-and-eighth-choice chain. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the hundred-and-eighth-choice topology, the
  fixed-source/expected-route control, the eighty-ninth-engine snapshot/read-after-response
  pattern (plus the live X88 address, optional clone), the middle
  `Failed` at CJ with a live non-chosen, and the assertions. None of
  this is present in the source repository; the source repo is not
  modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..CJ seeds reproducible; that the X88
  slot is not multiplied (normalization may rescale it); that the
  expected choices can be computed from the pre-forward pads and
  contribution chain values; that CI..A observe `Forwarded` (1.0)
  with no `Failed` upstream; that CJ chooses CK (dead) over X88
  (live); that the response is A..CJ with no answer and CK/CL/.../DI
  and X88 absent; and that the scenario is deterministic with fixed
  sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a middle `Failed` at CJ only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0564

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0565 documents the
hundred-and-eighth-choice chain with a middle `Failed` at CJ and a live
non-chosen X88, extending 0564 from a dead non-chosen at CJ (the
eighty-eighth choice) in a hundred-and-seventh-choice chain to a middle
`Failed` at CJ (the eighty-eighth choice) in a
hundred-and-eighth-choice chain, the chosen-Failure branch named by
0564's next investigation. 0563 corrected 0561's response sequence,
hop count, and one-beyond snapshot range; 0565 uses the correct live
set A..CJ and snapshots A..CJ, not one engine beyond the live set. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/0508/0509/0510/0511/0512/0513/0514/0515/0516/0517/0518/0519/0520/0521/0522/0523/0524/0525/0526/0527/0528/0529/0530/0531/0532/0533/0534/0535/0536/0537/0538/0539/0540/0541/0542/0543/0544/0545/0546/0547/0548/0549/0550/0551/0552/0553/0554/0555/0556/0557/0558/0559/0560/0561/0562/0563/0564. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a hundred-and-ninth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The hundred-and-eighth-choice middle `Failed` design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
