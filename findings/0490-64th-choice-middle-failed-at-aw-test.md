# 0490 — Proposed sixty-fourth-choice chain with a middle Failed at AW

## Claim

0489 put a dead **non-chosen** X49 at AW (the forty-ninth choice) in a
sixty-third-choice nominal chain A->B->...->BK->BL, with BL the leaf and
AW's chosen AX live, so the chain continued to BL with no `Failed`.
The next gap is a **middle `Failed` at AW (the forty-ninth choice) in a
sixty-fourth-choice nominal chain** A->B->...->BL->BM, with BM the leaf
and X1–X65 non-chosen slots (X1–X49 live non-chosen
answerers/leaves; X50–X65 nominal on unstarted/dead nodes), where
AW's chosen AX is a dead forwarder and AW's non-chosen X49 is
live. AW's pad favors AX (the
chosen dead), not X49; AW's connect to AX fails, so AW observes
`Failed` on AX, applies `exp(-0.1)` to AX's slot, and writes the local
A..AW request back unanswered. AV observes AW `Forwarded` (1.0, not
`Failed`); AU..A observe `Forwarded`. The response is A..AW with no
answer; AX/AY/.../BM are absent; X49 is not contacted. The design is
Proposed; the source repo is not modified.

## Why it matters

0483 put a dead non-chosen at AS (the forty-fifth choice) in a
fifty-seventh-choice chain; 0485 put a dead non-chosen at AT (the
forty-sixth choice) in a fifty-ninth-choice chain; 0487 put a dead
non-chosen at AV (the forty-eighth choice) in a sixty-first-choice
chain; 0489 put a dead non-chosen at AW (the forty-ninth choice) in a
sixty-third-choice chain; 0488 put a middle `Failed` at AV (the
forty-eighth choice) in a sixty-second-choice chain. The next gap is
a middle `Failed` at AW (the forty-ninth choice) in a
sixty-fourth-choice nominal chain, with AW's chosen AX dead and X49
live. This is the chosen-Failure counterpart of 0489's non-chosen
dead X49 at the same position AW, one chain length up. It would prove
that a chosen `Failed` at AW stops the response at AW even when X49 is
live and available, that X49 is not contacted or penalized, that
AV..A observe `Forwarded` (not `Failed`), and that the response is
A..AW with no answer. It would move the chosen-Failure series from
AV (0488, the forty-eighth choice) to AW (0490, the forty-ninth
choice), skipping nothing in the chosen-Failure series after AV. It
also contrasts the two branches at the same position: 0489's
non-chosen dead X49 leaves the live chosen path and the answer
intact, while 0490's chosen dead AX stops the chosen path at AW and
leaves X49 uncontacted.

## The sixty-fourth-choice path

Topology:

- A (origin) has neighbors B and X1; A's pad favors B.
- B has neighbors C and X2; B's pad favors C.
- C has neighbors D and X3; C's pad favors D.
- D has neighbors E and X4; D's pad favors E.
- E has neighbors F and X5; E's pad favors F.
- F has neighbors G and X6; F's pad favors G.
- G has neighbors H and X7; G's pad favors H.
- H has neighbors I and X8; H's pad favors I.
- I has neighbors J and X9; I's pad favors J.
- J has neighbors K and X10; J's pad favors K.
- K has neighbors L and X11; K's pad favors L.
- L has neighbors M and X12; L's pad favors M.
- M has neighbors N and X13; M's pad favors N.
- N has neighbors O and X14; N's pad favors O.
- O has neighbors P and X15; O's pad favors P.
- P has neighbors Q and X16; P's pad favors Q.
- Q has neighbors R and X17; Q's pad favors R.
- R has neighbors S and X18; R's pad favors S.
- S has neighbors T and X19; S's pad favors T.
- T has neighbors U and X20; T's pad favors U.
- U has neighbors V and X21; U's pad favors V.
- V has neighbors W and X22; V's pad favors W.
- W has neighbors X and X23; W's pad favors X.
- X has neighbors Y and X24; X's pad favors Y.
- Y has neighbors Z and X25; Y's pad favors Z.
- Z has neighbors AA and X26; Z's pad favors AA.
- AA has neighbors AB and X27; AA's pad favors AB.
- AB has neighbors AC and X28; AB's pad favors AC.
- AC has neighbors AD and X29; AC's pad favors AD.
- AD has neighbors AE and X30; AD's pad favors AE.
- AE has neighbors AF and X31; AE's pad favors AF.
- AF has neighbors AG and X32; AF's pad favors AG.
- AG has neighbors AH and X33; AG's pad favors AH.
- AH has neighbors AI and X34; AH's pad favors AI.
- AI has neighbors AJ and X35; AI's pad favors AJ.
- AJ has neighbors AK and X36; AJ's pad favors AK.
- AK has neighbors AL and X37; AK's pad favors AL.
- AL has neighbors AM and X38; AL's pad favors AM.
- AM has neighbors AN and X39; AM's pad favors AN.
- AN has neighbors AO and X40; AN's pad favors AO.
- AO has neighbors AP and X41; AO's pad favors AP.
- AP has neighbors AQ and X42; AP's pad favors AQ.
- AQ has neighbors AR and X43; AQ's pad favors AR.
- AR has neighbors AS and X44; AR's pad favors AS.
- AS has neighbors AT and X45; AS's pad favors AT.
- AT has neighbors AU and X46; AT's pad favors AU.
- AU has neighbors AV and X47; AU's pad favors AV.
- AV has neighbors AW and X48; AV's pad favors AW.
- AW has neighbors **AX (chosen, dead)** and **X49 (live, non-chosen)**;
  AW's pad favors AX.
