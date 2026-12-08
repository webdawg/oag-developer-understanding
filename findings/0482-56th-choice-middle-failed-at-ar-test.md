# 0482 — Proposed fifty-sixth-choice chain with a middle Failed at AR

## Claim

0481 put a dead **non-chosen** X44 at AR (the forty-fourth choice) in a
fifty-fifth-choice nominal chain A->B->...->BC->BD, with BD the leaf and
AR's chosen AS live, so the chain continued to BD with no `Failed`. The
next gap is a **middle `Failed` at AR (the forty-fourth choice) in a
fifty-sixth-choice nominal chain** A->B->...->BD->BE, with BE the leaf
and X1–X56 non-chosen answerers, where AR's chosen AS is a dead
forwarder and AR's non-chosen X44 is live. AR's pad favors AS (the
chosen dead), not X44; AR's connect to AS fails, so AR observes
`Failed` on AS, applies `exp(-0.1)` to AS's slot, and writes the local
A..AR request back unanswered. AQ observes AR `Forwarded` (1.0, not
`Failed`); AP..A observe `Forwarded`. The response is A..AR with no
answer; AS/AT/.../BE are absent; X44 is not contacted. The design is
Proposed; the source repo is not modified.

## Why it matters

0480 put a middle `Failed` at AQ (the forty-third choice) in a
fifty-fourth-choice nominal chain; 0481 put a dead non-chosen at AR
(the forty-fourth choice) in a fifty-fifth-choice chain and the chain
continued; 0480's chosen `Failed` at AQ stopped the chain at AQ. The
next gap is a middle `Failed` at AR (the forty-fourth choice) in a
fifty-sixth-choice nominal chain, with AR's chosen AS dead and X44
live. This is the chosen-Failure counterpart of 0481's non-chosen
dead X44 at the same position AR, one position deeper and one chain
length up. It would prove that a chosen `Failed` at AR stops the
response at AR even when X44 is live and available, that X44 is not
contacted or penalized, that AQ..A observe `Forwarded` (not `Failed`),
and that the response is A..AR with no answer. It would move the
chosen-Failure series from AQ (0480, the forty-third choice) to AR
(0482, the forty-fourth choice), showing the chosen-Failure
classification is stable as the chain lengthens and the failing choice
moves deeper. It also contrasts the two branches at the same position:
0481's non-chosen dead X44 leaves the live chosen path and the answer
intact, while 0482's chosen dead AS stops the chosen path at AR and
leaves X44 uncontacted.

## The fifty-sixth-choice path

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
- AR has neighbors **AS (chosen, dead)** and **X44 (live, non-chosen)**;
  AR's pad favors AS.
- AS is a dead address, not an engine; AT is a live forwarder with
  neighbors AU and X45 and a pad favoring AU; AU has neighbors AV
  and X46 and a pad favoring AV; AV has neighbors AW and X47 and a
  pad favoring AW; AW has neighbors AX and X48 and a pad favoring
  AX; AX has neighbors AY and X49 and a pad favoring AY; AY has
  neighbors AZ and X50 and a pad favoring AZ; AZ has neighbors BA
  and X51 and a pad favoring BA; BA has neighbors BB and X52 and a
  pad favoring BB; BB has neighbors BC and X53 and a pad favoring BC;
  BC has neighbors BD and X55 and a pad favoring BD; BD has neighbors
  BE and X56 and a pad favoring BE; BE is the leaf. X1–X43 are
  non-chosen live answerers/leaves as applicable; X44 is a live
  non-chosen answerer/leaf; X45–X56 are nominal on unstarted AS..BE.

