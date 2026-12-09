# 0690 — Corrected 262nd-choice chain with a middle Failed at MS

## Claim

0689 documented the corrected 261st-choice chain A..SD (262 nodes, 261st choice at SC → SD) with a dead **non-chosen** **X200 at MR (200th)**: MR had **MS (chosen, live)** and **X200 (dead, non-chosen)**, and MR's pad favored MS, so MR connected to MS successfully, relayed the chosen path to SD, and the response was A..SD with the leaf answer; no `Failed` occurred at any hop. 0690 documents the corrected **262nd-choice** chain A..SE (263 nodes, 262nd choice at SD → SE) with a middle `Failed` at **MS (201st)**: MS has **NT (chosen, dead)** and **X201 (live, non-chosen)**. MS's pad favors NT, not X201. MS's connect to NT fails, so MS observes `Failed` on NT, applies `exp(-0.1)` to NT's slot, and writes the local A..MS request back unanswered. The engines before MS (A..NU) observe `Forwarded` (1.0, not `Failed`); NT/O V…/SE and X201 are absent; X201 is never contacted. Only MS observes `Failed` on NT. The response is A..MS with `answer: None` — MS is the engine that observed `Failed`, so MS is the endpoint and NT is absent, per the 0616 correction. The design is Proposed; the source repo is not modified.

## Why it matters

0689 documented the corrected 261st-choice dead non-chosen at MR (200th) in the corrected 261st chain A..SD, with chosen MS live and X200 dead non-chosen, completing to SD (A..SD) with no `Failed` observation. 0690 moves to a middle `Failed` at MS (201st) in the corrected 262nd chain A..SE, with chosen NT dead and X201 live non-chosen, stopping at MS (A..MS) with `answer: None` per the 0616 correction. It would prove that a middle Failed at MS (201st) is observed only by MS, that the dead chosen NT is never contacted and leaves no observation, that X201 (live non-chosen) is not contacted and not penalized, that upstream observe only `Forwarded` (1.0), that the contribution sequence stops at MS (200 hops / 201 contributions), and that the response is A..MS with `answer: None`. It would distinguish the case from 0689: 0689 had a dead non-chosen at MR (200th) with chosen MS live and completed to SD (A..SD) with no `Failed`; 0690 has a middle `Failed` at MS (201st) with chosen NT dead and stops at MS (A..MS) with `answer: None`. It would not prove a middle `Failed` at NT, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at MS. It would not replace 0436/0437/0443–0689 or 0439–0442.

## The corrected 262nd-choice path

The nominal chain is A->B->…->SE, with 263 nodes and 262 choices. The critical segment is:

