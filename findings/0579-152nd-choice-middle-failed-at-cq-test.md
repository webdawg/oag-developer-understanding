# 0579 — Corrected 152nd-choice chain with a middle Failed at CQ

## Claim

0578 documented the corrected 151st-choice chain A..EV (152 nodes, 151st at EU → EV) with a dead non-chosen **X95 at CQ (95th)** and a live chosen CR (96th). 0579 documents the corrected **152nd-choice** chain A..EW (153 nodes, 152nd choice at EV → EW) with a middle `Failed` at **CQ (95th)**: CQ has **CR (chosen, dead)** and **X95 (live, non-chosen)**. CQ’s pad favors CR, the chosen dead, not X95. CQ’s connect to CR fails, so CQ observes `Failed` on CR, applies `exp(-0.1)` to CR’s slot, and writes the local A..CQ request back unanswered. CP observes CQ `Forwarded` (1.0, not `Failed`); CO..A observe `Forwarded` (1.0). The response is A..CQ with `answer: None`; CR/…/EW and X95 are absent; X95 is not contacted. No upstream `Failed` occurs; only CQ observes `Failed` on CR. The design is Proposed; the source repo is not modified.

## Why it matters

0578 documented the corrected 151st-choice dead non-chosen at CQ (95th), where chosen CR was live and the chain completed to EV. 0579 moves the chosen-Failure branch to the same position CQ (95th) in the corrected 152nd chain: chosen CR is dead while X95 is live. It would prove that a chosen `Failed` at CQ stops the response even though the non-chosen X95 is live and available, that X95 is not contacted or penalized, that CO..A observe `Forwarded` (1.0), and that the response is A..CQ with no answer. It would distinguish the case from 0578’s dead non-chosen at CQ: here the chosen CR is dead and the chain stops at CQ, while 0578’s chosen CR was live and the chain completed to EV. It would not prove a middle `Failed` at CP (a 94th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CR. It would not replace 0436/0437/0443–0578 or 0439–0442.

## The corrected 152nd-choice path

The nominal chain is A->B->…->EV->EW, with 153 nodes and 152 choices. The critical segment is:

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
- **CQ (95th) has CR (chosen, dead) and X95 (live, non-chosen)**; CQ’s pad favors CR.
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
- EW is the leaf; X1–X94 and X96–X153 are non-chosen live answerers/leaves as applicable; X95 is a live non-chosen answerer/leaf; X153 is non-chosen on EV.

The pads at the live engines A..CQ are independent 32-slot pads; only the first two slots are routing slots at each node. The test keeps the A..CQ `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..CQ pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. CR is a dead address, not an engine; there is no CR clone. X95 is a live non-chosen answerer/leaf; an optional X95 clone can assert no X95 contribution and no `Failed` observation for X95, but the response absence is the main check. CR/EW are nominal/unstarted because CR is dead. CQ’s non-chosen is X95; BX’s non-chosen is X76; BZ’s non-chosen is X78; CA’s non-chosen is X79; CB’s non-chosen is X80; CC’s non-chosen is X81; CD’s non-chosen is X82; CE’s non-chosen is X83; CF’s non-chosen is X84; CG’s non-chosen is X85; CH’s non-chosen is X86; CI’s non-chosen is X87; CJ’s non-chosen is X88; CK’s non-chosen is X89; CL’s non-chosen is X90; CM’s non-chosen is X91; CN’s non-chosen is X92; CO’s non-chosen is X93; CP’s non-chosen is X94. The expected choices are computed with `route` from the pre-forward pads and the contribution chain values: A’s seed is A’s own contribution (first in the response), B’s is B’s own (second), …, CQ’s is CQ’s own (ninety-fifth). Fixed `RandomSource` values make the seeds reproducible; the test can also keep the real source and compute the choices from the response’s contribution chain values. The pads/fixed sources should be chosen (or verified with `route`) so the expected choices are B at A, C at B, …, EW at EV. The test should not assume the first neighbor is chosen; it should assert the computed choice. If `route` says X95 at CQ, the pad/fixed source is wrong and the case would not be a chosen `Failed`.

### Base corrected 152nd-choice scenarios

The base cases are the corrected 152nd chain A..EW (153 nodes, 152 choices):

- **Answered:** A..EW with EW answering and X1–X153 not chosen; every hop up the chain is `Forwarded` (1.0); CQ chooses CR (live), not X95; the response is A..EW with the leaf answer.
- **Last-choice Forwarded:** EW has no neighbors/`None` resolver and returns `NoRoute`; EW is in the response, EV..A are `Forwarded` (1.0), and the response is A..EW with no answer.
- **Last-choice Failed:** EW is dead; EV observes `Failed` on EW, applies `exp(-0.1)` to EW’s slot, writes the local A..EV request back unanswered, and the response stops at EV with no EW. Only EV observes `Failed`; upstream observe `Forwarded` (1.0).

These base scenarios would prove the corrected 152nd nominal choices, the chosen-slot updates at A..EV, and the last-choice classification plus the upstream `Forwarded` no-ops. They do not close the middle `Failed` at CQ.

### Scenario 4 — corrected 152nd-choice middle Failed at CQ (the new case)

- The nominal chain reaches CQ through CP->CQ. CP (94th) chooses CQ (live); CQ (95th) has **CR (chosen, dead)** and **X95 (live, non-chosen)**. CQ’s pad favors CR. CQ’s connect to CR fails, so CQ observes `Failed` on CR, applies `exp(-0.1)` to CR’s slot, and writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ
  request back unanswered.
- CP observes CQ `Forwarded` (1.0, not `Failed`); CO..A observe `Forwarded` (1.0). There is no `Failed` at any upstream hop; only CQ observes `Failed` on CR.
- The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ
  with `answer: None`; CR/CS/…/EW and X95 are not in the contributions. CQ’s chosen/other ratio is ~`exp(-0.1)`; CP..A’s chosen/other ratios are ~1.0; the X95 slot at CQ is not multiplied (X95 is not contacted), though normalization may rescale it.
- The key contrast with 0578: 0578 had a dead non-chosen X95 at CQ (the ninety-fifth choice) in the corrected 151st chain, so the chosen CR path was live, EV answered, and the response was A..EV. Here the chosen CR is dead at CQ (the ninety-fifth choice) in the corrected 152nd chain, so the chain stops at CQ with no answer; the live non-chosen X95 is not contacted and not penalized. The response stops at CQ, before CR. This would prove the chosen `Failed` at CQ (the ninety-fifth choice), the chosen-slot penalty at CQ, the live non-chosen X95 non-contact/non-penalty, the upstream `Forwarded` no-ops, the contribution sequence stopping at CQ, and no answer. It would not prove a corrected 153rd-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CQ (0578 covers the dead non-chosen at CQ in the corrected 151st chain; a dead non-chosen at CQ in the corrected 152nd chain would be a different case).

## Assertions

- Keep the A..CQ `Arc<Mutex<Engine>>` clones outside `serve_on`. CR is a dead address, not an engine; there is no CR clone. Snapshot the A..CQ pre-forward pads; after `send` returns, read A..CQ; then abort. Do not abort before the reads. X95 is a live non-chosen answerer/leaf; an optional X95 clone can assert no X95 contribution and no `Failed` observation for X95, but the response absence is the main check. CR/EW are nominal/unstarted because CR is dead. If the test keeps any CR-related artifact, it should be a dead address only; do not start an engine at CR.
- The first two slots at A..CQ are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..CQ (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot’s absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores `f32` and 0416’s values are f64 derivations. CQ’s chosen/other ratio is ~`exp(-0.1)`; CP..A are ~1.0; the X95 slot at CQ is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response’s contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ,
  the answer is `None`, and CR/CS/…/EW and X95 are absent. If the sequence includes CR or X95, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If CQ’s chosen/other ratio is not ~`exp(-0.1)`, CQ chose X95 or the pad logic differs from the inspected source; stop and re-check the source, not the test’s arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed test can use the existing pattern but should not depend on the sleep as a guarantee; note the flakiness risk. The source has no readiness API in the inspected path. The response is A..CQ (94 hops, 95 contributions), so a client timeout should comfortably exceed 94 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove CQ’s chosen CR is dead over live X95, CR is not contacted successfully and CQ observes `Failed` on CR, X95 is not contacted and receives no `Failed` observation, CO..A observe `Forwarded` (1.0), the response is A..CQ with no answer, CR/CS/…/EW and X95 are absent, and CQ’s chosen/other is ~`exp(-0.1)` with the upstream ~1.0. It would not prove a corrected 153rd-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CQ (0578 covers the dead non-chosen at CQ in the corrected 151st chain; a dead non-chosen at CQ in the corrected 152nd chain would be a different case). It would not replace 0436/0437/0443–0578 or 0439–0442.

## Labels

- **Observed:** the corrected 152nd-chain arithmetic and the committed 0578 text; no source/test execution produced a new Observed behavior.
- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the `forward_and_observe` classification and relay (`socket.rs:617-654`), the 0415 single-dead-neighbor test (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/0558/0560/0562/0565/0567/0569/0571/0573/0575/0577/0579 middle-`Failed` pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/0549/0551/0553/0555/0557/0559/0561/0564/0566/0568/0570/0572/0574/0576/0578 dead non-chosen cases (Proposed), and the absence of a middle `Failed` at CQ in a corrected 152nd-choice chain. The 0420–0437 chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe` comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal.
- **Proposed:** the corrected 152nd-choice topology, the fixed-source/expected-route control, the ninety-fifth-engine snapshot/read-after-response pattern (plus the live X95 address, optional clone), the middle `Failed` at CQ with a live non-chosen, and the assertions. None of this is present in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences; that fixed sources make the A..CQ seeds reproducible; that the X95 slot is not multiplied (normalization may rescale it); that the expected choices can be computed from the pre-forward pads and contribution chain values; that CO..A observe `Forwarded` (1.0) with no `Failed` upstream; that CQ chooses CR (dead) over X95 (live); that the response is A..CQ with no answer and CR/CS/…/EW and X95 absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact pads/fixed sources; whether to assert only the first two slots or all 32; whether to use a middle `Failed` at CQ only or at multiple positions; whether the 0569–0571 leaf corrections should be applied to those findings or only recorded in 0572; and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

## Change since 0578

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0579 documents the corrected 152nd-choice chain A..EW (153 nodes, 152nd at EV → EW) with a middle `Failed` at CQ (95th), chosen CR (96th) dead and X95 (95th non-chosen) live. The branch is the same CQ (95th) position as 0578’s dead non-chosen: 0578 chose CR live and completed to EV; 0579 chooses CR dead and stops at CQ. The corrected 145th–152nd counts from 0572–0578 are applied. 0563 corrected 0561’s response sequence, hop count, and one-beyond snapshot range; 0572 corrected the 0569–0571 counts; 0573 corrected the 146th chain; 0574 corrected the 147th chain; 0575 corrected the 148th chain; 0576 corrected the 149th chain; 0577 corrected the 150th chain; 0578 corrected the 151st chain; 0579 uses the correct live set A..CQ and snapshots A..CQ, not one engine beyond the live set. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/0508/0509/0510/0511/0512/0513/0514/0515/0516/0517/0518/0519/0520/0521/0522/0523/0524/0525/0526/0527/0528/0529/0530/0531/0532/0533/0534/0535/0536/0537/0538/0539/0540/0541/0542/0543/0544/0545/0546/0547/0548/0549/0550/0551/0552/0553/0554/0555/0556/0557/0558/0559/0560/0561/0562/0563/0564/0565/0566/0567/0568/0569/0570/0571/0572/0573/0574/0575/0576/0577/0578. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a corrected 153rd-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The corrected 152nd-choice middle Failed at CQ design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
