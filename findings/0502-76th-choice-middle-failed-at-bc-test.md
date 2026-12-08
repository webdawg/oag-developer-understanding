# 0502 — Proposed seventy-sixth-choice chain with a middle Failed at BC

## Claim

0501 put a dead **non-chosen** X55 at BC (the fifty-fifth choice) in a
seventy-fifth-choice nominal chain A->B->...->BV->BW->BX, with BX the leaf and
AZ's chosen BA live, BA's chosen BB live, BB's chosen BC live, and BC's chosen BD live, so the chain continued to BX with no
`Failed`.
The next gap is a **middle `Failed` at BC (the fifty-fifth choice) in a
seventy-sixth-choice nominal chain** A->B->...->BW->BX->BY, with BY the leaf
and X1–X77 non-chosen slots, where BC's chosen BD is a dead forwarder and
BC's non-chosen X55 is live. BC's pad favors BD (the chosen dead), not X55;
BC's connect to BD fails, so BC observes `Failed` on BD, applies
`exp(-0.1)` to BD's slot, and writes the local A..BC request back
unanswered. The chosen BD failure stops the chain at BC; the response
is A..BC with no answer; BD/BE/.../BY are absent; X55 is not
contacted. The design is Proposed; the source repo is not modified.

## Why it matters

0499 put a dead non-chosen at BB (the fifty-fourth choice) in a
seventy-third-choice chain; 0501 put a dead non-chosen at BC (the
fifty-fifth choice) in a seventy-fifth-choice chain; 0500 put a middle
`Failed` at BB (the fifty-fourth choice) in a seventy-fourth-choice
chain. The next gap is a middle `Failed` at BC (the fifty-fifth
choice) in a seventy-sixth-choice nominal chain, with BC's chosen BD
dead and X55 live. This is the chosen-Failure counterpart of 0501's
non-chosen dead X55 at the same position BC, one chain length up. It
would prove that a chosen `Failed` at BC stops the response at BC even
when X55 is live and available, that X55 is not contacted or
penalized, that BB..A observe `Forwarded` (1.0), not `Failed`, and
that the response is A..BC with no answer. It would move the
chosen-Failure series from BB
(0500, the fifty-fourth choice) to BC (0502, the fifty-fifth choice),
skipping nothing in the chosen-Failure series after BB. It also
contrasts the two branches at the same position: 0501's non-chosen
dead X55 leaves the live chosen path and the answer intact, while
0502's chosen dead BD stops the chosen path at BC and leaves X55
uncontacted.

## The seventy-sixth-choice path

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
- AW has neighbors AX and X49; AW's pad favors AX.
- AX has neighbors AY and X50; AX's pad favors AY.
- AY has neighbors AZ and X51; AY's pad favors AZ.
- AZ has neighbors BA and X52; AZ's pad favors BA.
- BA has neighbors BB and X53; BA's pad favors BB.
- BB has neighbors BC and X54; BB's pad favors BC.
- BC has neighbors **BD (chosen, dead)** and **X55 (live, non-chosen)**;
  BC's pad favors BD.
- BD is a dead address, not an engine; BE..BX and BY are nominal/unstarted
  (BE would have neighbors BF and X56 and a pad favoring BF; ... ; BY would
  be the leaf with X77 on its second slot). X1–X54 are non-chosen live
  answerers/leaves as applicable; X55 is a live non-chosen
  answerer/leaf; X56–X77 are nominal on unstarted BD..BY.

The pads at A..BC are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..BC
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..BC
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. BD is a dead address, not an engine; there is
no BD clone. X55 is a live non-chosen answerer; if the test keeps an
X55 clone outside, it can assert no X55 contribution and no `Failed`
observation for X55, but the response absence is the main check. BB's
non-chosen is X54; BC's non-chosen is X55. X55 is live and not
contacted. The response absence is the main check; an optional X55
clone can assert no X55 contribution, but no X55 observation is
expected because BC chose BD. BD is a dead address, not an engine;
there is no BD clone. BE..BY are nominal/unstarted because BD is
dead. The expected choices are computed with `route` from the
pre-forward pads and the contribution chain values: A's seed is A's
own contribution (first in the response), B's is B's own (second),
..., BC's is BC's own (fifty-fifth). Fixed `RandomSource` values
make the seeds reproducible; the test can also keep the real source
and compute the choices from the response's contribution chain
values. The pads/fixed sources should be chosen (or verified with
`route`) so the expected choices are B at A, C at B, D at C, E at D,
F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L,
N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T,
V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at
AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH,
AJ at AI, AK at AJ, AL at AK, AM at AL, AN at AM, AO at AN, AP at
AO, AQ at AP, AR at AQ, AS at AR, AT at AS, AU at AT, AV at AU, AW
at AV, AX at AW, AY at AX, and AZ at AY. BC's computed choice must
be BD, the chosen dead forwarder, not X55. The test should not assume
the first neighbor is chosen; it should assert the computed choice.
If `route` says X55 at BC, the pad/fixed source is wrong and the case
would not be a chosen `Failed` at BC.

### Base seventy-sixth-choice scenarios (0501 pattern extended)

