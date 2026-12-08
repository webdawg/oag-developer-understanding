# 0477 — Proposed fifty-first-choice chain with a dead non-chosen at AP

## Claim

0476 put a middle-choice `Failed` at AO (the forty-first choice) in a
fiftieth-choice nominal chain A->B->...->AX->AY, with AY the leaf and
AO's chosen AP dead. The next gap is a **dead non-chosen at AP (the
forty-second choice) in a fifty-first-choice nominal chain**
A->B->...->AY->AZ, with AZ the leaf and X1–X51 non-chosen answerers,
where AP's chosen AQ is a live forwarder and AP's non-chosen X42 is
dead. AP's pad favors AQ (the chosen live), not X42; AP's connect to
AQ succeeds, so AP relays the chosen path to AZ and the answer
propagates back. X42 is never contacted and leaves no `Failed`
observation. The response is A..AZ with the leaf answer; AP..A
observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any
hop. The design is Proposed; the source repo is not modified.

## Why it matters

0436/0437/0443–0476 documented middle-choice `Failed` classifications
at M/N/O/Q/S/T/U/V/W/X/Y/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP and the last-choice
Failed at the final choice in chains from fourteen to fifty choices,
and 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475 documented dead
**non-chosen** cases at O/W/X/Z/AI/AJ/AK/AL/AM/AN/AO, where the chain continues through
the live chosen path. 0476 put a chosen `Failed` at AO (the
forty-first choice) in a fiftieth-choice chain and the chain stopped
at AO. The next gap is a dead non-chosen at the next choice AP (the
forty-second choice) in a fifty-first-choice chain, with the chosen
AQ live and the chain continuing to AZ. A fifty-first-choice chain
with a dead non-chosen at AP would prove that a dead non-chosen at
the next position leaves the live chosen path and the leaf answer
intact, with no `Failed` observation and no contribution from X42, and
that the upstream `Forwarded` behavior is unchanged. It would show the
classification is stable as the chain lengthens and the non-chosen
failure moves deeper, not just at O/W/X/Z/AI/AJ/AK/AL/AM/AN/AO.

It also distinguishes the case from 0476's chosen `Failed` at AO: here
the chosen path is live and the dead node is non-chosen, so the chain
completes to an answer, whereas 0476's chosen AP is dead and stops the
chain at AO. This is the non-chosen counterpart of the chosen-Failure
series, at the next position and in a longer chain.

## The fifty-first-choice path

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
- AP has neighbors **AQ (chosen, live)** and **X42 (dead, non-chosen)**;
  AP's pad favors AQ.
- AQ has neighbors AR and X43; AQ's pad favors AR.
- AR has neighbors AS and X44; AR's pad favors AS.
- AS has neighbors AT and X45; AS's pad favors AT.
- AT has neighbors AU and X46; AT's pad favors AU.
- AU has neighbors AV and X47; AU's pad favors AV.
- AV has neighbors AW and X48; AV's pad favors AW.
- AW has neighbors AX and X49; AW's pad favors AX.
- AX has neighbors AY and X50; AX's pad favors AY.
- AY has neighbors AZ and X51; AY's pad favors AZ.
- AZ is the leaf. X1–X41 and X43–X51 are non-chosen live
  answerers/leaves as applicable; X42 is a dead address, not an
  engine; X43–X51 are non-chosen live answerers/leaves as applicable.

The pads at A..AY are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..AY
`Arc<Mutex<Engine>>` clones outside `serve_on`, plus the AZ engine,
snapshots the A..AY pre-forward pads, sends one request, reads the
pads after `send` returns, then aborts. X42 is a dead address, not
an engine; there is no X42 clone. AP..AY are live forwarders; AZ is
the live leaf. X42 is never contacted. If the test wants to assert
non-contact, the response absence and the absence of an X42 clone
are the checks; there is no X42 observation to read.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is A's own
contribution (first in the response), B's is B's own (second), ...,
AY's is AY's own (fifty-first), and AZ's answer does not choose a
next hop. Fixed `RandomSource` values make the seeds reproducible;
the test can also keep the real source and compute the choices from
the response's contribution chain values. The pads/fixed sources
should be chosen (or verified with `route`) so the expected choices
are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H,
J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P,
R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X,
Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE,
AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, AL at AK, AM at
AL, AN at AM, AO at AN, and AP at AO. AP's computed choice must be
AQ, the chosen live forwarder, not X42. The test should not assume
the first neighbor is chosen; it should assert the computed choice.
If `route` says X42 at AP, the pad/fixed source is wrong and the case
would not be a dead non-chosen at AP.

### Base fifty-first-choice scenarios (0476 pattern extended)

The base cases are the 0476 fiftieth-choice pattern extended by
AY->AZ: the Answered chain A->...->AZ with AZ answering and X1–X51
not chosen; the last-choice Forwarded chain with AZ having no
neighbors/`None` resolver and returning `NoRoute`, so AZ is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with AZ dead, so AY observes `Failed` on AZ, penalizes
AZ's slot, writes the local A..AY request back, and the response
stops at AY with no AZ. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X51 and unreachable targets. These base scenarios would prove the
fifty-first nominal choices, the chosen-slot updates at A..AY, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the dead non-chosen at AP.

### Scenario 4 — fifty-first-choice dead non-chosen at AP (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U,
  U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z,
  Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD
  chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH
  chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL
  chooses AM, AM chooses AN, AN chooses AO, AO chooses AP; **AP
  chooses AQ (live), not X42**; AQ chooses AR, AR chooses AS, AS
  chooses AT, AT chooses AU, AU chooses AV, AV chooses AW, AW
  chooses AX, AX chooses AY, AY chooses AZ, and AZ answers. X1–X41
  and X43–X51 are non-chosen live answerers/leaves as applicable;
  X42 is a dead address, not an engine, and is not chosen; X43–X51
  are non-chosen live answerers/leaves as applicable.