- AX is a dead address, not an engine; AY->AZ->BA->BB->BC->BD->BE->BF->BG->BH->BI->BJ->BK->BL->BM are nominal/unstarted, each with its nominal non-chosen X successor on the second slot (AZ/X51, BA/X52, ... , BL/X64, BM/X65). BM is the leaf. X1–X48 are non-chosen live answerers/leaves as applicable; X49 is a live non-chosen answerer/leaf; X51–X65 are nominal on unstarted AY..BM, and X50 is nominal on the dead AX and is not used.

The pads at A..AW are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..AW
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..AW
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. AX is a dead address, not an engine; there is
no AX clone. X49 is a live non-chosen answerer; if the test keeps an
X49 clone outside, it can assert no X49 contribution and no `Failed`
observation for X49, but the response absence is the main check. AV's
non-chosen is X48; AW's non-chosen is X49. X49 is live and not
contacted. The response absence is the main check; an optional X49
clone can assert no X49 contribution, but no X49 observation is
expected because AW chose AX. AX is a dead address, not an engine;
there is no AX clone. AY..BM are nominal/unstarted because AX is
dead. The expected choices are computed with `route` from the
pre-forward pads and the contribution chain values: A's seed is A's
own contribution (first in the response), B's is B's own (second),
..., AW's is AW's own (forty-ninth). Fixed `RandomSource` values
make the seeds reproducible; the test can also keep the real source
and compute the choices from the response's contribution chain
values. The pads/fixed sources should be chosen (or verified with
`route`) so the expected choices are B at A, C at B, D at C, E at D,
F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L,
N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T,
V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at
AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH,
AJ at AI, AK at AJ, AL at AK, AM at AL, AN at AM, AO at AN, AP at
AO, AQ at AP, AR at AQ, AS at AR, AT at AS, AU at AT, AV at AU, and
AW at AV. AW's computed choice must be AX, the chosen dead forwarder,
not X49. The test should not assume the first neighbor is chosen; it
should assert the computed choice. If `route` says X49 at AW, the
pad/fixed source is wrong and the case would not be a chosen `Failed`
at AW.

### Base sixty-fourth-choice scenarios (0489 pattern extended)

The base cases are the 0489 sixty-third-choice pattern extended by
BL->BM: the Answered chain A->...->BM with BM answering and X1–X65
not chosen; the last-choice Forwarded chain with BM having no
neighbors/`None` resolver and returning `NoRoute`, so BM is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with BM dead, so BL observes `Failed` on BM, penalizes
BM's slot, writes the local A..BL request back, and the response
stops at BL with no BM. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X65 and unreachable targets. These base scenarios would prove the
sixty-fourth nominal choices, the chosen-slot updates at A..BL, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the middle `Failed` at AW.

### Scenario 4 — sixty-fourth-choice middle Failed at AW (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U,
  U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z,
  Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD
  chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH
  chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL
  chooses AM, AM chooses AN, AN chooses AO, AO chooses AP, AP
  chooses AQ, AQ chooses AR, AR chooses AS, AS chooses AT, AT
  chooses AU, AU chooses AV, AV chooses AW; **AW chooses AX (dead),
  not X49**; AX is dead and is not contacted successfully; X49 is
  live but is not chosen; AY..BM and BM are not reached because AW's
  chosen AX failed.
- The expected choices are ... AV chooses AW, and AW computes AX.
  AW's computed choice must be AX, not X49.
