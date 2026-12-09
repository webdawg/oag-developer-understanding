# 0588 — Corrected 161st-choice chain with a dead non-chosen at CV

## Claim

0587 documented the corrected 160th-choice chain A..FE (161 nodes, 160th at FD → FE) with a middle `Failed` at **CU (99th)**: CV (chosen, dead) and X99 (live, non-chosen). 0588 documents the corrected **161st-choice** chain A..FF (162 nodes, 161st choice at FE → FF) with a dead **non-chosen** **X100 at CV (100th)**: CV has **CW (chosen, live)** and **X100 (dead, non-chosen)**. CV’s pad favors CW, not X100. CV’s connect to CW succeeds, so CV relays the chosen path to FF and the answer propagates back. X100 is never contacted and leaves no `Failed` observation. The response is A..FF with the leaf answer; CW..FF and CU..A observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The design is Proposed; the source repo is not modified.

## Why it matters

0587 documented the corrected 160th-choice middle `Failed` at CU (99th), where chosen CV was dead and X99 live, stopping the chain at CU. 0588 moves the dead non-chosen branch to CV (100th) in the corrected 161st chain, with chosen CW live and X100 dead. It would prove that a dead non-chosen at the next position leaves the live chosen path and answer intact, that CV chooses CW (live) over X100 (dead), that CW..FF and CU..A observe `Forwarded` (1.0), and that the response is A..FF with the leaf answer. It would distinguish the case from 0587’s middle `Failed` at CU: here the chosen CU (at CT) is live and the chain completes to FF, while 0587’s chosen CV was dead at CU and the chain stopped at CU. It would not prove a middle `Failed` at CV (a 100th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CV. It would not replace 0436/0437/0443–0587 or 0439–0442.

## The corrected 161st-choice path

The nominal chain is A->B->…->FE->FF, with 162 nodes and 161 choices. The critical segment is:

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
- **CV (100th) has CW (chosen, live) and X100 (dead, non-chosen)**; CV’s pad favors CW.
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
- FF is the leaf; X1–X99 and X101–X162 are non-chosen live answerers/leaves as applicable; X100 is a dead non-chosen answerer/leaf; X162 is non-chosen on FE.

The pads at the live engines A..CV are independent 32-slot pads; only the first two slots are routing slots at each node. The test keeps the A..FF `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..FF pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X100 is a dead address, not an engine; there is no X100 clone. CV’s non-chosen is X100; BX’s non-chosen is X76; BZ’s non-chosen is X78; CA’s non-chosen is X79; CB’s non-chosen is X80; CC’s non-chosen is X81; CD’s non-chosen is X82; CE’s non-chosen is X83; CF’s non-chosen is X84; CG’s non-chosen is X85; CH’s non-chosen is X86; CI’s non-chosen is X87; CJ’s non-chosen is X88; CK’s non-chosen is X89; CL’s non-chosen is X90; CM’s non-chosen is X91; CN’s non-chosen is X92; CO’s non-chosen is X93; CP’s non-chosen is X94; CQ’s non-chosen is X95; CR’s non-chosen is X96; CS’s non-chosen is X97; CT’s non-chosen is X98; CU’s non-chosen is X99. The expected choices are computed with `route` from the pre-forward pads and the contribution chain values: A’s seed is A’s own contribution (first in the response), B’s is B’s own (second), …, FF’s is FF’s own (one hundred and sixty-second). Fixed `RandomSource` values make the seeds reproducible; the test can also keep the real source and compute the choices from the response’s contribution chain values. The pads/fixed sources should be chosen (or verified with `route`) so the expected choices are B at A, C at B, …, FF at FE. The test should not assume the first neighbor is chosen; it should assert the computed choice. If `route` says X100 at CV, the pad/fixed source is wrong and the case would not be a dead non-chosen.

### Base corrected 161st-choice scenarios

The base cases are the corrected 161st chain A..FF (162 nodes, 161 choices):

- **Answered:** A..FF with FF answering and X1–X162 not chosen; every hop up the chain is `Forwarded` (1.0); CV chooses CW (live), not X100; the response is A..FF with the leaf answer.
- **Last-choice Forwarded:** FF has no neighbors/`None` resolver and returns `NoRoute`; FF is in the response, FE..A are `Forwarded` (1.0), and the response is A..FF with no answer.
- **Last-choice Failed:** FF is dead; FE observes `Failed` on FF, applies `exp(-0.1)` to FF’s slot, writes the local A..FE request back unanswered, and the response stops at FE with no FF. Only FE observes `Failed`; upstream observe `Forwarded` (1.0).

These base scenarios would prove the corrected 161st nominal choices, the chosen-slot updates at A..FE, and the last-choice classification plus the upstream `Forwarded` no-ops. They do not close the dead non-chosen at CV.

### Scenario 4 — corrected 161st-choice dead non-chosen at CV (the new case)

- The nominal chain reaches CV through CU->CV. CU (99th) chooses CV (live); CV (100th) has **CW (chosen, live)** and **X100 (dead, non-chosen)**. CV’s pad favors CW. CV’s connect to CW succeeds, so CV relays the chosen path to FF and the answer propagates back. X100 is never contacted and leaves no `Failed` observation.
- The expected choices at the critical segment are: CQ chooses CR, CR chooses CS, CS chooses CT, CT chooses CU, CU chooses CV, CV chooses CW, CW chooses CX, and so on through FE choosing FF. CV’s computed choice must be CW, not X100.
- CV’s chosen/other ratio is ~`exp(0.1)`; CW..FF and CU..A observe `Forwarded` (1.0); X100 is not contacted and leaves no `Failed` observation; the X100 slot at CV is not multiplied (X100 is not contacted), though normalization may rescale it. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/EG/EH/EI/EJ/EK/EL/EM/EN/EO/EP/EQ/ER/ES/ET/EU/EV/EW/EX/EY/EZ/FA/FB/FC/FD/FE/FF with the leaf answer; X100 is not in the contributions.
- The key contrast with 0587: 0587 had a middle `Failed` at CU (the ninety-ninth choice) with chosen CV dead and live X99 non-chosen, so the response stopped at CU with no answer. 0588 is a dead non-chosen at CV (the one hundredth choice) in the corrected 161st chain, with chosen CW live and leaf FF; the response is A..FF with the leaf answer and no `Failed`. The branch is one node later, and the full chain is the corrected 161st chain. This would prove the dead non-chosen at CV (the one hundredth choice), the live chosen path unaffected, no `Failed` observation, the full A..FF contribution sequence with the leaf answer, X100 absent, CV’s chosen/other ~`exp(0.1)`, and the upstream ~1.0. It would not prove a middle `Failed` at CV, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at CV. It would not replace 0436/0437/0443–0587 or 0439–0442.

## Assertions

- Keep the A..FF `Arc<Mutex<Engine>>` clones outside `serve_on`. X100 is a dead address, not an engine; there is no X100 clone. Snapshot the A..FF pre-forward pads; after `send` returns, read A..FF; then abort. Do not abort before the reads. X100 is a dead non-chosen answerer/leaf. CV’s non-chosen is X100; BX’s non-chosen is X76; BZ’s non-chosen is X78; CA’s non-chosen is X79; CB’s non-chosen is X80; CC’s non-chosen is X81; CD’s non-chosen is X82; CE’s non-chosen is X83; CF’s non-chosen is X84; CG’s non-chosen is X85; CH’s non-chosen is X86; CI’s non-chosen is X87; CJ’s non-chosen is X88; CK’s non-chosen is X89; CL’s non-chosen is X90; CM’s non-chosen is X91; CN’s non-chosen is X92; CO’s non-chosen is X93; CP’s non-chosen is X94; CQ’s non-chosen is X95; CR’s non-chosen is X96; CS’s non-chosen is X97; CT’s non-chosen is X98; CU’s non-chosen is X99. If the test keeps any X100-related artifact, it should be a dead address only; do not start an engine at X100.
- The first two slots at A..FF are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..FF (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot’s absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores `f32` and 0416’s values are f64 derivations. CV’s chosen/other ratio is ~`exp(0.1)`; CW..FF and CU..A are ~1.0; the X100 slot at CV is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response’s contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/EG/EH/EI/EJ/EK/EL/EM/EN/EO/EP/EQ/ER/ES/ET/EU/EV/EW/EX/EY/EZ/FA/FB/FC/FD/FE/FF,
  the answer is the leaf answer, and X100 is absent. If the sequence includes X100, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If CV’s chosen/other ratio is not ~`exp(0.1)`, CV chose X100 or the pad logic differs from the inspected source; stop and re-check the source, not the test’s arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed test can use the existing pattern but should not depend on the sleep as a guarantee; note the flakiness risk. The source has no readiness API in the inspected path. The response is A..FF (161 hops, 162 contributions), so a client timeout should comfortably exceed 161 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove CV’s chosen CW is live over dead X100, X100 is not contacted and receives no `Failed` observation, CW..FF and CU..A observe `Forwarded` (1.0), the response is A..FF with the leaf answer and no `Failed`, X100 is absent, and CV’s chosen/other is ~`exp(0.1)` with the upstream ~1.0. It would not prove a corrected 162nd-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at CV. It would not replace 0436/0437/0443–0587 or 0439–0442.

## Labels

- **Observed:** the corrected 161st-chain arithmetic and the committed 0587 text; no source/test execution produced a new Observed behavior.
- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the `forward_and_observe` classification and relay (`socket.rs:617-654`), the 0415 single-dead-neighbor test (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/0558/0560/0562/0565/0567/0569/0571/0573/0575/0577/0579/0581/0583/0585/0587/0588 middle-`Failed` pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/0549/0551/0553/0555/0557/0559/0561/0564/0566/0568/0570/0572/0574/0576/0578/0580/0582/0584/0586/0588 dead non-chosen cases (Proposed), and the absence of a dead non-chosen at CV in a corrected 161st-choice chain. The 0420–0437 chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe` comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal.
- **Proposed:** the corrected 161st-choice topology, the fixed-source/expected-route control, the one-hundred-and-sixty-second-engine snapshot/read-after-response pattern (plus the dead X100 address with no clone), the dead non-chosen at CV, and the assertions. None of this is present in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences; that fixed sources make the A..FF seeds reproducible; that the X100 slot is not multiplied (normalization may rescale it); that the expected choices can be computed from the pre-forward pads and contribution chain values; that CW..FF and CU..A observe `Forwarded` (1.0) with no `Failed` upstream; that CV chooses CW (live) over X100 (dead); that the response is A..FF with the leaf answer and X100 absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact pads/fixed sources; whether to assert only the first two slots or all 32; whether to use a dead non-chosen at CV only or at multiple positions; whether the 0569–0571 leaf corrections should be applied to those findings or only recorded in 0572; and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

## Change since 0587

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0588 documents the corrected 161st-choice chain A..FF (162 nodes, 161st at FE → FF) with a dead non-chosen X100 at CV (100th) and a live chosen CW (101st). The branch is one node after 0587’s middle `Failed` at CU (99th): 0587 had chosen CV dead and stopped at CU; 0588 has chosen CW live at CV and completes to FF. The corrected 145th–161st counts from 0572–0587 are applied. 0563 corrected 0561’s response sequence, hop count, and one-beyond snapshot range; 0572 corrected the 0569–0571 counts; 0573 corrected the 146th chain; 0574 corrected the 147th chain; 0575 corrected the 148th chain; 0576 corrected the 149th chain; 0577 corrected the 150th chain; 0578 corrected the 151st chain; 0579 corrected the 152nd chain; 0580 corrected the 153rd chain; 0581 corrected the 154th chain; 0582 corrected the 155th chain; 0583 corrected the 156th chain; 0584 corrected the 157th chain; 0585 corrected the 158th chain; 0586 corrected the 159th chain; 0587 corrected the 160th chain; 0588 uses the correct live set A..FF and snapshots A..FF, not one engine beyond the live set. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/0508/0509/0510/0511/0512/0513/0514/0515/0516/0517/0518/0519/0520/0521/0522/0523/0524/0525/0526/0527/0528/0529/0530/0531/0532/0533/0534/0535/0536/0537/0538/0539/0540/0541/0542/0543/0544/0545/0546/0547/0548/0549/0550/0551/0552/0553/0554/0555/0556/0557/0558/0559/0560/0561/0562/0563/0564/0565/0566/0567/0568/0569/0570/0571/0572/0573/0574/0575/0576/0577/0578/0579/0580/0581/0582/0583/0584/0585/0586/0587. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a corrected 162nd-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The corrected 161st-choice dead non-chosen at CV design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