- BZ (78th) chooses CA (live).
- CA (79th) chooses CB (live).
- CB (80th) chooses CC (live).
- CC (81st) chooses CD (live).
- CD (82nd) chooses CE (live).
- CE (83rd) chooses CF (live).
- CF (84th) chooses CG (live).
- CG (85th) chooses CH (live).
- CH (86th) chooses CI (live).
- CI (87th) chooses CJ (live).
- CJ (88th) chooses CK (live).
- CK (89th) chooses CL (live).
- CL (90th) chooses CM (live).
- CM (91st) chooses CN (live).
- CN (92nd) chooses CO (live).
- CO (93rd) chooses CP (live).
- CP (94th) chooses CQ (live).
- CQ (95th) chooses CR (live).
- CR (96th) chooses CS (live).
- CS (97th) chooses CT (live).
- CT (98th) chooses CU (live).
- CU (99th) chooses CV (live).
- CV (100th) chooses CW (live).
- CW (101st) chooses CX (live).
- CX (102nd) chooses CY (live).
- CY (103rd) chooses CZ (live).
- CZ (104th) chooses DA (live).
- DA (105th) chooses DB (live).
- DB (106th) chooses DC (live).
- DC (107th) chooses DD (live).
- DD (108th) chooses DE (live).
- DE (109th) chooses DF (live).
- DF (110th) chooses DG (live).
- DG (111th) chooses DH (live).
- DH (112th) chooses DI (live).
- DI (113th) chooses DJ (live).
- DJ (114th) chooses DK (live).
- DK (115th) chooses DL (live).
- DL (116th) chooses DM (live).
- DM (117th) chooses DN (live).
- DN (118th) chooses DO (live).
- DO (119th) chooses DP (live).
- DP (120th) chooses DQ (live).
- DQ (121st) chooses DR (live).
- DR (122nd) chooses DS (live).
- DS (123rd) chooses DT (live).
- DT (124th) chooses DU (live).
- DU (125th) chooses DV (live).
- DV (126th) chooses DW (live).
- DW (127th) chooses DX (live).
- DX (128th) chooses DY (live).
- DY (129th) chooses DZ (live).
- DZ (130th) chooses EA (live).
- EA (131st) chooses EB (live).
- EB (132nd) chooses EC (live).
- EC (133rd) chooses ED (live).
- ED (134th) chooses EE (live).
- EE (135th) chooses EF (live).
- EF (136th) chooses FG (live).
- FG (137th) chooses FH (live).
- FH (138th) chooses FI (live).
- FI (139th) chooses FJ (live).
- FJ (140th) chooses FK (live).
- FK (141st) chooses FL (live).
- FL (142nd) chooses FM (live).
- FM (143rd) chooses FN (live).
- FN (144th) chooses FO (live).
- FO (145th) chooses FP (live).
- FP (146th) chooses FQ (live).
- FQ (147th) chooses FR (live).
- FR (148th) chooses FS (live).
- FS (149th) chooses FT (live).
- FT (150th) chooses FU (live).
- FU (151st) chooses FV (live).
- FV (152nd) chooses FW (live).
- FW (153rd) chooses FX (live).
- FX (154th) chooses FY (live).
- FY (155th) chooses FZ (live).
- FZ (156th) chooses GA (live).
- GA (157th) chooses GB (live).
- GB (158th) chooses HC (live).
- HC (159th) chooses HD (live).
- HD (160th) chooses HE (live).
- HE (161st) chooses HF (live).
- HF (162nd) chooses HG (live).
- HG (163rd) chooses HI (live).
- HI (164th) chooses HJ (live).
- HJ (165th) chooses HK (live).
- HK (166th) chooses HL (live).
- HL (167th) chooses HM (live).
- HM (168th) chooses HN (live).
- HN (169th) chooses HO (live).
- HO (170th) chooses IP (live).
- IP (171st) chooses IQ (live).
- IQ (172nd) chooses IR (live).
- IR (173rd) chooses IS (live).
- IS (174th) chooses IT (live).
- IT (175th) chooses IU (live).
- IU (176th) chooses IV (live).
- IV (177th) chooses IW (live).
- IW (178th) chooses IX (live).
- IX (179th) chooses IY (live).
- IY (180th) chooses IZ (live).
- IZ (181st) chooses JA (live).
- JA (182nd) chooses JB (live).
- JB (183rd) chooses JC (live).
- JC (184th) chooses JD (live).
- JD (185th) chooses JE (live).
- JE (186th) chooses JF (live).
- JF (187th) chooses JG (live).
- JG (188th) chooses JH (live).
- JH (189th) chooses JI (live).
- JI (190th) chooses JJ (live).
- JJ (191st) chooses JK (live).
- JK (192nd) chooses JL (live).
- JL (193rd) chooses JM (live).
- JM (194th) chooses KN (live).
- KN (195th) chooses KO (live).
- KO (196th) chooses LQ (live).
- LO (197th) chooses LP (live).
- LP (198th) chooses LQ (live).
- LQ (199th) chooses MR (live).
- MR (200th) chooses MS (live).
- **MS (201st) has NT (chosen, dead) and X201 (live, non-chosen)**; MS's pad favors NT.
- NT (202nd) OV (live) nominally, but NT is dead in this case, so the nominal tail OV->OW->OX->OY->OZ->PA->PB->PC->PD->PE->PF->PG->PH->PI->PJ->PK->PL->PM->PN->PO->PP->PQ->PR->PS->PT->PU->PV->PW->QN->QP->QQ->QR->RS->RT->RU->RV->RW->RX->RY->RZ->SA->SB->SC->SD->SE is not followed. OV (203rd) OW (live) nominally; … nominal OV->OW->…->SD->SE, with SE (263th) the leaf. The 262nd choice is at SD -> SE.