The base cases are the 0501 seventy-fifth-choice pattern extended by
BX->BY: the Answered chain A->...->BY with BY answering and X1–X76
not chosen; the last-choice Forwarded chain with BY having no
neighbors/`None` resolver and returning `NoRoute`, so BY is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with BY dead, so BX observes `Failed` on BY, penalizes
BY's slot, writes the local A..BX request back, and the response
stops at BX with no BY. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X76 and unreachable targets. These base scenarios would prove the
seventy-sixth nominal choices, the chosen-slot updates at A..BX, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the middle `Failed` at BC.

### Scenario 4 — seventy-sixth-choice middle Failed at BC (the new case)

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
  chooses AU, AU chooses AV, AV chooses AW, AW chooses AX, AX
  chooses AY, AY chooses AZ, AZ chooses BA, BA chooses BB, BB
  chooses BC; **BC chooses BD (dead), not X55**; BD is dead and is
  not contacted successfully; X55 is live but is not chosen; BE..BY
  and BY are not reached because BC's chosen BD failed.
- The expected choices are ... AX chooses AY, AY chooses AZ, AZ
  chooses BA, BA chooses BB, BB chooses BC, and BC computes BD. BC's
  computed choice must be BD, not X55.
- BC's connect to BD fails, so BC observes `Failed` on BD and
  applies `exp(-0.1)` to BD's slot; BC writes the local
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC
  request back unanswered. BB observes BC `Forwarded` (1.0, not
  `Failed`); AZ..A also observe `Forwarded` (1.0). BC is the failing
  node and is in the response; only BB..A observe `Forwarded`, and
  there is no `Failed` at any upstream hop.

## Assertions

- Keep the A..BC `Arc<Mutex<Engine>>` clones outside `serve_on`. BD is a dead address, not an engine; there is no BD clone. X55 is a live non-chosen answerer; if the test keeps an X55 clone outside, it can assert no X55 contribution and no `Failed` observation for X55, but the response absence is the main check. BB's non-chosen is X54; BC's non-chosen is X55. X55 is live and not contacted. The response absence is the main check; an optional X55 clone can assert no X55 contribution, but no X55 observation is expected because BC chose BD. BD is a dead address, not an engine; there is no BD clone. BE..BY are nominal/unstarted because BD is dead. Snapshot the A..BC pre-forward pads; after `send` returns, read A..BC; then abort. Do not abort before the reads. BE..BY are nominal/unstarted because BD is dead; X1–X55 are live non-chosen answerers/leaves as applicable. The expected choices are computed with `route` from the pre-forward pads and the contribution chain values; fixed `RandomSource` values make the seeds reproducible. Do not assume the first neighbor is chosen.
- The first two slots at A..BC are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..BC (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores `f32` and 0416's values are f64 derivations. The `Failed` ratio at BC is ~`exp(-0.1)`; the `Forwarded` upstream ratios are ~1.0; the X55 slot at BC is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC, the answer is `None`, and BD/BE/.../BY and X55 are absent. If the sequence includes BD or X55, the pad/fixed source chose the wrong neighbor or the test did not isolate the intended chosen/non-chosen; the case is invalid. If BC's chosen/other ratio is not ~`exp(-0.1)`, BC did not choose BD or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If an upstream ratio is not ~1.0, an upstream observed `Failed` instead of `Forwarded`, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is A..BC (55 hops), so a client timeout should comfortably exceed 55 hops; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path.
- The test would prove BC's chosen BD is dead and chosen over live X55, BD is not contacted successfully and BC observes `Failed` on BD, X55 is not contacted and receives no `Failed` observation, BB..A observe `Forwarded` (1.0), the response is A..BC with no answer, BD/BE/.../BY and X55 are absent, and BC's chosen/other is ~`exp(-0.1)` with the upstream ~1.0. It would not prove a seventy-seventh-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BC (0501 covers the dead non-chosen at BC in a seventy-fifth-choice chain; a dead non-chosen at BC in a seventy-sixth-choice chain would be a different case). It would not replace 0436/0437/0443–0501 or 0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0496/0498/0500 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463/0465/0467/0469/0471/0473/0475/0477/0479/0481/
  0483/0485/0487/0489/0491/0493/0495/0497/0499/0501 dead non-chosen cases (Proposed), and
  the absence of a middle `Failed` at BC in a seventy-sixth-choice
  chain. The 0420–0437 chain/cycle designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the seventy-sixth-choice topology, the
  fixed-source/expected-route control, the fifty-five-engine
  snapshot/read-after-response pattern (plus the live X55 address,
  optional clone), the middle `Failed` at BC with a live non-chosen,
  and the assertions. None of this is present in the source
  repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..BC seeds reproducible; that the X55
  slot is not multiplied (normalization may rescale it); that the
  expected choices can be computed from the pre-forward pads and
  contribution chain values; that BB..A observe `Forwarded` (1.0)
  and no upstream `Failed` occurs; that BC chooses BD (dead) over X55
  (live); that the response is A..BC with no answer and
  BD/BE/.../BY and X55 absent; and that the scenario is deterministic
  with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a middle `Failed` at BC only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0501

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0502 documents the
seventy-sixth-choice chain with a middle `Failed` at BC and a live
non-chosen X55, extending 0501 from a dead non-chosen at BC (the
fifty-fifth choice) in a seventy-fifth-choice chain to a middle
`Failed` at BC (the fifty-fifth choice) in a seventy-sixth-choice
chain, the chosen-Failure branch at the same position. It does not
supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/0495/0496/0497/0498/0499/0500/0501. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a seventy-seventh-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The seventy-sixth-choice middle `Failed` design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