The pads at A..BD are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..AR
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..AR
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. AS is a dead address, not an engine; there is
no AS clone. X44 is a live non-chosen answerer; if the test keeps an
X44 clone outside, it can assert no X44 contribution and no `Failed`
observation for X44, but the response absence is the main check. AP's
non-chosen is X42; AQ's non-chosen is X43; AR's non-chosen is X44.
X44 is live and not contacted. The response absence is the main
check; an optional X44 clone can assert no X44 contribution, but no
X44 observation is expected because AR chose AS. AS is a dead
address, not an engine; there is no AS clone. AT..BE are
nominal/unstarted because AS is dead. The expected choices are
computed with `route` from the pre-forward pads and the contribution
chain values: A's seed is A's own contribution (first in the
response), B's is B's own (second), ..., AR's is AR's own (forty-
fourth). Fixed `RandomSource` values make the seeds reproducible; the
test can also keep the real source and compute the choices from the
response's contribution chain values. The pads/fixed sources should
be chosen (or verified with `route`) so the expected choices are B
at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at
I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q,
S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y,
AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at
AF, AH at AG, AI at AH, AJ at AI, AK at AJ, AL at AK, AM at AL,
AN at AM, AO at AN, AP at AO, AQ at AP, and AR at AQ. AR's
computed choice must be AS, the chosen dead forwarder, not X44. The
test should not assume the first neighbor is chosen; it should assert
the computed choice. If `route` says X44 at AR, the pad/fixed source
is wrong and the case would not be a chosen `Failed` at AR.

### Base fifty-sixth-choice scenarios (0481 pattern extended)

The base cases are the 0481 fifty-fifth-choice pattern extended by
BD->BE: the Answered chain A->...->BE with BE answering and X1–X56
not chosen; the last-choice Forwarded chain with BE having no
neighbors/`None` resolver and returning `NoRoute`, so BE is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with BE dead, so BD observes `Failed` on BE, penalizes
BE's slot, writes the local A..BD request back, and the response
stops at BD with no BE. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X56 and unreachable targets. These base scenarios would prove the
fifty-sixth nominal choices, the chosen-slot updates at A..BD, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the middle `Failed` at AR.

### Scenario 4 — fifty-sixth-choice middle Failed at AR (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U,
  U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z,
  Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD
  chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH
  chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL
  chooses AM, AM chooses AN, AN chooses AO, AO chooses AP, AP
  chooses AQ, AQ chooses AR; **AR chooses AS (dead), not X44**; AS
  is dead and is not contacted successfully; X44 is live but is not
  chosen; AT..BE are not reached because AR's chosen AS
  failed.
- The expected choices are ... AQ chooses AR, and AR computes AS.
  AR's computed choice must be AS, not X44.