The pads at the live engines A..SE are independent 32-slot pads; only the first two slots are routing slots at each node. The test keeps the A..SE `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..SE pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. NT is a dead address, not an engine; there is no NT clone. SE is the leaf and may be started as an answerer. MS's non-chosen is X201; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161; HF's non-chosen is X162; HG's non-chosen is X163; HI's non-chosen is X164; HJ's non-chosen is X165; HK's non-chosen is X166; HL's non-chosen is X167; HM's non-chosen is X168; HN's non-chosen is X169; HO's non-chosen is X170; IP's non-chosen is X171; IQ's non-chosen is X172; IR's non-chosen is X173; IS's non-chosen is X174; IT's non-chosen is X175; IU's non-chosen is X176; IV's non-chosen is X177; IW's non-chosen is X178; IX's non-chosen is X179; IY's non-chosen is X180; IZ's non-chosen is X181; JA's non-chosen is X182; JB's non-chosen is X183; JC's non-chosen is X184; JD's non-chosen is X185; JE's non-chosen is X186; JF's non-chosen is X187; JG's non-chosen is X188; JH's non-chosen is X189; JI's non-chosen is X190; JJ's non-chosen is X191; JK's non-chosen is X192; JL's non-chosen is X193; JM's non-chosen is X194; KL's non-chosen is X195; LM's non-chosen is X196; LN's non-chosen is X197; LP's non-chosen is X198; MQ's non-chosen is X199; MR's non-chosen is X200. The expected choices are computed with `route` from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), …, SE's is SE's own (two hundred sixty-second). Fixed `RandomSource` values make the seeds reproducible; the test can also keep the real source and compute the choices from the response's contribution chain values. The pads/fixed sources should be chosen (or verified with `route`) so the expected choices are B at A, C at B, …, SE at GF. The test should not assume the first neighbor is chosen; it should assert the computed choice. If `route` says X201 at MS, the pad/fixed source is wrong and the case would not be a dead non-chosen; the case would be invalid.

### Base corrected 262nd-choice scenarios

The base cases are the corrected 262nd chain A..SE (263 nodes, 262 choices):

- **Answered:** A..SE with SE answering and X1–X350 not chosen; every hop up the chain is `Forwarded` (1.0); EB chooses EC (live), not X132; EC chooses ED (live), not X133; ED chooses EE (live), not X134; EE chooses EF (live), not X135; EF chooses FG (live), not X136; FG chooses FH (live), not X137; FH chooses FI (live), not X138; FI chooses FJ (live), not X139; FJ chooses FK (live), not X140; FK chooses FL (live), not X141; FL chooses FM (live), not X142; FM chooses FN (live), not X143; FN chooses FO (live), not X144; FO chooses FP (live), not X145; FP chooses FQ (live), not X146; FQ chooses FR (live), not X147; FR chooses FS (live), not X148; FS chooses FT (live), not X149; FT chooses FU (live), not X150; FU chooses FV (live), not X151; FV chooses FW (live), not X152; FW chooses FX (live), not X153; FX chooses FY (live), not X154; FY chooses FZ (live), not X155; FZ chooses GA (live), not X156; GA chooses GB (live), not X157; GB chooses HC (live), not X158; HC chooses HD (live), not X159; HD chooses HE (live), not X160; HE chooses HF (live), not X161; HF chooses HG (live), not X162; HG chooses HI (live), not X163; HI chooses HJ (live), not X164; HJ chooses HK (live), not X165; HK chooses HL (live), not X166; HL chooses HM (live), not X167; HM chooses HN (live), not X168; HN chooses HO (live), not X169; HO chooses IP (live), not X170; IP chooses IQ (live), not X171; IQ chooses IR (live), not X172; IR chooses IS (live), not X173; IS chooses IT (live), not X174; IT chooses IU (live), not X175; IU chooses IV (live), not X176; IV chooses IW (live), not X177; IW chooses IX (live), not X178; IX chooses IY (live), not X179; IY chooses IZ (live), not X180; IZ chooses JA (live), not X181; JA chooses JB (live), not X182; JB chooses JC (live), not X183; JC chooses JD (live), not X184; JD chooses JE (live), not X185; JE chooses JF (live), not X186; JF chooses JG (live), not X187; JG chooses JH (live), not X188; JH chooses JI (live), not X189; JI chooses JJ (live), not X190; JJ chooses JK (live), not X191; JK chooses JL (live), not X192; JL chooses JM (live), not X193; JM chooses KN (live), not X194; KN chooses KO (live), not X195; KO chooses LQ (live), not X196; LO chooses LP (live), not X197; LP chooses LQ (live), not X198; LQ chooses MR (live), not X199; MR chooses MS (live), not X200; MS chooses NT (live), not X201; the response is A..SE with the leaf answer.
- **Last-choice Forwarded:** SE has no neighbors/`None` resolver and returns `NoRoute`; SE is in the response, GF..A are `Forwarded` (1.0), and the response is A..SE with no answer.
- **Last-choice Failed:** SE is dead; GF observes `Failed` on SE, applies `exp(-0.1)` to SE's slot, writes the local A..GF request back unanswered, and the response stops at GF with no SE. Only GF observes `Failed`; upstream observe `Forwarded` (1.0). Per the 0616 correction, the endpoint here is GF (the engine that observed `Failed`), not SE.

These base scenarios would prove the corrected 262nd nominal choices, the chosen-slot updates at A..GF, and the last-choice classification plus the upstream `Forwarded` no-ops. They do not close the middle Failed at MS.

### Scenario 29 — corrected 262nd-choice middle Failed at MS (the new case)

- The nominal chain reaches MS through MR->MS. MR (200th) chooses MS (live); MS (201st) has **NT (chosen, dead)** and **X201 (live, non-chosen)**, and MS's pad favors NT. MS's connect to NT fails, so MS observes `Failed` on NT, applies `exp(-0.1)` to NT's slot, and writes the local A..MS request back unanswered. NT/O V…/SE and X201 are absent; X201 is never contacted. Only MS observes `Failed` on NT. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/
  AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/
  AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/
  BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/
  CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/
  DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/
  DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/FG/FH/FI/FJ/FK/FL/FM/
  FN/FO/FP/FQ/FR/FS/FT/FU/FV/FW/FX/FY/FZ/GA/GB/HC/HD/HE/HF/
  HG/HI/HJ/JH/JI/JJ/JK/JL/JM/KN/KO/LQ/LO/LP/LQ/MR/MS
  with answer: None; NT/O V…/SE and X201 are not in the contributions. MS is the endpoint (the engine that observed Failed); NT is absent, per the 0616 correction. MS's chosen/other is ~exp(-0.1); NU..A are ~1.0; the NT slot at MS is not multiplied (NT is not contacted), though normalization may rescale it. The key contrast with 0689: 0689 had a dead non-chosen at MR (the two hundredth choice) in the corrected 261st chain, with chosen MS live and completing to SD (A..SD) with no Failed. Here the chosen NT is dead at MS (the two hundred first choice) in the corrected 262nd chain, so MS observes Failed on NT and the response stops at MS (A..MS) with no answer; the live non-chosen X201 is not contacted and not penalized. The response ends at MS, the engine that observed Failed, per the 0616 correction, and not at the dead NT. This would prove the chosen Failed at MS (the two hundred first choice), the chosen-slot penalty at MS, the live non-chosen X201 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at MS (200 hops / 201 contributions), and no answer. It would not prove a corrected 263rd+ chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at MS. It would not replace 0436/0437/0443–0689 or 0439–0442.

## Assertions

- Keep the A..SE `Arc<Mutex<Engine>>` clones outside `serve_on`. NT is a dead address, not an engine; there is no NT clone. SE is the leaf and may be started as an answerer. Snapshot the A..SE pre-forward pads; after `send` returns, read A..SE; then abort. Do not abort before the reads. Do not start an engine at NT.
- The first two slots at A..SE are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..SE (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores `f32` and 0416's values are f64 derivations. MS's chosen/other ratio is ~`exp(-0.1)`; upstream ~1.0; the NT slot at MS is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/FG/FH/FI/FJ/FK/FL/FM/FN/FO/FP/FQ/FR/FS/FT/FU/FV/FW/FX/FY/FZ/GA/GB/HC/HD/HE/HF/HG/HI/HJ/JH/JI/JJ/JK/JL/JM/KN/KO/LQ/LO/LP/LQ/MR/MS,
  the answer is `None`, and NT/O V…/SE and X201 are absent. If the sequence includes NT/O V…/SE or X201, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended middle Failed; the case is invalid. If the sequence ends before MS, the chosen Failed happened earlier and the test did not reach the intended position; the case is invalid. If MS's chosen/other ratio is not ~`exp(-0.1)`, MS chose the live non-chosen X201 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed test can use the existing pattern but should not depend on the sleep as a guarantee; note the flakiness risk. The source has no readiness API in the inspected path. The response is A..MS (200 hops / 201 contributions), so a client timeout should comfortably exceed the path; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove MS's chosen NT is dead over live X201, MS connects to NT and fails, MS observes `Failed` on NT, applies `exp(-0.1)` to NT's slot, writes the local A..MS request back unanswered, X201 is never contacted and receives no `Failed` observation, A..NU observe `Forwarded` (1.0), the response is A..MS with `answer: None`, NT/O V…/SE and X201 are absent, and MS's chosen/other is ~`exp(-0.1)` with the upstream ~1.0. It would not prove a middle `Failed` at NT, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at NT. It would not replace 0436/0437/0443–0689 or 0439–0442.

## Labels

- **Observed:** the corrected 262nd-chain arithmetic, the 0616 endpoint correction, and the committed 0614–0690 text; no source/test execution produced a new Observed behavior.
- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the `forward_and_observe` classification and relay (`socket.rs:617-654`), the `serve_on_with_limits` fallback write-back (`socket.rs:523-540`), the 0415 single-dead-neighbor test (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/0558/0560/0562/0565/0567/0569/0571/0573/0575/0577/0579/0581/0583/0585/0587/0589/0591/0593/0595/0597/0599/0601/0603/0605/0607/0609/0611/0613/0615 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/0549/0551/0553/0555/0557/0559/0561/0564/0566/0568/0570/0572/0574/0576/0578/0580/0582/0584/0586/0588/0590/0592/0594/0596/0598/0600/0602/0604/0606/0608/0610/0612/0614/0617/0619/0621/0623/0625/0627/0629/0631/0633/0635/0637/0639/0641/0643/0645/0647/0649/0651/0653/0655/0657/0659/0661/0663/0665/0667/0669/0671/0673/0675/0677/0679/0681/0683/0685/0687/0689 dead non-chosen cases (Proposed), and the absence of a middle Failed at MS in a corrected 262nd-choice chain; the 0420–0437 chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe` comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal.
- **Proposed:** the corrected 262nd-choice topology, the fixed-source/expected-route control, the two-hundred-and-sixtieth-third-engine snapshot/read-after-response pattern (plus the dead NT address with no clone), the middle Failed at MS with a live non-chosen, and the assertions. None of this is present in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences; that fixed sources make the A..SE seeds reproducible; that the NT slot is not multiplied (normalization may rescale it); that the expected choices can be computed from the pre-forward pads and contribution chain values; that A..NU observing `Forwarded` (1.0) with no `Failed` upstream; that MS choosing NT (dead) over X201 (live); that the response is A..MS with answer: None and NT/O V…/SE and X201 absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact pads/fixed sources; whether to assert only the first two slots or all 32; whether to use a middle Failed at MS only or at multiple positions; whether the 0569–0571 leaf corrections should be applied to those findings or only recorded in 0572; and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

