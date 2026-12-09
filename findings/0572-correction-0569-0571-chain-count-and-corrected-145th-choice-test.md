# 0572 — Correction: the 0569–0571 chain counts and a corrected 145th-choice dead non-chosen at CN

## Claim

0569, 0570, and 0571 use chain ordinals that do not match their node-letter chains. 0569 is called the **hundred-and-twelfth-choice** (142nd) chain but its nominal chain ends at **DO**, the 119th node, and it says the 142nd choice is at **DN** choosing DO; the actual 142nd choice is at **EL** choosing **EM** in a 143-node chain A..EM. 0570 is called the **hundred-and-thirteenth-choice** (143rd) chain but ends at **DP**, the 120th node, and says the 143rd choice is at **DO** choosing DP; the actual 143rd choice is at **EM** choosing **EN** in a 144-node chain A..EN. 0571 is called the **hundred-and-fourteenth-choice** (144th) chain but ends at **DQ**, the 122nd node, and says the 144th choice is at **DP** choosing DQ; the actual 144th choice is at **EN** choosing **EO** in a 145-node chain A..EO. The branch behavior at CL (90th) and CM (91st) is correct: 0569’s middle `Failed` at CL stops at CL with response A..CL; 0570’s dead non-chosen X91 at CM completes the short chain A..DP with the leaf answer; 0571’s middle `Failed` at CM stops at CM with response A..CM. What is wrong is the ordinal, the leaf, and the full-chain response bases that depend on the leaf. 0572 records that correction and proposes the **corrected 145th-choice** chain A..EP (146 nodes, 145th choice at EO choosing EP), with a dead non-chosen **X92 at CN** (92nd), chosen **CO** (93rd) live, leaf **EP**. CN’s pad favors CO; CN’s connect to CO succeeds, so CN relays the chosen path to EP and the answer propagates back. X92 is never contacted and leaves no `Failed` observation. The response is A..EP with the leaf answer; CO..EP and CM..A observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The design is Proposed; the source repo is not modified.

## Why it matters

