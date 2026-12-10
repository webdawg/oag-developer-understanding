# 0780 — Corrected 352nd-choice chain with a middle Failed at SR

## Claim

0779 documented the corrected 351st-choice chain A..SR (352 nodes, 351st choice at SO → SR) with a dead **non-chosen** **X305 at SO (295th)**: SO had **SR (chosen, live)** and **X305 (dead, non-chosen)**. SO's pad favored SR; SO's connect to SR succeeded, SO relayed the chosen path to SR, and the answer propagated back; SR… and upstream observed `Forwarded` (1.0); no `Failed` occurred at any hop. The response was A..SR with the leaf answer; X305 was not in the contributions. 0780 documents the corrected **352nd-choice** chain A..ST (353 nodes, 352nd choice at SR → ST) with a middle `Failed` at **SR (296th)**: SR has **ST (chosen, dead)** and **X306 (live, non-chosen)**. SR's pad favors ST, not X306. SR's connect to ST fails, so SR observes `Failed` on ST, applies `exp(-0.1)` to ST's slot, and writes the local A..SR request back unanswered. The engines before SR observe `Forwarded` (1.0, not `Failed`); ST…/SR and X306 are absent; X306 is never contacted. Only SR observes `Failed` on ST. The response is A..SR with `answer: None` — SR is the engine that observed `Failed`, so SR is the endpoint and ST is absent, per the 0616 correction. The design is Proposed; the source repo is not modified.

## Why it matters

0779 documented the corrected 351st-choice dead non-chosen at SO (295th) in the corrected 351st chain A..SR, with chosen SR live and completing to SR (A..SR) with the leaf answer and no `Failed`. 0780 documents the corrected 352nd-choice middle `Failed` at SR (296th) in the corrected 352nd chain A..ST, with chosen ST dead and stopping at SR (A..SR) with `answer: None`. It would prove that a middle `Failed` at SR (296th) is observed only by SR, that ST is never contacted and leaves no `Failed` observation, that X306 is not contacted and not penalized, that the upstream ratios are ~1.0, and that SR's chosen/other is ~`exp(-0.1)`. It would distinguish the case from 0779: 0779 had a dead non-chosen at SO (295th) with chosen SR live and completing to SR (A..SR) with the leaf answer; 0780 has a middle `Failed` at SR (296th) with chosen ST dead and stops at SR (A..SR). It would not prove a dead non-chosen at SR, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at SR. It would not replace 0436/0437/0443–0780 or 0439–0442.

## The corrected 352nd-choice path

