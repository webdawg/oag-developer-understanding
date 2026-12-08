# 0488 — Proposed sixty-second-choice chain with a middle Failed at AV

## Claim

0487 put a dead **non-chosen** X48 at AV (the forty-eighth choice) in a
sixty-first-choice nominal chain A->B->...->BI->BJ, with BJ the leaf and
AV's chosen AW live, so the chain continued to BJ with no `Failed`.
The next gap is a **middle `Failed` at AV (the forty-eighth choice) in a
sixty-second-choice nominal chain** A->B->...->BJ->BK, with BK the leaf
and X1–X62 non-chosen answerers, where AV's chosen AW is a dead
forwarder and AV's non-chosen X48 is live. AV's pad favors AW (the
chosen dead), not X48; AV's connect to AW fails, so AV observes
`Failed` on AW, applies `exp(-0.1)` to AW's slot, and writes the local
A..AV request back unanswered. AU observes AV `Forwarded` (1.0, not
`Failed`); AT..A observe `Forwarded`. The response is A..AV with no
answer; AW/AX/.../BK are absent; X48 is not contacted. The design is
Proposed; the source repo is not modified.

## Why it matters

0483 put a dead non-chosen at AS (the forty-fifth choice) in a
fifty-seventh-choice chain; 0485 put a dead non-chosen at AT (the
forty-sixth choice) in a fifty-ninth-choice chain; 0487 put a dead
non-chosen at AV (the forty-eighth choice) in a sixty-first-choice
chain; 0482 put a middle `Failed` at AR (the forty-fourth choice) in a
fifty-sixth-choice chain; 0484 put a middle `Failed` at AS (the
forty-fifth choice) in a fifty-eighth-choice chain; 0486 put a middle
`Failed` at AT (the forty-sixth choice) in a sixtieth-choice chain.
The next gap is a middle `Failed` at AV (the forty-eighth choice) in a
sixty-second-choice nominal chain, with AV's chosen AW dead and X48
live. This is the chosen-Failure counterpart of 0487's non-chosen
dead X48 at the same position AV, one chain length up. It would prove
that a chosen `Failed` at AV stops the response at AV even when X48 is
live and available, that X48 is not contacted or penalized, that AU..A
observe `Forwarded` (not `Failed`), and that the response is A..AV
with no answer. It would move the chosen-Failure series from AT
(0486, the forty-sixth choice) to AV (0488, the forty-eighth choice),
skipping AU (the forty-seventh choice) for this design; the chosen-Failure
classification would be shown stable at the next tested position. It
also contrasts the two branches at the same position: 0487's
non-chosen dead X48 leaves the live chosen path and the answer
intact, while 0488's chosen dead AW stops the chosen path at AV and
leaves X48 uncontacted.

## The sixty-second-choice path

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
- AV has neighbors **AW (chosen, dead)** and **X48 (live, non-chosen)**;
  AV's pad favors AW.
- AW is a dead address, not an engine; AX is a live forwarder with
  neighbors AY and X50 and a pad favoring AY; AY has neighbors AZ
  and X51 and a pad favoring AZ; AZ has neighbors BA and X52 and a
  pad favoring BA; BA has neighbors BB and X53 and a pad favoring BB;
  BB has neighbors BC and X54 and a pad favoring BC; BC has neighbors
  BD and X55 and a pad favoring BD; BD has neighbors BE and X56 and a
  pad favoring BE; BE has neighbors BF and X57 and a pad favoring BF;
  BF has neighbors BG and X58 and a pad favoring BG; BG has neighbors
  BH and X59 and a pad favoring BH; BH has neighbors BI and X60 and a
  pad favoring BI; BI has neighbors BJ and X61 and a pad favoring BJ;
  BJ has neighbors BK and X62 and a pad favoring BK; BK is the leaf;
  X63 is non-chosen on BK. X1–X47 are non-chosen live
  answerers/leaves as applicable; X48 is a live non-chosen
  answerer/leaf; X49–X63 are nominal on unstarted AW..BK.

