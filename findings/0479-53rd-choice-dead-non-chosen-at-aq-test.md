# 0479 — Proposed fifty-third-choice chain with a dead non-chosen at AQ

## Claim

0478 put a middle-choice `Failed` at AP (the forty-second choice) in a
fifty-second-choice nominal chain A->B->...->AZ->BA, with BA the leaf and
AP's chosen AQ dead. The next gap is a **dead non-chosen at AQ (the
forty-third choice) in a fifty-third-choice nominal chain**
A->B->...->BA->BB, with BB the leaf and X1–X53 non-chosen answerers,
where AQ's chosen AR is a live forwarder and AQ's non-chosen X43 is
dead. AQ's pad favors AR (the chosen live), not X43; AQ's connect to
AR succeeds, so AQ relays the chosen path to BB and the answer
propagates back. X43 is never contacted and leaves no `Failed`
observation. The response is A..BB with the leaf answer; AQ..A
observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any
hop. The design is Proposed; the source repo is not modified.

## Why it matters

0436/0437/0443–0478 documented middle-choice `Failed` classifications
at M/N/O/Q/S/T/U/V/W/X/Y/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ and the last-choice
Failed at the final choice in chains from fourteen to fifty-two
choices, and 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475/0477 documented dead
**non-chosen** cases at O/W/X/Z/AI/AJ/AK/AL/AM/AN/AO/AP, where the chain continues through
the live chosen path. 0478 put a chosen `Failed` at AP (the
forty-second choice) in a fifty-second-choice chain and the chain
stopped at AP. The next gap is a dead non-chosen at the next choice AQ
(the forty-third choice) in a fifty-third-choice chain, with the
chosen AR live and the chain continuing to BB. A fifty-third-choice
chain with a dead non-chosen at AQ would prove that a dead non-chosen
at the next position leaves the live chosen path and the leaf answer
intact, with no `Failed` observation and no contribution from X43, and
that the upstream `Forwarded` behavior is unchanged. It would show the
classification is stable as the chain lengthens and the non-chosen
failure moves deeper, not just at O/W/X/Z/AI/AJ/AK/AL/AM/AN/AO/AP.

It also distinguishes the case from 0478's chosen `Failed` at AP: here
the chosen path is live and the dead node is non-chosen, so the chain
completes to an answer, whereas 0478's chosen AQ is dead and stops the
chain at AP. This is the non-chosen counterpart of the chosen-Failure
series, at the next position and in a longer chain.

## The fifty-third-choice path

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
- AQ has neighbors **AR (chosen, live)** and **X43 (dead, non-chosen)**;
  AQ's pad favors AR.
- AR has neighbors AS and X44; AR's pad favors AS.
- AS has neighbors AT and X45; AS's pad favors AT.
- AT has neighbors AU and X46; AT's pad favors AU.
- AU has neighbors AV and X47; AU's pad favors AV.
- AV has neighbors AW and X48; AV's pad favors AW.
- AW has neighbors AX and X49; AW's pad favors AX.
- AX has neighbors AY and X50; AX's pad favors AY.
- AY has neighbors AZ and X51; AY's pad favors AZ.
- AZ has neighbors BA and X52; AZ's pad favors BA.
- BA has neighbors BB and X53; BA's pad favors BB.
- BB is the leaf. X1–X42 and X44–X53 are non-chosen live
  answerers/leaves as applicable; X43 is a dead address, not an
  engine; X44–X53 are non-chosen live answerers/leaves as applicable.

The pads at A..BA are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..BA
`Arc<Mutex<Engine>>` clones outside `serve_on`, plus the BB engine,
snapshots the A..BA pre-forward pads, sends one request, reads the
pads after `send` returns, then aborts. X43 is a dead address, not
an engine; there is no X43 clone. AQ..BA are live forwarders; BB is
the live leaf. X43 is never contacted. If the test wants to assert
non-contact, the response absence and the absence of an X43 clone
are the checks; there is no X43 observation to read.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is A's own
contribution (first in the response), B's is B's own (second), ...,
BA's is BA's own (fifty-third), and BB's answer does not choose a
next hop. Fixed `RandomSource` values make the seeds reproducible;
the test can also keep the real source and compute the choices from
the response's contribution chain values. The pads/fixed sources
should be chosen (or verified with `route`) so the expected choices
are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H,
J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P,
R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X,
Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE,
AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, AL at AK, AM at
AL, AN at AM, AO at AN, AP at AO, and AQ at AP. AQ's computed
choice must be AR, the chosen live forwarder, not X43. The test
should not assume the first neighbor is chosen; it should assert the
computed choice. If `route` says X43 at AQ, the pad/fixed source is
wrong and the case would not be a dead non-chosen at AQ.

### Base fifty-third-choice scenarios (0478 pattern extended)

The base cases are the 0478 fifty-second-choice pattern extended by
BA->BB: the Answered chain A->...->BB with BB answering and X1–X53
not chosen; the last-choice Forwarded chain with BB having no
neighbors/`None` resolver and returning `NoRoute`, so BB is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with BB dead, so BA observes `Failed` on BB, penalizes
BB's slot, writes the local A..BA request back, and the response
stops at BA with no BB. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X53 and unreachable targets. These base scenarios would prove the
fifty-third nominal choices, the chosen-slot updates at A..BA, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the dead non-chosen at AQ.

### Scenario 4 — fifty-third-choice dead non-chosen at AQ (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U,
  U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z,
  Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD
  chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH
  chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL
  chooses AM, AM chooses AN, AN chooses AO, AO chooses AP, AP
  chooses AQ; **AQ chooses AR (live), not X43**; AR chooses AS, AS
  chooses AT, AT chooses AU, AU chooses AV, AV chooses AW, AW
  chooses AX, AX chooses AY, AY chooses AZ, AZ chooses BA, BA
  chooses BB, and BB answers. X1–X42
  and X44–X53 are non-chosen live answerers/leaves as applicable;
  X43 is a dead address, not an engine, and is not chosen; X44–X53
  are non-chosen live answerers/leaves as applicable.
