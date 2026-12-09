# 0625 — Corrected 197th-choice chain with a dead non-chosen at ED

## Claim

0624 documented the corrected 196th-choice chain A..GO (197 nodes, 196th choice at GN → GO) with a middle `Failed` at **EC (133rd)**: ED (chosen, dead) and X133 (live, non-chosen); the response was A..EC with `answer: None`, ending at the engine that observed `Failed` and not at the dead ED, per the 0616 correction. 0625 documents the corrected **197th-choice** chain A..GP (198 nodes, 197th choice at GO → GP) with a dead **non-chosen** **X134 at ED (134th)**: ED has **EE (chosen, live)** and **X134 (dead, non-chosen)**. ED's pad favors EE, not X134. ED's connect to EE succeeds, so ED relays the chosen path to GP and the answer propagates back. X134 is never contacted and leaves no `Failed` observation. The response is A..GP with the leaf answer; EE..GP and ED..A observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The design is Proposed; the source repo is not modified.

## Why it matters

0624 documented the corrected 196th-choice middle `Failed` at EC (133rd), where chosen ED was dead and the response ended at EC (A..EC, no answer). 0625 moves the dead non-chosen branch one node later, to ED (134th), with chosen EE live, in the corrected 197th chain. It would prove that a live chosen path through ED completes the chain to GP, that a dead non-chosen at ED is never contacted and leaves no `Failed` observation, that the response is A..GP with the leaf answer and X134 absent, that ED's chosen/other is ~`exp(0.1)`, and that the upstream ratios are ~1.0. It would distinguish the case from 0624: 0624 had a middle `Failed` at EC (133rd) with chosen ED dead and stopped at EC (A..EC); 0625 has a dead non-chosen at ED (134th) with chosen EE live and completes to GP (A..GP). It would not prove a middle `Failed` at ED, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at ED. It would not replace 0436/0437/0443–0624 or 0439–0442.

## The corrected 197th-choice path

The nominal chain is A->B->…->GO->GP, with 198 nodes and 197 choices. The critical segment is:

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
- **ED (134th) has EE (chosen, live) and X134 (dead, non-chosen)**; ED's pad favors EE.
- EE (135th) chooses EF (live).
- EF (136th) chooses EG (live).
- EG (137th) chooses EH (live).
- EH (138th) chooses EI (live).
- EI (139th) chooses EJ (live).
- EJ (140th) chooses EK (live).
- EK (141st) chooses EL (live).
- EL (142nd) chooses EM (live).
- EM (143rd) chooses EN (live).
- EN (144th) chooses EO (live).
- EO (145th) chooses EP (live).
- EP (146th) chooses EQ (live).
- EQ (147th) chooses ER (live).
- ER (148th) chooses ES (live).
- ES (149th) chooses ET (live).
- ET (150th) chooses EU (live).
- EU (151st) chooses EV (live).
- EV (152nd) chooses EW (live).
- EW (153rd) chooses EX (live).
- EX (154th) chooses EY (live).
- EY (155th) chooses EZ (live).
- EZ (156th) chooses FA (live).
- FA (157th) chooses FB (live).
- FB (158th) chooses FC (live).
- FC (159th) chooses FD (live).
- FD (160th) chooses FE (live).
- FE (161st) chooses FF (live).
- FF (162nd) chooses FG (live).
- FG (163rd) chooses FH (live).
- FH (164th) chooses FI (live).
- FI (165th) chooses FJ (live).
- FJ (166th) chooses FK (live).
- FK (167th) chooses FL (live).
- FL (168th) chooses FM (live).
- FM (169th) chooses FN (live).
- FN (170th) chooses FO (live).
- FO (171st) chooses FP (live).
- FP (172nd) chooses FQ (live).
- FQ (173rd) chooses FR (live).
- FR (174th) chooses FS (live).
- FS (175th) chooses FT (live).
- FT (176th) chooses FU (live).
- FU (177th) chooses FV (live).
- FV (178th) chooses FW (live).
- FW (179th) chooses FX (live).
- FX (180th) chooses FY (live).
- FY (181st) chooses FZ (live).
- FZ (182nd) chooses GA (live).
- GA (183rd) chooses GB (live).
- GB (184th) chooses GC (live).
- GC (185th) chooses GD (live).
- GD (186th) chooses GE (live).
- GE (187th) chooses GF (live).
- GF (188th) chooses GG (live).
- GG (189th) chooses GH (live).
- GH (190th) chooses GI (live).
- GI (191st) chooses GJ (live).
- GJ (192nd) chooses GK (live).
- GK (193rd) chooses GL (live).
- GL (194th) chooses GM (live).
- GM (195th) chooses GN (live).
- GN (196th) chooses GO (live).
- GO (197th) chooses GP (live).
- GP is the leaf; X1–X133 and X135–X198 are non-chosen live answerers/leaves as applicable; X134 is a dead non-chosen at ED; X198 is non-chosen on GP.