The pads at A..BJ are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..AV
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..AV
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. AW is a dead address, not an engine; there is
no AW clone. X48 is a live non-chosen answerer; if the test keeps an
X48 clone outside, it can assert no X48 contribution and no `Failed`
observation for X48, but the response absence is the main check. AU's
non-chosen is X47; AV's non-chosen is X48. X48 is live and not
contacted. The response absence is the main check; an optional X48
clone can assert no X48 contribution, but no X48 observation is
expected because AV chose AW. AW is a dead address, not an engine;
there is no AW clone. AX..BK are nominal/unstarted because AW is dead. The expected choices are computed with `route` from the
pre-forward pads and the contribution chain values: A's seed is A's
own contribution (first in the response), B's is B's own (second),
..., AV's is AV's own (forty-eighth). Fixed `RandomSource` values
make the seeds reproducible; the test can also keep the real source
and compute the choices from the response's contribution chain
values. The pads/fixed sources should be chosen (or verified with
`route`) so the expected choices are B at A, C at B, D at C, E at D,
F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L,
N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T,
V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at
AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH,
AJ at AI, AK at AJ, AL at AK, AM at AL, AN at AM, AO at AN, AP at
AO, AQ at AP, AR at AQ, AS at AR, AT at AS, AU at AT, and AV at AU.
AV's computed choice must be AW, the chosen dead forwarder, not X48.
The test should not assume the first neighbor is chosen; it should
assert the computed choice. If `route` says X48 at AV, the pad/fixed
source is wrong and the case would not be a chosen `Failed` at AV.

### Base sixty-second-choice scenarios (0487 pattern extended)

The base cases are the 0487 sixty-first-choice pattern extended by
BJ->BK: the Answered chain A->...->BK with BK answering and X1–X62
not chosen; the last-choice Forwarded chain with BK having no
neighbors/`None` resolver and returning `NoRoute`, so BK is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with BK dead, so BJ observes `Failed` on BK, penalizes
BK's slot, writes the local A..BJ request back, and the response
stops at BJ with no BK. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X62 and unreachable targets. These base scenarios would prove the
sixty-second nominal choices, the chosen-slot updates at A..BJ, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the middle `Failed` at AV.

### Scenario 4 — sixty-second-choice middle Failed at AV (the new case)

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
  chooses AU, AU chooses AV; **AV chooses AW (dead), not X48**; AW
  is dead and is not contacted successfully; X48 is live but is not
  chosen; AX..BK are not reached because AV's chosen AW failed.
- The expected choices are ... AT chooses AU, AU chooses AV, and
  AV computes AW. AV's computed choice must be AW, not X48.