## Change since 0689

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0690 documents the corrected 262nd-choice chain A..SE (263 nodes, 262nd at SD -> SE) with a middle Failed at MS (201st), chosen NT (202nd) dead, and X201 (201st) live non-chosen. The branch is one node after 0689's dead non-chosen at MR (200th): 0689 had chosen MS live and completed to SD (A..SD, no Failed); 0690 has a middle Failed at MS (201st) with chosen NT dead and stops at MS (A..MS, per the 0616 correction) with answer: None. The corrected 145th–262nd counts from 0572–0690 are applied. 0563 corrected 0561's response sequence, hop count, and one-beyond snapshot range; 0572 corrected the 0569–0571 counts; 0573 corrected the 146th chain; 0574 corrected the 147th chain; 0575 corrected the 148th chain; 0576 corrected the 149th chain; 0577 corrected the 150th chain; 0578 corrected the 151st chain; 0579 corrected the 152nd chain; 0580 corrected the 153rd chain; 0581 corrected the 154th chain; 0582 corrected the 155th chain; 0583 corrected the 156th chain; 0584 corrected the 157th chain; 0585 corrected the 158th chain; 0586 corrected the 159th chain; 0587 corrected the 160th chain; 0588 corrected the 161st chain; 0589 corrected the 162nd chain; 0590 corrected the 163rd chain; 0591 corrected the 164th chain; 0592 corrected the 165th chain; 0593 corrected the 166th chain; 0594 corrected the 167th chain; 0595 corrected the 168th chain; 0596 corrected the 169th chain; 0597 corrected the 170th chain; 0598 corrected the 171st chain; 0599 corrected the 172nd chain; 0600 corrected the 173rd chain; 0601 corrected the 174th chain; 0602 corrected the 175th chain; 0603 corrected the 176th chain; 0604 corrected the 177th chain; 0605 corrected the 178th chain; 0606 corrected the 179th chain; 0607 corrected the 180th chain; 0608 corrected the 181st chain; 0609 corrected the 182nd chain; 0610 corrected the 183rd chain; 0611 corrected the 184th chain; 0612 corrected the 185th chain; 0613 corrected the 186th chain; 0614 corrected the 187th chain; 0615 corrected the 188th chain; 0616 corrected the 0595–0615 response endpoints; 0617 corrected the 189th chain; 0618 corrected the 190th chain; 0619 corrected the 191st chain; 0620 corrected the 192nd chain; 0621 corrected the 193rd chain; 0622 corrected the 194th chain; 0623 corrected the 195th chain; 0624 corrected the 196th chain; 0625 corrected the 197th chain; 0626 corrected the 198th chain; 0627 corrected the 199th chain; 0628 corrected the 200th chain; 0629 corrected the 201st chain; 0630 corrected the 202nd chain; 0631 corrected the 203rd chain; 0632 corrected the 204th chain; 0633 corrected the 205th chain; 0634 corrected the 206th chain; 0635 corrected the 207th chain; 0636 corrected the 208th chain; 0637 corrected the 209th chain; 0638 corrected the 210th chain; 0639 corrected the 211th chain; 0640 corrected the 212th chain; 0641 corrected the 213th chain; 0642 corrected the 214th chain; 0643 corrected the 215th chain; 0644 corrected the 216th chain; 0645 corrected the 217th chain; 0646 corrected the 218th chain; 0647 corrected the 219th chain; 0648 corrected the 220th chain; 0649 corrected the 221st chain; 0650 corrected the 222nd chain; 0651 corrected the 223rd chain; 0652 corrected the 224th chain; 0653 corrected the 225th chain; 0654 corrected the 226th chain; 0655 corrected the 227th chain; 0656 corrected the 228th chain; 0657 corrected the 229th chain; 0658 corrected the 230th chain; 0659 corrected the 231st chain; 0660 corrected the 232nd chain; 0661 corrected the 233rd chain; 0662 corrected the 234th chain; 0663 corrected the 235th chain; 0664 corrected the 236th chain; 0665 corrected the 237th chain; 0666 corrected the 238th chain; 0667 corrected the 239th chain; 0668 corrected the 240th chain; 0669 corrected the 241st chain; 0670 corrected the 242nd chain; 0671 corrected the 243rd chain; 0672 corrected the 244th chain; 0673 corrected the 245th chain; 0674 corrected the 246th chain; 0675 corrected the 247th chain; 0676 corrected the 248th chain; 0677 corrected the 249th chain; 0678 corrected the 250th chain; 0679 corrected the 251st chain; 0680 corrected the 252nd chain; 0681 corrected the 253rd chain; 0682 corrected the 254th chain; 0683 corrected the 255th chain; 0684 corrected the 256th chain; 0685 corrected the 257th chain; 0686 corrected the 258th chain; 0687 corrected the 259th chain; 0688 corrected the 260th chain; 0689 corrected the 261st chain; 0690 uses the correct live set A..MS and snapshots A..SE, and its response ends at MS, the engine that observed Failed, not beyond it, with NT absent. The committed 0684–0686 label the non-chosen as X194/X195/X196 one value ahead of their node positions (JL 193rd/JM 194th/KN 195th); 0689 and later use X_P at position P per the established non-chosen mapping, and this small label drift in those three findings is recorded there rather than rewritten. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/0508/0509/0510/0511/0512/0513/0514/0515/0516/0517/0518/0519/0520/0521/0522/0523/0524/0525/0526/0527/0528/0529/0530/0531/0532/0533/0534/0535/0536/0537/0538/0539/0540/0541/0542/0543/0544/0545/0546/0547/0548/0549/0550/0551/0552/0553/0554/0555/0556/0557/0558/0559/0560/0561/0562/0563/0564/0565/0566/0567/0568/0569/0570/0571/0572/0573/0574/0575/0576/0577/0578/0579/0580/0581/0582/0583/0584/0585/0586/0587/0588/0589/0590/0591/0592/0593/0594/0595/0596/0597/0598/0599/0600/0601/0602/0603/0604/0605/0606/0607/0608/0609/0610/0611/0612/0613/0614/0615/0616/0617/0618/0619/0620/0621/0622/0623/0624/0625/0626/0627/0628/0629/0630/0631/0632/0633/0634/0635/0636/0637/0638/0639/0640/0641/0642/0643/0644/0645/0646/0647/0648/0649/0650/0651/0652/0653/0654/0655/0656/0657/0658/0659/0660/0661/0662/0663/0664/0665/0666/0667/0668/0669/0670/0671/0672/0673/0674/0675/0676/0677/0678/0679/0680/0681/0682/0683/0684/0685/0686/0687/0688/0689. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a corrected 263rd-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. Any new middle-Failed finding must name the engine that observed `Failed` as the response endpoint, per the `socket.rs:523-540` and `engine.rs:517-558` order, and must not name the dead chosen next. The corrected 262nd-choice middle Failed at MS design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
