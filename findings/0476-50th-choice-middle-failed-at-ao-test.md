# 0476 — Proposed fiftieth-choice chain with a middle Failed at AO

## Claim

0475 put a **dead non-chosen at AO (the forty-first choice)** in a
forty-ninth-choice nominal chain A->B->...->AW->AX, with AX the leaf
and AX answering. The next gap is a **middle-choice `Failed` at AO
(the forty-first choice) in a fiftieth-choice nominal chain**
A->B->...->AX->AY, with AY the leaf and X1–X50 non-chosen answerers,
where AO's chosen AP is a dead forwarder and AO's non-chosen X41 is a
live answerer. AO's pad favors AP (the chosen dead), not X41; AO's
connect to AP fails, so AO observes `Failed` on AP, penalizes AP's
slot, and writes the local A..AO request back. AN observes AO
`Forwarded` (1.0, not `Failed`), and the upstream nodes observe
`Forwarded`. The response is A..AO with no answer; AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY
are not in the contributions; X41 is not contacted. The design is
Proposed; the source repo is not modified.

## Why it matters

0436/0437/0443–0475 documented middle-choice `Failed` classifications
at M/N/O/Q/S/T/U/V/W/X/Y/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO and the last-choice
Failed at the final choice in chains from fourteen to forty-nine
choices, and 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475 documented dead
**non-chosen** cases at O/W/X/Z/AI/AJ/AK/AL/AM/AN/AO, where the chain continues through
the live chosen path. 0475 put a dead non-chosen at AO (the
forty-first choice) in a forty-ninth-choice chain and the chain
continued to AX. The next gap is a middle `Failed` at the same choice
AO, in a fiftieth-choice chain, with the chosen AP dead and the
non-chosen X41 live. A fiftieth-choice chain with a middle `Failed`
at AO would prove that a chosen dead at AO stops the chain at AO,
one position beyond the non-chosen case, with the chosen dead AP
absent, the live non-chosen X41 never contacted and not penalized,
and the upstream nodes seeing only `Forwarded`. It would show the
chosen/non-chosen distinction at the same choice position in longer
chains, not just at the earlier positions.

It also distinguishes the case from 0475's dead non-chosen at AO (the
chain completes to an answer) and from 0474's chosen `Failed` at AN
in a forty-eighth-choice chain (an earlier position). Here the chosen
AP is dead and stops the chain at AO, while X41 is live and
non-chosen; the chain stops because of the chosen failure, not
because of the non-chosen neighbor.

## The fiftieth-choice path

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
- AO has neighbors **AP (chosen, dead)** and **X41 (live, non-chosen)**;
  AO's pad favors AP.
- AP would have neighbors AQ and X42; AP is a dead forwarder, and
  AQ/AR/AS/AT/AU/AV/AW/AX/AY are not started.
- AQ would have neighbors AR and X43; AQ is nominal on AP, which is
  not started.
- AR would have neighbors AS and X44; AR is nominal on AQ, which is
  not started.
- AS would have neighbors AT and X45; AS is nominal on AR, which is
  not started.
- AT would have neighbors AU and X46; AT is nominal on AS, which is
  not started.
- AU would have neighbors AV and X47; AU is nominal on AT, which is
  not started.
- AV would have neighbors AW and X48; AV is nominal on AU, which is
  not started.
- AW would have neighbors AX and X49; AW is nominal on AV, which is
  not started.
- AX would have neighbors AY and X50; AX is nominal on AW, which is
  not started.
- AY is the leaf. These are nominal only because AP is dead.
- X1–X40 and X42–X50 are non-chosen live answerers/leaves as
  applicable; X41 is AO's live non-chosen, not contacted; AP is a
  dead address, not an engine; X42–X50 are nominal on AP, which is
  not started.

