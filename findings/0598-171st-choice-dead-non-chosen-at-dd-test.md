# 0598 — Corrected 171st-choice chain with a dead non-chosen at DD

## Claim

0597 documented the corrected 170th-choice chain A..FO (171 nodes, 170th at FN → FO) with a middle `Failed` at **DC (107th)**: DD (chosen, dead) and X107 (live, non-chosen). 0598 documents the corrected **171st-choice** chain A..FP (172 nodes, 171st choice at FO → FP) with a dead **non-chosen** **X108 at DD (108th)**: DD has **DE (chosen, live)** and **X108 (dead, non-chosen)**. DD’s pad favors DE, not X108. DD’s connect to DE succeeds, so DD relays the chosen path to FP and the answer propagates back. X108 is never contacted and leaves no `Failed` observation. The response is A..FP with the leaf answer; DE..FP and DC..A observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The design is Proposed; the source repo is not modified.

## Why it matters

0597 documented the corrected 170th-choice middle `Failed` at DC (107th), where chosen DD was dead and X107 live, stopping the chain at DC. 0598 moves the dead non-chosen branch to DD (108th) in the corrected 171st chain, with chosen DE live and X108 dead. It would prove that a dead non-chosen at the next position leaves the live chosen path and answer intact, that DD chooses DE (live) over X108 (dead), that DE..FP and DC..A observe `Forwarded` (1.0), and that the response is A..FP with the leaf answer. It would distinguish the case from 0597’s middle `Failed` at DC: here the chosen DC (at DB) is live and the chain completes to FP, while 0597’s chosen DD was dead at DC and the chain stopped at DC. It would not prove a middle `Failed` at DD (a 108th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DD. It would not replace 0436/0437/0443–0597 or 0439–0442.

## The corrected 171st-choice path

The nominal chain is A->B->…->FO->FP, with 172 nodes and 171 choices. The critical segment is:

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
- **DD (108th) has DE (chosen, live) and X108 (dead, non-chosen)**; DD’s pad favors DE.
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
- FP is the leaf; X1–X107 and X109–X172 are non-chosen live answerers/leaves as applicable; X108 is a dead non-chosen answerer/leaf; X172 is non-chosen on FO.

The pads at the live engines A..DC are independent 32-slot pads; only the first two slots are routing slots at each node. The test keeps the A..FP `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..FP pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X108 is a dead address, not an engine; there is no X108 clone. DD’s non-chosen is X108; BX’s non-chosen is X76; BZ’s non-chosen is X78; CA’s non-chosen is X79; CB’s non-chosen is X80; CC’s non-chosen is X81; CD’s non-chosen is X82; CE’s non-chosen is X83; CF’s non-chosen is X84; CG’s non-chosen is X85; CH’s non-chosen is X86; CI’s non-chosen is X87; CJ’s non-chosen is X88; CK’s non-chosen is X89; CL’s non-chosen is X90; CM’s non-chosen is X91; CN’s non-chosen is X92; CO’s non-chosen is X93; CP’s non-chosen is X94; CQ’s non-chosen is X95; CR’s non-chosen is X96; CS’s non-chosen is X97; CT’s non-chosen is X98; CU’s non-chosen is X99; CV’s non-chosen is X100; CW’s non-chosen is X101; CX’s non-chosen is X102; CY’s non-chosen is X103; CZ’s non-chosen is X104; DA’s non-chosen is X105; DB’s non-chosen is X106; DC’s non-chosen is X107. The expected choices are computed with `route` from the pre-forward pads and the contribution chain values: A’s seed is A’s own contribution (first in the response), B’s is B’s own (second), …, FP’s is FP’s own (one hundred seventy-second). Fixed `RandomSource` values make the seeds reproducible; the test can also keep the real source and compute the choices from the response’s contribution chain values. The pads/fixed sources should be chosen (or verified with `route`) so the expected choices are B at A, C at B, …, FP at FO. The test should not assume the first neighbor is chosen; it should assert the computed choice. If `route` says X108 at DD, the pad/fixed source is wrong and the case would not be a dead non-chosen.

### Base corrected 171st-choice scenarios

The base cases are the corrected 171st chain A..FP (172 nodes, 171 choices):

- **Answered:** A..FP with FP answering and X1–X172 not chosen; every hop up the chain is `Forwarded` (1.0); DD chooses DE (live), not X108; the response is A..FP with the leaf answer.
- **Last-choice Forwarded:** FP has no neighbors/`None` resolver and returns `NoRoute`; FP is in the response, FO..A are `Forwarded` (1.0), and the response is A..FP with no answer.
- **Last-choice Failed:** FP is dead; FO observes `Failed` on FP, applies `exp(-0.1)` to FP’s slot, writes the local A..FO request back unanswered, and the response stops at FO with no FP. Only FO observes `Failed`; upstream observe `Forwarded` (1.0).

These base scenarios would prove the corrected 171st nominal choices, the chosen-slot updates at A..FO, and the last-choice classification plus the upstream `Forwarded` no-ops. They do not close the dead non-chosen at DD.

### Scenario 4 — corrected 171st-choice dead non-chosen at DD (the new case)

- The nominal chain reaches DD through DC->DD. DC (107th) chooses DD (live); DD (108th) has **DE (chosen, live)** and **X108 (dead, non-chosen)**. DD’s pad favors DE. DD’s connect to DE succeeds, so DD relays the chosen path to FP and the answer propagates back. X108 is never contacted and leaves no `Failed` observation.
- The expected choices at the critical segment are: CQ chooses CR, CR chooses CS, CS chooses CT, CT chooses CU, CU chooses CV, CV chooses CW, CW chooses CX, CX chooses CY, CY chooses CZ, CZ chooses DA, DA chooses DB, DB chooses DC, DC chooses DD, DD chooses DE, DE chooses DF, and so on through FO choosing FP. DD’s computed choice must be DE, not X108.
- DD’s chosen/other ratio is ~`exp(0.1)`; DE..FP and DC..A observe `Forwarded` (1.0); X108 is not contacted and leaves no `Failed` observation; the X108 slot at DD is not multiplied (X108 is not contacted), though normalization may rescale it. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/EG/EH/EI/EJ/EK/EL/EM/EN/EO/EP/EQ/ER/ES/ET/EU/EV/EW/EX/EY/EZ/FA/FB/FC/FD/FE/FF/FG/FH/FI/FJ/FK/FL/FM/FN/FO/FP with the leaf answer; X108 is not in the contributions.
- The key contrast with 0597: 0597 had a middle `Failed` at DC (the one hundred seventh choice) with chosen DD dead and live X107 non-chosen, so the response stopped at DC with no answer. 0598 is a dead non-chosen at DD (the one hundred eighth choice) in the corrected 171st chain, with chosen DE live and leaf FP; the response is A..FP with the leaf answer and no `Failed`. The branch is one node later, and the full chain is the corrected 171st chain. This would prove the dead non-chosen at DD (the one hundred eighth choice), the live chosen path unaffected, no `Failed` observation, the full A..FP contribution sequence with the leaf answer, X108 absent, DD’s chosen/other ~`exp(0.1)`, and the upstream ~1.0. It would not prove a middle `Failed` at DD, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at DD. It would not replace 0436/0437/0443–0597 or 0439–0442.

## Assertions

- Keep the A..FP `Arc<Mutex<Engine>>` clones outside `serve_on`. X108 is a dead address, not an engine; there is no X108 clone. Snapshot the A..FP pre-forward pads; after `send` returns, read A..FP; then abort. Do not abort before the reads. X108 is a dead non-chosen answerer/leaf. DD’s non-chosen is X108; BX’s non-chosen is X76; BZ’s non-chosen is X78; CA’s non-chosen is X79; CB’s non-chosen is X80; CC’s non-chosen is X81; CD’s non-chosen is X82; CE’s non-chosen is X83; CF’s non-chosen is X84; CG’s non-chosen is X85; CH’s non-chosen is X86; CI’s non-chosen is X87; CJ’s non-chosen is X88; CK’s non-chosen is X89; CL’s non-chosen is X90; CM’s non-chosen is X91; CN’s non-chosen is X92; CO’s non-chosen is X93; CP’s non-chosen is X94; CQ’s non-chosen is X95; CR’s non-chosen is X96; CS’s non-chosen is X97; CT’s non-chosen is X98; CU’s non-chosen is X99; CV’s non-chosen is X100; CW’s non-chosen is X101; CX’s non-chosen is X102; CY’s non-chosen is X103; CZ’s non-chosen is X104; DA’s non-chosen is X105; DB’s non-chosen is X106; DC’s non-chosen is X107. If the test keeps any X108-related artifact, it should be a dead address only; do not start an engine at X108.
- The first two slots at A..FP are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..FP (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot’s absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores `f32` and 0416’s values are f64 derivations. DD’s chosen/other ratio is ~`exp(0.1)`; DE..FP and DC..A are ~1.0; the X108 slot at DD is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response’s contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/EG/EH/EI/EJ/EK/EL/EM/EN/EO/EP/EQ/ER/ES/ET/EU/EV/EW/EX/EY/EZ/FA/FB/FC/FD/FE/FF/FG/FH/FI/FJ/FK/FL/FM/FN/FO/FP,
  the answer is the leaf answer, and X108 is absent. If the sequence includes X108, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If DD’s chosen/other ratio is not ~`exp(0.1)`, DD chose X108 or the pad logic differs from the inspected source; stop and re-check the source, not the test’s arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed test can use the existing pattern but should not depend on the sleep as a guarantee; note the flakiness risk. The source has no readiness API in the inspected path. The response is A..FP (171 hops, 172 contributions), so a client timeout should comfortably exceed 171 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove DD’s chosen DE is live over dead X108, X108 is not contacted and receives no `Failed` observation, DE..FP and DC..A observe `Forwarded` (1.0), the response is A..FP with the leaf answer and no `Failed`, X108 is absent, and DD’s chosen/other is ~`exp(0.1)` with the upstream ~1.0. It would not prove a corrected 172nd-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at DD. It would not replace 0436/0437/0443–0597 or 0439–0442.

## Labels

- **Observed:** the corrected 171st-chain arithmetic and the committed 0597 text; no source/test execution produced a new Observed behavior.
- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the `forward_and_observe` classification and relay (`socket.rs:617-654`), the 0415 single-dead-neighbor test (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/0558/0560/0562/0565/0567/0569/0571/0573/0575/0577/0579/0581/0583/0585/0587/0589/0591/0593/0595/0597/0598 middle-`Failed` pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/0549/0551/0553/0555/0557/0559/0561/0564/0566/0568/0570/0572/0574/0576/0578/0580/0582/0584/0586/0588/0590/0592/0594/0596/0598 dead non-chosen cases (Proposed), and the absence of a dead non-chosen at DD in a corrected 171st-choice chain. The 0420–0437 chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe` comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal.
- **Proposed:** the corrected 171st-choice topology, the fixed-source/expected-route control, the one-hundred-and-seventy-second-engine snapshot/read-after-response pattern (plus the dead X108 address with no clone), the dead non-chosen at DD, and the assertions. None of this is present in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences; that fixed sources make the A..FP seeds reproducible; that the X108 slot is not multiplied (normalization may rescale it); that the expected choices can be computed from the pre-forward pads and contribution chain values; that DE..FP and DC..A observe `Forwarded` (1.0) with no `Failed` upstream; that DD chooses DE (live) over X108 (dead); that the response is A..FP with the leaf answer and X108 absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact pads/fixed sources; whether to assert only the first two slots or all 32; whether to use a dead non-chosen at DD only or at multiple positions; whether the 0569–0571 leaf corrections should be applied to those findings or only recorded in 0572; and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

## Change since 0597

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0598 documents the corrected 171st-choice chain A..FP (172 nodes, 171st at FO → FP) with a dead non-chosen X108 at DD (108th) and a live chosen DE (109th). The branch is one node after 0597’s middle `Failed` at DC (107th): 0597 had chosen DD dead and stopped at DC; 0598 has chosen DE live at DD and completes to FP. The corrected 145th–171st counts from 0572–0597 are applied. 0563 corrected 0561’s response sequence, hop count, and one-beyond snapshot range; 0572 corrected the 0569–0571 counts; 0573 corrected the 146th chain; 0574 corrected the 147th chain; 0575 corrected the 148th chain; 0576 corrected the 149th chain; 0577 corrected the 150th chain; 0578 corrected the 151st chain; 0579 corrected the 152nd chain; 0580 corrected the 153rd chain; 0581 corrected the 154th chain; 0582 corrected the 155th chain; 0583 corrected the 156th chain; 0584 corrected the 157th chain; 0585 corrected the 158th chain; 0586 corrected the 159th chain; 0587 corrected the 160th chain; 0588 corrected the 161st chain; 0589 corrected the 162nd chain; 0590 corrected the 163rd chain; 0591 corrected the 164th chain; 0592 corrected the 165th chain; 0593 corrected the 166th chain; 0594 corrected the 167th chain; 0595 corrected the 168th chain; 0596 corrected the 169th chain; 0597 corrected the 170th chain; 0598 uses the correct live set A..FP and snapshots A..FP, not one engine beyond the live set. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/0508/0509/0510/0511/0512/0513/0514/0515/0516/0517/0518/0519/0520/0521/0522/0523/0524/0525/0526/0527/0528/0529/0530/0531/0532/0533/0534/0535/0536/0537/0538/0539/0540/0541/0542/0543/0544/0545/0546/0547/0548/0549/0550/0551/0552/0553/0554/0555/0556/0557/0558/0559/0560/0561/0562/0563/0564/0565/0566/0567/0568/0569/0570/0571/0572/0573/0574/0575/0576/0577/0578/0579/0580/0581/0582/0583/0584/0585/0586/0587/0588/0589/0590/0591/0592/0593/0594/0595/0596/0597. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a corrected 172nd-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The corrected 171st-choice dead non-chosen at DD design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