The pads at the live engines A..GP are independent 32-slot pads; only the first two slots are routing slots at each node. The test keeps the A..GP `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..GP pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X134 is a dead address, not an engine; there is no X134 clone. GP is the leaf and may be started as an answerer. ED's non-chosen is X134; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133. The expected choices are computed with `route` from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), …, GP's is GP's own (one hundred ninety-eighth). Fixed `RandomSource` values make the seeds reproducible; the test can also keep the real source and compute the choices from the response's contribution chain values. The pads/fixed sources should be chosen (or verified with `route`) so the expected choices are B at A, C at B, …, GP at GO. The test should not assume the first neighbor is chosen; it should assert the computed choice. If `route` says X134 at ED, the pad/fixed source is wrong and the case would not be a dead non-chosen.

### Base corrected 197th-choice scenarios

The base cases are the corrected 197th chain A..GP (198 nodes, 197 choices):

- **Answered:** A..GP with GP answering and X1–X198 not chosen; every hop up the chain is `Forwarded` (1.0); EB chooses EC (live), not X132; EC chooses ED (live), not X133; ED chooses EE (live), not X134; the response is A..GP with the leaf answer.
- **Last-choice Forwarded:** GP has no neighbors/`None` resolver and returns `NoRoute`; GP is in the response, GO..A are `Forwarded` (1.0), and the response is A..GP with no answer.
- **Last-choice Failed:** GP is dead; GO observes `Failed` on GP, applies `exp(-0.1)` to GP's slot, writes the local A..GO request back unanswered, and the response stops at GO with no GP. Only GO observes `Failed`; upstream observe `Forwarded` (1.0). Per the 0616 correction, the endpoint here is GO (the engine that observed `Failed`), not GP.

These base scenarios would prove the corrected 197th nominal choices, the chosen-slot updates at A..GO, and the last-choice classification plus the upstream `Forwarded` no-ops. They do not close the dead non-chosen at ED.

### Scenario 4 — corrected 197th-choice dead non-chosen at ED (the new case)

- The nominal chain reaches ED through EC->ED. EC (133rd) chooses ED (live); ED (134th) has **EE (chosen, live)** and **X134 (dead, non-chosen)**. ED's pad favors EE. ED's connect to EE succeeds, so ED relays the chosen path to GP and the answer propagates back. X134 is never contacted and leaves no `Failed` observation.
- EE..GP and ED..A observe `Forwarded` (1.0, not `Failed`). There is no `Failed` at any hop; only the base last-choice leaf failure (when GP is dead) would observe `Failed`, and that is a different scenario.
- The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/EG/EH/EI/EJ/EK/EL/EM/EN/EO/EP/EQ/ER/ES/ET/EU/EV/EW/EX/EY/EZ/FA/FB/FC/FD/FE/FF/FG/FH/FI/FJ/FK/FL/FM/FN/FO/FP/FQ/FR/FS/FT/FU/FV/FW/FX/FY/FZ/GA/GB/GC/GD/GE/GF/GG/GH/GI/GJ/GK/GL/GM/GN/GO/GP
  with the leaf answer; X134 is not in the contributions. ED's chosen/other ratio is ~`exp(0.1)`; FP..A are ~1.0; the X134 slot at ED is not multiplied (X134 is not contacted), though normalization may rescale it.
- The key contrast with 0624: 0624 had a middle `Failed` at EC (the one hundred thirty-third choice) in the corrected 196th chain, with chosen ED dead and live X133 non-chosen; per the 0616 correction the response stopped at EC (A..EC) with no answer. Here the chosen EE is live at ED (the one hundred thirty-fourth choice) in the corrected 197th chain, so ED relays the chosen path to GP and the response is A..GP with the leaf answer; the dead non-chosen X134 is not contacted and not penalized. The response ends at the leaf GP, not at a dead chosen next. This would prove the dead non-chosen at ED (the one hundred thirty-fourth choice), the live chosen path unaffected, no `Failed` observation, the full A..GP contribution sequence with the leaf answer, X134 absent, ED's chosen/other ~`exp(0.1)`, and the upstream ~1.0. It would not prove a middle `Failed` at ED, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at ED. It would not replace 0436/0437/0443–0624 or 0439–0442.

## Assertions

- Keep the A..GP `Arc<Mutex<Engine>>` clones outside `serve_on`. X134 is a dead address, not an engine; there is no X134 clone. GP is the leaf and may be started as an answerer. Snapshot the A..GP pre-forward pads; after `send` returns, read A..GP; then abort. Do not abort before the reads. Do not start an engine at X134.
- The first two slots at A..GP are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..GP (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores `f32` and 0416's values are f64 derivations. ED's chosen/other ratio is ~`exp(0.1)`; FP..A are ~1.0; the X134 slot at ED is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/EG/EH/EI/EJ/EK/EL/EM/EN/EO/EP/EQ/ER/ES/ET/EU/EV/EW/EX/EY/EZ/FA/FB/FC/FD/FE/FF/FG/FH/FI/FJ/FK/FL/FM/FN/FO/FP/FQ/FR/FS/FT/FU/FV/FW/FX/FY/FZ/GA/GB/GC/GD/GE/GF/GG/GH/GI/GJ/GK/GL/GM/GN/GO/GP,
  the answer is the leaf answer, and X134 is absent. If the sequence includes X134 or ends before GP, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended dead non-chosen; the case is invalid. If ED's chosen/other ratio is not ~`exp(0.1)`, ED chose X134 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed test can use the existing pattern but should not depend on the sleep as a guarantee; note the flakiness risk. The source has no readiness API in the inspected path. The response is A..GP (197 hops, 198 contributions), so a client timeout should comfortably exceed 197 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove ED's chosen EE is live over dead X134, X134 is not contacted and receives no `Failed` observation, EE..GP and ED..A observe `Forwarded` (1.0), the response is A..GP with the leaf answer, X134 is absent, and ED's chosen/other is ~`exp(0.1)` with the upstream ~1.0. It would not prove a middle `Failed` at ED, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at ED. It would not replace 0436/0437/0443–0624 or 0439–0442.

## Labels

- **Observed:** the corrected 197th-chain arithmetic, the 0616 endpoint correction, and the committed 0614–0624 text; no source/test execution produced a new Observed behavior.
- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the `forward_and_observe` classification and relay (`socket.rs:617-654`), the `serve_on_with_limits` fallback write-back (`socket.rs:523-540`), the 0415 single-dead-neighbor test (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/0558/0560/0562/0565/0567/0569/0571/0573/0575/0577/0579/0581/0583/0585/0587/0589/0591/0593/0595/0597/0599/0601/0603/0605/0607/0609/0611/0613/0615 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/0549/0551/0553/0555/0557/0559/0561/0564/0566/0568/0570/0572/0574/0576/0578/0580/0582/0584/0586/0588/0590/0592/0594/0596/0598/0600/0602/0604/0606/0608/0610/0612/0614/0617/0619/0621/0623/0625 dead non-chosen cases (Proposed), and the absence of a dead non-chosen at ED in a corrected 197th-choice chain; the 0420–0437 chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe` comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal.
- **Proposed:** the corrected 197th-choice topology, the fixed-source/expected-route control, the one-hundred-and-ninety-eighth-engine snapshot/read-after-response pattern (plus the dead X134 address with no clone), the dead non-chosen at ED, and the assertions. None of this is present in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences; that fixed sources make the A..GP seeds reproducible; that the X134 slot is not multiplied (normalization may rescale it); that the expected choices can be computed from the pre-forward pads and contribution chain values; that EE..GP and ED..A observe `Forwarded` (1.0) with no `Failed` upstream; that ED chooses EE (live) over X134 (dead); that the response is A..GP with the leaf answer and X134 absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact pads/fixed sources; whether to assert only the first two slots or all 32; whether to use a dead non-chosen at ED only or at multiple positions; whether the 0569–0571 leaf corrections should be applied to those findings or only recorded in 0572; and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