- The expected choices are ... AO chooses AP, and AP chooses AQ.
  AP's computed choice must be AQ, not X42.
- AP's connect to AQ succeeds, so AP relays the chosen request to AQ.
  X42 is never contacted. AQ observes AP `Forwarded` (1.0, not
  `Failed`); AR observes AQ `Forwarded`; AS observes AR `Forwarded`;
  AT observes AS `Forwarded`; AU observes AT `Forwarded`; AV
  observes AU `Forwarded`; AW observes AV `Forwarded`; AX observes
  AW `Forwarded`; AY observes AX `Forwarded`; AZ observes AY
  `Forwarded`; upstream observe `Forwarded` (1.0). There is no
  `Failed` at any hop. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ
  with the leaf answer; X42 is absent. AP's chosen/other ratio is
  ~`exp(0.1)`; AQ/AR/AS/AT/AU/AV/AW/AX/AY/AO/AN/.../A's chosen/other ratios are ~1.0;
  the X42 slot at AP is not multiplied (X42 is not contacted), though
  normalization may rescale it.
- The key contrast with 0476: 0476 had the chosen `Failed` at AO (the
  forty-first choice) in a fiftieth-choice nominal chain, so the
  chain stopped at AO with no answer. Here the non-chosen X42 is
  dead at AP (the forty-second choice) in a fifty-first-choice
  nominal chain, so the chosen AQ path is live, AZ answers, and the
  response is A..AZ with no `Failed` and no X42 contribution. The
  dead non-chosen leaves the live chosen path and the answer intact.
  This would prove the dead non-chosen classification at AP (the
  forty-second choice), the live chosen path unaffected, no `Failed`
  observation, the full A..AZ contribution sequence with the leaf
  answer, X42 absent, AP's chosen/other ~`exp(0.1)`, and the upstream
  ~1.0. It would not prove a middle `Failed` at AP (0476's chosen
  Failure is at AO, the forty-first choice), the convergence/recovery
  horizon (0407), pad persistence, the client policy
  (0417/0419/0422/0424/0426), or a dead **chosen** node at AP (a
  42nd-position chosen Failure would be a different case).

## Assertions

- Keep the A..AY `Arc<Mutex<Engine>>` clones outside `serve_on`, plus
  the AZ engine. X42 is a dead address, not an engine; there is no
  X42 clone. Snapshot the A..AY pre-forward pads; after `send`
  returns, read A..AY; then abort. Do not abort before the reads.
  AP..AY are live forwarders; AZ is the live leaf. X42 is never
  contacted. If the test keeps any X42-related artifact, it should be
  a dead address only; do not start an engine at X42.
- The first two slots at A..AY are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..AY (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The
  chosen-path ratios are ~`exp(0.1)` at AP and ~1.0 upstream; the
  X42 slot at AP is not multiplied, but normalization may rescale
  it; the floor (0.01) should not bind; floor/recovery belongs to
  0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ, the answer is the leaf answer, and X42 is absent. If the sequence includes X42, the pad/fixed source chose the dead non-chosen or the test did not isolate the intended non-chosen; the case is invalid. If AP's chosen/other ratio is not ~`exp(0.1)`, AP chose X42 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, an upstream observed `Failed` or `Answered` unexpectedly, which would mean the dead non-chosen was chosen or the path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response is A..AZ (52 hops), so a
  client timeout should comfortably exceed 52 hops; the current
  `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request
  deadline. The source has no overall request deadline in the inspected
  path.
- The test would prove AP's chosen AQ is live and chosen over dead
  X42, X42 is not contacted, no `Failed` occurs at any hop, the
  response is A..AZ with the leaf answer, X42 is absent, AP's
  chosen/other is ~`exp(0.1)`, and the upstream ~1.0. It would not
  prove a middle `Failed` at AP (0476's chosen Failure is at AO, the
  forty-first choice), the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or
  a dead **chosen** node at AP (a 42nd-position chosen Failure would
  be a different case). It would not replace 0436/0437/0443–0476 or
  0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0476 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463/0465/0467/0469/0471/0473/0475 dead non-chosen cases (Proposed), and
  the absence of a dead non-chosen at AP in a fifty-first-choice
  chain. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the fifty-first-choice topology, the
  fixed-source/expected-route control, the fifty-two-engine
  snapshot/read-after-response pattern (plus the dead X42 address with
  no clone), the dead non-chosen at AP, and the assertions. None of
  this is present in the source repository; the source repo is not
  modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..AY seeds reproducible; that the X42
  slot is not multiplied (normalization may rescale it); that the
  expected choices can be computed from the pre-forward pads and
  contribution chain values; that AQ..AZ and AO..AP choose the chosen
  path and AP chooses AQ (live) over X42 (dead); that AP..A observe
  `Forwarded` (1.0) and no `Failed` occurs; that the response is A..AZ
  with the leaf answer and X42 absent; and that the scenario is
  deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a dead non-chosen at AP only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0476

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0477 documents the
fifty-first-choice chain with a dead non-chosen at AP and a live
chosen AQ, extending 0476 from a middle `Failed` at AO (the
forty-first choice) in a fiftieth-choice chain to a dead
non-chosen at AP (the forty-second choice) in a fifty-first-choice
chain, the non-chosen branch named by 0476's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476. The source repository is not modified; no
test/engine/server/client/database was run.

## Next investigation

Named next file/symbol: a fifty-second-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The fifty-first-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
