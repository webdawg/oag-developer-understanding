# 0464 — Proposed thirty-eighth-choice chain with a middle Failed at AI

## Claim

0463 put a **dead non-chosen at AI (the thirty-fifth choice)** in a
thirty-seventh-choice nominal chain A->B->...->AJ->AK->AL, with AL
the leaf and AL answering. The next gap is a **middle-choice
`Failed` at AI (the thirty-fifth choice) in a thirty-eighth-choice
nominal chain** A->B->...->AK->AL->AN, with AN the leaf and X1–X38
non-chosen answerers, where AI's chosen AJ is a dead forwarder and
AI's non-chosen X35 is a live answerer. AI's pad favors AJ (the
chosen dead), not X35; AI's connect to AJ fails, so AI observes
`Failed` on AJ, penalizes AJ's slot, and writes the local A..AI
request back. AH observes AI `Forwarded` (1.0, not `Failed`), and
the upstream nodes observe `Forwarded`. The response is A..AI with
no answer; AJ/AK/AL/AN are not in the contributions; X35 is not
contacted. The design is Proposed; the source repo is not modified.

## Why it matters

0436/0437/0443–0462 documented middle-choice `Failed` classifications
at M/N/O/Q/S/T/U/V/W/X/Y/AA/AB/AC/AD/AE/AF/AG/AH and the last-choice
Failed at the final choice in chains from fourteen to thirty-six
choices, and 0439–0442/0451/0452/0454/0463 documented dead
**non-chosen** cases at O/W/X/Z/AI, where the chain continues through
the live chosen path. 0463 put the dead non-chosen at AI in a
thirty-seventh-choice chain and the chain continued to AL. The next
gap is a middle `Failed` at the same choice AI, in a thirty-eighth-
choice chain, with the chosen AJ dead and the non-chosen X35 live. A
thirty-eighth-choice chain with a middle `Failed` at AI would prove
that a chosen dead at AI stops the chain at AI, even one hop beyond
the non-chosen case, with the chosen dead AJ absent, the live
non-chosen X35 never contacted and not penalized, and the upstream
nodes seeing only `Forwarded`. It would show the chosen/non-chosen
distinction at the same choice position in longer chains, not just at
the earlier positions.

It also distinguishes the case from 0463's dead non-chosen at AI
(the chain completes to an answer) and from 0462's chosen `Failed` at
AH in a thirty-sixth-choice chain (an earlier position). Here the
chosen AJ is dead and stops the chain at AI, while X35 is live and
non-chosen; the chain stops because of the chosen failure, not
because of the non-chosen neighbor.

## The thirty-eighth-choice path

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
- AI has neighbors **AJ (chosen, dead)** and **X35 (live, non-chosen)**;
  AI's pad favors AJ.
- AJ would have neighbors AK and X36; AJ is a dead forwarder, and
  AK/AL/AN are not started.
- AK would have neighbors AL and X37; AK is nominal on AJ, which is
  not started.
- AL would have neighbors AN and X38; AL is nominal on AK, which is
  not started.
- AN is the leaf. These are nominal only because AJ is dead.
- X1–X34 and X36–X38 are non-chosen live answerers/leaves as
  applicable; X35 is AH/AI's live non-chosen, not contacted; AJ is a
  dead address, not an engine; X36–X38 are nominal on AJ, which is
  not started.

The pads at A..AI are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..AI
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..AI
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. AJ is a dead address, not an engine. X35 is a
live non-chosen answerer; if the test wants to assert non-contact, it
can keep an X35 clone outside and assert no contribution, but the
response absence is the main check. AK/AL/AN are not started because
AJ is dead.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is A's own
contribution (first in the response), B's is B's own (second), ...,
AH's is AH's own (thirty-third), and AI's is AI's own
(thirty-fifth). Fixed `RandomSource` values make the seeds
reproducible; the test can also keep the real source and compute the
choices from the response's contribution chain values. The
pads/fixed sources should be chosen (or verified with `route`) so the
expected choices are B at A, C at B, D at C, E at D, F at E, G at F,
H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N,
P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V,
X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC,
AE at AD, AF at AE, AG at AF, AH at AG, and AI at AH. AI's computed
choice must be AJ, the chosen dead forwarder, not X35. The test should
not assume the first neighbor is chosen; it should assert the
computed choice. If `route` says X35 at AI, the pad/fixed source is
wrong and the case would not be a middle `Failed` on the chosen AJ.

### Base thirty-eighth-choice scenarios (0463 pattern extended)

The base cases are the 0463 thirty-seventh-choice pattern extended by
AL->AN: the Answered chain A->...->AN with AN answering and X1–X38
not chosen; the last-choice Forwarded chain with AN having no
neighbors/`None` resolver and returning `NoRoute`, so AN is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with AN dead, so AL observes `Failed` on AN, penalizes
AN's slot, writes the local A..AL request back, and the response
stops at AL with no AN. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X38 and unreachable targets. These base scenarios would prove the
thirty-eighth nominal choices, the chosen-slot updates at A..AL, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the middle `Failed` at AI.

### Scenario 4 — thirty-eighth-choice middle Failed at AI (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U,
  U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z,
  Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD
  chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH
  chooses AI; **AI chooses AJ (dead), not X35**; AJ's intended AK is
  not started; AK/AL/AN are not reached. X1–X34 and X36–X38 are
  non-chosen live answerers/leaves as applicable; X35 is a live
  answerer but is not chosen and is not contacted. AJ is a dead
  address, not an engine; X36–X38 are nominal on AJ, which is not
  started.
- The expected choices are ... AH chooses AI, and AI chooses AJ. AI's
  computed choice must be AJ, not X35.