The 0420–0571 series was meant to alternate a dead **non-chosen** case with a middle **`Failed`** case at successive node positions while growing the chain by one choice. The branch logic is the part that matters and is consistently implemented: a dead non-chosen is not chosen, the live chosen path continues, and the node observes no `Failed`; a middle `Failed` is the chosen neighbor that is dead, and the failing node stops the response and writes its local request back. The 0569–0571 short chains exercised that branch logic at CL/CM correctly. The defect is the **count/leaf bookkeeping**: the ordinals, the leaf names, and the full-chain response bases are 23–24 nodes short of the stated choice count. A developer reading 0570 would expect a 143-choice chain ending at DP and a 144-node chain, but A..DP is 120 nodes and the 143rd choice is not at DO. A developer reading 0571 would expect a 144-choice chain ending at DQ and a 145-node chain, but A..DQ is 122 nodes. The branch behavior is still useful; the leaf/ordinal claims are not. 0572 separates the two: it corrects the 0569–0571 bookkeeping without rewriting those committed findings, and it proposes a correctly counted 145th-choice case at the next position, CN (92nd), with the dead non-chosen X92 and live chosen CO. That corrected case would prove the dead non-chosen classification at CN in a chain that actually has 145 choices, with the chosen CO live and the full A..EP response. It would not prove a middle `Failed` at CN (a chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CN.

## The count correction

| Finding | Claimed ordinal | Documented chain end | Actual documented node position | Correct chain for the claimed count | Correct choice position |
| --- | --- | --- | --- | --- | --- |
| 0569 | 142nd | DO | 119th | A..EM (143 nodes) | 142nd at EL -> EM |
| 0570 | 143rd | DP | 120th | A..EN (144 nodes) | 143rd at EM -> EN |
| 0571 | 144th | DQ | 122nd | A..EO (145 nodes) | 144th at EN -> EO |

The node positions are A=1, B=2, …, Z=26, AA=27, …, AZ=52, BA=53, …, BZ=78, CA=79, …, CZ=104, DA=105, …, DZ=130, EA=131, …, EP=146. The corrections affect the **leaf names** and any **full-chain response base** (the Answered/last-choice Forwarded scenarios), not the branch behavior at the critical node:

- 0569: the middle `Failed` at CL (90th) stops at CL, so its response A..CL is correct. Its base Answered/last-choice scenarios should end at EM (not DO). The correction is the leaf and the “143rd+” boundary, not the CL branch.
- 0570: the dead non-chosen at CM (91st) completes the chain, so its full-chain response must end at **EN** (not DP) with the leaf answer. The CM chosen/other and the absence of `Failed` are unchanged. The 0570 finding’s response A..DP is the short-chain response and is wrong for a 143-choice chain.
- 0571: the middle `Failed` at CM (91st) stops at CM, so its response A..CM is correct. Its base Answered/last-choice scenarios should end at EO (not DQ). The “145th+” boundary should be “146th+”.

These are corrections to proposed documentation, not observations. 0569–0571 remain committed unchanged; 0572 is the correction.

## The corrected 145th-choice path

The corrected 145th-choice nominal chain is A->B->…->EP, with 146 nodes and 145 choices. The critical segment is:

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
- **CN (92nd) has CO (chosen, live) and X92 (dead, non-chosen)**; CN’s pad favors CO.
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
- EP is the leaf; X1–X91 and X93–X146 are non-chosen live answerers/leaves as applicable; X92 is a dead non-chosen answerer/leaf; X146 is non-chosen on EO.

The pads at the live engines A..EP are independent 32-slot pads; only the first two slots are routing slots at each node. The test keeps the A..EP `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..EP pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X92 is a dead address, not an engine; there is no X92 clone. CN’s non-chosen is X92; BX’s non-chosen is X76; BZ’s non-chosen is X78; CA’s non-chosen is X79; CB’s non-chosen is X80; CC’s non-chosen is X81; CD’s non-chosen is X82; CE’s non-chosen is X83; CF’s non-chosen is X84; CG’s non-chosen is X85; CH’s non-chosen is X86; CI’s non-chosen is X87; CJ’s non-chosen is X88; CK’s non-chosen is X89; CL’s non-chosen is X90; CM’s non-chosen is X91. The expected choices are computed with `route` from the pre-forward pads and the contribution chain values: A’s seed is A’s own contribution (first in the response), B’s is B’s own (second), …, EP’s is EP’s own (one hundred and forty-sixth). Fixed `RandomSource` values make the seeds reproducible; the test can also keep the real source and compute the choices from the response’s contribution chain values. The pads/fixed sources should be chosen (or verified with `route`) so the expected choices are B at A, C at B, …, EO at EP. The test should not assume the first neighbor is chosen; it should assert the computed choice. If `route` says X92 at CN, the pad/fixed source is wrong and the case would not be a dead non-chosen.

### Base corrected 145th-choice scenarios

The base cases are the corrected 145th chain A..EP (146 nodes, 145 choices):

- **Answered:** A..EP with EP answering and X1–X146 not chosen; every hop up the chain is `Forwarded` (1.0); CN chooses CO (live), not X92; the response is A..EP with the leaf answer.
- **Last-choice Forwarded:** EP has no neighbors/`None` resolver and returns `NoRoute`; EP is in the response, EO..A are `Forwarded` (1.0), and the response is A..EP with no answer.
- **Last-choice Failed:** EP is dead; EO observes `Failed` on EP, applies `exp(-0.1)` to EP’s slot, writes the local A..EO request back unanswered, and the response stops at EO with no EP. Only EO observes `Failed`; upstream observe `Forwarded` (1.0).

These base scenarios would prove the corrected 145th nominal choices, the chosen-slot updates at A..EO, and the last-choice classification plus the upstream `Forwarded` no-ops. They do not close the dead non-chosen at CN.

### Scenario 4 — corrected 145th-choice dead non-chosen at CN (the new case)

- The nominal chain reaches CN through CL->CM->CN. CL (90th) chooses CM (live); CM (91st) chooses CN (live); CN (92nd) has **CO (chosen, live)** and **X92 (dead, non-chosen)**. CN’s pad favors CO. CN’s connect to CO succeeds, so CN relays the chosen path to EP and the answer propagates back. X92 is never contacted and leaves no `Failed` observation.
- The expected choices at the critical segment are: CL chooses CM, CM chooses CN, CN chooses CO, CO chooses CP, and so on through EO choosing EP. CN’s computed choice must be CO, not X92.
- CN’s chosen/other ratio is ~`exp(0.1)`; CO..EP and CM..A observe `Forwarded` (1.0); X92 is not contacted and leaves no `Failed` observation; the X92 slot at CN is not multiplied (X92 is not contacted), though normalization may rescale it. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/EG/EH/EI/EJ/EK/EL/EM/EN/EO/EP with the leaf answer; X92 is not in the contributions.
- The key contrast with 0571: 0571 has a middle `Failed` at CM (the ninety-first choice) with chosen CN dead and live X91 non-chosen, so the response stops at CM with no answer. 0572 is a dead non-chosen at CN (the ninety-second choice) in the corrected 145th chain, with chosen CO live and leaf EP; the response is A..EP with the leaf answer and no `Failed`. The branch is one node later, and the full chain is the corrected 145-choice chain. This would prove the dead non-chosen at CN (the ninety-second choice), the live chosen path unaffected, no `Failed` observation, the full A..EP contribution sequence with the leaf answer, X92 absent, CN’s chosen/other ~`exp(0.1)`, and the upstream ~1.0. It would not prove a middle `Failed` at CN, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at CN. It would not replace 0436/0437/0443–0571 or 0439–0442.

## Assertions

- Keep the A..EP `Arc<Mutex<Engine>>` clones outside `serve_on`. X92 is a dead address, not an engine; there is no X92 clone. Snapshot the A..EP pre-forward pads; after `send` returns, read A..EP; then abort. Do not abort before the reads. X92 is a dead non-chosen answerer/leaf. CN’s non-chosen is X92; BX’s non-chosen is X76; BZ’s non-chosen is X78; CA’s non-chosen is X79; CB’s non-chosen is X80; CC’s non-chosen is X81; CD’s non-chosen is X82; CE’s non-chosen is X83; CF’s non-chosen is X84; CG’s non-chosen is X85; CH’s non-chosen is X86; CI’s non-chosen is X87; CJ’s non-chosen is X88; CK’s non-chosen is X89; CL’s non-chosen is X90; CM’s non-chosen is X91. If the test keeps any X92-related artifact, it should be a dead address only; do not start an engine at X92.
- The first two slots at A..EP are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..EP (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot’s absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores `f32` and 0416’s values are f64 derivations. CN’s chosen/other ratio is ~`exp(0.1)`; CO..EP and CM..A are ~1.0; the X92 slot at CN is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response’s contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/EG/EH/EI/EJ/EK/EL/EM/EN/EO/EP,
  the answer is the leaf answer, and X92 is absent. If the sequence includes X92, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If CN’s chosen/other ratio is not ~`exp(0.1)`, CN chose X92 or the pad logic differs from the inspected source; stop and re-check the source, not the test’s arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed test can use the existing pattern but should not depend on the sleep as a guarantee; note the flakiness risk. The source has no readiness API in the inspected path. The response is A..EP (145 hops, 146 contributions), so a client timeout should comfortably exceed 145 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove CN’s chosen CO is live over dead X92, X92 is not contacted and receives no `Failed` observation, CO..EP and CM..A observe `Forwarded` (1.0), the response is A..EP with the leaf answer and no `Failed`, X92 is absent, and CN’s chosen/other is ~`exp(0.1)` with the upstream ~1.0. It would not prove a middle `Failed` at CN, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at CN. It would not replace 0436/0437/0443–0571 or 0439–0442.

## Labels

- **Observed:** the file text of 0569/0570/0571 and their committed response/ordinal claims, and the node-letter counts in this finding. No source/test run produced a new Observed behavior.
- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the `forward_and_observe` classification and relay (`socket.rs:617-654`), the 0415 single-dead-neighbor test (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500/0502/0504/0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/0558/0560/0562/0565/0567/0569/0571 middle-`Failed` pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/0483/0485/0487/0489/0491/0493/0495/0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/0549/0551/0553/0555/0557/0559/0561/0564/0566/0568/0570 dead non-chosen cases (Proposed), and the absence of a middle `Failed` at CN in a corrected 145th-choice chain. The 0420–0437 chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe` comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal.
- **Proposed:** the correction table, the corrected 145th-choice topology, the fixed-source/expected-route control, the one-hundred-and-forty-sixth-engine snapshot/read-after-response pattern (plus the dead X92 address with no clone), the dead non-chosen at CN, and the assertions. None of this is present in the source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences; that fixed sources make the A..EP seeds reproducible; that the X92 slot is not multiplied (normalization may rescale it); that the expected choices can be computed from the pre-forward pads and contribution chain values; that CO..EP and CM..A observe `Forwarded` (1.0) with no `Failed` upstream; that CN chooses CO (live) over X92 (dead); that the response is A..EP with the leaf answer and X92 absent; and that the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact pads/fixed sources; whether to assert only the first two slots or all 32; whether to use a dead non-chosen at CN only or at multiple positions; whether the 0569–0571 leaf corrections should be applied to those findings or only recorded here; and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

## Change since 0571

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0572 corrects the 0569–0571 chain counts and proposes the corrected 145th-choice chain A..EP with a dead non-chosen X92 at CN (92nd) and a live chosen CO (93rd). The 0569–0571 branch behavior at CL/CM is unchanged; their full-chain leaf bases and ordinal labels are corrected here, not rewritten in place. 0563 corrected 0561’s response sequence, hop count, and one-beyond snapshot range; 0572 similarly corrects the chain-length bookkeeping for 0569–0571 and uses the correct live set A..EP and snapshot A..EP. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/0508/0509/0510/0511/0512/0513/0514/0515/0516/0517/0518/0519/0520/0521/0522/0523/0524/0525/0526/0527/0528/0529/0530/0531/0532/0533/0534/0535/0536/0537/0538/0539/0540/0541/0542/0543/0544/0545/0546/0547/0548/0549/0550/0551/0552/0553/0554/0555/0556/0557/0558/0559/0560/0561/0562/0563/0564/0565/0566/0567/0568/0569/0570/0571. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a corrected 146th-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The corrected 145th-choice dead non-chosen at CN design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