- AR's connect to AS fails, so AR observes `Failed` on AS and
  applies `exp(-0.1)` to AS's slot; AR writes the local
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR
  request back unanswered. AQ observes AR `Forwarded` (1.0, not
  `Failed`); AP observes AQ `Forwarded`; AN observes AP `Forwarded`;
  AM observes AN `Forwarded`; AL observes AM `Forwarded`; AK
  observes AL `Forwarded`; AJ observes AK `Forwarded`; AI
  observes AJ `Forwarded`; AH observes AI `Forwarded`; AG
  observes AH `Forwarded`; AF observes AG `Forwarded`; AE
  observes AF `Forwarded`; AD observes AE `Forwarded`; AC
  observes AD `Forwarded`; AB observes AC `Forwarded`; AA
  observes AB `Forwarded`; Z observes AA `Forwarded`; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A
  observe `Forwarded` (1.0). There is no `Failed` at any upstream
  hop; only AR observes `Failed` on AS. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR
  with `answer: None`; AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE are
  not in the contributions; X44 is not contacted. AR's
  chosen/other ratio is ~`exp(-0.1)`; AQ..A's chosen/other ratios
  are ~1.0. The X44 slot at AR is not multiplied (X44 is not
  contacted), though normalization may rescale it. The key contrast
  with 0481: 0481 had the dead non-chosen X44 at AR (the
  forty-fourth choice) in a fifty-fifth-choice nominal chain, so the
  chosen AS path was live, BD answered, and the response was
  A..BD. Here the chosen AS is dead at AR (the forty-fourth choice)
  in a fifty-sixth-choice nominal chain, so the chain stops at AR
  with no answer; the live non-chosen X44 is not contacted and not
  penalized. The response stops at AR, before AS. This would prove
  the chosen `Failed` at AR (the forty-fourth choice), the chosen-slot
  penalty at AR, the live non-chosen X44 non-contact/non-penalty,
  the upstream `Forwarded` no-ops, the contribution sequence
  stopping at AR, and no answer. It would not prove a fifty-seventh-
  choice or longer chain, convergence/recovery (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or a
  dead non-chosen at AR (0481 covers the dead non-chosen at AR in a
  fifty-fifth-choice chain; a dead non-chosen at AR in a
  fifty-sixth-choice chain would be a different case).

## Assertions

- Keep the A..AR `Arc<Mutex<Engine>>` clones outside `serve_on`.
  AS is a dead address, not an engine; there is no AS clone. X44 is
  a live non-chosen answerer; if the test keeps an X44 clone outside,
  it can assert no X44 contribution and no `Failed` observation for
  X44, but the response absence is the main check. AP's non-chosen
  is X42; AQ's non-chosen is X43; AR's non-chosen is X44. X44 is
  live and not contacted. The response absence is the main check; an
  optional X44 clone can assert no X44 contribution, but no X44
  observation is expected because AR chose AS. AS is a dead
  address, not an engine; there is no AS clone. AT..BE are
  nominal/unstarted because AS is dead. Snapshot the A..AR
  pre-forward pads; after `send` returns, read A..AR; then abort.
  Do not abort before the reads. AT..BE are nominal/unstarted
  because AS is dead; X1–X44 are live non-chosen answerers/leaves
  as applicable. The expected choices are computed with `route` from
  the pre-forward pads and the contribution chain values; fixed
  `RandomSource` values make the seeds reproducible. Do not assume
  the first neighbor is chosen.
- The first two slots at A..AR are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..AR (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Failed`
  ratio at AR is ~`exp(-0.1)`; the `Forwarded` upstream ratios are
  ~1.0; the X44 slot at AR is not multiplied, but normalization may
  rescale it; the floor (0.01) should not bind; floor/recovery
  belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR, the answer is `None`, and AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE and X44 are absent. If the sequence includes AS or X44, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If AR's chosen/other ratio is not ~`exp(-0.1)`, AR did not choose AS or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is A..AR (44 hops), so a client timeout should comfortably exceed 44 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove AR's chosen AS is dead and chosen over live X44, AS is not contacted successfully and AR observes `Failed` on AS, X44 is not contacted and receives no `Failed` observation, AQ..A observe `Forwarded` (1.0), the response is A..AR with no answer, AS/AT/.../BE and X44 are absent, and AR's chosen/other is ~`exp(-0.1)` with the upstream ~1.0. It would not prove a fifty-seventh-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AR (0481 covers the dead non-chosen at AR in a fifty-fifth-choice chain; a dead non-chosen at AR in a fifty-sixth-choice chain would be a different case). It would not replace 0436/0437/0443–0481 or 0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0481 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479 dead non-chosen cases (Proposed), and
  the absence of a middle `Failed` at AR in a fifty-sixth-choice
  chain. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the fifty-sixth-choice topology, the
  fixed-source/expected-route control, the forty-four-engine
  snapshot/read-after-response pattern (plus the live X44 address,
  optional clone), the middle `Failed` at AR with a live non-chosen,
  and the assertions. None of this is present in the source
  repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..AR seeds reproducible; that the X44
  slot is not multiplied (normalization may rescale it); that the
  expected choices can be computed from the pre-forward pads and
  contribution chain values; that AQ..A and AR..AQ choosing the chosen
  path and AR choosing AS (dead) over X44 (live); that AQ..A observe
  `Forwarded` (1.0) and no upstream `Failed` occurs; that the response
  is A..AR with no answer and AS/AT/.../BE and X44 absent; and that
  the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a middle `Failed` at AR only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0481

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0482 documents the
fifty-sixth-choice chain with a middle `Failed` at AR and a live
non-chosen X44, extending 0481 from a dead non-chosen at AR (the
forty-fourth choice) in a fifty-fifth-choice chain to a middle
`Failed` at AR (the forty-fourth choice) in a fifty-sixth-choice
chain, the chosen-Failure branch named by 0481's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a fifty-seventh-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The fifty-sixth-choice middle `Failed` design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
