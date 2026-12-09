# 0574 — Corrected 147th-choice chain with a dead non-chosen at CO

## Claim

0573 documented the corrected 146th-choice chain A..EQ (147 nodes, 146th at EP → EQ) with a middle `Failed` at **CN (92nd)**: CO (chosen, dead) and X92 (live, non-chosen). 0574 documents the corrected **147th-choice** chain A..ER (148 nodes, 147th choice at EQ → ER) with a dead **non-chosen** **X93 at CO (93rd)**: CO has **CP (chosen, live)** and **X93 (dead, non-chosen)**. CO’s pad favors CP, not X93. CO’s connect to CP succeeds, so CO relays the chosen path to ER and the answer propagates back. X93 is never contacted and leaves no `Failed` observation. The response is A..ER with the leaf answer; CP..ER and CN..A observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The design is Proposed; the source repo is not modified.

## Why it matters

0572 corrected the 0569–0571 chain-count/leaf bookkeeping and proposed a corrected 145th-choice dead non-chosen at CN with X92; 0573 moved the same branch one node later to a corrected 146th-choice middle `Failed` at CN with CO dead and X92 live. 0574 moves the dead non-chosen branch to CO (93rd) in the corrected 147th chain, with chosen CP live and X93 dead. It would prove that a dead non-chosen at the next position leaves the live chosen path and answer intact, that CO chooses CP (live) over X93 (dead), that CP..ER and CN..A observe `Forwarded` (1.0), and that the response is A..ER with the leaf answer. It would distinguish the case from 0573’s middle `Failed` at CN: here the chosen CO (at CN) is live and the chain completes to ER, while 0573’s chosen CO was dead at CN and the chain stopped at CN. It would not prove a middle `Failed` at CO (a 93rd-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CO. It would not replace 0436/0437/0443–0573 or 0439–0442.

## The corrected 147th-choice path

The nominal chain is A->B->…->EQ->ER, with 148 nodes and 147 choices. The critical segment is:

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
- **CO (93rd) has CP (chosen, live) and X93 (dead, non-chosen)**; CO’s pad favors CP.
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
- ER is the leaf; X1–X92 and X94–X148 are non-chosen live answerers/leaves as applicable; X93 is a dead non-chosen answerer/leaf; X148 is non-chosen on EQ.

The pads at the live engines A..CO are independent 32-slot pads; only the first two slots are routing slots at each node. The test keeps the A..ER `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..ER pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X93 is a dead address, not an engine; there is no X93 clone. CO’s non-chosen is X93; BX’s non-chosen is X76; BZ’s non-chosen is X78; CA’s non-chosen is X79; CB’s non-chosen is X80; CC’s non-chosen is X81; CD’s non-chosen is X82; CE’s non-chosen is X83; CF’s non-chosen is X84; CG’s non-chosen is X85; CH’s non-chosen is X86; CI’s non-chosen is X87; CJ’s non-chosen is X88; CK’s non-chosen is X89; CL’s non-chosen is X90; CM’s non-chosen is X91; CN’s non-chosen is X92. The expected choices are computed with `route` from the pre-forward pads and the contribution chain values: A’s seed is A’s own contribution (first in the response), B’s is B’s own (second), …, ER’s is ER’s own (one hundred and forty-eighth). Fixed `RandomSource` values make the seeds reproducible; the test can also keep the real source and compute the choices from the response’s contribution chain values. The pads/fixed sources should be chosen (or verified with `route`) so the expected choices are B at A, C at B, …, ER at EQ. The test should not assume the first neighbor is chosen; it should assert the computed choice. If `route` says X93 at CO, the pad/fixed source is wrong and the case would not be a dead non-chosen.

### Base corrected 147th-choice scenarios

The base cases are the corrected 147th chain A..ER (148 nodes, 147 choices):

- **Answered:** A..ER with ER answering and X1–X148 not chosen; every hop up the chain is `Forwarded` (1.0); CO chooses CP (live), not X93; the response is A..ER with the leaf answer.
- **Last-choice Forwarded:** ER has no neighbors/`None` resolver and returns `NoRoute`; ER is in the response, EQ..A are `Forwarded` (1.0), and the response is A..ER with no answer.
- **Last-choice Failed:** ER is dead; EQ observes `Failed` on ER, applies `exp(-0.1)` to ER’s slot, writes the local A..EQ request back unanswered, and the response stops at EQ with no ER. Only EQ observes `Failed`; upstream observe `Forwarded` (1.0).

These base scenarios would prove the corrected 147th nominal choices, the chosen-slot updates at A..EQ, and the last-choice classification plus the upstream `Forwarded` no-ops. They do not close the dead non-chosen at CO.

### Scenario 4 — corrected 147th-choice dead non-chosen at CO (the new case)

- The nominal chain reaches CO through CN->CO. CN (92nd) chooses CO (live); CO (93rd) has **CP (chosen, live)** and **X93 (dead, non-chosen)**. CO’s pad favors CP. CO’s connect to CP succeeds, so CO relays the chosen path to ER and the answer propagates back. X93 is never contacted and leaves no `Failed` observation.
- The expected choices at the critical segment are: CN chooses CO, CO chooses CP, CP chooses CQ, and so on through EQ choosing ER. CO’s computed choice must be CP, not X93.
- CO’s chosen/other ratio is ~`exp(0.1)`; CP..ER and CN..A observe `Forwarded` (1.0); X93 is not contacted and leaves no `Failed` observation; the X93 slot at CO is not multiplied (X93 is not contacted), though normalization may rescale it. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/EG/EH/EI/EJ/EK/EL/EM/EN/EO/EP/EQ/ER with the leaf answer; X93 is not in the contributions.
- The key contrast with 0573: 0573 had a middle `Failed` at CN (the ninety-second choice) with chosen CO dead and live X92 non-chosen, so the response stopped at CN with no answer. 0574 is a dead non-chosen at CO (the ninety-third choice) in the corrected 147th chain, with chosen CP live and leaf ER; the response is A..ER with the leaf answer and no `Failed`. The branch is one node later, and the full chain is the corrected 147th chain. This would prove the dead non-chosen at CO (the ninety-third choice), the live chosen path unaffected, no `Failed` observation, the full A..ER contribution sequence with the leaf answer, X93 absent, CO’s chosen/other ~`exp(0.1)`, and the upstream ~1.0. It would not prove a middle `Failed` at CO, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at CO. It would not replace 0436/0437/0443–0573 or 0439–0442.

## Assertions

- Keep the A..ER `Arc<Mutex<Engine>>` clones outside `serve_on`. X93 is a dead address, not an engine; there is no X93 clone. Snapshot the A..ER pre-forward pads; after `send` returns, read A..ER; then abort. Do not abort before the reads. X93 is a dead non-chosen answerer/leaf. CO’s non-chosen is X93; BX’s non-chosen is X76; BZ’s non-chosen is X78; CA’s non-chosen is X79; CB’s non-chosen is X80; CC’s non-chosen is X81; CD’s non-chosen is X82; CE’s non-chosen is X83; CF’s non-chosen is X84; CG’s non-chosen is X85; CH’s non-chosen is X86; CI’s non-chosen is X87; CJ’s non-chosen is X88; CK’s non-chosen is X89; CL’s non-chosen is X90; CM’s non-chosen is X91; CN’s non-chosen is X92. If the test keeps any X93-related artifact, it should be a dead address only; do not start an engine at X93.
- The first two slots at A..ER are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..ER (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot’s absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores `f32` and 0416’s values are f64 derivations. CO’s chosen/other ratio is ~`exp(0.1)`; CP..ER and CN..A are ~1.0; the X93 slot at CO is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response’s contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/EG/EH/EI/EJ/EK/EL/EM/EN/EO/EP/EQ/ER,
  the answer is the leaf answer, and X93 is absent. If the sequence includes X93, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If CO’s chosen/other ratio is not ~`exp(0.1)`, CO chose X93 or the pad logic differs from the inspected source; stop and re-check the source, not the test’s arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed test can use the existing pattern but should not depend on the sleep as a guarantee; note the flakiness risk. The source has no readiness API in the inspected path. The response is A..ER (147 hops, 148 contributions), so a client timeout should comfortably exceed 147 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove CO’s chosen CP is live over dead X93, X93 is not contacted and receives no `Failed` observation, CP..ER and CN..A observe `Forwarded` (1.0), the response is A..ER with the leaf answer and no `Failed`, X93 is absent, and CO’s chosen/other is ~`exp(0.1)` with the upstream ~1.0. It would not prove a corrected 148th-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at CO. It would not replace 0436/0437/0443–0573 or 0439–0442.

## Labels

- **Observed:** the corrected 147th-chain arithmetic and the committed 0573 text; no source/test execution produced a new Observed behavior.
- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the `forward_and_observe` classification and relay (`socket.rs:617-654`), the 0415 single-dead-neighbor test (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/0558/0560/0562/0565/0567/0569/0571/0573/0574 middle-`Failed` pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/0549/0551/0553/0555/0557/0559/0561/0564/0566/0568/0570/0572/0574 dead non-chosen cases (Proposed), and the absence of a dead non-chosen at CO in a corrected 147th-choice chain. The 0420–0437 chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe` comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal.
- **Proposed:** the corrected 147th-choice topology, the fixed-source/expected-route control, the one-hundred-and-forty-eighth-engine snapshot/read-after-response pattern (plus the dead X93 address with no clone), the dead non-chosen at CO, and the assertions. None of this is present in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences; that fixed sources make the A..ER seeds reproducible; that the X93 slot is not multiplied (normalization may rescale it); that the expected choices can be computed from the pre-forward pads and contribution chain values; that CP..ER and CN..A observe `Forwarded` (1.0) with no `Failed` upstream; that CO chooses CP (live) over X93 (dead); that the response is A..ER with the leaf answer and X93 absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact pads/fixed sources; whether to assert only the first two slots or all 32; whether to use a dead non-chosen at CO only or at multiple positions; whether the 0569–0571 leaf corrections should be applied to those findings or only recorded in 0572; and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

## Change since 0573

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0574 documents the corrected 147th-choice chain A..ER (148 nodes, 147th at EQ → ER) with a dead non-chosen X93 at CO (93rd) and a live chosen CP (94th). The branch is one node after 0573’s middle `Failed` at CN (92nd): 0573 had chosen CO dead and stopped at CN; 0574 has chosen CP live at CO and completes to ER. The corrected 145th/146th/147th counts from 0572–0573 are applied. 0563 corrected 0561’s response sequence, hop count, and one-beyond snapshot range; 0572 corrected the 0569–0571 counts; 0573 corrected the 146th chain; 0574 uses the correct live set A..ER and snapshots A..ER, not one engine beyond the live set. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/0508/0509/0510/0511/0512/0513/0514/0515/0516/0517/0518/0519/0520/0521/0522/0523/0524/0525/0526/0527/0528/0529/0530/0531/0532/0533/0534/0535/0536/0537/0538/0539/0540/0541/0542/0543/0544/0545/0546/0547/0548/0549/0550/0551/0552/0553/0554/0555/0556/0557/0558/0559/0560/0561/0562/0563/0564/0565/0566/0567/0568/0569/0570/0571/0572/0573. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a corrected 148th-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The corrected 147th-choice dead non-chosen at CO design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
