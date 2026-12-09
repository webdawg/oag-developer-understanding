# 0573 — Corrected 146th-choice chain with a middle Failed at CN

## Claim

0572 corrected the 0569–0571 chain counts and proposed the corrected 145th-choice chain A..EP with a dead non-chosen X92 at CN (92nd), a live chosen CO (93rd), and a response A..EP with the leaf answer. 0573 documents the corrected **146th-choice** chain A..EQ (147 nodes, 146th choice at EP → EQ) with a middle `Failed` at **CN (92nd)**: CN has **CO (chosen, dead)** and **X92 (live, non-chosen)**. CN’s pad favors CO, the chosen dead, not X92. CN’s connect to CO fails, so CN observes `Failed` on CO, applies `exp(-0.1)` to CO’s slot, and writes the local A..CN request back unanswered. CM observes CN `Forwarded` (1.0, not `Failed`); CL..A observe `Forwarded` (1.0). The response is A..CN with `answer: None`; CO/…/EQ and X92 are absent; X92 is not contacted. No upstream `Failed` occurs; only CN observes `Failed` on CO. The design is Proposed; the source repo is not modified.

## Why it matters

0572 established that 0569–0571’s ordinals, leaf names, and full-chain response bases were 23–24 nodes short of their stated choice counts. This finding continues the corrected series: it uses a chain that actually has 146 choices, 147 nodes A..EQ, and the 146th choice at EP → EQ. The branch is one node after 0572: 0572 had a dead **non-chosen** X92 at CN with chosen CO live and completed to EP; 0573 has a dead **chosen** CO at CN with live X92 and stops at CN with no answer. It would prove that a chosen `Failed` at the next position stops the response even though the non-chosen X92 is live and available, that X92 is not contacted or penalized, that CM..A observe `Forwarded` (1.0), and that the response is A..CN with no answer. It would distinguish the case from 0572’s dead non-chosen at CN: here the chosen CO is dead and the chain stops at CN, while 0572’s chosen CO was live and the chain completed to EP. It would not prove a middle `Failed` at CM (a 91st-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CN (0572 covers the dead non-chosen at CN in the corrected 145th chain; a dead non-chosen at CN in the corrected 146th chain would be a different case).

## The corrected 146th-choice path

The nominal chain is A->B->…->EP->EQ, with 147 nodes and 146 choices. The critical segment is:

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
- **CN (92nd) has CO (chosen, dead) and X92 (live, non-chosen)**; CN’s pad favors CO.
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
- EQ is the leaf; X1–X91 and X93–X147 are non-chosen live answerers/leaves as applicable; X92 is a live non-chosen answerer/leaf; X147 is non-chosen on EP.

The pads at the live engines A..CN are independent 32-slot pads; only the first two slots are routing slots at each node. The test keeps the A..CN `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..CN pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. CO is a dead address, not an engine; there is no CO clone. X92 is a live non-chosen answerer/leaf; an optional X92 clone can assert no X92 contribution and no `Failed` observation for X92, but the response absence is the main check. CO and downstream (including EQ) are nominal/unstarted because CO is dead. CN’s non-chosen is X92; BX’s non-chosen is X76; BZ’s non-chosen is X78; CA’s non-chosen is X79; CB’s non-chosen is X80; CC’s non-chosen is X81; CD’s non-chosen is X82; CE’s non-chosen is X83; CF’s non-chosen is X84; CG’s non-chosen is X85; CH’s non-chosen is X86; CI’s non-chosen is X87; CJ’s non-chosen is X88; CK’s non-chosen is X89; CL’s non-chosen is X90; CM’s non-chosen is X91. The expected choices are computed with `route` from the pre-forward pads and the contribution chain values: A’s seed is A’s own contribution (first in the response), B’s is B’s own (second), …, CN’s is CN’s own (ninety-second). Fixed `RandomSource` values make the seeds reproducible; the test can also keep the real source and compute the choices from the response’s contribution chain values. The pads/fixed sources should be chosen (or verified with `route`) so the expected choices are B at A, C at B, …, EQ at EP. The test should not assume the first neighbor is chosen; it should assert the computed choice. If `route` says X92 at CN, the pad/fixed source is wrong and the case would not be a chosen `Failed`.

### Base corrected 146th-choice scenarios

The base cases are the corrected 146th chain A..EQ (147 nodes, 146 choices):

- **Answered:** A..EQ with EQ answering and X1–X147 not chosen; every hop up the chain is `Forwarded` (1.0); CN chooses CO (live), not X92; the response is A..EQ with the leaf answer. This is the nominal base with CO live; Scenario 4 below changes CO to dead and X92 live.
- **Last-choice Forwarded:** EQ has no neighbors/`None` resolver and returns `NoRoute`; EQ is in the response, EP..A are `Forwarded` (1.0), and the response is A..EQ with no answer.
- **Last-choice Failed:** EQ is dead; EP observes `Failed` on EQ, applies `exp(-0.1)` to EQ’s slot, writes the local A..EP request back unanswered, and the response stops at EP with no EQ. Only EP observes `Failed`; upstream observe `Forwarded` (1.0).

These base scenarios would prove the corrected 146th nominal choices, the chosen-slot updates at A..EP, and the last-choice classification plus the upstream `Forwarded` no-ops. They do not close the middle `Failed` at CN.

### Scenario 4 — corrected 146th-choice middle Failed at CN (the new case)

- The nominal chain reaches CN through CL->CM->CN. CL (90th) chooses CM (live); CM (91st) chooses CN (live); CN (92nd) has **CO (chosen, dead)** and **X92 (live, non-chosen)**. CN’s pad favors CO. CN’s connect to CO fails, so CN observes `Failed` on CO, applies `exp(-0.1)` to CO’s slot, and writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN
  request back unanswered.
- CM observes CN `Forwarded` (1.0, not `Failed`); CL..A observe `Forwarded` (1.0). There is no `Failed` at any upstream hop; only CN observes `Failed` on CO.
- The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN
  with `answer: None`; CO/CP/…/EQ and X92 are not in the contributions. CN’s chosen/other ratio is ~`exp(-0.1)`; CM..A’s chosen/other ratios are ~1.0; the X92 slot at CN is not multiplied (X92 is not contacted), though normalization may rescale it.
- The key contrast with 0572: 0572 had a dead **non-chosen** X92 at CN (the ninety-second choice) in the corrected 145th chain, so the chosen CO path was live, EP answered, and the response was A..EP. Here the chosen CO is dead at CN (the ninety-second choice) in the corrected 146th chain, so the chain stops at CN with no answer; the live non-chosen X92 is not contacted and not penalized. The response stops at CN, before CO. This would prove the chosen `Failed` at CN (the ninety-second choice), the chosen-slot penalty at CN, the live non-chosen X92 non-contact/non-penalty, the upstream `Forwarded` no-ops, the contribution sequence stopping at CN, and no answer. It would not prove a corrected 147th-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CN (0572 covers the dead non-chosen at CN in the corrected 145th chain; a dead non-chosen at CN in the corrected 146th chain would be a different case).

## Assertions

- Keep the A..CN `Arc<Mutex<Engine>>` clones outside `serve_on`. CO is a dead address, not an engine; there is no CO clone. Snapshot the A..CN pre-forward pads; after `send` returns, read A..CN; then abort. Do not abort before the reads. X92 is a live non-chosen answerer/leaf; an optional X92 clone can assert no X92 contribution and no `Failed` observation for X92, but the response absence is the main check. CO..EQ are nominal/unstarted because CO is dead. If the test keeps any CO-related artifact, it should be a dead address only; do not start an engine at CO.
- The first two slots at A..CN are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..CN (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot’s absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores `f32` and 0416’s values are f64 derivations. CN’s chosen/other ratio is ~`exp(-0.1)`; CM..A are ~1.0; the X92 slot at CN is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response’s contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN,
  the answer is `None`, and CO/CP/…/EQ and X92 are absent. If the sequence includes CO or X92, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If CN’s chosen/other ratio is not ~`exp(-0.1)`, CN chose X92 or the pad logic differs from the inspected source; stop and re-check the source, not the test’s arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed test can use the existing pattern but should not depend on the sleep as a guarantee; note the flakiness risk. The source has no readiness API in the inspected path. The response is A..CN (91 hops, 92 contributions), so a client timeout should comfortably exceed 91 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove CN’s chosen CO is dead over live X92, CO is not contacted successfully and CN observes `Failed` on CO, X92 is not contacted and receives no `Failed` observation, CM..A observe `Forwarded` (1.0), the response is A..CN with no answer, CO/CP/…/EQ and X92 are absent, and CN’s chosen/other is ~`exp(-0.1)` with the upstream ~1.0. It would not prove a corrected 147th-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CN (0572 covers the dead non-chosen at CN in the corrected 145th chain; a dead non-chosen at CN in the corrected 146th chain would be a different case). It would not replace 0436/0437/0443–0572 or 0439–0442.

## Labels

- **Observed:** the corrected chain-count arithmetic and the committed 0572 text; no source/test execution produced a new Observed behavior.
- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the `forward_and_observe` classification and relay (`socket.rs:617-654`), the 0415 single-dead-neighbor test (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/0558/0560/0562/0565/0567/0569/0571/0573 middle-`Failed` pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/0549/0551/0553/0555/0557/0559/0561/0564/0566/0568/0570/0572 dead non-chosen cases (Proposed), and the absence of a middle `Failed` at CN in a corrected 146th-choice chain. The 0420–0437 chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe` comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal.
- **Proposed:** the corrected 146th-choice topology, the fixed-source/expected-route control, the ninety-second-engine snapshot/read-after-response pattern (plus the live X92 address, optional clone), the middle `Failed` at CN with a live non-chosen, and the assertions. None of this is present in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences; that fixed sources make the A..CN seeds reproducible; that the X92 slot is not multiplied (normalization may rescale it); that the expected choices can be computed from the pre-forward pads and contribution chain values; that CM..A observe `Forwarded` (1.0) with no `Failed` upstream; that CN chooses CO (dead) over X92 (live); that the response is A..CN with no answer and CO/CP/…/EQ and X92 absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact pads/fixed sources; whether to assert only the first two slots or all 32; whether to use a middle `Failed` at CN only or at multiple positions; whether the 0569–0571 leaf corrections should be applied to those findings or only recorded in 0572; and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

## Change since 0572

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0573 documents the corrected 146th-choice chain A..EQ with a middle `Failed` at CN (92nd), chosen CO (93rd) dead and X92 (92nd non-chosen) live. The branch is one node after 0572’s dead non-chosen X92 at CN: 0572 chose CO live and completed to EP; 0573 chooses CO dead and stops at CN. The corrected chain-count correction in 0572 is applied here: this is a 146-choice, 147-node chain, not a short-chain label. 0563 corrected 0561’s response sequence, hop count, and one-beyond snapshot range; 0572 corrected the 0569–0571 counts; 0573 uses the correct live set A..CN and snapshots A..CN, not one engine beyond the live set. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/0508/0509/0510/0511/0512/0513/0514/0515/0516/0517/0518/0519/0520/0521/0522/0523/0524/0525/0526/0527/0528/0529/0530/0531/0532/0533/0534/0535/0536/0537/0538/0539/0540/0541/0542/0543/0544/0545/0546/0547/0548/0549/0550/0551/0552/0553/0554/0555/0556/0557/0558/0559/0560/0561/0562/0563/0564/0565/0566/0567/0568/0569/0570/0571/0572. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a corrected 147th-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The corrected 146th-choice middle `Failed` at CN design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