- The expected choices are ... AP chooses AQ, and AQ chooses AR.
  AQ's computed choice must be AR, not X43.
- AQ's connect to AR succeeds, so AQ relays the chosen request to AR.
  X43 is never contacted. AR observes AQ `Forwarded` (1.0, not
  `Failed`); AS observes AR `Forwarded`; AT observes AS `Forwarded`;
  AU observes AT `Forwarded`; AV observes AU `Forwarded`; AW
  observes AV `Forwarded`; AX observes AW `Forwarded`; AY
  observes AX `Forwarded`; AZ observes AY `Forwarded`; BA
  observes AZ `Forwarded`; BB observes BA `Forwarded`; upstream
  observe `Forwarded` (1.0). There is no `Failed` at any hop. The
  response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB
  with the leaf answer; X43 is absent. AQ's chosen/other ratio is
  ~`exp(0.1)`; AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/AP/AO/.../A's chosen/other ratios are ~1.0;
  the X43 slot at AQ is not multiplied (X43 is not contacted), though
  normalization may rescale it.
- The key contrast with 0478: 0478 had the chosen `Failed` at AP (the
  forty-second choice) in a fifty-second-choice nominal chain, so
  the chain stopped at AP with no answer. Here the non-chosen X43 is
  dead at AQ (the forty-third choice) in a fifty-third-choice
  nominal chain, so the chosen AR path is live, BB answers, and the
  response is A..BB with no `Failed` and no X43 contribution. The
  dead non-chosen leaves the live chosen path and the answer intact.
  This would prove the dead non-chosen classification at AQ (the
  forty-third choice), the live chosen path unaffected, no `Failed`
  observation, the full A..BB contribution sequence with the leaf
  answer, X43 absent, AQ's chosen/other ~`exp(0.1)`, and the upstream
  ~1.0. It would not prove a middle `Failed` at AQ (0478's chosen
  Failure is at AP, the forty-second choice), the convergence/recovery
  horizon (0407), pad persistence, the client policy
  (0417/0419/0422/0424/0426), or a dead **chosen** node at AQ (a
  43rd-position chosen Failure would be a different case).

## Assertions

- Keep the A..BA `Arc<Mutex<Engine>>` clones outside `serve_on`, plus
  the BB engine. X43 is a dead address, not an engine; there is no
  X43 clone. Snapshot the A..BA pre-forward pads; after `send`
  returns, read A..BA; then abort. Do not abort before the reads.
  AQ..BA are live forwarders; BB is the live leaf. X43 is never
  contacted. If the test keeps any X43-related artifact, it should be
  a dead address only; do not start an engine at X43.
- The first two slots at A..BA are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..BA (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The
  chosen-path ratios are ~`exp(0.1)` at AQ and ~1.0 upstream; the
  X43 slot at AQ is not multiplied, but normalization may rescale
  it; the floor (0.01) should not bind; floor/recovery belongs to
  0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB, the answer is the leaf answer, and X43 is absent. If the sequence includes X43, the pad/fixed source chose the dead non-chosen or the test did not isolate the intended non-chosen; the case is invalid. If AQ's chosen/other ratio is not ~`exp(0.1)`, AQ chose X43 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, an upstream observed `Failed` or `Answered` unexpectedly, which would mean the dead non-chosen was chosen or the path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response is A..BB (54 hops), so a
  client timeout should comfortably exceed 54 hops; the current
  `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request
  deadline. The source has no overall request deadline in the inspected
  path.
- The test would prove AQ's chosen AR is live and chosen over dead
  X43, X43 is not contacted, no `Failed` occurs at any hop, the
  response is A..BB with the leaf answer, X43 is absent, AQ's
  chosen/other is ~`exp(0.1)`, and the upstream ~1.0. It would not
  prove a middle `Failed` at AQ (0478's chosen Failure is at AP, the
  forty-second choice), the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or
  a dead **chosen** node at AQ (a 43rd-position chosen Failure would
  be a different case). It would not replace 0436/0437/0443–0478 or
  0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0478 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463/0465/0467/0469/0471/0473/0475/0477 dead non-chosen cases (Proposed), and
  the absence of a dead non-chosen at AQ in a fifty-third-choice
  chain. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the fifty-third-choice topology, the
  fixed-source/expected-route control, the fifty-four-engine
  snapshot/read-after-response pattern (plus the dead X43 address with
  no clone), the dead non-chosen at AQ, and the assertions. None of
  this is present in the source repository; the source repo is not
  modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..BA seeds reproducible; that the X43
  slot is not multiplied (normalization may rescale it); that the
  expected choices can be computed from the pre-forward pads and
  contribution chain values; that AR..BB and AP..AQ choose the chosen
  path and AQ chooses AR (live) over X43 (dead); that AQ..A observe
  `Forwarded` (1.0) and no `Failed` occurs; that the response is A..BB
  with the leaf answer and X43 absent; and that the scenario is
  deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a dead non-chosen at AQ only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0478

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0479 documents the
fifty-third-choice chain with a dead non-chosen at AQ and a live
chosen AR, extending 0478 from a middle `Failed` at AP (the
forty-second choice) in a fifty-second-choice chain to a dead
non-chosen at AQ (the forty-third choice) in a fifty-third-choice
chain, the non-chosen branch named by 0478's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478. The source repository is not modified; no
test/engine/server/client/database was run.

## Next investigation

Named next file/symbol: a fifty-fourth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The fifty-third-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