The pads at A..AO are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..AO
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..AO
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. AP is a dead address, not an engine. X41 is a
live non-chosen answerer; if the test wants to assert non-contact, it
can keep an X41 clone outside and assert no contribution, but the
response absence is the main check. AQ/AR/AS/AT/AU/AV/AW/AX/AY are not
started because AP is dead.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is A's own
contribution (first in the response), B's is B's own (second), ...,
AN's is AN's own (thirty-ninth), and AO's is AO's own
(forty-first). Fixed `RandomSource` values make the seeds
reproducible; the test can also keep the real source and compute the
choices from the response's contribution chain values. The
pads/fixed sources should be chosen (or verified with `route`) so the
expected choices are B at A, C at B, D at C, E at D, F at E, G at F,
H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N,
P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V,
X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC,
AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AJ at
AI, AK at AJ, AL at AK, AM at AL, AN at AM, and AO at AN. AO's
computed choice must be AP, the chosen dead forwarder, not X41. The
test should not assume the first neighbor is chosen; it should assert
the computed choice. If `route` says X41 at AO, the pad/fixed source
is wrong and the case would not be a middle `Failed` on the chosen AP.

### Base fiftieth-choice scenarios (0475 pattern extended)

The base cases are the 0475 forty-ninth-choice pattern extended by
AX->AY: the Answered chain A->...->AY with AY answering and X1–X50
not chosen; the last-choice Forwarded chain with AY having no
neighbors/`None` resolver and returning `NoRoute`, so AY is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with AY dead, so AX observes `Failed` on AY, penalizes
AY's slot, writes the local A..AX request back, and the response
stops at AX with no AY. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X50 and unreachable targets. These base scenarios would prove the
fiftieth nominal choices, the chosen-slot updates at A..AX, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the middle `Failed` at AO.

### Scenario 4 — fiftieth-choice middle Failed at AO (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U,
  U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z,
  Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD
  chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH
  chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL
  chooses AM, AM chooses AN, AN chooses AO; **AO chooses AP (dead),
  not X41**; AP's intended AQ is not started; AQ/AR/AS/AT/AU/AV/AW/AX/AY
  are not reached. X1–X40 and X42–X50 are non-chosen live
  answerers/leaves as applicable; X41 is a live answerer but is not
  chosen and is not contacted. AP is a dead address, not an engine;
  X42–X50 are nominal on AP, which is not started.
- The expected choices are ... AN chooses AO, and AO chooses AP. AO's
  computed choice must be AP, not X41.
- AO's connect to AP fails, so AO observes `Failed` on AP and applies
  `exp(-0.1)` to AP's slot; AO writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO
  request back unanswered. AN observes AO `Forwarded` (1.0, not
  `Failed`); AM observes AN `Forwarded`; AL observes AM `Forwarded`;
  AK observes AL `Forwarded`; AJ observes AK `Forwarded`; AI
  observes AJ `Forwarded`; AH observes AI `Forwarded`; AG observes
  AH `Forwarded`; AF observes AG `Forwarded`; AE observes AF
  `Forwarded`; AD observes AE `Forwarded`; AC observes AD `Forwarded`;
  AB observes AC `Forwarded`; AA observes AB `Forwarded`; Z observes
  AA `Forwarded`; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A
  observe `Forwarded` (1.0). (The chosen path's AN is a live forwarder
  to AO; it observes `Forwarded`, not `Failed`.)
- The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO with `answer: None`;
  AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY are not in the contributions because AO's connect to AP failed.
  X41 is not contacted. AO's chosen/other ratio is ~`exp(-0.1)`;
  AN/AM/AL/AK/AJ/AI/AH/AG/AF/AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0.