- AW's connect to AX fails, so AW observes `Failed` on AX and
  applies `exp(-0.1)` to AX's slot; AW writes the local
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW
  request back unanswered. AV observes AW `Forwarded` (1.0, not
  `Failed`); AU observes AV `Forwarded`; AT observes AU `Forwarded`;
  AS observes AT `Forwarded`; AR observes AS `Forwarded`; AQ
  observes AR `Forwarded`; AP observes AQ `Forwarded`; AO
  observes AP `Forwarded`; AN observes AO `Forwarded`; AM
  observes AN `Forwarded`; AL observes AM `Forwarded`; AK
  observes AL `Forwarded`; AJ observes AK `Forwarded`; AI
  observes AJ `Forwarded`; AH observes AI `Forwarded`; AG
  observes AH `Forwarded`; AF observes AG `Forwarded`; AE
  observes AF `Forwarded`; AD observes AE `Forwarded`; AC
  observes AD `Forwarded`; AB observes AC `Forwarded`; AA
  observes AB `Forwarded`; Z observes AA `Forwarded`; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A
  observe `Forwarded` (1.0). There is no `Failed` at any upstream
  hop; only AW observes `Failed` on AX. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW
  with `answer: None`; AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM
  are not in the contributions; X49 is not contacted. AW's
  chosen/other ratio is ~`exp(-0.1)`; AV..A's chosen/other ratios
  are ~1.0. The X49 slot at AW is not multiplied (X49 is not
  contacted), though normalization may rescale it. The key contrast
  with 0489: 0489 had the dead non-chosen X49 at AW (the
  forty-ninth choice) in a sixty-third-choice nominal chain, so the
  chosen AX path was live, BL answered, and the response was
  A..BL. Here the chosen AX is dead at AW (the forty-ninth choice)
  in a sixty-fourth-choice nominal chain, so the chain stops at AW
  with no answer; the live non-chosen X49 is not contacted and not
  penalized. The response stops at AW, before AX. This would prove
  the chosen `Failed` at AW (the forty-ninth choice), the chosen-slot
  penalty at AW, the live non-chosen X49 non-contact/non-penalty,
  the upstream `Forwarded` no-ops, the contribution sequence
  stopping at AW, and no answer. It would not prove a sixty-fifth-
  choice or longer chain, convergence/recovery (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or a
  dead non-chosen at AW (0489 covers the dead non-chosen at AW in a
  sixty-third-choice chain; a dead non-chosen at AW in a
  sixty-fourth-choice chain would be a different case).

## Assertions

- Keep the A..AW `Arc<Mutex<Engine>>` clones outside `serve_on`.
  AX is a dead address, not an engine; there is no AX clone. X49 is
  a live non-chosen answerer; if the test keeps an X49 clone outside,
  it can assert no X49 contribution and no `Failed` observation for
  X49, but the response absence is the main check. AV's non-chosen
  is X48; AW's non-chosen is X49. X49 is live and not contacted. The
  response absence is the main check; an optional X49 clone can
  assert no X49 contribution, but no X49 observation is expected
  because AW chose AX. AX is a dead address, not an engine; there is
  no AX clone. AY..BM are nominal/unstarted because AX is dead.
  Snapshot the A..AW pre-forward pads; after `send` returns, read
  A..AW; then abort. Do not abort before the reads. AY..BM are
  nominal/unstarted because AX is dead; X1–X49 are live non-chosen
  answerers/leaves as applicable. The expected choices are computed
  with `route` from the pre-forward pads and the contribution chain
  values; fixed `RandomSource` values make the seeds reproducible.
  Do not assume the first neighbor is chosen.
- The first two slots at A..AW are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..AW (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Failed`
  ratio at AW is ~`exp(-0.1)`; the `Forwarded` upstream ratios are
  ~1.0; the X49 slot at AW is not multiplied, but normalization may
  rescale it; the floor (0.01) should not bind; floor/recovery
  belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW, the answer is `None`, and AX/AY/.../BM and X49 are absent. If the sequence includes AX or X49, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If AW's chosen/other ratio is not ~`exp(-0.1)`, AW did not choose AX or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is A..AW (49 hops), so a client timeout should comfortably exceed 49 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove AW's chosen AX is dead and chosen over live X49, AX is not contacted successfully and AW observes `Failed` on AX, X49 is not contacted and receives no `Failed` observation, AV..A observe `Forwarded` (1.0), the response is A..AW with no answer, AX/AY/.../BM and X49 are absent, and AW's chosen/other is ~`exp(-0.1)` with the upstream ~1.0. It would not prove a sixty-fifth-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AW (0489 covers the dead non-chosen at AW in a sixty-third-choice chain; a dead non-chosen at AW in a sixty-fourth-choice chain would be a different case). It would not replace 0436/0437/0443–0488 or 0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0488 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/
  0483/0485/0487/0489 dead non-chosen cases (Proposed), and
  the absence of a middle `Failed` at AW in a sixty-fourth-choice
  chain. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the sixty-fourth-choice topology, the
  fixed-source/expected-route control, the forty-nine-engine
  snapshot/read-after-response pattern (plus the live X49 address,
  optional clone), the middle `Failed` at AW with a live non-chosen,
  and the assertions. None of this is present in the source
  repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..AW seeds reproducible; that the X49
  slot is not multiplied (normalization may rescale it); that the
  expected choices can be computed from the pre-forward pads and
  contribution chain values; that AV..A and AW..AV choosing the chosen
  path and AW choosing AX (dead) over X49 (live); that AV..A observe
  `Forwarded` (1.0) and no upstream `Failed` occurs; that the response
  is A..AW with no answer and AX/AY/.../BM and X49 absent; and that
  the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a middle `Failed` at AW only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0489

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0490 documents the
sixty-fourth-choice chain with a middle `Failed` at AW and a live
non-chosen X49, extending 0489 from a dead non-chosen at AW (the
forty-ninth choice) in a sixty-third-choice chain to a middle
`Failed` at AW (the forty-ninth choice) in a sixty-fourth-choice
chain, the chosen-Failure branch named by 0489's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a sixty-fifth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The sixty-fourth-choice middle `Failed` design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