- AI's connect to AJ fails, so AI observes `Failed` on AJ and applies
  `exp(-0.1)` to AJ's slot; AI writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI
  request back unanswered. AH observes AI `Forwarded` (1.0, not
  `Failed`); AG observes AH `Forwarded`; AF observes AG `Forwarded`;
  AE observes AF `Forwarded`; AD observes AE `Forwarded`; AC observes
  AD `Forwarded`; AB observes AC `Forwarded`; AA observes AB
  `Forwarded`; Z observes AA `Forwarded`; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A
  observe `Forwarded` (1.0). (The chosen path's AH is a live forwarder
  to AI; it observes `Forwarded`, not `Failed`.)
- The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI with `answer: None`;
  AJ/AK/AL/AN are not in the contributions because AI's connect to AJ failed.
  X35 is not contacted. AI's chosen/other ratio is ~`exp(-0.1)`;
  AH/AG/AF/AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0.
- The key contrast with 0463: 0463 had the dead non-chosen X35 at AI
  (the thirty-fifth choice) in a thirty-seventh-choice nominal chain,
  so the chosen AJ path was live, AL answered, and the response was
  A..AL. Here the chosen AJ is dead at AI (the thirty-fifth choice)
  in a thirty-eighth-choice nominal chain, so the chain stops at AI
  with no answer; the live non-chosen X35 is not contacted and not
  penalized. The response stops at AI, before AJ. This would prove the
  `Failed` classification at the same choice AI in a longer chain, the
  chosen-slot penalty at AI, the upstream `Forwarded` no-ops, the
  contribution sequence stopping at AI, and the non-chosen live X35
  non-contact/non-multiplication. It would not prove a
  thirty-nine-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy
  (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond the
  tested hops.

## Assertions

- Keep the A..AI `Arc<Mutex<Engine>>` clones outside `serve_on`. AJ is a
  dead address, not an engine; there is no AJ clone. Snapshot the A..AI
  pre-forward pads; after `send` returns, read A..AI; then abort. Do not
  abort before the reads. X35 is a live non-chosen answerer; if the
  test keeps an X35 clone outside, it can assert no X35 contribution
  and no `Failed` observation for X35, but the response absence is the
  main check. AK/AL/AN are not started because AJ is dead.
- The first two slots at A..AI are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..AI (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Failed` ratio
  at AI is `exp(-0.1)`; the `Forwarded` upstream ratios are ~1.0; the
  floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI, the answer is `None`, and
  AJ/AK/AL/AN and X35 are absent. If the sequence includes AJ or X35, the
  pad/fixed source did not choose the intended dead AJ or the test did
  not isolate the intended non-chosen; the case is invalid. If AI's
  chosen/other ratio is not ~`exp(-0.1)`, the dead AJ was not the chosen
  neighbor or the pad logic differs from the inspected source; stop and
  re-check the source, not the test's arithmetic. The upstream ~1.0
  ratios should hold; if an upstream ratio is not ~1.0, the upstream
  observed `Failed` instead of `Forwarded`, which would mean the
  failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response stops at AI (35 hops), so a
  client timeout should comfortably exceed 35 hops; the current
  `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request
  deadline. The source has no overall request deadline in the inspected
  path.
- The test would prove AI chooses dead AJ over live X35, AJ is not
  contacted successfully and receives a `Failed` observation, X35 is
  not contacted and receives no `Failed` observation, AH..A observe
  `Forwarded` (1.0), the response is A..AI with no answer, AJ/AK/AL/AN and
  X35 are absent, and AI's chosen/other ratio is ~`exp(-0.1)` with the
  upstream ~1.0. It would not prove a thirty-nine-choice or longer
  chain, convergence/recovery (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or a dead **non-chosen** at AI
  (0463 covers the dead non-chosen at AI in a thirty-seventh-choice
  chain; a dead non-chosen at AI in a thirty-eighth-choice chain
  would be a different case). It would not replace 0436/0437/0443–0463 or
  0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0463 middle-`Failed`
  pattern (Proposed, not current source tests), the 0439–0442/0451/
  0452/0454/0463 dead non-chosen cases (Proposed), and the absence of a
  thirty-eighth-choice middle `Failed` at AI with a live non-chosen.
  The 0420–0437 chain/cycle designs are Proposed, not current source
  tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the thirty-eighth-choice topology, the
  fixed-source/expected-route control, the thirty-five-engine
  snapshot/read-after-response pattern (plus an optional X35 clone to
  assert non-contact), the middle `Failed` at AI, and the assertions.
  None of this is present in the source repository; the source repo
  is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..AI seeds reproducible; that the
  non-chosen X35 slot is not multiplied (normalization may rescale it);
  that the expected choices can be computed from the pre-forward pads
  and contribution chain values; that AH..AI choose the chosen path and
  AI chooses AJ (dead) over X35; that AI observes `Failed` on AJ and
  AH..A observe `Forwarded`; that the response is A..AI with no answer
  and AJ/AK/AL/AN and X35 absent; and that the scenario is deterministic
  with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a middle `Failed` at AI only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0463

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0464 documents the
thirty-eighth-choice chain with a middle `Failed` at AI and a live
non-chosen X35, extending 0463 from a dead non-chosen at AI (the
thirty-fifth choice) in a thirty-seventh-choice chain to a middle
`Failed` at AI (the thirty-fifth choice) in a thirty-eighth-choice
chain, the chosen-Failure branch named by 0463's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463. The
source repository is not modified; no test/engine/server/client/database
was run.

## Next investigation

Named next file/symbol: a thirty-nine-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The thirty-eighth-choice middle `Failed` design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