- The key contrast with 0475: 0475 had the dead non-chosen X41 at AO
  (the forty-first choice) in a forty-ninth-choice nominal chain,
  so the chosen AP path was live, AX answered, and the response was
  A..AX. Here the chosen AP is dead at AO (the forty-first choice)
  in a fiftieth-choice nominal chain, so the chain stops at AO with
  no answer; the live non-chosen X41 is not contacted and not
  penalized. The response stops at AO, before AP. This would prove the
  `Failed` classification at the same choice AO in a longer chain, the
  chosen-slot penalty at AO, the upstream `Forwarded` no-ops, the
  contribution sequence stopping at AO, and the non-chosen live X41
  non-contact/non-multiplication. It would not prove a
  fifty-first-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy
  (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond the
  tested hops.

## Assertions

- Keep the A..AO `Arc<Mutex<Engine>>` clones outside `serve_on`. AP is a
  dead address, not an engine; there is no AP clone. Snapshot the A..AO
  pre-forward pads; after `send` returns, read A..AO; then abort. Do not
  abort before the reads. X41 is a live non-chosen answerer; if the
  test keeps an X41 clone outside, it can assert no X41 contribution
  and no `Failed` observation for X41, but the response absence is the
  main check. AQ/AR/AS/AT/AU/AV/AW/AX/AY are not started because AP is dead.
- The first two slots at A..AO are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..AO (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Failed` ratio
  at AO is `exp(-0.1)`; the `Forwarded` upstream ratios are ~1.0; the
  floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO, the answer is `None`, and
  AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY and X41 are absent. If the sequence includes AP or X41, the
  pad/fixed source did not choose the intended dead AP or the test did
  not isolate the intended non-chosen; the case is invalid. If AO's
  chosen/other ratio is not ~`exp(-0.1)`, the dead AP was not the chosen
  neighbor or the pad logic differs from the inspected source; stop and
  re-check the source, not the test's arithmetic. The upstream ~1.0
  ratios should hold; if an upstream ratio is not ~1.0, the upstream
  observed `Failed` instead of `Forwarded`, which would mean the
  failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response stops at AO (41 hops), so a
  client timeout should comfortably exceed 41 hops; the current
  `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request
  deadline. The source has no overall request deadline in the inspected
  path.
- The test would prove AO chooses dead AP over live X41, AP is not
  contacted successfully and receives a `Failed` observation, X41 is
  not contacted and receives no `Failed` observation, AN..A observe
  `Forwarded` (1.0), the response is A..AO with no answer, AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY and
  X41 are absent, and AO's chosen/other ratio is ~`exp(-0.1)` with the
  upstream ~1.0. It would not prove a fifty-first-choice or longer
  chain, convergence/recovery (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or a dead **non-chosen** at AO
  (0475 covers the dead non-chosen at AO in a forty-ninth-choice
  chain; a dead non-chosen at AO in a fiftieth-choice chain would
  be a different case). It would not replace 0436/0437/0443–0475 or
  0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0475 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463/0465/0467/0469/0471/0473/0475 dead non-chosen cases (Proposed), and
  the absence of a fiftieth-choice middle `Failed` at AO with a live
  non-chosen. The 0420–0437 chain/cycle designs are Proposed, not
  current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the fiftieth-choice topology, the
  fixed-source/expected-route control, the forty-one-engine
  snapshot/read-after-response pattern (plus an optional X41 clone to
  assert non-contact), the middle `Failed` at AO, and the assertions.
  None of this is present in the source repository; the source repo
  is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..AO seeds reproducible; that the
  non-chosen X41 slot is not multiplied (normalization may rescale it);
  that the expected choices can be computed from the pre-forward pads
  and contribution chain values; that AN..AO choose the chosen path and
  AO chooses AP (dead) over X41; that AO observes `Failed` on AP and
  AN..A observe `Forwarded`; that the response is A..AO with no answer
  and AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY and X41 absent; and that the scenario is
  deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a middle `Failed` at AO only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0475

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0476 documents the
fiftieth-choice chain with a middle `Failed` at AO and a live
non-chosen X41, extending 0475 from a dead non-chosen at AO (the
forty-first choice) in a forty-ninth-choice chain to a middle
`Failed` at AO (the forty-first choice) in a fiftieth-choice chain,
the chosen-Failure branch named by 0475's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475. The source repository is not modified; no
test/engine/server/client/database was run.

## Next investigation

Named next file/symbol: a fifty-first-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The fiftieth-choice middle `Failed` design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