The nominal chain is A->B->…->ST, with 353 nodes and 352 choices. The critical segment is:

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
- MS (201st) chooses NT (live).
- NT (202nd) chooses OV (live).
- OV (203rd) chooses OW (live).
- OW (204th) chooses PX (live).
- PX (205th) chooses PY (live).
- PY (206th) chooses QZ (live).
- QZ (207th) chooses RA (live).
- RA (208th) chooses RB (live).
- RB (209th) chooses RC (live).
- RC (210th) chooses RD (live).
- RD (211th) chooses RE (live).
- RE (212th) chooses RF (live).
- RF (213th) chooses RG (live).
- RG (214th) chooses RH (live).
- RH (215th) chooses SI (live).
- SH (216th) chooses SI (live).
- SI (217th) chooses SJ (live).
- SJ (218th) chooses SK (live).
- SK (219th) chooses SL (live).
- SL (220th) chooses SM (live).
- SM (221st) chooses SN (live).
- SN (222nd) chooses SO (live).
- SO (223rd) chooses SR (live).
- SR (224th) chooses ST (live).
- ST (225th) chooses SJ (live).
- SJ (226th) chooses SK (live).
- SK (227th) chooses SL (live).
- SL (228th) chooses SM (live).
- SM (229th) chooses SN (live).
- SN (230th) chooses SO (live).
- SO (231st) chooses SR (live).
- SR (232nd) chooses ST (live).
- ST (233rd) chooses SJ (live).
- SJ (234th) chooses SK (live).
- SK (235th) chooses SL (live).
- SL (236th) chooses SM (live).
- SM (237th) chooses SN (live).
- SN (238th) chooses SO (live).
- SO (239th) chooses SR (live).
- SR (240th) chooses ST (live).
- ST (241st) chooses SJ (live).
- SJ (242nd) chooses SK (live).
- SK (243rd) chooses SL (live).
- SL (244th) chooses SM (live).
- SM (245th) chooses SN (live).
- SN (246th) chooses SO (live).
- SO (247th) chooses SR (live).
- SR (248th) chooses ST (live).
- ST (249th) chooses SJ (live).
- SJ (250th) chooses SK (live).
- SK (251st) chooses SL (live).
- SL (252nd) chooses SM (live).
- SM (253rd) chooses SN (live).
- SN (254th) chooses SO (live).
- SO (255th) chooses SR (live).
- SR (256th) chooses ST (live).
- ST (257th) chooses SJ (live).
- SJ (258th) chooses SK (live).
- SK (259th) chooses SL (live).
- SL (260th) chooses SM (live).
- SM (261st) chooses SN (live).
- SN (262nd) chooses SO (live).
- SO (263rd) chooses SR (live).
- SR (264th) chooses ST (live).
- ST (265th) chooses SJ (live).
- SJ (266th) chooses SK (live).
- SK (267th) chooses SL (live).
- SL (268th) chooses SM (live).
- SM (269th) chooses SN (live).
- SN (270th) chooses SO (live).
- SO (271st) chooses SR (live).
- SR (272nd) chooses ST (live).
- ST (273rd) chooses SJ (live).
- SJ (274th) chooses SK (live).
- SK (275th) chooses SL (live).
- SL (276th) chooses SM (live).
- SM (277th) chooses SN (live).
- SN (278th) chooses SO (live).
- SO (279th) chooses SR (live).
- SR (280th) chooses ST (live).
- ST (281st) chooses SJ (live).
- SJ (282nd) chooses SK (live) nominally.
- SK (283rd) chooses SL (live) nominally.
- SL (284th) chooses SM (live) nominally.
- SM (285th) chooses SN (live) nominally.
- SN (286th) chooses SO (live) nominally.
- SO (287th) chooses SR (live) nominally.
- SR (288th) chooses ST (live) nominally.
- ST (289th) chooses SJ (live) nominally.
- SJ (290th) chooses SK (live) nominally.
- SK (291st) chooses SL (live) nominally.
- SL (292nd) chooses SM (live) nominally.
- SM (293rd) chooses SN (live) nominally.
- SN (294th) chooses SO (live) nominally.
- SO (295th) chooses SR (live) nominally.
- SR (296th) has ST (chosen, dead) and X306 (live, non-chosen), and SR's pad favors ST. SR's connect to ST fails, so SR observes Failed on ST, applies exp(-0.1) to ST's slot, and writes the local A..SR request back unanswered. ST…/SR and X306 are absent; X306 is never contacted. Only SR observes Failed on ST. ST (297th) SJ (live) nominally, but ST is dead in this case, so the nominal tail ST->SJ->SK->SL->SM->SN->SO->SR is not followed. SJ (298th) SK (live) nominally; … nominal ST->SJ->…->SO->SR, with ST (353rd) the leaf. The 352nd choice is at SR -> ST.

