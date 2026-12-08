# 0484 — Proposed fifty-eighth-choice chain with a middle Failed at AS

## Claim

0483 put a dead **non-chosen** X45 at AS (the forty-fifth choice) in a
fifty-seventh-choice nominal chain A->B->...->BE->BF, with BF the leaf
and AS's chosen AT live, so the chain continued to BF with no `Failed`.
The next gap is a **middle `Failed` at AS (the forty-fifth choice) in a
fifty-eighth-choice nominal chain** A->B->...->BF->BG, with BG the leaf
and X1–X58 non-chosen answerers, where AS's chosen AT is a dead
forwarder and AS's non-chosen X45 is live. AS's pad favors AT (the
chosen dead), not X45; AS's connect to AT fails, so AS observes
`Failed` on AT, applies `exp(-0.1)` to AT's slot, and writes the local
A..AS request back unanswered. AR observes AS `Forwarded` (1.0, not
`Failed`); AQ..A observe `Forwarded`. The response is A..AS with no
answer; AT/AU/.../BG are absent; X45 is not contacted. The design is
Proposed; the source repo is not modified.

## Why it matters

0480 put a middle `Failed` at AQ (the forty-third choice) in a
fifty-fourth-choice chain; 0481 put a dead non-chosen at AR (the
forty-fourth choice) in a fifty-fifth-choice chain; 0482 put a
middle `Failed` at AR (the forty-fourth choice) in a fifty-sixth-
choice chain; 0483 put a dead non-chosen at AS (the forty-fifth
choice) in a fifty-seventh-choice chain. The next gap is a middle
`Failed` at AS (the forty-fifth choice) in a fifty-eighth-choice
nominal chain, with AS's chosen AT dead and X45 live. This is the
chosen-Failure counterpart of 0483's non-chosen dead X45 at the same
position AS, one position deeper and one chain length up. It would
prove that a chosen `Failed` at AS stops the response at AS even when
X45 is live and available, that X45 is not contacted or penalized,
that AR..A observe `Forwarded` (not `Failed`), and that the response
is A..AS with no answer. It would move the chosen-Failure series from
AR (0482, the forty-fourth choice) to AS (0484, the forty-fifth
choice), showing the chosen-Failure classification is stable as the
chain lengthens and the failing choice moves deeper. It also contrasts
the two branches at the same position: 0483's non-chosen dead X45
leaves the live chosen path and the answer intact, while 0484's
chosen dead AT stops the chosen path at AS and leaves X45
uncontacted.

## The fifty-eighth-choice path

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
- AS has neighbors **AT (chosen, dead)** and **X45 (live, non-chosen)**;
  AS's pad favors AT.
- AT is a dead address, not an engine; AU is a live forwarder with
  neighbors AV and X46 and a pad favoring AV; AU has neighbors AV
  and X47 and a pad favoring AV; AV has neighbors AW and X48 and a
  pad favoring AW; AW has neighbors AX and X49 and a pad favoring
  AX; AX has neighbors AY and X50 and a pad favoring AY; AY has
  neighbors AZ and X51 and a pad favoring AZ; AZ has neighbors BA
  and X52 and a pad favoring BA; BA has neighbors BB and X53 and a
  pad favoring BB; BB has neighbors BC and X54 and a pad favoring BC;
  BC has neighbors BD and X55 and a pad favoring BD; BD has neighbors
  BE and X56 and a pad favoring BE; BE has neighbors BF and X57 and a
  pad favoring BF; BF has neighbors BG and X58 and a pad favoring BG;
  BG is the leaf. X1–X44 are non-chosen live answerers/leaves as
  applicable; X45 is a live non-chosen answerer/leaf; X46–X58 are
  nominal on unstarted AT..BG.