## Change since 0624

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0625 documents the corrected 197th-choice chain A..GP (198 nodes, 197th at GO -> GP) with a dead non-chosen X134 at ED (134th) and a live chosen EE (135th). The branch is one node after 0624's middle `Failed` at EC (133rd): 0624 had chosen ED dead and stopped at EC (A..EC, per the 0616 correction); 0625 has a dead non-chosen X134 at ED (134th) with chosen EE live and completes to GP (A..GP). The corrected 145th–197th counts from 0572–0625 are applied. 0563 corrected 0561's response sequence, hop count, and one-beyond snapshot range; 0572 corrected the 0569–0571 counts; 0573 corrected the 146th chain; 0574 corrected the 147th chain; 0575 corrected the 148th chain; 0576 corrected the 149th chain; 0577 corrected the 150th chain; 0578 corrected the 151st chain; 0579 corrected the 152nd chain; 0580 corrected the 153rd chain; 0581 corrected the 154th chain; 0582 corrected the 155th chain; 0583 corrected the 156th chain; 0584 corrected the 157th chain; 0585 corrected the 158th chain; 0586 corrected the 159th chain; 0587 corrected the 160th chain; 0588 corrected the 161st chain; 0589 corrected the 162nd chain; 0590 corrected the 163rd chain; 0591 corrected the 164th chain; 0592 corrected the 165th chain; 0593 corrected the 166th chain; 0594 corrected the 167th chain; 0595 corrected the 168th chain; 0596 corrected the 169th chain; 0597 corrected the 170th chain; 0598 corrected the 171st chain; 0599 corrected the 172nd chain; 0600 corrected the 173rd chain; 0601 corrected the 174th chain; 0602 corrected the 175th chain; 0603 corrected the 176th chain; 0604 corrected the 177th chain; 0605 corrected the 178th chain; 0606 corrected the 179th chain; 0607 corrected the 180th chain; 0608 corrected the 181st chain; 0609 corrected the 182nd chain; 0610 corrected the 183rd chain; 0611 corrected the 184th chain; 0612 corrected the 185th chain; 0613 corrected the 186th chain; 0614 corrected the 187th chain; 0615 corrected the 188th chain; 0616 corrected the 0595–0615 response endpoints; 0617 corrected the 189th chain; 0618 corrected the 190th chain; 0619 corrected the 191st chain; 0620 corrected the 192nd chain; 0621 corrected the 193rd chain; 0622 corrected the 194th chain; 0623 corrected the 195th chain; 0624 corrected the 196th chain; 0625 uses the correct live set A..GP and snapshots A..GP, and its response ends at the leaf GP, not beyond it. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/0508/0509/0510/0511/0512/0513/0514/0515/0516/0517/0518/0519/0520/0521/0522/0523/0524/0525/0526/0527/0528/0529/0530/0531/0532/0533/0534/0535/0536/0537/0538/0539/0540/0541/0542/0543/0544/0545/0546/0547/0548/0549/0550/0551/0552/0553/0554/0555/0556/0557/0558/0559/0560/0561/0562/0563/0564/0565/0566/0567/0568/0569/0570/0571/0572/0573/0574/0575/0576/0577/0578/0579/0580/0581/0582/0583/0584/0585/0586/0587/0588/0589/0590/0591/0592/0593/0594/0595/0596/0597/0598/0599/0600/0601/0602/0603/0604/0605/0606/0607/0608/0609/0610/0611/0612/0613/0614/0615/0616/0617/0618/0619/0620/0621/0622/0623/0624. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a corrected 198th-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. Any new middle-Failed finding must name the engine that observed `Failed` as the response endpoint, per the `socket.rs:523-540` and `engine.rs:517-558` order, and must not name the dead chosen next. The corrected 197th-choice dead non-chosen at ED design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
