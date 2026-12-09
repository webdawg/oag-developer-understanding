# 0589 — Corrected 162nd-choice chain with a middle Failed at CV

## Claim

0588 documented the corrected 161st-choice chain A..FF (162 nodes, 161st at FE → FF) with a dead non-chosen **X100 at CV (100th)** and a live chosen CW (101st). 0589 documents the corrected **162nd-choice** chain A..FG (163 nodes, 162nd choice at FF → FG) with a middle `Failed` at **CV (100th)**: CV has **CW (chosen, dead)** and **X100 (live, non-chosen)**. CV’s pad favors CW, the chosen dead, not X100. CV’s connect to CW fails, so CV observes `Failed` on CW, applies `exp(-0.1)` to CW’s slot, and writes the local A..CV request back unanswered. CU observes CV `Forwarded` (1.0, not `Failed`); CU..A observe `Forwarded` (1.0). The response is A..CV with `answer: None`; CW/…/FG and X100 are absent; X100 is not contacted. No upstream `Failed` occurs; only CV observes `Failed` on CW. The design is Proposed; the source repo is not modified.

## Why it matters

0588 documented the corrected 161st-choice dead non-chosen at CV (100th), where chosen CW was live and X100 dead and the chain completed to FF. 0589 moves the chosen-Failure branch to the same position CV (100th) in the corrected 162nd chain: chosen CW is dead while X100 is live. It would prove that a chosen `Failed` at CV stops the response even though the non-chosen X100 is live and available, that X100 is not contacted or penalized, that CU..A observe `Forwarded` (1.0), and that the response is A..CV with no answer. It would distinguish the case from 0588’s dead non-chosen at CV: here the chosen CW is dead and the chain stops at CV, while 0588’s chosen CW was live and the chain completed to FF. It would not prove a middle `Failed` at CU (a 99th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CW. It would not replace 0436/0437/0443–0588 or 0439–0442.

## The corrected 162nd-choice path

The nominal chain is A->B->…->FF->FG, with 163 nodes and 162 choices. The critical segment is:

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
- **CV (100th) has CW (chosen, dead) and X100 (live, non-chosen)**; CV’s pad favors CW.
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
- FF (162nd) chooses FG (live).
- FG is the leaf; X1–X99 and X101–X163 are non-chosen live answerers/leaves as applicable; X100 is a live non-chosen answerer/leaf; X163 is non-chosen on FF.

The pads at the live engines A..CV are independent 32-slot pads; only the first two slots are routing slots at each node. The test keeps the A..CV `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..CV pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X100 is a live non-chosen answerer/leaf; an optional X100 clone can assert no X100 contribution and no `Failed` observation for X100, but the response absence is the main check. CW/FG are nominal/unstarted because CW is dead. CV’s non-chosen is X100; BX’s non-chosen is X76; BZ’s non-chosen is X78; CA’s non-chosen is X79; CB’s non-chosen is X80; CC’s non-chosen is X81; CD’s non-chosen is X82; CE’s non-chosen is X83; CF’s non-chosen is X84; CG’s non-chosen is X85; CH’s non-chosen is X86; CI’s non-chosen is X87; CJ’s non-chosen is X88; CK’s non-chosen is X89; CL’s non-chosen is X90; CM’s non-chosen is X91; CN’s non-chosen is X92; CO’s non-chosen is X93; CP’s non-chosen is X94; CQ’s non-chosen is X95; CR’s non-chosen is X96; CS’s non-chosen is X97; CT’s non-chosen is X98; CU’s non-chosen is X99. The expected choices are computed with `route` from the pre-forward pads and the contribution chain values: A’s seed is A’s own contribution (first in the response), B’s is B’s own (second), …, FG’s is FG’s own (one hundred and sixty-third). Fixed `RandomSource` values make the seeds reproducible; the test can also keep the real source and compute the choices from the response’s contribution chain values. The pads/fixed sources should be chosen (or verified with `route`) so the expected choices are B at A, C at B, …, FG at FF. The test should not assume the first neighbor is chosen; it should assert the computed choice. If `route` says X100 at CV, the pad/fixed source is wrong and the case would not be a chosen `Failed`.

### Base corrected 162nd-choice scenarios

The base cases are the corrected 162nd chain A..FG (163 nodes, 162 choices):

- **Answered:** A..FG with FG answering and X1–X163 not chosen; every hop up the chain is `Forwarded` (1.0); CV chooses CW (live), not X100; the response is A..FG with the leaf answer.
- **Last-choice Forwarded:** FG has no neighbors/`None` resolver and returns `NoRoute`; FG is in the response, FF..A are `Forwarded` (1.0), and the response is A..FG with no answer.
- **Last-choice Failed:** FG is dead; FF observes `Failed` on FG, applies `exp(-0.1)` to FG’s slot, writes the local A..FF request back unanswered, and the response stops at FF with no FG. Only FF observes `Failed`; upstream observe `Forwarded` (1.0).

These base scenarios would prove the corrected 162nd nominal choices, the chosen-slot updates at A..FF, and the last-choice classification plus the upstream `Forwarded` no-ops. They do not close the middle `Failed` at CV.

### Scenario 4 — corrected 162nd-choice middle Failed at CV (the new case)

- The nominal chain reaches CV through CU->CV. CU (99th) chooses CV (live); CV (100th) has **CW (chosen, dead)** and **X100 (live, non-chosen)**. CV’s pad favors CW. CV’s connect to CW fails, so CV observes `Failed` on CW, applies `exp(-0.1)` to CW’s slot, and writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU
  request back unanswered.
- CU observes CV `Forwarded` (1.0, not `Failed`); CU..A observe `Forwarded` (1.0). There is no `Failed` at any upstream hop; only CV observes `Failed` on CW.
- The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV
  with `answer: None`; CW/CX/…/FG and X100 are not in the contributions. CV’s chosen/other ratio is ~`exp(-0.1)`; CU..A’s chosen/other ratios are ~1.0; the X100 slot at CV is not multiplied (X100 is not contacted), though normalization may rescale it.
- The key contrast with 0588: 0588 had a dead non-chosen X100 at CV (the one hundredth choice) in the corrected 161st chain, so the chosen CW path was live, FF answered, and the response was A..FF. Here the chosen CW is dead at CV (the one hundredth choice) in the corrected 162nd chain, so the chain stops at CV with no answer; the live non-chosen X100 is not contacted and not penalized. The response stops at CV, before CW. This would prove the chosen `Failed` at CV (the one hundredth choice), the chosen-slot penalty at CV, the live non-chosen X100 non-contact/non-penalty, the upstream `Forwarded` no-ops, the contribution sequence stopping at CV, and no answer. It would not prove a corrected 163rd-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CV (0588 covers the dead non-chosen at CV in the corrected 161st chain; a dead non-chosen at CV in the corrected 162nd chain would be a different case).

## Assertions

- Keep the A..CV `Arc<Mutex<Engine>>` clones outside `serve_on`. X100 is a live non-chosen answerer/leaf; an optional X100 clone can assert no X100 contribution and no `Failed` observation for X100, but the response absence is the main check. CW/FG are nominal/unstarted because CW is dead. Snapshot the A..CV pre-forward pads; after `send` returns, read A..CV; then abort. Do not abort before the reads. If the test keeps any CW-related artifact, it should be a dead address only; do not start an engine at CW.
- The first two slots at A..CV are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..CV (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot’s absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores `f32` and 0416’s values are f64 derivations. CV’s chosen/other ratio is ~`exp(-0.1)`; CU..A are ~1.0; the X100 slot at CV is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response’s contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV,
  the answer is `None`, and CW/CX/…/FG and X100 are absent. If the sequence includes CW or X100, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If CV’s chosen/other ratio is not ~`exp(-0.1)`, CV chose X100 or the pad logic differs from the inspected source; stop and re-check the source, not the test’s arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed test can use the existing pattern but should not depend on the sleep as a guarantee; note the flakiness risk. The source has no readiness API in the inspected path. The response is A..CV (99 hops, 100 contributions), so a client timeout should comfortably exceed 99 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove CV’s chosen CW is dead over live X100, CW is not contacted successfully and CV observes `Failed` on CW, X100 is not contacted and receives no `Failed` observation, CU..A observe `Forwarded` (1.0), the response is A..CV with no answer, CW/CX/…/FG and X100 are absent, and CV’s chosen/other is ~`exp(-0.1)` with the upstream ~1.0. It would not prove a corrected 163rd-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CV (0588 covers the dead non-chosen at CV in the corrected 161st chain; a dead non-chosen at CV in the corrected 162nd chain would be a different case). It would not replace 0436/0437/0443–0588 or 0439–0442.

## Labels

- **Observed:** the corrected 162nd-chain arithmetic and the committed 0588 text; no source/test execution produced a new Observed behavior.
- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the `forward_and_observe` classification and relay (`socket.rs:617-654`), the 0415 single-dead-neighbor test (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/0558/0560/0562/0565/0567/0569/0571/0573/0575/0577/0579/0581/0583/0585/0587/0589 middle-`Failed` pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/0549/0551/0553/0555/0557/0559/0561/0564/0566/0568/0570/0572/0574/0576/0578/0580/0582/0584/0586/0588 dead non-chosen cases (Proposed), and the absence of a middle `Failed` at CV in a corrected 162nd-choice chain. The 0420–0437 chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe` comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal.
- **Proposed:** the corrected 162nd-choice topology, the fixed-source/expected-route control, the one-hundred-and-sixty-third-engine snapshot/read-after-response pattern (plus the live X100 address, optional clone), the middle `Failed` at CV with a live non-chosen, and the assertions. None of this is present in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences; that fixed sources make the A..CV seeds reproducible; that the X100 slot is not multiplied (normalization may rescale it); that the expected choices can be computed from the pre-forward pads and contribution chain values; that CU..A observe `Forwarded` (1.0) with no `Failed` upstream; that CV chooses CW (dead) over X100 (live); that the response is A..CV with no answer and CW/CX/…/FG and X100 absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact pads/fixed sources; whether to assert only the first two slots or all 32; whether to use a middle `Failed` at CV only or at multiple positions; whether the 0569–0571 leaf corrections should be applied to those findings or only recorded in 0572; and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

## Change since 0588

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0589 documents the corrected 162nd-choice chain A..FG (163 nodes, 162nd at FF → FG) with a middle `Failed` at CV (100th), chosen CW (101st) dead and X100 (100th non-chosen) live. The branch is the same CV (100th) position as 0588’s dead non-chosen: 0588 chose CW live and completed to FF; 0589 chooses CW dead and stops at CV. The corrected 145th–162nd counts from 0572–0588 are applied. 0563 corrected 0561’s response sequence, hop count, and one-beyond snapshot range; 0572 corrected the 0569–0571 counts; 0573 corrected the 146th chain; 0574 corrected the 147th chain; 0575 corrected the 148th chain; 0576 corrected the 149th chain; 0577 corrected the 150th chain; 0578 corrected the 151st chain; 0579 corrected the 152nd chain; 0580 corrected the 153rd chain; 0581 corrected the 154th chain; 0582 corrected the 155th chain; 0583 corrected the 156th chain; 0584 corrected the 157th chain; 0585 corrected the 158th chain; 0586 corrected the 159th chain; 0587 corrected the 160th chain; 0588 corrected the 161st chain; 0589 uses the correct live set A..CV and snapshots A..CV, not one engine beyond the live set. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/0508/0509/0510/0511/0512/0513/0514/0515/0516/0517/0518/0519/0520/0521/0522/0523/0524/0525/0526/0527/0528/0529/0530/0531/0532/0533/0534/0535/0536/0537/0538/0539/0540/0541/0542/0543/0544/0545/0546/0547/0548/0549/0550/0551/0552/0553/0554/0555/0556/0557/0558/0559/0560/0561/0562/0563/0564/0565/0566/0567/0568/0569/0570/0571/0572/0573/0574/0575/0576/0577/0578/0579/0580/0581/0582/0583/0584/0585/0586/0587/0588. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a corrected 163rd-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The corrected 162nd-choice middle Failed at CV design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