The pads at the live engines A..SR are independent 32-slot pads; only the first two slots are routing slots at each node. The test keeps the A..SR `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..SR pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. SR is the engine that observed `Failed` and is the endpoint; it may be started as an answerer for the base last-choice scenarios. SR's non-chosen is X307; SI's non-chosen is X217; RI's non-chosen is X308; the earlier non-chosen assignments (BX X76 through RH X214) are as in the preceding findings. The expected choices are computed with `route` from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), …, SR's is SR's own (three hundred fifty-second). Fixed `RandomSource` values make the seeds reproducible; the test can also keep the real source and compute the choices from the response's contribution chain values. The pads/fixed sources should be chosen (or verified with `route`) so the expected choices are B at A, C at B, …, ST at SR. The test should not assume the first neighbor is chosen; it should assert the computed choice. If `route` says X306 at SR, the pad/fixed source is wrong and the case would not be a middle `Failed`; the case would be invalid.

### Base corrected 352nd-choice scenarios

The base cases are the corrected 352nd chain A..ST (353 nodes, 352 choices):

- **Answered:** A..ST with ST answering and X1–X453 not chosen; every hop up the chain is `Forwarded` (1.0); EB chooses EC (live), not X132; EC chooses ED (live), not X133; ED chooses EE (live), not X134; EE chooses EF (live), not X135; EF chooses FG (live), not X136; FG chooses FH (live), not X137; FH chooses FI (live), not X138; FI chooses FJ (live), not X139; FJ chooses FK (live), not X140; FK chooses FL (live), not X141; FL chooses FM (live), not X142; FM chooses FN (live), not X143; FN chooses FO (live), not X144; FO chooses FP (live), not X145; FP chooses FQ (live), not X146; FQ chooses FR (live), not X147; FR chooses FS (live), not X148; FS chooses FT (live), not X149; FT chooses FU (live), not X150; FU chooses FV (live), not X151; FV chooses FW (live), not X152; FW chooses FX (live), not X153; FX chooses FY (live), not X154; FY chooses FZ (live), not X155; FZ chooses GA (live), not X156; GA chooses GB (live), not X157; GB chooses HC (live), not X158; HC chooses HD (live), not X159; HD chooses HE (live), not X160; HE chooses HF (live), not X161; HF chooses HG (live), not X162; HG chooses HI (live), not X163; HI chooses HJ (live), not X164; HJ chooses HK (live), not X165; HK chooses HL (live), not X166; HL chooses HM (live), not X167; HM chooses HN (live), not X168; HN chooses HO (live), not X169; HO chooses IP (live), not X170; IP chooses IQ (live), not X171; IQ chooses IR (live), not X172; IR chooses IS (live), not X173; IS chooses IT (live), not X174; IT chooses IU (live), not X175; IU chooses IV (live), not X176; IV chooses IW (live), not X177; IW chooses IX (live), not X178; IX chooses IY (live), not X179; IY chooses IZ (live), not X180; IZ chooses JA (live), not X181; JA chooses JB (live), not X182; JB chooses JC (live), not X183; JC chooses JD (live), not X184; JD chooses JE (live), not X185; JE chooses JF (live), not X186; JF chooses JG (live), not X187; JG chooses JH (live), not X188; JH chooses JI (live), not X189; JI chooses JJ (live), not X190; JJ chooses JK (live), not X191; JK chooses JL (live), not X192; JL chooses JM (live), not X193; JM chooses KN (live), not X194; KN chooses KO (live), not X195; KO chooses LQ (live), not X196; LO chooses LP (live), not X197; LP chooses LQ (live), not X198; LQ chooses MR (live), not X199; MR chooses MS (live), not X200; MS chooses NT (live), not X201; NT chooses OV (live), not X202; OV chooses OW (live), not X203; OW chooses PX (live), not X204; PX chooses PY (live), not X205; PY chooses QZ (live), not X206; QZ chooses RA (live), not X207; RA chooses RB (live), not X208; RB chooses RC (live), not X209; RC chooses RD (live), not X210; RD chooses RE (live), not X211; RE chooses RF (live), not X212; RF chooses RG (live), not X213; RG chooses RH (live), not X214; RH chooses SI (live), not X215; SH chooses SI (live), not X216; SI chooses SJ (live), not X217; SJ chooses SK (live), not X218; SK chooses SL (live), not X219; SL chooses SM (live), not X220; SM chooses SN (live), not X221; SN chooses SO (live), not X222; SO chooses SR (live), not X223; SR chooses ST (live), not X224; ST chooses SJ (live), not X225; SJ chooses SK (live), not X226; SK chooses SL (live), not X227; SL chooses SM (live), not X228; SM chooses SN (live), not X229; SN chooses SO (live), not X230; SO chooses SR (live), not X231; SR chooses ST (live), not X232; ST chooses SJ (live), not X233; SJ chooses SK (live), not X234; SK chooses SL (live), not X235; SL chooses SM (live), not X236; SM chooses SN (live), not X237; SN chooses SO (live), not X238; SO chooses SR (live), not X239; SR chooses ST (live), not X240; ST chooses SJ (live), not X241; SJ chooses SK (live), not X242; SK chooses SL (live), not X243; SL chooses SM (live), not X244; SM chooses SN (live), not X245; SN chooses SO (live), not X246; SO chooses SR (live), not X247; SR chooses ST (live), not X248; ST chooses SJ (live), not X249; SJ chooses SK (live), not X250; SK chooses SL (live), not X251; SL chooses SM (live), not X252; SM chooses SN (live), not X253; SN chooses SO (live), not X254; SO chooses SR (live), not X255; SR chooses ST (live), not X256; ST chooses SJ (live), not X257; SJ chooses SK (live), not X258; SK chooses SL (live), not X259; SL chooses SM (live), not X260; SM chooses SN (live), not X261; SN chooses SO (live), not X262; SO chooses SR (live), not X263; SR chooses ST (live), not X264; ST chooses SJ (live), not X265; SJ chooses SK (live), not X266; SK chooses SL (live), not X267; SL chooses SM (live), not X268; SM chooses SN (live), not X269; SN chooses SO (live), not X270; SO chooses SR (live), not X271; SR chooses ST (live), not X272; ST chooses SJ (live), not X273; SJ chooses SK (live), not X274; SK chooses SL (live), not X275; SL chooses SM (live), not X276; SM chooses SN (live), not X277; SN chooses SO (live), not X278; SO chooses SR (live), not X279; SR chooses ST (live), not X280; ST chooses SJ (live), not X281; SJ chooses SK (live), not X282; SK chooses SL (live), not X283; SL chooses SM (live), not X284; SM chooses SN (live), not X285; SN chooses SO (live), not X286; SO chooses SR (live), not X287; SR chooses ST (live), not X288; ST chooses SJ (live), not X289; SJ chooses SK (live), not X290; SK chooses SL (live), not X291; SL chooses SM (live), not X292; SM chooses SN (live), not X293; SN chooses SO (live), not X294; SO chooses SR (live), not X295; SR chooses ST (live), not X296; ST chooses SJ (live), not X297; SJ chooses SK (live), not X298; SK chooses SL (live), not X299; SL chooses SM (live), not X300; SM chooses SN (live), not X301; SN chooses SO (live), not X302; SO chooses SR (live), not X303; SR chooses ST (live), not X304; ST chooses SJ (live), not X305; SJ chooses SK (live), not X306; SK chooses SL (live), not X307; SL chooses SM (live), not X308; SM chooses SN (live), not X309; SN chooses SO (live), not X310; SO chooses SR (live), not X311; SR chooses ST (live), not X312; ST chooses SJ (live), not X313; SJ chooses SK (live), not X314; SK chooses SL (live), not X315; SL chooses SM (live), not X316; SM chooses SN (live), not X317; SN chooses SO (live), not X318; SO chooses SR (live), not X319; SR chooses ST (live), not X320; ST chooses SJ (live), not X321; SJ chooses SK (live), not X322; SK chooses SL (live), not X323; SL chooses SM (live), not X324; SM chooses SN (live), not X325; SN chooses SO (live), not X326; SO chooses SR (live), not X327; SR chooses ST (live), not X328; ST chooses SJ (live), not X329; SJ chooses SK (live), not X330; SK chooses SL (live), not X331; SL chooses SM (live), not X332; SM chooses SN (live), not X333; SN chooses SO (live), not X334; SO chooses SR (live), not X335; SR chooses ST (live), not X336; ST chooses SJ (live), not X337; SJ chooses SK (live), not X338; SK chooses SL (live), not X339; SL chooses SM (live), not X340; SM chooses SN (live), not X341; SN chooses SO (live), not X342; SO chooses SR (live), not X343; SR chooses ST (live), not X344; ST chooses SJ (live), not X345; SJ chooses SK (live), not X346; SK chooses SL (live), not X347; SL chooses SM (live), not X348; SM chooses SN (live), not X349; SN chooses SO (live), not X350; SO chooses SR (live), not X351; SR chooses ST (live), not X352; last-choice Forwarded with ST having no neighbors/`None` resolver and returning `NoRoute`, so ST is in the response and GF..A are `Forwarded` (1.0); and last-choice Failed with ST dead, so GF observes `Failed` on ST, penalizes ST's slot, writes the local A..GF request back unanswered, and the response stops at GF with no ST. Per the 0616 correction, that endpoint is GF (the engine that observed `Failed`), not ST.

These base scenarios would prove the corrected 352nd nominal choices, the chosen-slot updates at A..GF, and the last-choice classification plus the upstream `Forwarded` no-ops. They do not close the middle Failed at SR.

### Scenario 110 — corrected 352nd-choice middle Failed at SR (the new case)

- The nominal chain reaches SR through SO->SR. SO (295th) chooses SR (live) nominally; SR (296th) has ST (chosen, dead) and X306 (live, non-chosen), and SR's pad favors ST. SR's connect to ST fails, so SR observes `Failed` on ST, applies `exp(-0.1)` to ST's slot, and writes the local A..SR request back unanswered. ST…/SR and X306 are absent; X306 is never contacted. Only SR observes `Failed` on ST. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/
  AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/
  AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/
  BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/
  CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/
  DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/
  DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/FG/FH/FI/FJ/FK/FL/FM/
  FN/FO/FP/FQ/FR/FS/FT/FU/FV/FW/FX/FY/FZ/GA/GB/HC/HD/HE/HF/
  HG/HI/HJ/JH/JI/JJ/JK/JL/JM/KN/KO/LQ/LO/LP/LQ/MR/MS/NT/OV/
  OW/PX/PY/QZ/RA/RB/RC/RD/RE/RF/RG/RH/SH/SI/SJ/SK/SL/SM/SN/SO/SR
  with `answer: None`; ST…/SR and X306 are not in the contributions. SR is the endpoint (the engine that observed `Failed`); ST is absent, per the 0616 correction. SR's chosen/other is ~exp(-0.1); SO..A are ~1.0; the ST slot at SR is not multiplied (ST is not contacted), though normalization may rescale it. The key contrast with 0779: 0779 had a dead non-chosen at SO (the two hundred ninety-fifth choice) in the corrected 351st chain, with chosen SR live and completing to SR (A..SR) with the leaf answer, no `Failed`. Here the chosen ST is dead at SR (the two hundred ninety-sixth choice) in the corrected 352nd chain, so SR observes `Failed` on ST and the response stops at SR (A..SR) with no answer; the live non-chosen X306 is not contacted and not penalized. The response ends at SR, the engine that observed `Failed`, per the 0616 correction, and not at the dead ST. This would prove the chosen Failed at SR (the two hundred ninety-sixth choice), the chosen-slot penalty at SR, the live non-chosen X306 non-contact/non-penalty, the upstream `Forwarded` no-ops, the contribution sequence stopping at SR (296 hops / 297 contributions), and no answer. It would not prove a dead non-chosen at SR, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at SR. It would not replace 0436/0437/0443–0780 or 0439–0442.

## Assertions

- Keep the A..SR `Arc<Mutex<Engine>>` clones outside `serve_on`. SR is the engine that observed `Failed` and is the endpoint; it may be started as an answerer for the base last-choice scenarios. Snapshot the A..SR pre-forward pads; after `send` returns, read A..SR; then abort. Do not abort before the reads.
- The first two slots at A..SR are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..SR (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores `f32` and 0416's values are f64 derivations. SR's chosen/other ratio is ~`exp(-0.1)`; upstream ~1.0; the ST slot at SR is not multiplied, though normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/FG/FH/FI/FJ/FK/FL/FM/FN/FO/FP/FQ/FR/FS/FT/FU/FV/FW/FX/FY/FZ/GA/GB/HC/HD/HE/HF/HG/HI/HJ/JH/JI/JJ/JK/JL/JM/KN/KO/LQ/LO/LP/LQ/MR/MS/NT/OV/OW/PX/PY/QZ/RA/RB/RC/RD/RE/RF/RG/RH/SH/SI/SJ/SK/SL/SM/SN/SO/SR,
  the answer is `None`, and ST…/SR and X306 are absent. If the sequence includes ST or is missing SR, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended middle `Failed`; the case is invalid. If SR's chosen/other ratio is not ~`exp(-0.1)`, SR chose X306 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed test can use the existing pattern but should not depend on the sleep as a guarantee; note the flakiness risk. The source has no readiness API in the inspected path. The nominal answered response is A..ST with the leaf answer (352 hops / 353 contributions); the failing response is A..SR (296 hops / 297 contributions), so a client timeout should comfortably exceed the path; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove SR's chosen ST is dead over live X306, SR connects to ST and fails, only SR observes `Failed` on ST, ST is never contacted and leaves no `Failed` observation, SO..A observe `Forwarded` (1.0), the response is A..SR with `answer: None`, ST is absent, and SR's chosen/other is ~`exp(-0.1)` with the upstream ~1.0. It would not prove a dead non-chosen at SR, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at SR. It would not replace 0436/0437/0443–0780 or 0439–0442.

## Labels

- **Observed:** the corrected 352nd-chain arithmetic, the 0616 endpoint correction, and the committed 0614–0780 text; no source/test execution produced a new Observed behavior.
- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the `forward_and_observe` classification and relay (`socket.rs:617-654`), the `serve_on_with_limits` fallback write-back (`socket.rs:523-540`), the 0415 single-dead-neighbor test (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/0558/0560/0562/0565/0567/0569/0571/0573/0575/0577/0579/0581/0583/0585/0587/0589/0591/0593/0595/0597/0599/0601/0603/0605/0607/0609/0611/0613/0615 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/0549/0551/0553/0555/0557/0559/0561/0564/0566/0568/0570/0572/0574/0576/0578/0580/0582/0584/0586/0588/0590/0592/0594/0596/0598/0600/0602/0604/0606/0608/0610/0612/0614/0617/0619/0621/0623/0625/0627/0629/0631/0633/0635/0637/0639/0641/0643/0645/0647/0649/0651/0653/0655/0657/0659/0661/0663/0665/0667/0669/0671/0673/0675/0677/0679/0681/0683/0685/0687/0689/0691/0693/0695/0697/0699/0701 dead non-chosen cases (Proposed), and the absence of a middle `Failed` at SR in a corrected 352nd-choice chain; the 0420–0437 chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe` comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal.
- **Proposed:** the corrected 352nd-choice topology, the fixed-source/expected-route control, the three-hundred-and-thirteenth-engine snapshot/read-after-response pattern (plus the dead ST address with no clone), the middle `Failed` at SR with a live non-chosen, and the assertions. None of this is present in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences; that fixed sources make the A..SR seeds reproducible; that the ST slot is not multiplied (normalization may rescale it); that the expected choices can be computed from the pre-forward pads and contribution chain values; that SO.. observing `Forwarded` (1.0) with no `Failed` upstream; that SR choosing ST (dead) over X306 (live); that the response is A..SR with `answer: None` and ST…/SR and X306 absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact pads/fixed sources; whether to assert only the first two slots or all 32; whether to use a middle `Failed` at SR only or at multiple positions; whether the 0569–0571 leaf corrections should be applied to those findings or only recorded in 0572; and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

## Next investigation

Named next file/symbol: a corrected 353rd-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. Any new middle-Failed finding must name the engine that observed `Failed` as the response endpoint, per the `socket.rs:523-540` and `engine.rs:517-558` order, and must not name the dead chosen next. The corrected 352nd-choice middle Failed at SR design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