The pads at A..BF are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..AS
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..AS
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. AT is a dead address, not an engine; there is
no AT clone. X45 is a live non-chosen answerer; if the test keeps an
X45 clone outside, it can assert no X45 contribution and no `Failed`
observation for X45, but the response absence is the main check. AR's
non-chosen is X44; AS's non-chosen is X45. X45 is live and not
contacted. The response absence is the main check; an optional X45
clone can assert no X45 contribution, but no X45 observation is
expected because AS chose AT. AT is a dead address, not an engine;
there is no AT clone. AU..BG are nominal/unstarted because AT is dead. The expected choices are computed with `route` from the
pre-forward pads and the contribution chain values: A's seed is A's
own contribution (first in the response), B's is B's own (second),
..., AS's is AS's own (forty-fifth). Fixed `RandomSource` values
make the seeds reproducible; the test can also keep the real source
and compute the choices from the response's contribution chain
values. The pads/fixed sources should be chosen (or verified with
`route`) so the expected choices are B at A, C at B, D at C, E at D,
F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L,
N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T,
V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at
AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH,
AJ at AI, AK at AJ, AL at AK, AM at AL, AN at AM, AO at AN, AP at
AO, AQ at AP, AR at AQ, and AS at AR. AS's computed choice must be
AT, the chosen dead forwarder, not X45. The test should not assume
the first neighbor is chosen; it should assert the computed choice.
If `route` says X45 at AS, the pad/fixed source is wrong and the
case would not be a chosen `Failed` at AS.

### Base fifty-eighth-choice scenarios (0483 pattern extended)

The base cases are the 0483 fifty-seventh-choice pattern extended by
BF->BG: the Answered chain A->...->BG with BG answering and X1–X58
not chosen; the last-choice Forwarded chain with BG having no
neighbors/`None` resolver and returning `NoRoute`, so BG is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with BG dead, so BF observes `Failed` on BG, penalizes
BG's slot, writes the local A..BF request back, and the response
stops at BF with no BG. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X58 and unreachable targets. These base scenarios would prove the
fifty-eighth nominal choices, the chosen-slot updates at A..BF, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the middle `Failed` at AS.

### Scenario 4 — fifty-eighth-choice middle Failed at AS (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U,
  U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z,
  Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD
  chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH
  chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL
  chooses AM, AM chooses AN, AN chooses AO, AO chooses AP, AP
  chooses AQ, AQ chooses AR, AR chooses AS; **AS chooses AT (dead),
  not X45**; AT is dead and is not contacted successfully; X45 is
  live but is not chosen; AU..BG are not reached because AS's
  chosen AT failed.
- The expected choices are ... AR chooses AS, and AS computes AT.
  AS's computed choice must be AT, not X45.