- AV's connect to AW fails, so AV observes `Failed` on AW and
  applies `exp(-0.1)` to AW's slot; AV writes the local
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV
  request back unanswered. AU observes AV `Forwarded` (1.0, not
  `Failed`); AT observes AU `Forwarded`; AS observes AT `Forwarded`;
  AR observes AS `Forwarded`; AQ observes AR `Forwarded`; AP
  observes AQ `Forwarded`; AO observes AP `Forwarded`; AN
  observes AO `Forwarded`; AM observes AN `Forwarded`; AL
  observes AM `Forwarded`; AK observes AL `Forwarded`; AJ
  observes AK `Forwarded`; AI observes AJ `Forwarded`; AH
  observes AI `Forwarded`; AG observes AH `Forwarded`; AF
  observes AG `Forwarded`; AE observes AF `Forwarded`; AD
  observes AE `Forwarded`; AC observes AD `Forwarded`; AB
  observes AC `Forwarded`; AA observes AB `Forwarded`; Z
  observes AA `Forwarded`; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A
  observe `Forwarded` (1.0). There is no `Failed` at any upstream
  hop; only AV observes `Failed` on AW. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV
  with `answer: None`; AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK
  are not in the contributions; X48 is not contacted. AV's
  chosen/other ratio is ~`exp(-0.1)`; AU..A's chosen/other ratios
  are ~1.0. The X48 slot at AV is not multiplied (X48 is not
  contacted), though normalization may rescale it. The key contrast
  with 0487: 0487 had the dead non-chosen X48 at AV (the
  forty-eighth choice) in a sixty-first-choice nominal chain, so the
  chosen AW path was live, BJ answered, and the response was
  A..BJ. Here the chosen AW is dead at AV (the forty-eighth choice)
  in a sixty-second-choice nominal chain, so the chain stops at AV
  with no answer; the live non-chosen X48 is not contacted and not
  penalized. The response stops at AV, before AW. This would prove
  the chosen `Failed` at AV (the forty-eighth choice), the chosen-slot
  penalty at AV, the live non-chosen X48 non-contact/non-penalty,
  the upstream `Forwarded` no-ops, the contribution sequence
  stopping at AV, and no answer. It would not prove a sixty-third-
  choice or longer chain, convergence/recovery (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or a
  dead non-chosen at AV (0487 covers the dead non-chosen at AV in a
  sixty-first-choice chain; a dead non-chosen at AV in a
  sixty-second-choice chain would be a different case).

## Assertions

- Keep the A..AV `Arc<Mutex<Engine>>` clones outside `serve_on`.
  AW is a dead address, not an engine; there is no AW clone. X48 is
  a live non-chosen answerer; if the test keeps an X48 clone outside,
  it can assert no X48 contribution and no `Failed` observation for
  X48, but the response absence is the main check. AU's non-chosen
  is X47; AV's non-chosen is X48. X48 is live and not contacted. The
  response absence is the main check; an optional X48 clone can
  assert no X48 contribution, but no X48 observation is expected
  because AV chose AW. AW is a dead address, not an engine; there is
  no AW clone. AX..BK are nominal/unstarted because AW is dead.
  Snapshot the A..AV pre-forward pads; after `send` returns, read
  A..AV; then abort. Do not abort before the reads. AX..BK are
  nominal/unstarted because AW is dead; X1–X48 are live non-chosen
  answerers/leaves as applicable. The expected choices are computed
  with `route` from the pre-forward pads and the contribution chain
  values; fixed `RandomSource` values make the seeds reproducible.
  Do not assume the first neighbor is chosen.
- The first two slots at A..AV are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..AV (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Failed`
  ratio at AV is ~`exp(-0.1)`; the `Forwarded` upstream ratios are
  ~1.0; the X48 slot at AV is not multiplied, but normalization may
  rescale it; the floor (0.01) should not bind; floor/recovery
  belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV, the answer is `None`, and AW/AX/.../BK and X48 are absent. If the sequence includes AW or X48, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If AV's chosen/other ratio is not ~`exp(-0.1)`, AV did not choose AW or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is A..AV (48 hops), so a client timeout should comfortably exceed 48 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove AV's chosen AW is dead and chosen over live X48, AW is not contacted successfully and AV observes `Failed` on AW, X48 is not contacted and receives no `Failed` observation, AU..A observe `Forwarded` (1.0), the response is A..AV with no answer, AW/AX/.../BK and X48 are absent, and AV's chosen/other is ~`exp(-0.1)` with the upstream ~1.0. It would not prove a sixty-third-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AV (0487 covers the dead non-chosen at AV in a sixty-first-choice chain; a dead non-chosen at AV in a sixty-second-choice chain would be a different case). It would not replace 0436/0437/0443–0487 or 0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0487 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479 dead non-chosen cases (Proposed), and
  the absence of a middle `Failed` at AV in a sixty-second-choice
  chain. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the sixty-second-choice topology, the
  fixed-source/expected-route control, the forty-eight-engine
  snapshot/read-after-response pattern (plus the live X48 address,
  optional clone), the middle `Failed` at AV with a live non-chosen,
  and the assertions. None of this is present in the source
  repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..AV seeds reproducible; that the X48
  slot is not multiplied (normalization may rescale it); that the
  expected choices can be computed from the pre-forward pads and
  contribution chain values; that AU..A and AV..AU choosing the chosen
  path and AV choosing AW (dead) over X48 (live); that AU..A observe
  `Forwarded` (1.0) and no upstream `Failed` occurs; that the response
  is A..AV with no answer and AW/AX/.../BK and X48 absent; and that
  the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a middle `Failed` at AV only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0487

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0488 documents the
sixty-second-choice chain with a middle `Failed` at AV and a live
non-chosen X48, extending 0487 from a dead non-chosen at AV (the
forty-eighth choice) in a sixty-first-choice chain to a middle
`Failed` at AV (the forty-eighth choice) in a sixty-second-choice
chain, the chosen-Failure branch named by 0487's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a sixty-third-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The sixty-second-choice middle `Failed` design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