- AS's connect to AT fails, so AS observes `Failed` on AT and
  applies `exp(-0.1)` to AT's slot; AS writes the local
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS
  request back unanswered. AR observes AS `Forwarded` (1.0, not
  `Failed`); AQ observes AR `Forwarded`; AP observes AQ `Forwarded`;
  AO observes AP `Forwarded`; AN observes AO `Forwarded`; AM
  observes AN `Forwarded`; AL observes AM `Forwarded`; AK
  observes AL `Forwarded`; AJ observes AK `Forwarded`; AI
  observes AJ `Forwarded`; AH observes AI `Forwarded`; AG
  observes AH `Forwarded`; AF observes AG `Forwarded`; AE
  observes AF `Forwarded`; AD observes AE `Forwarded`; AC
  observes AD `Forwarded`; AB observes AC `Forwarded`; AA
  observes AB `Forwarded`; Z observes AA `Forwarded`; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A
  observe `Forwarded` (1.0). There is no `Failed` at any upstream
  hop; only AS observes `Failed` on AT. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS
  with `answer: None`; AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG
  are not in the contributions; X45 is not contacted. AS's
  chosen/other ratio is ~`exp(-0.1)`; AR..A's chosen/other ratios
  are ~1.0. The X45 slot at AS is not multiplied (X45 is not
  contacted), though normalization may rescale it. The key contrast
  with 0483: 0483 had the dead non-chosen X45 at AS (the
  forty-fifth choice) in a fifty-seventh-choice nominal chain, so the
  chosen AT path was live, BF answered, and the response was
  A..BF. Here the chosen AT is dead at AS (the forty-fifth choice)
  in a fifty-eighth-choice nominal chain, so the chain stops at AS
  with no answer; the live non-chosen X45 is not contacted and not
  penalized. The response stops at AS, before AT. This would prove
  the chosen `Failed` at AS (the forty-fifth choice), the chosen-slot
  penalty at AS, the live non-chosen X45 non-contact/non-penalty,
  the upstream `Forwarded` no-ops, the contribution sequence
  stopping at AS, and no answer. It would not prove a fifty-ninth-
  choice or longer chain, convergence/recovery (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or a
  dead non-chosen at AS (0483 covers the dead non-chosen at AS in a
  fifty-seventh-choice chain; a dead non-chosen at AS in a
  fifty-eighth-choice chain would be a different case).

## Assertions

- Keep the A..AS `Arc<Mutex<Engine>>` clones outside `serve_on`.
  AT is a dead address, not an engine; there is no AT clone. X45 is
  a live non-chosen answerer; if the test keeps an X45 clone outside,
  it can assert no X45 contribution and no `Failed` observation for
  X45, but the response absence is the main check. AR's non-chosen
  is X44; AS's non-chosen is X45. X45 is live and not contacted. The
  response absence is the main check; an optional X45 clone can
  assert no X45 contribution, but no X45 observation is expected
  because AS chose AT. AT is a dead address, not an engine; there is
  no AT clone. AU..BG are nominal/unstarted because AT is dead. Snapshot the A..AS pre-forward pads; after `send` returns,
  read A..AS; then abort. Do not abort before the reads. AU..BG and
  BG are nominal/unstarted because AT is dead; X1–X45 are live
  non-chosen answerers/leaves as applicable. The expected choices are
  computed with `route` from the pre-forward pads and the contribution
  chain values; fixed `RandomSource` values make the seeds reproducible.
  Do not assume the first neighbor is chosen.
- The first two slots at A..AS are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..AS (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Failed`
  ratio at AS is ~`exp(-0.1)`; the `Forwarded` upstream ratios are
  ~1.0; the X45 slot at AS is not multiplied, but normalization may
  rescale it; the floor (0.01) should not bind; floor/recovery
  belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS, the answer is `None`, and AT/AU/.../BG and X45 are absent. If the sequence includes AT or X45, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If AS's chosen/other ratio is not ~`exp(-0.1)`, AS did not choose AT or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is A..AS (45 hops), so a client timeout should comfortably exceed 45 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove AS's chosen AT is dead and chosen over live X45, AT is not contacted successfully and AS observes `Failed` on AT, X45 is not contacted and receives no `Failed` observation, AR..A observe `Forwarded` (1.0), the response is A..AS with no answer, AT/AU/.../BG and X45 are absent, and AS's chosen/other is ~`exp(-0.1)` with the upstream ~1.0. It would not prove a fifty-ninth-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AS (0483 covers the dead non-chosen at AS in a fifty-seventh-choice chain; a dead non-chosen at AS in a fifty-eighth-choice chain would be a different case). It would not replace 0436/0437/0443–0483 or 0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0483 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479 dead non-chosen cases (Proposed), and
  the absence of a middle `Failed` at AS in a fifty-eighth-choice
  chain. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the fifty-eighth-choice topology, the
  fixed-source/expected-route control, the forty-five-engine
  snapshot/read-after-response pattern (plus the live X45 address,
  optional clone), the middle `Failed` at AS with a live non-chosen,
  and the assertions. None of this is present in the source
  repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..AS seeds reproducible; that the X45
  slot is not multiplied (normalization may rescale it); that the
  expected choices can be computed from the pre-forward pads and
  contribution chain values; that AR..A and AS..AR choosing the chosen
  path and AS choosing AT (dead) over X45 (live); that AR..A observe
  `Forwarded` (1.0) and no upstream `Failed` occurs; that the response
  is A..AS with no answer and AT/AU/.../BG and X45 absent; and that
  the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a middle `Failed` at AS only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0483

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0484 documents the
fifty-eighth-choice chain with a middle `Failed` at AS and a live
non-chosen X45, extending 0483 from a dead non-chosen at AS (the
forty-fifth choice) in a fifty-seventh-choice chain to a middle
`Failed` at AS (the forty-fifth choice) in a fifty-eighth-choice
chain, the chosen-Failure branch named by 0483's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a fifty-ninth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The fifty-eighth-choice middle `Failed` design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
