# Progress

## State (2026-12-07)

All six source repositories are at their latest fetched heads, and
`specs/revisions.md` records `latest == explained` for each:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Findings `0001`–`0510` exist. The latest findings close the
client-policy branch: 0426 documents a proposed standalone test-only
harness for the 0424 `decide`/`Action` design (pure policy tests, stub
typed transport, action loop, old `send_with` compatibility, and base
`peer_fetch` write contrast) and a scoped search finding no existing
client policy, retry/fallback loop, or `decide`/`Action` type in the
base transfer/CLI or imagination engine/examples; the only matches were
the `relay_fetch` "caller decides" comment, an unrelated semantic-search
runtime-fallback comment, and pad/device fallback comments. The harness
is Proposed; no source change and no test run. 0427 then documents the
five-choice/middle-choice multi-hop/multi-choice pad/route test: the
0425 four-choice pattern extended by E->F, with the new middle-choice
Failed case at D (E a dead forwarder) and the companion middle-choice
Forwarded case (E a live leaf refusing); the expected choices are
computed with `route` from pre-forward pads and the contribution chain
values, and the test keeps the relevant Arc clones outside and reads
the pads after `send` returns. Proposed, not present; no source change
and no test run. 0428 then documents the six-choice/middle-choice
multi-hop/multi-choice pad/route test: the 0427 five-choice pattern
extended by F->G, with a middle-choice Failed at C (D a dead
forwarder; the response stops at C, no D/E/F/G) and a middle-choice
Forwarded at E (F a live leaf refusing; the response is
A/B/C/D/E/F with F present and G absent); the expected choices are
computed with `route` from pre-forward pads and the contribution chain
values, and the test keeps the relevant Arc clones outside and reads
the pads after `send` returns. Proposed, not present; no source change
and no test run. 0429 then documents the seventh-choice/early-middle-choice
and non-chosen forwarder-subtree multi-hop/multi-choice pad/route test:
the 0428 six-choice pattern extended by G->H, with a middle-choice
Failed at B (C a dead forwarder; the response stops at B, no C/D/E/F/G/H)
and a non-chosen forwarder subtree at C (X3 a forwarder to answerer Z;
the chosen path A/B/C/D/E/F/G/H is present and X3/Z absent); the expected
choices are computed with `route` from pre-forward pads and the contribution
chain values, and the test keeps the relevant Arc clones outside and reads
the pads after `send` returns. Proposed, not present; no source change
and no test run. 0430 then documents the eighth-choice/origin-B
non-chosen forwarder-subtree multi-hop/multi-choice pad/route test:
the 0429 seven-choice pattern extended by H->I, with pruning at A
(X1 a forwarder to Z1, answerer) and B (X2 a forwarder to Z2,
answerer); the chosen path A/B/C/D/E/F/G/H/I is present and
X1/Z1/X2/Z2 absent; the expected choices are computed with `route`
from pre-forward pads and the contribution chain values, and the test
keeps the relevant Arc clones outside and reads the pads after `send`
returns. Proposed, not present; no source change and no test run.
0431 then documents the ninth-choice/later-position non-chosen
forwarder-subtree multi-hop/multi-choice pad/route test: the 0430
eight-choice pattern extended by I->J, with pruning at C (X3 a
forwarder to Z3, answerer) and D (X4 a forwarder to Z4, answerer);
the chosen path A/B/C/D/E/F/G/H/I/J is present and X3/Z3/X4/Z4
absent; the expected choices are computed with `route` from
pre-forward pads and the contribution chain values, and the test keeps
the relevant Arc clones outside and reads the pads after `send` returns.
Proposed, not present; no source change and no test run.
0432 then documents the tenth-choice/later-position non-chosen
forwarder-subtree multi-hop/multi-choice pad/route test: the 0431
nine-choice pattern extended by J->K, with pruning at E (X5 a
forwarder to Z5, answerer) and F (X6 a forwarder to Z6, answerer);
the chosen path A/B/C/D/E/F/G/H/I/J/K is present and X5/Z5/X6/Z6
absent; the expected choices are computed with `route` from
pre-forward pads and the contribution chain values, and the test keeps
the relevant Arc clones outside and reads the pads after `send` returns.
Proposed, not present; no source change and no test run.
0433 then documents the eleventh-choice/later-position non-chosen
forwarder-subtree multi-hop/multi-choice pad/route test: the 0432
ten-choice pattern extended by K->L, with pruning at G (X7 a
forwarder to Z7, answerer) and H (X8 a forwarder to Z8, answerer);
the chosen path A/B/C/D/E/F/G/H/I/J/K/L is present and
X7/Z7/X8/Z8 absent; the expected choices are computed with `route`
from pre-forward pads and the contribution chain values, and the test
keeps the relevant Arc clones outside and reads the pads after `send`
returns. Proposed, not present; no source change and no test run.
0434 then documents the twelfth-choice/late middle-choice `Failed` at I and I/J pruning multi-hop/multi-choice pad/route test: the 0433 eleven-choice pattern extended by L->M, with a middle-choice `Failed` at I (J a dead forwarder; the response stops at I, no J/K/L/M) and I/J pruning (I chooses J over X9 a forwarder to Z9; J chooses K over X10 a forwarder to Z10; the chosen path A/B/C/D/E/F/G/H/I/J/K/L/M is present and X9/Z9/X10/Z10 absent); the expected choices are computed with `route` from pre-forward pads and the contribution chain values, and the test keeps the relevant Arc clones outside and reads the pads after `send` returns. Proposed, not present; no source change and no test run.
0435 then documents the thirteenth-choice/late middle-choice `Failed` at K and K/L pruning multi-hop/multi-choice pad/route test: the 0434 twelve-choice pattern extended by M->N, with a middle-choice `Failed` at K (L a dead forwarder; the response stops at K, no L/M/N) and K/L pruning (K chooses L over X11 a forwarder to Z11; L chooses M over X12 a forwarder to Z12; the chosen path A/B/C/D/E/F/G/H/I/J/K/L/M/N is present and X11/Z11/X12/Z12 absent); the expected choices are computed with `route` from pre-forward pads and the contribution chain values, and the test keeps the relevant Arc clones outside and reads the pads after `send` returns. Proposed, not present; no source change and no test run.
0436 then documents the fourteenth-choice/late middle-choice `Failed` at M and M/N pruning multi-hop/multi-choice pad/route test: the 0435 thirteen-choice pattern extended by N->O, with a middle-choice `Failed` at M (N a dead forwarder; the response stops at M, no N/O) and M/N pruning (M chooses N over X13 a forwarder to Z13; N chooses O over X14 a forwarder to Z14; the chosen path A/B/C/D/E/F/G/H/I/J/K/L/M/N/O is present and X13/Z13/X14/Z14 absent); the expected choices are computed with `route` from pre-forward pads and the contribution chain values, and the test keeps the relevant Arc clones outside and reads the pads after `send` returns. Proposed, not present; no source change and no test run.
0437 then documents the fifteenth-choice/late middle-choice `Failed` at N and N/O pruning multi-hop/multi-choice pad/route test: the 0436 fourteenth-choice pattern extended by O->P, with a middle-choice `Failed` at N (O a dead forwarder; the response stops at N, no O/P) and N/O pruning (N chooses O over X14 a forwarder to Z14; O chooses P over X15 a forwarder to Z15; the chosen path A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P is present and X14/Z14/X15/Z15 absent); the expected choices are computed with `route` from pre-forward pads and the contribution chain values, and the test keeps the relevant Arc clones outside and reads the pads after `send` returns. Proposed, not present; no source change and no test run.
0438 then documents the cyclic two-hop TooManyHops multi-choice pad/route test: A neighbors B/X1 with a pad favoring B, B neighbors A/X2 with a pad favoring A, X1/X2 are non-chosen; A appends A (1) and routes B, B appends B (2) and routes A, and when B receives 63 contributions it appends B (64), checks `64 >= 64`, and returns TooManyHops; the response has 64 contributions alternating A/B and ending with B, answer None, and no X1/X2; every forward is Forwarded, so the A/B pads are effectively unchanged on the already normalized/floored pad. Proposed, not present; no source change and no test run.
0439 then documents the dead non-chosen neighbor vs live chosen forwarder multi-choice pad/route test: A neighbors B (live forwarder to C) and X1 (dead address), A's pad favors B; B has one neighbor C and no resolver; C answers "answer-from-c"; X1 is not an engine. A appends A (1) and routes B; B appends B (2) and routes C; C appends C (3) and answers. A observes B `Answered` (B slot gains exp(0.1)); B observes C `Answered` (C slot gains exp(0.1)). X1 is never contacted, so it receives no `Failed` observation; the response is A/B/C with the C answer and no X1. A's X1 slot is not multiplied, though normalization may rescale it; assert chosen/other ~exp(0.1) and mean ~1.0, not X1's absolute pre-send value. Proposed, not present; no source change and no test run.
0440 then documents the middle dead non-chosen neighbor vs live chosen forwarder multi-choice pad/route test: A neighbors B (live chosen forwarder to C) and XA (dead); B neighbors C (live chosen forwarder to D) and X2 (dead); C has one neighbor D; D answers "answer-from-d"; XA/X2 are dead addresses, not engines. A appends A (1) and routes B; B appends B (2) and routes C, not X2; C appends C (3) and routes D; D appends D (4) and answers. B's forward to C reads C's response carrying D's answer, classifies C `Answered`, and observes C; C's forward to D reads D's answer, classifies D `Answered`, and observes D. The response is A/B/C/D with D's answer and no X2. A/B/C observe the chosen Answered hops; B's X2 slot is not multiplied (not contacted), though normalization may rescale it; assert chosen/other ~exp(0.1) and mean ~1.0, not X2's absolute pre-send value. Proposed, not present; no source change and no test run.
0441 then documents the sixteenth-choice chain with a middle dead non-chosen at M: the chain A->B->...->P->Q has Q as the leaf and X1–X16 non-chosen answerers; M (the thirteenth choice) neighbors N (chosen live forwarder to O) and X13 (dead); M's pad favors N; M never contacts X13. The test keeps the A..Q Arc clones outside, snapshots the A..P pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... Q at P, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. A appends A (1) and routes B; ...; L appends L (12) and routes M; M appends M (13) and routes N, not X13; N appends N (14) and routes O; O appends O (15) and routes P; P appends P (16) and routes Q; Q appends Q (17) and answers. M's forward to N reads N's response carrying Q's answer, classifies N `Answered`, and observes N; M's X13 slot is not multiplied (not contacted), though normalization may rescale it. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q with Q's answer and no X13. A..P observe the chosen Answered hops; chosen/other ~exp(0.1), mean ~1.0, not the non-chosen slot's absolute pre-send value. Proposed, not present; no source change and no test run.
0442 then documents the seventeenth-choice chain with a middle dead non-chosen at O: the chain A->B->...->Q->R has R as the leaf and X1–X17 non-chosen answerers; O (the fifteenth choice) neighbors P (chosen live forwarder to Q) and X15 (dead); O's pad favors P; O never contacts X15. The test keeps the A..R Arc clones outside, snapshots the A..Q pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... R at Q, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. A appends A (1) and routes B; ...; N appends N (14) and routes O; O appends O (15) and routes P, not X15; P appends P (16) and routes Q; Q appends Q (17) and routes R; R appends R (18) and answers. O's forward to P reads P's response carrying R's answer, classifies P `Answered`, and observes P; O's X15 slot is not multiplied (not contacted), though normalization may rescale it. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R with R's answer and no X15. A..Q observe the chosen Answered hops; chosen/other ~exp(0.1), mean ~1.0, not the non-chosen slot's absolute pre-send value. Proposed, not present; no source change and no test run.
0443 then documents the eighteenth-choice chain with a middle Failed at O and a live non-chosen X15: the nominal chain A->B->...->R->S has S as the leaf and X1–X18 non-chosen answerers; O (the fifteenth choice) neighbors P (dead chosen forwarder) and X15 (live answerer); O's pad favors P, not X15; O's connect to P fails, so O observes Failed on P, penalizes P's slot, and writes the local A..O request back. N observes O Forwarded (1.0, not Failed); M..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with answer None; P/Q/R/S are not in the contributions; X15 is not contacted. P is a dead address, not an engine. The test keeps the A..O Arc clones outside, snapshots the A..O pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... O at N, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. O's computed choice must be P, not X15. O's X15 slot is not multiplied (not contacted), though normalization may rescale it; O's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..O no answer; P/Q/R/S and X15 absent. Proposed, not present; no source change and no test run.
0444 then documents the nineteenth-choice chain with a middle Failed at Q and a live non-chosen X17: the nominal chain A->B->...->S->T has T as the leaf and X1–X19 non-chosen answerers; Q (the seventeenth choice) neighbors R (dead chosen forwarder) and X17 (live answerer); Q's pad favors R, not X17; Q's connect to R fails, so Q observes Failed on R, penalizes R's slot, and writes the local A..Q request back. P observes Q Forwarded (1.0, not Failed); O..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q with answer None; R/S/T are not in the contributions; X17 is not contacted. R is a dead address, not an engine. The test keeps the A..Q Arc clones outside, snapshots the A..Q pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... Q at P, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. Q's computed choice must be R, not X17. Q's X17 slot is not multiplied (not contacted), though normalization may rescale it; Q's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..Q no answer; R/S/T and X17 absent. Proposed, not present; no source change and no test run.
0445 then documents the twentieth-choice chain with a middle Failed at S and a live non-chosen X19: the nominal chain A->B->...->T->U has U as the leaf and X1–X20 non-chosen answerers; S (the nineteenth choice) neighbors T (dead chosen forwarder) and X19 (live answerer); S's pad favors T, not X19; S's connect to T fails, so S observes Failed on T, penalizes T's slot, and writes the local A..S request back. R observes S Forwarded (1.0, not Failed); Q..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S with answer None; T/U are not in the contributions; X19 is not contacted. T is a dead address, not an engine. The test keeps the A..S Arc clones outside, snapshots the A..S pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... S at R, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. S's computed choice must be T, not X19. S's X19 slot is not multiplied (not contacted), though normalization may rescale it; S's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..S no answer; T/U and X19 absent. Proposed, not present; no source change and no test run.
0446 then documents the twenty-first-choice chain with a middle Failed at T and a live non-chosen X20: the nominal chain A->B->...->U->V has V as the leaf and X1–X21 non-chosen answerers; T (the twentieth choice) neighbors U (dead chosen forwarder) and X20 (live answerer); T's pad favors U, not X20; T's connect to U fails, so T observes Failed on U, penalizes U's slot, and writes the local A..T request back. S observes T Forwarded (1.0, not Failed); R..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T with answer None; U/V/W are not in the contributions; X20 is not contacted. U is a dead address, not an engine. The test keeps the A..T Arc clones outside, snapshots the A..T pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... T at S, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. T's computed choice must be U, not X20. T's X20 slot is not multiplied (not contacted), though normalization may rescale it; T's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..T no answer; U/V/W and X20 absent. Proposed, not present; no source change and no test run.
0447 then documents the twenty-second-choice chain with a middle Failed at U and a live non-chosen X21: the nominal chain A->B->...->W->X has X as the leaf and X1–X22 non-chosen answerers; U (the twenty-first choice) neighbors V (dead chosen forwarder) and X21 (live answerer); U's pad favors V, not X21; U's connect to V fails, so U observes Failed on V, penalizes V's slot, and writes the local A..U request back. T observes U Forwarded (1.0, not Failed); S..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U with answer None; V/W/X are not in the contributions; X21 is not contacted. V is a dead address, not an engine. The test keeps the A..U Arc clones outside, snapshots the A..U pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... U at T, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. U's computed choice must be V, not X21. U's X21 slot is not multiplied (not contacted), though normalization may rescale it; U's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..U no answer; V/W/X and X21 absent. Proposed, not present; no source change and no test run.
0448 then documents the twenty-third-choice chain with a middle Failed at V and a live non-chosen X22: the nominal chain A->B->...->X->Y has Y as the leaf and X1–X23 non-chosen answerers; V (the twenty-second choice) neighbors W (dead chosen forwarder) and X22 (live answerer); V's pad favors W, not X22; V's connect to W fails, so V observes Failed on W, penalizes W's slot, and writes the local A..V request back. U observes V Forwarded (1.0, not Failed); T..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V with answer None; W/X/Y are not in the contributions; X22 is not contacted. W is a dead address, not an engine. The test keeps the A..V Arc clones outside, snapshots the A..V pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... V at U, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. V's computed choice must be W, not X22. V's X22 slot is not multiplied (not contacted), though normalization may rescale it; V's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..V no answer; W/X/Y and X22 absent. Proposed, not present; no source change and no test run.
0449 then documents the twenty-fourth-choice chain with a middle Failed at W and a live non-chosen X23: the nominal chain A->B->...->X->Y has Y as the leaf and X1–X24 non-chosen answerers; W (the twenty-third choice) neighbors X (dead chosen forwarder) and X23 (live answerer); W's pad favors X, not X23; W's connect to X fails, so W observes Failed on X, penalizes X's slot, and writes the local A..W request back. V observes W Forwarded (1.0, not Failed); U..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W with answer None; X/Y are not in the contributions; X23 is not contacted. X is a dead address, not an engine. The test keeps the A..W Arc clones outside, snapshots the A..W pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... W at V, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. W's computed choice must be X, not X23. W's X23 slot is not multiplied (not contacted), though normalization may rescale it; W's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..W no answer; X/Y and X23 absent. Proposed, not present; no source change and no test run.
0450 then documents the twenty-fifth-choice chain with a middle Failed at X and a live non-chosen X24: the nominal chain A->B->...->Y->Z has Z as the leaf and X1–X25 non-chosen answerers; X (the twenty-fourth choice) neighbors Y (dead chosen forwarder) and X24 (live answerer); X's pad favors Y, not X24; X's connect to Y fails, so X observes Failed on Y, penalizes Y's slot, and writes the local A..X request back. W observes X Forwarded (1.0, not Failed); V..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X with answer None; Y/Z are not in the contributions; X24 is not contacted. Y is a dead address, not an engine. The test keeps the A..X Arc clones outside, snapshots the A..X pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... X at W, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. X's computed choice must be Y, not X24. X's X24 slot is not multiplied (not contacted), though normalization may rescale it; X's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..X no answer; Y/Z and X24 absent. Proposed, not present; no source change and no test run.
0451 then documents the twenty-fifth-choice chain with a middle dead non-chosen at W (X23 dead; the chosen path X/Y/Z live): the nominal chain A->B->...->Y->Z has Z as the leaf and X1–X25 non-chosen answerers; W (the twenty-third choice) neighbors X (chosen live forwarder to Y) and X23 (dead non-chosen); W's pad favors X; W never contacts X23; the chosen path A..Z is active and Z answers. The response is A..Z with Z's answer and no X23; there is no Failed. X23 is a dead address, not an engine. The test keeps the A..Z Arc clones outside, snapshots the A..W pre-forward pads (and optionally Z's pad), sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... Y at X, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. W's computed choice must be X, not X23. W's X23 slot is not multiplied (not contacted), though normalization may rescale it; W's chosen/other ~exp(0.1); the upstream ~1.0. The response is the full A..Z chain (26 contributions) with Z's answer; X23 absent. Proposed, not present; no source change and no test run.
0452 then documents the twenty-sixth-choice chain with a middle dead non-chosen at X (X24 dead; the chosen path Y/Z/AA live): the nominal chain A->B->...->Z->AA has AA as the leaf and X1–X26 non-chosen answerers; X (the twenty-fourth choice) neighbors Y (chosen live forwarder to Z) and X24 (dead non-chosen); X's pad favors Y; X never contacts X24; the chosen path A..AA is active and AA answers. The response is A..AA with AA's answer and no X24; there is no Failed. X24 is a dead address, not an engine. The test keeps the A..AA Arc clones outside, snapshots the A..X pre-forward pads (and optionally AA's pad), sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AA at Z, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. X's computed choice must be Y, not X24. X's X24 slot is not multiplied (not contacted), though normalization may rescale it; X's chosen/other ~exp(0.1); the upstream ~1.0. The response is the full A..AA chain (27 contributions) with AA's answer; X24 absent. Proposed, not present; no source change and no test run.
0453 then documents the twenty-seventh-choice chain with a middle Failed at Y and a live non-chosen X25: the nominal chain A->B->...->Z->AA->AB has AB as the leaf and X1–X27 non-chosen answerers; Y (the twenty-fifth choice) neighbors Z (dead chosen forwarder) and X25 (live answerer); Y's pad favors Z, not X25; Y's connect to Z fails, so Y observes Failed on Z, penalizes Z's slot, and writes the local A..Y request back. X observes Y Forwarded (1.0, not Failed); W..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y with answer None; Z/AA/AB are not in the contributions; X25 is not contacted. Z is a dead address, not an engine. The test keeps the A..Y Arc clones outside, snapshots the A..Y pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... Y at X, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. Y's computed choice must be Z, not X25. Y's X25 slot is not multiplied (not contacted), though normalization may rescale it; Y's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..Y no answer; Z/AA/AB and X25 absent. Proposed, not present; no source change and no test run.
0454 then documents the twenty-eighth-choice chain with a middle dead non-chosen at Z (X26 dead; the chosen path AA/AB/AC live): the nominal chain A->B->...->AB->AC has AC as the leaf and X1–X28 non-chosen answerers; Z (the twenty-sixth choice) neighbors AA (chosen live forwarder to AB) and X26 (dead non-chosen); Z's pad favors AA; Z never contacts X26; the chosen path A..AC is active and AC answers. The response is A..AC with AC's answer and no X26; there is no Failed. X26 is a dead address, not an engine. The test keeps the A..AC Arc clones outside, snapshots the A..Z pre-forward pads (and optionally AC's pad), sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AC at AB, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. Z's computed choice must be AA, not X26. Z's X26 slot is not multiplied (not contacted), though normalization may rescale it; Z's chosen/other ~exp(0.1); the upstream ~1.0. The response is the full A..AC chain (29 contributions) with AC's answer; X26 absent. Proposed, not present; no source change and no test run.
0455 then documents the twenty-ninth-choice chain with a middle Failed at AA and a live non-chosen X27: the nominal chain A->B->...->AC->AD has AD as the leaf and X1–X29 non-chosen answerers; AA (the twenty-seventh choice) neighbors AB (dead chosen forwarder) and X27 (live answerer); AA's pad favors AB, not X27; AA's connect to AB fails, so AA observes Failed on AB, penalizes AB's slot, and writes the local A..AA request back. Z observes AA Forwarded (1.0, not Failed); Y..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA with answer None; AB/AC/AD are not in the contributions; X27 is not contacted. AB is a dead address, not an engine. The test keeps the A..AA Arc clones outside, snapshots the A..AA pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AA at Z, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AA's computed choice must be AB, not X27. AA's X27 slot is not multiplied (not contacted), though normalization may rescale it; AA's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AA no answer; AB/AC/AD and X27 absent. Proposed, not present; no source change and no test run.
0456 then documents the thirtieth-choice chain with a middle Failed at AB and a live non-chosen X28: the nominal chain A->B->...->AD->AE has AE as the leaf and X1–X30 non-chosen answerers; AB (the twenty-eighth choice) neighbors AC (dead chosen forwarder) and X28 (live answerer); AB's pad favors AC, not X28; AB's connect to AC fails, so AB observes Failed on AC, penalizes AC's slot, and writes the local A..AB request back. AA observes AB Forwarded (1.0, not Failed); Z..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB with answer None; AC/AD/AE are not in the contributions; X28 is not contacted. AC is a dead address, not an engine. The test keeps the A..AB Arc clones outside, snapshots the A..AB pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AB at AA, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AB's computed choice must be AC, not X28. AB's X28 slot is not multiplied (not contacted), though normalization may rescale it; AB's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AB no answer; AC/AD/AE and X28 absent. Proposed, not present; no source change and no test run.
0457 then documents the thirty-first-choice chain with a middle Failed at AC and a live non-chosen X29: the nominal chain A->B->...->AE->AF has AF as the leaf and X1–X31 non-chosen answerers; AC (the twenty-ninth choice) neighbors AD (dead chosen forwarder) and X29 (live answerer); AC's pad favors AD, not X29; AC's connect to AD fails, so AC observes Failed on AD, penalizes AD's slot, and writes the local A..AC request back. AB observes AC Forwarded (1.0, not Failed); AA..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC with answer None; AD/AE/AF are not in the contributions; X29 is not contacted. AD is a dead address, not an engine. The test keeps the A..AC Arc clones outside, snapshots the A..AC pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AC at AB, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AC's computed choice must be AD, not X29. AC's X29 slot is not multiplied (not contacted), though normalization may rescale it; AC's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AC no answer; AD/AE/AF and X29 absent. Proposed, not present; no source change and no test run.
0458 then documents the thirty-second-choice chain with a middle Failed at AD and a live non-chosen X30: the nominal chain A->B->...->AF->AG has AG as the leaf and X1–X32 non-chosen answerers; AD (the thirtieth choice) neighbors AE (dead chosen forwarder) and X30 (live answerer); AD's pad favors AE, not X30; AD's connect to AE fails, so AD observes Failed on AE, penalizes AE's slot, and writes the local A..AD request back. AC observes AD Forwarded (1.0, not Failed); AB..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD with answer None; AE/AF/AG are not in the contributions; X30 is not contacted. AE is a dead address, not an engine. The test keeps the A..AD Arc clones outside, snapshots the A..AD pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AD at AC, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AD's computed choice must be AE, not X30. AD's X30 slot is not multiplied (not contacted), though normalization may rescale it; AD's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AD no answer; AE/AF/AG and X30 absent. Proposed, not present; no source change and no test run.
0459 then documents the thirty-third-choice chain with a middle Failed at AE and a live non-chosen X31: the nominal chain A->B->...->AG->AH has AH as the leaf and X1–X33 non-chosen answerers; AE (the thirty-first choice) neighbors AF (dead chosen forwarder) and X31 (live answerer); AE's pad favors AF, not X31; AE's connect to AF fails, so AE observes Failed on AF, penalizes AF's slot, and writes the local A..AE request back. AD observes AE Forwarded (1.0, not Failed); AC..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE with answer None; AF/AG/AH are not in the contributions; X31 is not contacted. AF is a dead address, not an engine. The test keeps the A..AE Arc clones outside, snapshots the A..AE pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AE at AD, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AE's computed choice must be AF, not X31. AE's X31 slot is not multiplied (not contacted), though normalization may rescale it; AE's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AE no answer; AF/AG/AH and X31 absent. Proposed, not present; no source change and no test run.
0460 then documents the thirty-fourth-choice chain with a middle Failed at AF and a live non-chosen X32: the nominal chain A->B->...->AH->AI has AI as the leaf and X1–X34 non-chosen answerers; AF (the thirty-second choice) neighbors AG (dead chosen forwarder) and X32 (live answerer); AF's pad favors AG, not X32; AF's connect to AG fails, so AF observes Failed on AG, penalizes AG's slot, and writes the local A..AF request back. AE observes AF Forwarded (1.0, not Failed); AD..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF with answer None; AG/AH/AI are not in the contributions; X32 is not contacted. AG is a dead address, not an engine. The test keeps the A..AF Arc clones outside, snapshots the A..AF pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AF at AE, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AF's computed choice must be AG, not X32. AF's X32 slot is not multiplied (not contacted), though normalization may rescale it; AF's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AF no answer; AG/AH/AI and X32 absent. Proposed, not present; no source change and no test run.
0461 then documents the thirty-fifth-choice chain with a middle Failed at AG and a live non-chosen X33: the nominal chain A->B->...->AI->AJ has AJ as the leaf and X1–X35 non-chosen answerers; AG (the thirty-third choice) neighbors AH (dead chosen forwarder) and X33 (live answerer); AG's pad favors AH, not X33; AG's connect to AH fails, so AG observes Failed on AH, penalizes AH's slot, and writes the local A..AG request back. AF observes AG Forwarded (1.0, not Failed); AE..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG with answer None; AH/AI/AJ are not in the contributions; X33 is not contacted. AH is a dead address, not an engine. The test keeps the A..AG Arc clones outside, snapshots the A..AG pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AG at AF, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AG's computed choice must be AH, not X33. AG's X33 slot is not multiplied (not contacted), though normalization may rescale it; AG's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AG no answer; AH/AI/AJ and X33 absent. Proposed, not present; no source change and no test run.
0462 then documents the thirty-sixth-choice chain with a middle Failed at AH and a live non-chosen X34: the nominal chain A->B->...->AJ->AK has AK as the leaf and X1–X36 non-chosen answerers; AH (the thirty-fourth choice) neighbors AI (dead chosen forwarder) and X34 (live answerer); AH's pad favors AI, not X34; AH's connect to AI fails, so AH observes Failed on AI, penalizes AI's slot, and writes the local A..AH request back. AG observes AH Forwarded (1.0, not Failed); AF..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH with answer None; AI/AJ/AK are not in the contributions; X34 is not contacted. AI is a dead address, not an engine. The test keeps the A..AH Arc clones outside, snapshots the A..AH pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AH at AG, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AH's computed choice must be AI, not X34. AH's X34 slot is not multiplied (not contacted), though normalization may rescale it; AH's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AH no answer; AI/AJ/AK and X34 absent. Proposed, not present; no source change and no test run.
0463 then documents the thirty-seventh-choice chain with a dead non-chosen at AI and a live chosen AJ: the nominal chain A->B->...->AK->AL has AL as the leaf and X1–X37 non-chosen answerers; AI (the thirty-fifth choice) has AJ (chosen live) and X35 (dead non-chosen); AI's pad favors AJ, not X35; AI's connect to AJ succeeds, so AI relays the chosen path to AL and the answer propagates back. X35 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL with the leaf answer; AI..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AK Arc clones outside, plus the AL engine, snapshots the A..AK pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X35 is a dead address, not an engine; there is no X35 clone. The expected choices are B at A ... AK at AJ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AI's computed choice must be AJ, not X35. The X35 slot is not multiplied (X35 is not contacted), though normalization may rescale it; AI's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AL with the leaf answer; X35 absent. Proposed, not present; no source change and no test run.
0464 then documents the thirty-eighth-choice chain with a middle Failed at AI and a live non-chosen X35: the nominal chain A->B->...->AL->AN has AN as the leaf and X1–X38 non-chosen answerers; AI (the thirty-fifth choice) has AJ (chosen dead) and X35 (live non-chosen); AI's pad favors AJ, not X35; AI's connect to AJ fails, so AI observes Failed on AJ, penalizes AJ's slot, and writes the local A..AI request back. AH observes AI Forwarded (1.0, not Failed); AG..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI with answer None; AJ/AK/AL/AN are not in the contributions; X35 is not contacted. AJ is a dead address, not an engine. The test keeps the A..AI Arc clones outside, snapshots the A..AI pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AI at AH, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AI's computed choice must be AJ, not X35. The X35 slot is not multiplied (X35 is not contacted), though normalization may rescale it; AI's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AI no answer; AJ/AK/AL/AN and X35 absent. Proposed, not present; no source change and no test run.
0465 then documents the thirty-ninth-choice chain with a dead non-chosen at AJ and a live chosen AK: the nominal chain A->B->...->AM->AN has AN as the leaf and X1–X39 non-chosen answerers; AJ (the thirty-sixth choice) has AK (chosen live) and X36 (dead non-chosen); AJ's pad favors AK, not X36; AJ's connect to AK succeeds, so AJ relays the chosen path to AN and the answer propagates back. X36 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN with the leaf answer; AJ..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AM Arc clones outside, plus the AN engine, snapshots the A..AM pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X36 is a dead address, not an engine; there is no X36 clone. The expected choices are B at A ... AM at AL, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AJ's computed choice must be AK, not X36. The X36 slot is not multiplied (X36 is not contacted), though normalization may rescale it; AJ's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AN with the leaf answer; X36 absent. Proposed, not present; no source change and no test run.
0466 then documents the fortieth-choice chain with a middle Failed at AJ and a live non-chosen X36: the nominal chain A->B->...->AN->AO has AO as the leaf and X1–X40 non-chosen answerers; AJ (the thirty-sixth choice) has AK (chosen dead) and X36 (live non-chosen); AJ's pad favors AK, not X36; AJ's connect to AK fails, so AJ observes Failed on AK, penalizes AK's slot, and writes the local A..AJ request back. AI observes AJ Forwarded (1.0, not Failed); AH..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ with answer None; AK/AL/AM/AN/AO are not in the contributions; X36 is not contacted. AK is a dead address, not an engine. The test keeps the A..AJ Arc clones outside, snapshots the A..AJ pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AJ at AI, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AJ's computed choice must be AK, not X36. The X36 slot is not multiplied (X36 is not contacted), though normalization may rescale it; AJ's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AJ no answer; AK/AL/AM/AN/AO and X36 absent. Proposed, not present; no source change and no test run.
0467 then documents the forty-first-choice chain with a dead non-chosen at AK and a live chosen AL: the nominal chain A->B->...->AO->AP has AP as the leaf and X1–X41 non-chosen answerers; AK (the thirty-seventh choice) has AL (chosen live) and X37 (dead non-chosen); AK's pad favors AL, not X37; AK's connect to AL succeeds, so AK relays the chosen path to AP and the answer propagates back. X37 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP with the leaf answer; AK..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AO Arc clones outside, plus the AP engine, snapshots the A..AO pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X37 is a dead address, not an engine; there is no X37 clone. The expected choices are B at A ... AO at AN, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AK's computed choice must be AL, not X37. The X37 slot is not multiplied (X37 is not contacted), though normalization may rescale it; AK's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AP with the leaf answer; X37 absent. Proposed, not present; no source change and no test run.
0468 then documents the forty-second-choice chain with a middle Failed at AK and a live non-chosen X37: the nominal chain A->B->...->AP->AQ has AQ as the leaf and X1–X42 non-chosen answerers; AK (the thirty-seventh choice) has AL (chosen dead) and X37 (live non-chosen); AK's pad favors AL, not X37; AK's connect to AL fails, so AK observes Failed on AL, penalizes AL's slot, and writes the local A..AK request back. AJ observes AK Forwarded (1.0, not Failed); AI..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK with answer None; AL/AM/AN/AO/AP/AQ are not in the contributions; X37 is not contacted. AL is a dead address, not an engine. The test keeps the A..AK Arc clones outside, snapshots the A..AK pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AK at AJ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AK's computed choice must be AL, not X37. The X37 slot is not multiplied (X37 is not contacted), though normalization may rescale it; AK's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AK no answer; AL/AM/AN/AO/AP/AQ and X37 absent. Proposed, not present; no source change and no test run.
0469 then documents the forty-third-choice chain with a dead non-chosen at AL and a live chosen AM: the nominal chain A->B->...->AQ->AR has AR as the leaf and X1–X43 non-chosen answerers; AL (the thirty-eighth choice) has AM (chosen live) and X38 (dead non-chosen); AL's pad favors AM, not X38; AL's connect to AM succeeds, so AL relays the chosen path to AR and the answer propagates back. X38 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR with the leaf answer; AL..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AQ Arc clones outside, plus the AR engine, snapshots the A..AQ pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X38 is a dead address, not an engine; there is no X38 clone. The expected choices are B at A ... AQ at AP, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AL's computed choice must be AM, not X38. The X38 slot is not multiplied (X38 is not contacted), though normalization may rescale it; AL's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AR with the leaf answer; X38 absent. Proposed, not present; no source change and no test run.
0470 then documents the forty-fourth-choice chain with a middle Failed at AL and a live non-chosen X38: the nominal chain A->B->...->AR->AS has AS as the leaf and X1–X44 non-chosen answerers; AL (the thirty-eighth choice) has AM (chosen dead) and X38 (live non-chosen); AL's pad favors AM, not X38; AL's connect to AM fails, so AL observes Failed on AM, penalizes AM's slot, and writes the local A..AL request back. AK observes AL Forwarded (1.0, not Failed); AJ..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL with answer None; AM/AN/AO/AP/AQ/AR/AS are not in the contributions; X38 is not contacted. AM is a dead address, not an engine. The test keeps the A..AL Arc clones outside, snapshots the A..AL pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AL at AK, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AL's computed choice must be AM, not X38. The X38 slot is not multiplied (X38 is not contacted), though normalization may rescale it; AL's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AL no answer; AM/AN/AO/AP/AQ/AR/AS and X38 absent. Proposed, not present; no source change and no test run.
0471 then documents the forty-fifth-choice chain with a dead non-chosen at AM and a live chosen AN: the nominal chain A->B->...->AS->AT has AT as the leaf and X1–X45 non-chosen answerers; AM (the thirty-ninth choice) has AN (chosen live) and X39 (dead non-chosen); AM's pad favors AN, not X39; AM's connect to AN succeeds, so AM relays the chosen path to AT and the answer propagates back. X39 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT with the leaf answer; AM..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AS Arc clones outside, plus the AT engine, snapshots the A..AS pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X39 is a dead address, not an engine; there is no X39 clone. The expected choices are B at A ... AS at AR, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AM's computed choice must be AN, not X39. The X39 slot is not multiplied (X39 is not contacted), though normalization may rescale it; AM's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AT with the leaf answer; X39 absent. Proposed, not present; no source change and no test run.
0472 then documents the forty-sixth-choice chain with a middle Failed at AM and a live non-chosen X39: the nominal chain A->B->...->AT->AU has AU as the leaf and X1–X46 non-chosen answerers; AM (the thirty-ninth choice) has AN (chosen dead) and X39 (live non-chosen); AM's pad favors AN, not X39; AM's connect to AN fails, so AM observes Failed on AN, penalizes AN's slot, and writes the local A..AM request back. AL observes AM Forwarded (1.0, not Failed); AK..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM with answer None; AN/AO/AP/AQ/AR/AS/AT/AU are not in the contributions; X39 is not contacted. AN is a dead address, not an engine. The test keeps the A..AM Arc clones outside, snapshots the A..AM pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AM at AL, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AM's computed choice must be AN, not X39. The X39 slot is not multiplied (X39 is not contacted), though normalization may rescale it; AM's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AM no answer; AN/AO/AP/AQ/AR/AS/AT/AU and X39 absent. Proposed, not present; no source change and no test run.
0473 then documents the forty-seventh-choice chain with a dead non-chosen at AN and a live chosen AO: the nominal chain A->B->...->AU->AV has AV as the leaf and X1–X47 non-chosen answerers; AN (the fortieth choice) has AO (chosen live) and X40 (dead non-chosen); AN's pad favors AO, not X40; AN's connect to AO succeeds, so AN relays the chosen path to AV and the answer propagates back. X40 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV with the leaf answer; AN..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AU Arc clones outside, plus the AV engine, snapshots the A..AU pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X40 is a dead address, not an engine; there is no X40 clone. The expected choices are B at A ... AU at AT, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AN's computed choice must be AO, not X40. The X40 slot is not multiplied (X40 is not contacted), though normalization may rescale it; AN's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AV with the leaf answer; X40 absent. Proposed, not present; no source change and no test run.
0474 then documents the forty-eighth-choice chain with a middle Failed at AN and a live non-chosen X40: the nominal chain A->B->...->AV->AW has AW as the leaf and X1–X48 non-chosen answerers; AN (the fortieth choice) has AO (chosen dead) and X40 (live non-chosen); AN's pad favors AO, not X40; AN's connect to AO fails, so AN observes Failed on AO, penalizes AO's slot, and writes the local A..AN request back. AM observes AN Forwarded (1.0, not Failed); AL..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN with answer None; AO/AP/AQ/AR/AS/AT/AU/AV/AW are not in the contributions; X40 is not contacted. AO is a dead address, not an engine. The test keeps the A..AN Arc clones outside, snapshots the A..AN pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AN at AM, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AN's computed choice must be AO, not X40. The X40 slot is not multiplied (X40 is not contacted), though normalization may rescale it; AN's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AN no answer; AO/AP/AQ/AR/AS/AT/AU/AV/AW and X40 absent. Proposed, not present; no source change and no test run.
0475 then documents the forty-ninth-choice chain with a dead non-chosen at AO and a live chosen AP: the nominal chain A->B->...->AW->AX has AX as the leaf and X1–X49 non-chosen answerers; AO (the forty-first choice) has AP (chosen live) and X41 (dead non-chosen); AO's pad favors AP, not X41; AO's connect to AP succeeds, so AO relays the chosen path to AX and the answer propagates back. X41 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX with the leaf answer; AO..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AW Arc clones outside, plus the AX engine, snapshots the A..AW pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X41 is a dead address, not an engine; there is no X41 clone. The expected choices are B at A ... AW at AV, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AO's computed choice must be AP, not X41. The X41 slot is not multiplied (X41 is not contacted), though normalization may rescale it; AO's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AX with the leaf answer; X41 absent. Proposed, not present; no source change and no test run.
0476 then documents the fiftieth-choice chain with a middle Failed at AO and a live non-chosen X41: the nominal chain A->B->...->AX->AY has AY as the leaf and X1–X50 non-chosen answerers; AO (the forty-first choice) has AP (chosen dead) and X41 (live non-chosen); AO's pad favors AP, not X41; AO's connect to AP fails, so AO observes Failed on AP, penalizes AP's slot, and writes the local A..AO request back. AN observes AO Forwarded (1.0, not Failed); AM..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO with answer None; AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY are not in the contributions; X41 is not contacted. AP is a dead address, not an engine. The test keeps the A..AO Arc clones outside, snapshots the A..AO pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AO at AN, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AO's computed choice must be AP, not X41. The X41 slot is not multiplied (X41 is not contacted), though normalization may rescale it; AO's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AO no answer; AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY and X41 absent. Proposed, not present; no source change and no test run.
0477 then documents the fifty-first-choice chain with a dead non-chosen at AP and a live chosen AQ: the nominal chain A->B->...->AY->AZ has AZ as the leaf and X1–X51 non-chosen answerers; AP (the forty-second choice) has AQ (chosen live) and X42 (dead non-chosen); AP's pad favors AQ, not X42; AP's connect to AQ succeeds, so AP relays the chosen path to AZ and the answer propagates back. X42 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ with the leaf answer; AP..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AY Arc clones outside, plus the AZ engine, snapshots the A..AY pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X42 is a dead address, not an engine; there is no X42 clone. The expected choices are B at A ... AY at AX, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AP's computed choice must be AQ, not X42. The X42 slot is not multiplied (X42 is not contacted), though normalization may rescale it; AP's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AZ with the leaf answer; X42 absent. Proposed, not present; no source change and no test run.
0478 then documents the fifty-second-choice chain with a middle Failed at AP and a live non-chosen X42: the nominal chain A->B->...->AZ->BA has BA as the leaf and X1–X52 non-chosen answerers; AP (the forty-second choice) has AQ (chosen dead) and X42 (live non-chosen); AP's pad favors AQ, not X42; AP's connect to AQ fails, so AP observes Failed on AQ, penalizes AQ's slot, and writes the local A..AP request back. AO observes AP Forwarded (1.0, not Failed); AN..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP with answer None; AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA are not in the contributions; X42 is not contacted. AQ is a dead address, not an engine. The test keeps the A..AP Arc clones outside, snapshots the A..AP pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AP at AO, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AP's computed choice must be AQ, not X42. The X42 slot is not multiplied (X42 is not contacted), though normalization may rescale it; AP's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AP no answer; AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA and X42 absent. Proposed, not present; no source change and no test run.
0479 then documents the fifty-third-choice chain with a dead non-chosen at AQ and a live chosen AR: the nominal chain A->B->...->BA->BB has BB as the leaf and X1–X53 non-chosen answerers; AQ (the forty-third choice) has AR (chosen live) and X43 (dead non-chosen); AQ's pad favors AR, not X43; AQ's connect to AR succeeds, so AQ relays the chosen path to BB and the answer propagates back. X43 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB with the leaf answer; AQ..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BA Arc clones outside, plus the BB engine, snapshots the A..BA pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X43 is a dead address, not an engine; there is no X43 clone. The expected choices are B at A ... BA at AZ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AQ's computed choice must be AR, not X43. The X43 slot is not multiplied (X43 is not contacted), though normalization may rescale it; AQ's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BB with the leaf answer; X43 absent. Proposed, not present; no source change and no test run.
0480 then documents the fifty-fourth-choice chain with a middle Failed at AQ and a live non-chosen X43: the nominal chain A->B->...->BB->BC has BC as the leaf and X1–X54 non-chosen answerers; AQ (the forty-third choice) has AR (chosen dead) and X43 (live non-chosen); AQ's pad favors AR, not X43; AQ's connect to AR fails, so AQ observes Failed on AR, penalizes AR's slot, and writes the local A..AQ request back. AP observes AQ Forwarded (1.0, not Failed); AO..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ with answer None; AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC are not in the contributions; X43 is not contacted. AR is a dead address, not an engine; AS..BB and BC are nominal/unstarted because AR is dead. The test keeps the A..AQ Arc clones outside, snapshots the A..AQ pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AQ at AP, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AQ's computed choice must be AR, not X43. The X43 slot is not multiplied (X43 is not contacted), though normalization may rescale it; AQ's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AQ no answer; AR/AS/.../BC and X43 absent. Proposed, not present; no source change and no test run.
0481 then documents the fifty-fifth-choice chain with a dead non-chosen at AR and a live chosen AS: the nominal chain A->B->...->BC->BD has BD as the leaf and X1–X55 non-chosen answerers; AR (the forty-fourth choice) has AS (chosen live) and X44 (dead non-chosen); AR's pad favors AS, not X44; AR's connect to AS succeeds, so AR relays the chosen path to BD and the answer propagates back. X44 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD with the leaf answer; AR..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BC Arc clones outside, plus the BD engine, snapshots the A..BC pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X44 is a dead address, not an engine; there is no X44 clone. The expected choices are B at A ... BC at BB, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AR's computed choice must be AS, not X44. The X44 slot is not multiplied (X44 is not contacted), though normalization may rescale it; AR's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BD with the leaf answer; X44 absent. Proposed, not present; no source change and no test run.
0482 then documents the fifty-sixth-choice chain with a middle Failed at AR and a live non-chosen X44: the nominal chain A->B->...->BD->BE has BE as the leaf and X1–X56 non-chosen answerers; AR (the forty-fourth choice) has AS (chosen dead) and X44 (live non-chosen); AR's pad favors AS, not X44; AR's connect to AS fails, so AR observes Failed on AS, penalizes AS's slot, and writes the local A..AR request back. AQ observes AR Forwarded (1.0, not Failed); AP..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR with answer None; AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE are not in the contributions; X44 is not contacted. AS is a dead address, not an engine; AT..BE are nominal/unstarted because AS is dead. The test keeps the A..AR Arc clones outside, snapshots the A..AR pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AR at AQ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AR's computed choice must be AS, not X44. The X44 slot is not multiplied (X44 is not contacted), though normalization may rescale it; AR's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AR no answer; AS/AT/.../BE and X44 absent. Proposed, not present; no source change and no test run.
0483 then documents the fifty-seventh-choice chain with a dead non-chosen at AS and a live chosen AT: the nominal chain A->B->...->BE->BF has BF as the leaf and X1–X57 non-chosen answerers; AS (the forty-fifth choice) has AT (chosen live) and X45 (dead non-chosen); AS's pad favors AT, not X45; AS's connect to AT succeeds, so AS relays the chosen path to BF and the answer propagates back. X45 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF with the leaf answer; AS..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BE Arc clones outside, plus the BF engine, snapshots the A..BE pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X45 is a dead address, not an engine; there is no X45 clone. The expected choices are B at A ... BE at BB, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AS's computed choice must be AT, not X45. The X45 slot is not multiplied (X45 is not contacted), though normalization may rescale it; AS's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BF with the leaf answer; X45 absent. Proposed, not present; no source change and no test run.
0484 then documents the fifty-eighth-choice chain with a middle Failed at AS and a live non-chosen X45: the nominal chain A->B->...->BF->BG has BG as the leaf and X1–X58 non-chosen answerers; AS (the forty-fifth choice) has AT (chosen dead) and X45 (live non-chosen); AS's pad favors AT, not X45; AS's connect to AT fails, so AS observes Failed on AT, penalizes AT's slot, and writes the local A..AS request back. AR observes AS Forwarded (1.0, not Failed); AQ..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS with answer None; AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG are not in the contributions; X45 is not contacted. AT is a dead address, not an engine; AU..BG are nominal/unstarted because AT is dead. The test keeps the A..AS Arc clones outside, snapshots the A..AS pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AS at AR, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AS's computed choice must be AT, not X45. The X45 slot is not multiplied (X45 is not contacted), though normalization may rescale it; AS's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AS no answer; AT/AU/.../BG and X45 absent. Proposed, not present; no source change and no test run.
0485 then documents the fifty-ninth-choice chain with a dead non-chosen at AT and a live chosen AU: the nominal chain A->B->...->BG->BH has BH as the leaf and X1–X59 non-chosen answerers; AT (the forty-sixth choice) has AU (chosen live) and X46 (dead non-chosen); AT's pad favors AU, not X46; AT's connect to AU succeeds, so AT relays the chosen path to BH and the answer propagates back. X46 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH with the leaf answer; AT..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BG Arc clones outside, plus the BH engine, snapshots the A..BG pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X46 is a dead address, not an engine; there is no X46 clone. The expected choices are B at A ... BG at BB, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AT's computed choice must be AU, not X46. The X46 slot is not multiplied (X46 is not contacted), though normalization may rescale it; AT's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BH with the leaf answer; X46 absent. Proposed, not present; no source change and no test run.
0486 then documents the sixtieth-choice chain with a middle Failed at AT and a live non-chosen X46: the nominal chain A->B->...->BH->BI has BI as the leaf and X1–X60 non-chosen answerers; AT (the forty-sixth choice) has AU (chosen dead) and X46 (live non-chosen); AT's pad favors AU, not X46; AT's connect to AU fails, so AT observes Failed on AU, penalizes AU's slot, and writes the local A..AT request back. AS observes AT Forwarded (1.0, not Failed); AR..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT with answer None; AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI are not in the contributions; X46 is not contacted. AU is a dead address, not an engine; AV..BI are nominal/unstarted because AU is dead. The test keeps the A..AT Arc clones outside, snapshots the A..AT pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AT at AS, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AT's computed choice must be AU, not X46. The X46 slot is not multiplied (X46 is not contacted), though normalization may rescale it; AT's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AT no answer; AU/AV/.../BI and X46 absent. Proposed, not present; no source change and no test run.
0487 then documents the sixty-first-choice chain with a dead non-chosen at AV and a live chosen AW: the nominal chain A->B->...->BI->BJ has BJ as the leaf and X1–X61 non-chosen answerers; AV (the forty-eighth choice) has AW (chosen live) and X48 (dead non-chosen); AV's pad favors AW, not X48; AV's connect to AW succeeds, so AV relays the chosen path to BJ and the answer propagates back. X48 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ with the leaf answer; AV..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BI Arc clones outside, plus the BJ engine, snapshots the A..BI pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X48 is a dead address, not an engine; there is no X48 clone. The expected choices are B at A ... BI at BB, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AV's computed choice must be AW, not X48. The X48 slot is not multiplied (X48 is not contacted), though normalization may rescale it; AV's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BJ with the leaf answer; X48 absent. Proposed, not present; no source change and no test run.
0488 then documents the sixty-second-choice chain with a middle Failed at AV and a live non-chosen X48: the nominal chain A->B->...->BJ->BK has BK as the leaf and X1–X62 non-chosen answerers; AV (the forty-eighth choice) has AW (chosen dead) and X48 (live non-chosen); AV's pad favors AW, not X48; AV's connect to AW fails, so AV observes Failed on AW, penalizes AW's slot, and writes the local A..AV request back. AU observes AV Forwarded (1.0, not Failed); AT..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV with answer None; AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK are not in the contributions; X48 is not contacted. AW is a dead address, not an engine; AX..BK are nominal/unstarted because AW is dead. The test keeps the A..AV Arc clones outside, snapshots the A..AV pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AV at AU, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AV's computed choice must be AW, not X48. The X48 slot is not multiplied (X48 is not contacted), though normalization may rescale it; AV's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AV no answer; AW/AX/.../BK and X48 absent. Proposed, not present; no source change and no test run.
0489 then documents the sixty-third-choice chain with a dead non-chosen at AW and a live chosen AX: the nominal chain A->B->...->BK->BL has BL as the leaf and X1–X63 non-chosen answerers; AW (the forty-ninth choice) has AX (chosen live) and X49 (dead non-chosen); AW's pad favors AX, not X49; AW's connect to AX succeeds, so AW relays the chosen path to BL and the answer propagates back. X49 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL with the leaf answer; AW..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BK Arc clones outside, plus the BL engine, snapshots the A..BK pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X49 is a dead address, not an engine; there is no X49 clone. The expected choices are B at A ... BK at BJ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AW's computed choice must be AX, not X49. The X49 slot is not multiplied (X49 is not contacted), though normalization may rescale it; AW's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BL with the leaf answer; X49 absent. Proposed, not present; no source change and no test run.
0490 then documents the sixty-fourth-choice chain with a middle `Failed` at AW and a live non-chosen X49: the nominal chain A->B->...->BL->BM has BM as the leaf and X1–X65 non-chosen slots; AW (the forty-ninth choice) has AX (chosen dead) and X49 (live non-chosen); AW's pad favors AX, not X49; AW's connect to AX fails, so AW observes Failed on AX, penalizes AX's slot, and writes the local A..AW request back. AV observes AW Forwarded (1.0, not Failed); AU..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW with answer None; AX/AY/.../BM are not in the contributions; X49 is not contacted. Only AW observes Failed on AX; no upstream hop does. The test keeps the A..AW Arc clones outside, snapshots the A..AW pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. AX is a dead address, not an engine; there is no AX clone. X49 is a live non-chosen answerer; an optional X49 clone can assert no X49 contribution and no Failed observation for X49, but the response absence is the main check. The expected choices are B at A ... AW at AV, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AW's computed choice must be AX, not X49. The X49 slot is not multiplied (X49 is not contacted), though normalization may rescale it; AW's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AW no answer; AX/AY/.../BM and X49 absent. Proposed, not present; no source change and no test run.
0491 then documents the sixty-fifth-choice chain with a dead non-chosen at AX and a live chosen AY: the nominal chain A->B->...->BM->BN has BN as the leaf and X1–X66 non-chosen slots; AX (the fiftieth choice) has AY (chosen live) and X50 (dead non-chosen); AX's pad favors AY, not X50; AX's connect to AY succeeds, so AX relays the chosen path to BN and the answer propagates back. X50 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN with the leaf answer; AX..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BM Arc clones outside, plus the BN engine, snapshots the A..BM pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X50 is a dead address, not an engine; there is no X50 clone. The expected choices are B at A ... BM at BL, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AX's computed choice must be AY, not X50. The X50 slot is not multiplied (X50 is not contacted), though normalization may rescale it; AX's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BN with the leaf answer; X50 absent. Proposed, not present; no source change and no test run.
0492 then documents the sixty-sixth-choice chain with a middle `Failed` at AX and a live non-chosen X50: the nominal chain A->B->...->BN->BO has BO as the leaf and X1–X67 non-chosen slots; AX (the fiftieth choice) has AY (chosen dead) and X50 (live non-chosen); AX's pad favors AY, not X50; AX's connect to AY fails, so AX observes Failed on AY, penalizes AY's slot, and writes the local A..AX request back. AW observes AX Forwarded (1.0, not Failed); AV..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX with answer None; AY/AZ/.../BO are not in the contributions; X50 is not contacted. Only AX observes Failed on AY; no upstream hop does. The test keeps the A..AX Arc clones outside, snapshots the A..AX pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. AY is a dead address, not an engine; there is no AY clone. X50 is a live non-chosen answerer; an optional X50 clone can assert no X50 contribution and no Failed observation for X50, but the response absence is the main check. The expected choices are B at A ... AX at AW, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AX's computed choice must be AY, not X50. The X50 slot is not multiplied (X50 is not contacted), though normalization may rescale it; AX's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AX no answer; AY/AZ/.../BO and X50 absent. Proposed, not present; no source change and no test run.
0493 then documents the sixty-seventh-choice chain with a dead non-chosen at AY and a live chosen AZ: the nominal chain A->B->...->BO->BP has BP as the leaf and X1–X68 non-chosen slots; AX (the fiftieth choice) chooses AY (live), and AY (the fifty-first choice) has AZ (chosen live) and X51 (dead non-chosen); AY's pad favors AZ, not X51; AY's connect to AZ succeeds, so AY relays the chosen path to BP and the answer propagates back. X51 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP with the leaf answer; AY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BO Arc clones outside, plus the BP engine, snapshots the A..BO pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X51 is a dead address, not an engine; there is no X51 clone. The expected choices are B at A ... BO at BN, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AY's computed choice must be AZ, not X51. The X51 slot is not multiplied (X51 is not contacted), though normalization may rescale it; AY's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BP with the leaf answer; X51 absent. Proposed, not present; no source change and no test run.
0494 then documents the sixty-eighth-choice chain with a middle `Failed` at AY and a live non-chosen X51: the nominal chain A->B->...->BP->BQ has BQ as the leaf and X1–X69 non-chosen slots; AX (the fiftieth choice) chooses AY (live), and AY (the fifty-first choice) has AZ (chosen dead) and X51 (live non-chosen); AY's pad favors AZ, not X51; AY's connect to AZ fails, so AY observes Failed on AZ, penalizes AZ's slot, and writes the local A..AY request back. AX observes AY Forwarded (1.0, not Failed); AW..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY with answer None; AZ/BA/.../BQ are not in the contributions; X51 is not contacted. Only AY observes Failed on AZ; no upstream hop does. The test keeps the A..AY Arc clones outside, snapshots the A..AY pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. AZ is a dead address, not an engine; there is no AZ clone. X51 is a live non-chosen answerer; an optional X51 clone can assert no X51 contribution and no Failed observation for X51, but the response absence is the main check. The expected choices are B at A ... AY at AX, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AY's computed choice must be AZ, not X51. The X51 slot is not multiplied (X51 is not contacted), though normalization may rescale it; AY's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AY no answer; AZ/BA/.../BQ and X51 absent. Proposed, not present; no source change and no test run.
0495 then documents the sixty-ninth-choice chain with a dead non-chosen at AZ and a live chosen BA: the nominal chain A->B->...->BQ->BR has BR as the leaf and X1–X70 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), and AZ (the fifty-second choice) has BA (chosen live) and X52 (dead non-chosen); AZ's pad favors BA, not X52; AZ's connect to BA succeeds, so AZ relays the chosen path to BR and the answer propagates back. X52 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR with the leaf answer; AZ..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BQ Arc clones outside, plus the BR engine, snapshots the A..BQ pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X52 is a dead address, not an engine; there is no X52 clone. The expected choices are B at A ... BQ at BP, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AZ's computed choice must be BA, not X52. The X52 slot is not multiplied (X52 is not contacted), though normalization may rescale it; AZ's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BR with the leaf answer; X52 absent. Proposed, not present; no source change and no test run.
0496 then documents the seventieth-choice chain with a middle `Failed` at AZ and a live non-chosen X52: the nominal chain A->B->...->BR->BS has BS as the leaf and X1–X71 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), and AZ (the fifty-second choice) has BA (chosen dead) and X52 (live non-chosen); AZ's pad favors BA, not X52; AZ's connect to BA fails, so AZ observes Failed on BA, penalizes BA's slot, and writes the local A..AZ request back. AY observes AZ Forwarded (1.0, not Failed); AX..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ with answer None; BA/BB/.../BS are not in the contributions; X52 is not contacted. Only AZ observes Failed on BA; no upstream hop does. The test keeps the A..AZ Arc clones outside, snapshots the A..AZ pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. BA is a dead address, not an engine; there is no BA clone. X52 is a live non-chosen answerer; an optional X52 clone can assert no X52 contribution and no Failed observation for X52, but the response absence is the main check. The expected choices are B at A ... AZ at AY, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AZ's computed choice must be BA, not X52. The X52 slot is not multiplied (X52 is not contacted), though normalization may rescale it; AZ's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AZ no answer; BA/BB/.../BS and X52 absent. Proposed, not present; no source change and no test run.
0497 then documents the seventy-first-choice chain with a dead non-chosen at BA and a live chosen BB: the nominal chain A->B->...->BS->BT has BT as the leaf and X1–X72 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), and BA (the fifty-third choice) has BB (chosen live) and X53 (dead non-chosen); BA's pad favors BB, not X53; BA's connect to BB succeeds, so BA relays the chosen path to BT and the answer propagates back. X53 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT with the leaf answer; BA..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BS Arc clones outside, plus the BT engine, snapshots the A..BS pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X53 is a dead address, not an engine; there is no X53 clone. The expected choices are B at A ... BS at BR, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BA's computed choice must be BB, not X53. The X53 slot is not multiplied (X53 is not contacted), though normalization may rescale it; BA's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BT with the leaf answer; X53 absent. Proposed, not present; no source change and no test run.
0498 then documents the seventy-second-choice chain with a middle `Failed` at BA and a live non-chosen X53: the nominal chain A->B->...->BT->BU has BU as the leaf and X1–X73 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), and BA (the fifty-third choice) has BB (chosen dead) and X53 (live non-chosen); BA's pad favors BB, not X53; BA's connect to BB fails, so BA observes Failed on BB, penalizes BB's slot, and writes the local A..BA request back. AZ observes BA Forwarded (1.0, not Failed); AY..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA with answer None; BB/BC/.../BU are not in the contributions; X53 is not contacted. Only BA observes Failed on BB; no upstream hop does. The test keeps the A..BA Arc clones outside, snapshots the A..BA pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. BB is a dead address, not an engine; there is no BB clone. X53 is a live non-chosen answerer; an optional X53 clone can assert no X53 contribution and no Failed observation for X53, but the response absence is the main check. The expected choices are B at A ... BA at AZ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BA's computed choice must be BB, not X53. The X53 slot is not multiplied (X53 is not contacted), though normalization may rescale it; BA's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BA no answer; BB/BC/.../BU and X53 absent. Proposed, not present; no source change and no test run.
0499 then documents the seventy-third-choice chain with a dead non-chosen at BB and a live chosen BC: the nominal chain A->B->...->BT->BU->BV has BV as the leaf and X1–X74 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), and BB (the fifty-fourth choice) has BC (chosen live) and X54 (dead non-chosen); BB's pad favors BC, not X54; BB's connect to BC succeeds, so BB relays the chosen path to BV and the answer propagates back. X54 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV with the leaf answer; BB..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BU Arc clones outside, plus the BV engine, snapshots the A..BU pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X54 is a dead address, not an engine; there is no X54 clone. The expected choices are B at A ... BU at BT, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BB's computed choice must be BC, not X54. The X54 slot is not multiplied (X54 is not contacted), though normalization may rescale it; BB's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BV with the leaf answer; X54 absent. Proposed, not present; no source change and no test run.
0500 then documents the seventy-fourth-choice chain with a middle `Failed` at BB and a live non-chosen X54: the nominal chain A->B->...->BU->BV->BW has BW as the leaf and X1–X75 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), and BB (the fifty-fourth choice) has BC (chosen dead) and X54 (live non-chosen); BB's pad favors BC, not X54; BB's connect to BC fails, so BB observes Failed on BC, penalizes BC's slot, and writes the local A..BB request back. BC observes BB Forwarded (1.0, not Failed); BD..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB with answer None; BC/BD/.../BW are not in the contributions; X54 is not contacted. Only BB observes Failed on BC; no upstream hop does. The test keeps the A..BB Arc clones outside, snapshots the A..BB pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. BC is a dead address, not an engine; there is no BC clone. X54 is a live non-chosen answerer; an optional X54 clone can assert no X54 contribution and no Failed observation for X54, but the response absence is the main check. The expected choices are B at A ... BB at BA, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BB's computed choice must be BC, not X54. The X54 slot is not multiplied (X54 is not contacted), though normalization may rescale it; BB's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BB no answer; BC/BD/.../BW and X54 absent. Proposed, not present; no source change and no test run.
0501 then documents the seventy-fifth-choice chain with a dead non-chosen at BC and a live chosen BD: the nominal chain A->B->...->BV->BW->BX has BX as the leaf and X1–X76 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), and BC (the fifty-fifth choice) has BD (chosen live) and X55 (dead non-chosen); BC's pad favors BD, not X55; BC's connect to BD succeeds, so BC relays the chosen path to BX and the answer propagates back. X55 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX with the leaf answer; BC..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BW Arc clones outside, plus the BX engine, snapshots the A..BW pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X55 is a dead address, not an engine; there is no X55 clone. The expected choices are B at A ... BW at BV, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BC's computed choice must be BD, not X55. The X55 slot is not multiplied (X55 is not contacted), though normalization may rescale it; BC's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BX with the leaf answer; X55 absent. Proposed, not present; no source change and no test run.
0502 then documents the seventy-sixth-choice chain with a middle `Failed` at BC and a live non-chosen X55: the nominal chain A->B->...->BV->BW->BX->BY has BY as the leaf and X1–X77 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), and BC (the fifty-fifth choice) has BD (chosen dead) and X55 (live non-chosen); BC's pad favors BD, not X55; BC's connect to BD fails, so BC observes Failed on BD, penalizes BD's slot, and writes the local A..BC request back. BB observes BC Forwarded (1.0, not Failed); AZ..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC with answer None; BD/BE/.../BY are not in the contributions; X55 is not contacted. Only BC observes Failed on BD; no upstream hop does. The test keeps the A..BC Arc clones outside, snapshots the A..BC pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. BD is a dead address, not an engine; there is no BD clone. X55 is a live non-chosen answerer; an optional X55 clone can assert no X55 contribution and no Failed observation for X55, but the response absence is the main check. The expected choices are B at A ... BC at AZ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BC's computed choice must be BD, not X55. The X55 slot is not multiplied (X55 is not contacted), though normalization may rescale it; BC's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BC no answer; BD/BE/.../BY and X55 absent. Proposed, not present; no source change and no test run.
0503 then documents the seventy-seventh-choice chain with a dead non-chosen at BD and a live chosen BE: the nominal chain A->B->...->BV->BW->BX->BY->BZ has BZ as the leaf and X1–X77 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), and BD (the fifty-sixth choice) has BE (chosen live) and X56 (dead non-chosen); BD's pad favors BE, not X56; BD's connect to BE succeeds, so BD relays to BZ and the answer propagates back. X56 is never contacted and leaves no Failed observation. BD..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ with the leaf answer; X56 is absent. The test keeps the A..BY Arc clones outside, plus the BZ engine, snapshots the A..BY pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X56 is a dead address, not an engine; there is no X56 clone. BE..BZ are live forwarders/leaf; X56 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X56 clone are the checks; there is no X56 observation to read. The expected choices are B at A ... BY at BX, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BD's computed choice must be BE, not X56. If `route` says X56 at BD, the pad/fixed source is wrong. The X56 slot is not multiplied (X56 is not contacted), though normalization may rescale it; BD's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BZ with the leaf answer; X56 absent. The test proves the dead non-chosen at BD in a 77-choice nominal chain, the live chosen path unaffected, no Failed observation, and the full A..BZ contribution sequence; it does not prove a middle Failed at BD (a 56th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at BD (a 56th-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; no source change and no test run.
0504 then documents the seventy-eighth-choice chain with a middle Failed at BD and a live non-chosen X56: the nominal chain A->B->...->BV->BW->BX->BY->BZ->CA has CA as the leaf and X1–X78 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), and BD (the fifty-sixth choice) has BE (chosen dead) and X56 (live non-chosen); BD's pad favors BE, not X56; BD's connect to BE fails, so BD observes Failed on BE, penalizes BE's slot, and writes the local A..BD request back. BC observes BD Forwarded (1.0, not Failed); BD..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD with answer None; BE/BF/.../CA and X56 are absent; X56 is not contacted. Only BD observes Failed on BE; no upstream hop does. The test keeps the A..BD Arc clones outside, snapshots the A..BD pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. BE is a dead address, not an engine; there is no BE clone. X56 is a live non-chosen answerer; an optional X56 clone can assert no X56 contribution and no Failed observation for X56, but the response absence is the main check. The expected choices are B at A ... BD at BC, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BD's computed choice must be BE, not X56. If `route` says X56 at BD, the pad/fixed source is wrong. The X56 slot is not multiplied (X56 is not contacted), though normalization may rescale it; BD's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BD no answer; BE/BF/.../CA and X56 absent. The test proves the middle Failed at BD in a 78-choice nominal chain, the chosen-slot penalty, the live non-chosen X56 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a seventy-ninth-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BD (0503 covers the dead non-chosen at BD in a seventy-seventh-choice chain; a dead non-chosen at BD in a seventy-eighth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; no source change and no test run.
0505 then documents the seventy-ninth-choice chain with a dead non-chosen at BE and a live chosen BF: the nominal chain A->B->...->BW->BX->BY->BZ->CA->CB has CB as the leaf and X1–X79 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), and BE (the fifty-seventh choice) has BF (chosen live) and X57 (dead non-chosen); BE's pad favors BF, not X57; BE's connect to BF succeeds, so BE relays to CB and the answer propagates back. X57 is never contacted and leaves no Failed observation. BE..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB with the leaf answer; X57 is absent. The test keeps the A..CB Arc clones outside, snapshots the A..CA pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X57 is a dead address, not an engine; there is no X57 clone. BF..CB are live forwarders/leaf; X57 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X57 clone are the checks; there is no X57 observation to read. The expected choices are B at A ... CB at CA, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BE's computed choice must be BF, not X57. If `route` says X57 at BE, the pad/fixed source is wrong. The X57 slot is not multiplied (X57 is not contacted), though normalization may rescale it; BE's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..CB with the leaf answer; X57 absent. The test proves the dead non-chosen at BE in a 79-choice nominal chain, the live chosen path unaffected, no Failed observation, and the full A..CB contribution sequence; it does not prove a middle Failed at BE (a 57th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at BE (a 57th-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; no source change and no test run.
0506 then documents the eightieth-choice chain with a middle Failed at BE and a live non-chosen X57: the nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC has CC as the leaf and X1–X80 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), and BE (the fifty-seventh choice) has BF (chosen dead) and X57 (live non-chosen); BE's pad favors BF, not X57; BE's connect to BF fails, so BE observes Failed on BF, penalizes BF's slot, and writes the local A..BE request back. BD observes BE Forwarded (1.0, not Failed); BE..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE with answer None; BF/BG/.../CC and X57 are absent; X57 is not contacted. Only BE observes Failed on BF; no upstream hop does. The test keeps the A..BE Arc clones outside, snapshots the A..BE pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. BF is a dead address, not an engine; there is no BF clone. X57 is a live non-chosen answerer; an optional X57 clone can assert no X57 contribution and no Failed observation for X57, but the response absence is the main check. The expected choices are B at A ... BE at BD, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BE's computed choice must be BF, not X57. If `route` says X57 at BE, the pad/fixed source is wrong. The X57 slot is not multiplied (X57 is not contacted), though normalization may rescale it; BE's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BE no answer; BF/BG/.../CC and X57 absent. The test proves the middle Failed at BE in an 80-choice nominal chain, the chosen-slot penalty, the live non-chosen X57 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove an eighty-first-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BE (0505 covers the dead non-chosen at BE in a seventy-ninth-choice chain; a dead non-chosen at BE in an eighty-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; no source change and no test run.
0507 then documents the eighty-first-choice chain with a dead non-chosen at BG and a live chosen BH: the nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD has CD as the leaf and X1–X81 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), and BG (the fifty-ninth choice) has BH (chosen live) and X59 (dead non-chosen); BG's pad favors BH, not X59; BG's connect to BH succeeds, so BG relays to CD and the answer propagates back. X59 is never contacted and leaves no Failed observation. BG..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD with the leaf answer; X59 is absent. The test keeps the A..CD Arc clones outside, snapshots the A..CC pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X59 is a dead address, not an engine; there is no X59 clone. BH..CD are live forwarders/leaf; X59 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X59 clone are the checks; there is no X59 observation to read. The expected choices are B at A ... CD at CC, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BG's computed choice must be BH, not X59. If `route` says X59 at BG, the pad/fixed source is wrong. The X59 slot is not multiplied (X59 is not contacted), though normalization may rescale it; BG's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..CD with the leaf answer; X59 absent. The test proves the dead non-chosen at BG in an 81-choice nominal chain, the live chosen path unaffected, no Failed observation, and the full A..CD contribution sequence; it does not prove a middle Failed at BG (a 59th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at BG (a 59th-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; no source change and no test run.
0508 then documents the eighty-second-choice chain with a middle Failed at BG and a live non-chosen X59: the nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE has CE as the leaf and X1–X82 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), and BG (the fifty-ninth choice) has BH (chosen dead) and X59 (live non-chosen); BG's pad favors BH, not X59; BG's connect to BH fails, so BG observes Failed on BH, penalizes BH's slot, and writes the local A..BG request back. BF observes BG Forwarded (1.0, not Failed); BG..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG with answer None; BH/BI/.../CE and X59 are absent; X59 is not contacted. Only BG observes Failed on BH; no upstream hop does. The test keeps the A..BG Arc clones outside, snapshots the A..BG pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. BH is a dead address, not an engine; there is no BH clone. X59 is a live non-chosen answerer; an optional X59 clone can assert no X59 contribution and no Failed observation for X59, but the response absence is the main check. The expected choices are B at A ... BG at BF, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BG's computed choice must be BH, not X59. If `route` says X59 at BG, the pad/fixed source is wrong. The X59 slot is not multiplied (X59 is not contacted), though normalization may rescale it; BG's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BG no answer; BH/BI/.../CE and X59 absent. The test proves the middle Failed at BG in an 82-choice nominal chain, the chosen-slot penalty, the live non-chosen X59 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove an eighty-third-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BG (0507 covers the dead non-chosen at BG in an eighty-first-choice chain; a dead non-chosen at BG in an eighty-second-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; no source change and no test run.
0509 then documents the eighty-third-choice chain with a dead non-chosen at BI and a live chosen BJ: the nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF has CF as the leaf and X1–X83 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), and BI (the sixty-first choice) has BJ (chosen live) and X61 (dead non-chosen); BI's pad favors BJ, not X61; BI's connect to BJ succeeds, so BI relays to CF and the answer propagates back. X61 is never contacted and leaves no Failed observation. BI..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF with the leaf answer; X61 is absent. The test keeps the A..CF Arc clones outside, snapshots the A..CE pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X61 is a dead address, not an engine; there is no X61 clone. BJ..CF are live forwarders/leaf; X61 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X61 clone are the checks; there is no X61 observation to read. The expected choices are B at A ... CF at CE, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BI's computed choice must be BJ, not X61. If `route` says X61 at BI, the pad/fixed source is wrong. The X61 slot is not multiplied (X61 is not contacted), though normalization may rescale it; BI's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..CF with the leaf answer; X61 absent. The test proves the dead non-chosen at BI in an 83-choice nominal chain, the live chosen path unaffected, no Failed observation, and the full A..CF contribution sequence; it does not prove a middle Failed at BI (a 61st-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at BI (a 61st-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; no source change and no test run.
0510 then documents the eighty-fourth-choice chain with a middle Failed at BI and a live non-chosen X61: the nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG has CG as the leaf and X1–X84 non-chosen slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), and BI (the sixty-first choice) has BJ (chosen dead) and X61 (live non-chosen); BI's pad favors BJ, not X61; BI's connect to BJ fails, so BI observes Failed on BJ, penalizes BJ's slot, and writes the local A..BI request back. BH observes BI Forwarded (1.0, not Failed); BI..A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI with answer None; BJ/BK/.../CG and X61 are absent; X61 is not contacted. Only BI observes Failed on BJ; no upstream hop does. The test keeps the A..BI Arc clones outside, snapshots the A..BI pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. BJ is a dead address, not an engine; there is no BJ clone. X61 is a live non-chosen answerer; an optional X61 clone can assert no X61 contribution and no Failed observation for X61, but the response absence is the main check. The expected choices are B at A ... BI at BH, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BI's computed choice must be BJ, not X61. If `route` says X61 at BI, the pad/fixed source is wrong. The X61 slot is not multiplied (X61 is not contacted), though normalization may rescale it; BI's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BI no answer; BJ/BK/.../CG and X61 absent. The test proves the middle Failed at BI in an 84-choice nominal chain, the chosen-slot penalty, the live non-chosen X61 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove an eighty-fifth-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BI (0509 covers the dead non-chosen at BI in an eighty-third-choice chain; a dead non-chosen at BI in an eighty-fourth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; no source change and no test run.
The latest work documented the out-of-workspace `oag-brain` attention exchanger (0353), corrected the
“core” labels on findings 0348/0349/0350, whose SHAs are actually mesh and
collisions (0354), and analyzed the shared `tensor_pads` concurrent-writer
race (0355), documented the mesh transport's per-message/no-connection
authentication boundary, including the constructor-only bridge
self-reference check (0356), documented per-type replay/nonce/dedup
behavior (0357), and documented pull-merge trust and the anonymous
`AllClear` resolution marker (0358), and the responder merge's equal-
timestamp non-idempotence (0359), the unauthenticated `/sync/*` read
surface (0360), the responder inbox/claim-value read surfaces
(0361), and the anonymous search/prune plus persistence-trigger
gap (0362), and the route-search fan-out/amplification bounds
(0363), and the persistence durability/trigger contract (0364), and the core SQLite pool/migrations and atomic graph rebuild
boundary (0365), and the row-level artifact-versioning no-op shim with
Admin/CLI convert-perm call sites (0366), and the database backup/
identity-restore surface (0367), and the projector's event-to-
projection mapping/cross-event ordering (0368), and the local commit/
remote ingest transaction boundary with duplicate/fork/gap handling,
remote signature/key-orig origin checks, and the `ProjectionOutcome`
`ActorDeclared` return (0369), and the repo write layer's
insert-if-missing vs. plain-insert/foreign-key behavior, duplicate
node/edge/actor/alias no-ops, duplicate assertion/key failures, and
the missing-actor ordering dependency (0370), and the pull-only sync
apply order, 1000-event page, fork evidence without in-loop
resolution, and actor foreign-key stall/recovery conditions (0371),
and the fork lifecycle: evidence row, sticky forked flag, two pull
loops, no in-loop resolver, read-only CLI, peer-removal scope, and
rebuild exclusion (0372), and the actor API-key lifecycle:
  hash-only issuance, CLI-only management, duplicate-add rollback,
  revoke no-op/ordering semantics, ignored revoke actor id, and the
  spec/docs event-table mismatch (0373), and the actor declaration/
  proof path: local proof verification, key-derived/event-derived ids,
  INSERT OR IGNORE projection, and the presence-based mean
  `identity_assurance` signal (0374), and the actor `identity_uri`
  redaction: Admin/local tombstone, rebuild reapplication, post-redaction
  assurance drop, original URI retention in the event log/other peers,
  and repeat/unknown/admin behavior (0375), and evidence redaction and
search suppression: blank-only evidence fields/durable tombstones,
rebuild reapplication, retained evidence metadata and continued
evidence-strength contribution, the live search-only suppression
filter, and the local-only/no-distributed-erasure scope (0376),
and the batch edge-list-only PageRank authority, CLI-only
recompute, non-atomic clear/upsert cache, rebuild
non-recomputation/staleness boundary, and redaction/suppression
answer (0377), and the embedding cache/recompute path: node-text
  input, clear-then-embed non-atomic recompute, CLI-only command,
  rebuild non-recompute, semantic query path without
  suppression/provider checks/offset-cursor, and the provider/model
  mismatch and redaction/suppression boundaries (0378), and the keyword search
  contract: sanitize/FTS5 rank, offset vs cursor pagination, the node-id cursor
  boundary and stale/reorder limits, the full-page next-cursor heuristic, the
  trigger-maintained FTS index across rebuild, suppression/redaction survival,
  the evidence-FTS consumer gap, and the semantic/keyword surface asymmetry (0379),
  plus the correction of 0379's false spec/07 evidence-FTS attribution (spec/07 has
  no evidence mention) and the search-suppression lifecycle: the no-FK overlay,
  idempotent insert/delete and no-op unsuppress, the no-join audit list, rebuild/recompute
  survival, local-only Admin-gated CLI/API/MCP surfaces, the `--force` asymmetry, the
  combined list, and the maintained-but-unqueried evidence FTS (0380), plus the durable
  operator/fork table set audit: the FK/no-FK invariants tied to the rebuild treatment
  of `events` versus `actors`/`nodes`/peers, the clear-list exclusion, the replay/reapply
  order, the tombstone-count semantics (not rows changed), the ignored reapply boolean,
  the operator-vs-ingest writer contrast, the irreversible/reversible and `--force`
  asymmetry, the combined operator list versus the separate `oag peer forks` viewer, and
  the evidence-FTS boundary (0381), plus the fork resolver/merge gap: the durable
  `peer_forks` evidence with both ids and the incoming signed JSON, the sticky
  `peers.forked` flag, the parked origin head, the default-retry/positive-trust-
  refusal behavior, the read-only `oag peer forks`/`peer list`/`peer remove`
  surface, the absence of any accept/merge/resolver command or API/MCP path, the
  data a resolver would need, and the indefinite-stuck/hidden-state consequence
  (0382), plus the evidence-FTS intended-use/no-search-path conclusion: the evidence
  table and FTS external-content/triggers, the absence of any `evidence_fts` query
  (only `nodes_fts` MATCH queries), relational evidence reads by assertion id or
  node traversal across API/CLI/MCP/human, no full-text evidence search, the other
  five repositories’ no hits, the redaction/rebuild trigger maintenance, and the
  intended use still Unknown (0383), plus the evidence retrieval traversal/coverage:
  `find_sources`’ OR edge/assertion/evidence traversal and `list_evidence`’s direct read,
  no status/order/dedup, the flat Evidence list with assertion id but no edge/node
  context, the API/MCP/CLI/human differing context (flat sources vs
  assertion+observations/disputes/retractions vs CLI assertion+evidence only),
  suppression/redaction non-filtering, self-loop-once, the projection/event-log
  coverage boundary, and fork-evidence separation (0384), plus the evidence-redaction
  visibility gap: the separate Admin-only `redactions` tombstone keyed by the evidence
  event id and FK-to-events, no join/redacted flag in evidence reads, NULL
  title/excerpt indistinguishable from never-textual evidence, the Admin vs graph:read
  authorization asymmetry, the already-NULL-text tombstone edge, search-only
  suppression that does not hide evidence reads, and the evidence-FTS no-query
  boundary (0385), plus the redaction/suppression authorization/visibility matrix: the
  Permission/AuthContext/auth primitives, Admin mutation/list vs graph:read
  evidence/actor/search, the evidence/actor read no-tombstone/no-flag responses, the
  search-only suppression, the CLI synthetic/local vs API/MCP real bearer distinction,
  `--force` vs Admin, the combined redact list, the actor identity_uri parity, and the
  remaining policy Unknowns (0386), plus the actor-specific redaction read/assurance
  parity: the actor redaction Admin/transaction/tombstone/rebuild/no-FK/reapply and
  tombstone-list count, `get_actor` no-join/no-flag read, the presence-only assurance
  1.0 -> 0.7 / 0.3 -> 0.0 drops, the mean (not max) edge aggregation and on-demand/no
  stored assurance, the `redact list` composition and Admin/graph:read split, local-only/
  original-URI retention, and the already-NULL-URI edge (0387), plus the --force/Admin
  policy and human ?key= exposure: the CLI --force+synthetic Admin vs API/MCP real
  Admin/no --force, the Admin security boundary and --force muscle-memory guard, the
  human ?key=/authenticate_query graph:read path and link key propagation, the human
  no-redaction-actions/no-redactions-list route, the human rendering of redacted
  evidence/actor objects with NULL fields/no tombstone/flag, the separate
  unauthenticated /ipfs-site routes, and the remaining --force/key-exposure policy
  Unknowns (0388), plus the redact-list/actor-assurance exposure and human ?key=
  replacement policy: the Admin combined list (evidence/suppressed/actor tombstones,
  no assurance), the actor tombstone fields/no redacted-status flag, the
  presence-only/on-demand assurance and mean edge aggregation, the
  actor-read/edge-corroboration exposure asymmetry (assurance only in edge
  corroboration), the human ?key=/GraphRead path and link key propagation, the no
  session/cookie/POST path, the human no-redaction/no-list/no-assurance route, the
  NULL/no-flag evidence rendering, the separate /ipfs-site routes, and the remaining
  exposure/replacement Unknowns (0389). `0390` records the cross-repository dependency
  boundaries: mesh/imagination's git-pinned base core/crypto/storage links and one-shot
  peer/tensor-pad reads (with base-migration side effects) versus the confirmed
  non-connections for oag-listend and oag-collisions (no OAG dependency/import), no
  event-log reads at runtime, data-roads no implementation, and oag-listend's test-only
  CONNECT tunnel. `0391` records the example-only oag-collisions ranking and ordering
  experiments: EXP-024's prefix-vs-Hamming inversion/candidate/top-1 measurement and
  EXP-008's unigram order invariance versus bigram order sensitivity, with the
  `collide_by_hamming`/`collide_text` library paths and the recorded (not executed)
  EXPERIMENTS.md tables. `0392` records the multi-probe API and EXP-025 example: the normal
  prefix ladder plus perturbed length-8 buckets, the absence of a shared-bits re-filter,
  the 57/65/93 probe counts, the 62/118/143 near and 1/5/22 unrelated found counts, the
  per-distance table, and the 1-flip recommendation, with the example recorded rather than
  executed. `0393` records the domain-separated `simhash_with_domain` primitive and the
  EXP-026 `dual_hash.rs` experiment: two domains over the same 160 near/160 unrelated corpus,
  recorded A 117/160, B 36/160, union 121/160, unrelated 0/160, and the 2.5-point union gain
  and 50-point hash spread, as an experiment rather than a memory benchmark or an execution.
  `0394` records the base-document recall experiment and EXP-027: 24 bases x 24 variants at
  a 32-token edit, standard/1-flip/2-flip predicates, near-zero bit positions, and the
  recorded 20.8/50.0/95.8, 66.7/91.7/100, and 91.7/100/100 min/median/max with
  4.2/2.5/0.7 variant standard deviations, concluding base-dependent recall and multi-probe
  stabilization. The example is recorded, not executed. `0395` records the
  sensitivity example and EXP-007: 10..800 tokens against 1..64 edits (capped at
  half the document, 8 seeds), the ~19.5-bit unrelated noise floor, sensitivity
  falling with unit count (800 units: 0.5 bits at e=1, 7.8 at e=64), and the
  e2/e4 ranking gap collapsing from 5.1 bits at 10 units to 0.1 at 800; the
  record concludes a ranking window, not a detection window. The same file's
  fixed-50-budget/budget-sweep (EXP-014) and stride-vs-shuffle (EXP-015) panels
  show the unit-count constraint is bypassable by a fixed budget and the stride's
  structural step function. All recorded, not executed. `0396` records the
  prefix-level trade-off and EXP-004: `ranking_tradeoff.rs` builds a 200-token
  corpus with 60 requested variants (capped by `words/4+1` to 51 documents),
  indexes at 64/32/16/8 levels, and reports top-1, top ties, distinct bucket
  keys, and entry ratios; the record shows 32 levels is the fewest without a
  tie (16/8 tied) while 60/20/8 tokens have no working level count, and the
  default stays 64. The same file contains later panels for EXP-012/013/016/
  017/019-022; recorded, not executed. `0397` documents the three budgeted tokenizers
  (`WordsBudget` stride, `WordsShuffledBudget` seeded shuffle, `WordsWindowBudget`
  overlapping windows) and the later panels: the stride/shuffle/window semantics, the
  budget's effect on returned units but not transient allocation or index buckets, the
  EXP-016 stride-versus-window table, the EXP-017/018 rates (35.4/40.6/86.5%) and widths
  (40.7/86.5/97.2/95.4%), the example's EXP-019 versus the record's EXP-020 heading gap
  and the budget-200 peak table, and the EXP-021/022 withdrawal of a constant optimal
  budget fraction. The width-3 jump is read as the stride-4 gap closing, and the
  budget-200 plateau is budgets 200-265; both are inferred from the stride formula. All
  recorded, not executed; no example/test/server/migration/client was run. It names
  `distribution.rs`/EXP-023 as next. `0398` documents `distribution.rs` and EXP-023:
  the 10..200 fine budget grid, 100 pseudo-random positions x 5 seeds, the stride
  helper, the margin histogram, the residue table at budget 100, and the edit-length
  panel. The record shows the rate is a stride step function (same-stride budgets
  identical; 8 of 19 adjacent pairs exceed their combined Wilson half-widths), the
  2-token blind-spot fraction `(stride - window - 1) / stride` (50% at stride 8), and
  a margin growing with edit length (1.12 bits at 1 token to 4.06 at 16) while
  detection saturates (56.8% to 99.2%). The record's "62.2% of detections" is a
  denominator error: 62.2% is of all trials, or 73.9% of the 84.2% detections. The
  finding names the EXP-023/EXP-024 ranking join as next. `0399` joins the 0398 margin
  distribution with the 0391 ranking inversion: the 1-2-bit margin is a
  detection-confidence signal, not the ranking key. `collide` searches prefixes
  8..=64, returns the longest shared prefix and full-hash Hamming distance, and
  sorts by prefix; `collide_by_hamming` re-sorts the same 62 candidates by Hamming;
  `collide_multi_probe` widens the candidate set with perturbed 8-bit prefixes but
  does not re-apply the 8-bit floor. EXP-024 records +0.916 vs -0.443 Spearman,
  22.3% inversion among 10,409 pairs (29.7% among 62 candidates), 62/160 candidates
  (61% excluded), and a top-1 that is 4-token under prefix vs 2-token under Hamming.
  The finding names the multi-probe recall frontier as next. All recorded, not executed;
  no example/test/server/migration/client was run. `0400` documents the multi-probe
  frontier from 0392/0399: the standard 57-bucket ladder plus perturbed 8-bit prefixes
  (65 for 1 flip, 93 for 2) sorted by Hamming but not re-filtered by the 8-bit floor;
  62/118/143 near finds and 1/5/22 unrelated hits; 14 vs 3.9 near-per-unrelated against
  standard (25/17 ≈ 1.5 marginal over 1-flip); 1-flip recovers every 2/4/8 variant and
  18/20 at 16; 256 tokens remains 15/20 with 2 flips. The example counts all returned ids
  and does not filter by `shared_bits`. All recorded, not executed; no
  example/test/server/migration/client was run. `0401` documents the imagination
  TCP serving loop and pad gather: one message per 4-byte JSON frame with a 16 MiB
  cap, a pre-accept connection semaphore, 30s inbound/upstream timeouts, the
  engine contribution/resolver/route path, direct-TCP forwarding with
  `Answered`/`Forwarded`/`Failed` observation, the local-pad response to
  `PadRequest` (the requested `pad_id` is ignored and the gather sends an empty
  one), the 32-way all-or-nothing `gather_file_with`, and the fact that the
  engine handle/resolver is not wrapped in a `Limits` timeout. It also records
  the TCP-only forwarding scope and the `pad_id` seam. Source inspection only;
  no server/node/test/client was run. `0402` documents target inference and the
  resolver chain: `Target::infer` maps URL/CID/peer prefixes to `Url`/`Cid`/
  `Peer`, other strings to `Query`, and non-strings to `Other`, but never
  `Target::Store`; the example composes `LocalResolver`, `StoreResolver`,
  `UrlResolver`, `CidResolver`, and `PeerResolver`, yet the store arms are
  unreachable through the engine's infer path. `UrlResolver` answers HTTP
  errors as status JSON with no explicit timeout; `CidResolver` trusts gateway
  bytes without CID verification; `PeerResolver` calls `fetch` and drops the
  receipt that `HttpPeerFetcher` can return and `verify_receipt` can check. The
  verifier and signed request exist but are not wired into the normal resolver
  path. Source inspection only; no resolver/network/test/server/client was run.
  `0403` documents the transfer receipt wiring: the base `oag-api`/`oag-cli`
  path is complete and wired (`fetch_and_verify` -> full `verify_receipt` ->
  `record_transfer`; server route -> verify/rate-limit/fetch-or-relay -> build
  receipt -> record -> response), while imagination's `HttpPeerFetcher`/
  `PeerResolver` is a local, unwired clone that drops the receipt, cannot
  relay, and has a local verifier that checks only client nonce, content hash,
  and signature under a caller-supplied key (no CID binding, no mutual
  `receipt_hash`, no clock skew, no peer-ID/key pairing). The imagination crate
  does not depend on `oag-api` or implement the base route; the base path is
  the only wired full verification. The typed `Target::Store` path remains
  unreachable through `Target::infer`; direct construction is a test/example
  convenience. Source inspection only; no transfer, resolver, test, server, or
  client was run. `0404` documents the imagination dream log: `Engine::handle`
  records only answered requests as clones in a per-engine FIFO with
  1,000-entry and 8 MiB serialized-size caps; `record` caches the serialized
  size and evicts the oldest until both caps hold, and a single entry larger
  than the byte cap is evicted entirely, leaving the log empty. The log is not
  routing or pad state. The record point is after the node's contribution and
  resolver answer; the hop-budget check is after the resolver, so an answer at
  the budget is recorded while an unfulfilled over-budget request is not.
  Queries are `dreams()`/`for_target` (exact JSON target equality)/
  `for_node` (any contribution node ID)/`last`, plus counts and bytes; there
  is no ID/time/answer query, no persistence, and no wire/API dream query. The
  log stores the resolved answer and contribution chain, not a transfer
  receipt. Source inspection only; no test, server, or client was run.
  `0405` documents the datapad split/attach/gather/reconstruct library:
  `DEFAULT_SHARD_COUNT` is 1,000; `split` rejects 0, uses
  `len.div_ceil(count).max(1)`, chunks, pads to exactly the requested count
  with empty tail shards, and returns a manifest with the blake3 file ID, the
  ceiling shard size, and default `pad-0..` IDs; `split_to_pads` substitutes
  the supplied pad IDs; `gather` maps pad IDs to pads, walks them in manifest
  order, clones shards, and returns `CountMismatch` with `actual` set to the
  manifest index for a missing pad or shard; `reconstruct` checks the count,
  sorts by index, rejects gaps/duplicates with `OutOfOrder`, concatenates,
  and checks the blake3 hash against `file_id`, never using `shard_size`. The
  library is not erasure coding or redundancy; the socket's 32-way
  all-or-nothing fan-out is 0401. Source inspection only; no
  split/gather/reconstruct/socket/test was run. `0406` documents the
  contribution randomness sources: `Engine::handle` draws each 32-byte
  contribution from a `RandomSource`; the default is `SoftwareRandom` via
  `Engine::new`/`NodeAdapter::load`. `MixedSource<F>` always draws a software
  candidate, uses only `candidate[0] as f32 / 255.0` and a strict `<` against
  the clamped `random_probability` to choose the candidate or a caller
  `real_data` closure, and falls back to the candidate when the closure
  returns `None`; the choice is a 256-bin approximation (at 1.0 one first-byte
  value still takes the real-data branch; at 0.0 it always asks real data).
  `HardwareRandom` is a software-fallback placeholder; `DeviceRandom` reads
  exactly 32 bytes from a path (default `/dev/hwrng`) and falls back to
  software on any open/read/short-read failure, with no log/retry. The
  mixed/hardware/device sources are exported and tested but not the default
  node path; the convergence example uses a custom `CounterSource`. Source
  inspection only; no source/engine/example/test was run. `0407` documents
  the pad-learning path: `Engine::handle` routes only; `observe_hop` is the
  learning call. For a known neighbor, `Answered` multiplies the slot by
  `exp(HOP_STEP)`, `Forwarded` does nothing, `Failed` multiplies by
  `exp(-HOP_STEP)` (`HOP_STEP=0.1`), then the pad is normalized to mean 1.0
  and the first `neighbors.len()` slots are floored at 1% of their mean and
  renormalized. The floor is on the stored pad, caps the max/min ratio at
  about `neighbours / 0.01`, and bounds recovery at `ln(ratio)/0.1`
  decisions; source tests measure a <=400 ratio for three neighbours after
  1,000 cycles and recovery <=200 for four neighbours (analytic ~60; the
  convergence example records 1,061 pre-floor and ~69 post-floor). `route`
  is a deterministic BLAKE3-seeded weighted choice over the first neighbor
  slots with its own 1% / 1e-12 floor and does not modify the pad;
  `reinforce` is additive, out-of-range ignored, no normalization/floor, and
  the convergence `--no-signal` control uses it to reproduce the old
  rich-get-richer ~96% behavior; the signal path uses `observe_hop`.
  `combine_pads` adds element-wise, no normalization, truncates to the shorter
  length. Source inspection only; no engine/example/test was run. `0408`
  documents the alternate carriers: `ProxiedTransport` tunnels the framed
  JSON through an HTTP CONNECT proxy (status line 200, then
  `write_message`/`read_message`); `HttpIpfsPublisher` POSTs a multipart
  `file`/`message` part to `<api>/api/v0/add` and returns `Hash`;
  `PublishingIpfsTransport` publishes and answers `{"cid":...}` while
  ignoring the destination; `IpfsTransport` treats the address as a CID,
  fetches through a `CidFetcher`, and parses the bytes as a `Message`;
  `HttpTransport` POSTs JSON to `<address>/oag-imagination/v1/message`;
  `UdpTransport`/`serve_udp_on` do one JSON datagram in/out with
  `MAX_DATAGRAM_BYTES` 65,507, drop unparseable datagrams, handle only
  `Message::Request`, ignore the `HandleOutcome`, and send the mutated
  request back (local answers only, no routed forwarding, no pad requests);
  `ReticulumCarrier` is a trait seam with no implementation. The UDP server
  has no TCP-style limits/timeouts. Source inspection only; no
  carrier/proxy/IPFS/UDP/test was run. `0409` documents the node read
  adapter: `NodeAdapter::load` opens the oag pool with `open_pool` (base
  migrations only), acquires one connection, reads this node's pad from
  `tensor_pads` (missing -> empty `Vec<f32>`), lists peers, skips self and
  peers with no address, takes each peer's first address, and builds
  `Engine::with_source(hex(node_peer_id), pad, neighbors, SoftwareRandom)`
  with shard `None`. It writes no pad/peer rows, adds no migrations, and
  returns only the engine; the pool/connection drop, so it is a one-shot
  snapshot, not a subscription. A missing pad with neighbors is
  zero-filled to the neighbor count by `with_source`; the tests cover a
  loaded pad/one address and missing-pad/self/no-address, but not
  missing-pad-with-neighbors. Acquire errors become
  `NodeError::Sqlx(String)`, query/open errors `NodeError::Storage`; no
  retries/timeouts/address validation/sorting. Source inspection only; no
  database/pool/engine/test was run. `0410` documents the full file gather:
  `gather_file_with` sends one empty-pad-id `PadRequest` per node over
  `Arc<dyn Transport>` with a 32-permit semaphore and a `JoinSet`; each task
  maps semaphore/transport/join errors to `DataPadError::Transport`, accepts
  only `Message::PadResponse` (else `NotAPad`), and collects pads in
  completion order; `datapad::gather` selects by manifest `pad_ids`, then
  `datapad::reconstruct` applies count/order/hash checks. The first failing
  completion returns immediately; the `JoinSet` drop abandons the remaining
  tasks (Tokio behavior, Inferred), so the result is all-or-nothing and no
  partial file escapes. The requests do not use manifest pad IDs (the server
  returns the local pad and the manifest selects), nodes are not
  deduplicated, the semaphore bounds concurrency not total tasks, and there
  is no outer gather timeout. `gather_file` is the `TcpTransport` wrapper.
  Source inspection only; no gather/transport/node/test was run. `0411`
  documents the separate Reticulum adapter: `oag-imagination-reticulum`
  derives a Reticulum identity from a seed string, connects a `TcpClient`
  to an uplink, and holds an announce receiver; sends serialize, wait for
  the destination announce (30s), link activation (15s), frame JSON +
  4-byte length (8 MiB max) in 1400-byte chunks, and wait up to 15s for a
  reassembled reply; `ReticulumCarrier::send` maps every error to `None`
  and `Transport::send` maps that to a generic `TimedOut` io error.
  `serve`/`serve_on` announce every 5s, keep a per-link `Reassembler`, and
  answer only `Message::Request` by locking the engine, calling
  `engine.handle` in place, and sending the mutated request back; they do
  not forward `RouteTo`, relay, gather, or persist. `local_address(seed)`
  recomputes the identity because the transport does not store the seed; a
  different seed yields a different address. The loopback test and the
  test-only TCP `integration.rs` are inspected, not executed. Source
  inspection only; no Reticulum/engine/test was run. `0412` documents the
  example composition and absent production wiring: the imagination repo has
  no binary; `examples/node.rs` is the only application-level node
  composition. It takes `<oag.sqlite> <node-peer-id-hex> <listen-addr>`,
  hex-decodes the peer ID, loads the 0409 adapter, builds a five-resolver
  `CompositeResolver` in order Local (empty), Store (in-memory), Url, Cid
  (`HttpGatewayFetcher` to hardcoded `https://ipfs.io`), and Peer
  (`HttpPeerFetcher` with a fresh `oag_crypto::PeerIdentity::generate()` per
  run), logs to stderr, and calls TCP `socket::serve` forever. The comments'
  "assembled from the resolvers the node happens to have" overstate the
  code: the list is hardcoded, the store is not the oag store, and the peer
  path uses `fetch` (no receipt verification). No Reticulum seed/uplink,
  gather path, persistence, custom source/shard, graceful shutdown, or
  metrics. The Reticulum crate has no example/binary (loopback test only);
  `integration.rs` is test-only TCP. Source inspection only; no
  example/engine/database/resolver/server/client was run. `0413`
  documents the TCP 3-node chain: `integration.rs:70-139` (test-only) builds
  in-memory `node-a`/`node-b`/`node-c` engines (C zero pad/no neighbors and
  a resolver answering `answer-from-c`; A/B 32-slot pads with one neighbor
  and `None` resolvers), serves them with `serve_on` (default
  30s/30s/1024), sleeps 50ms, sends one request to A, and asserts the answer
  and exactly contributions in order A/B/C. A/B/C each append a contribution,
  resolve or route via `Engine::handle` (resolver before
  `MAX_ROUTE_HOPS`, no reinforcement), and the TCP server's
  `forward_and_observe` opens a new connection per hop, classifies `Answered`
  when the upstream response has an answer else `Forwarded` (a
  `NoRoute`/`TooManyHops` unanswered response is relayed as `Forwarded`, not
  `Failed`), observes the hop, and relays; connect/write/read failure
  observes `Failed` and writes the original request back unanswered. It
  exercises the in-memory chain and relay, not the
  adapter/storage/Reticulum/gather/pad-learning effect/failure paths; the
  companion full-stack test covers the adapter/storage read and a
  single-node answer. The 50ms sleep is not a readiness barrier; handles are
  aborted, not joined. Source inspection only; no test/engine/server/client/
  database was run. `0414` documents the refusal paths: `NoRoute` (empty
  neighbor list), `TooManyHops` (64-contribution forwarding budget checked
  after the resolver), and a failed forward (`forward_and_observe`
  connect/write/read/non-Request failure) have no distinct wire status.
  `Request` has only id/target/payload/contributions/answer;
  `NoRoute`/`TooManyHops` are written back as `Request` with `answer: None`
  and the contributions so far, and a failed forward writes the local
  request back. `send`/`send_with` return that `Request` on I/O success; the
  caller must check `answer.is_none()`, and the response cannot distinguish
  the refusal reasons. The engine budget tests cover near-limit RouteTo,
  at-limit TooManyHops with 64 contributions, and an answerable long chain;
  the TCP 3-node chain uses 3 hops and never refuses. `forward_and_observe`
  observes Failed on failure (no relay) and Forwarded for a relayed
  unanswered response (no pad change), relays it; the client-relay and
  non-route writes are ignored, so a client write failure can drop the
  connection. Source inspection only; no engine/test/server/client/database
  was run. `0415` documents the unreachable-next-hop test:
  `socket.rs:798-837` (test-only) drops a listener to get a closed port,
  builds `node-a` with a `[1.0; PAD_DIM]` pad and one dead neighbor, a
  `None` resolver, default limits, a 50ms startup sleep, and a 5s client
  timeout; it asserts the response has `answer: None`, exactly one
  contribution `node-a`, and no hang. The path is A appends/resolves
  None/routes to the dead neighbor, `forward_and_observe` connect is
  refused and observes `Failed`, `serve_on` writes the local request back.
  The test proves the refused-connect no-hang/local-unanswered behavior but
  does not inspect the engine's pad, so the `Failed` penalty is code
  behavior, not asserted; it does not cover write/read/non-Request/
  client-relay failures or relayed `NoRoute`/`TooManyHops` propagation. The
  2-node successful chain test (`:679-711`) asserts the answer and 2
  contributions without pads. No inspected example/test defines a general
  `answer: None` retry/fallback/typed-refusal policy. Source inspection
  only; no test/engine/server/client/database was run. `0416` documents pad
  learning under TCP forwarding: the only TCP-path pad mutation is
  `forward_and_observe` -> `Engine::observe_hop`. From the tests' uniform
  32-slot pad of 1.0, one Answered hop leaves the chosen slot at ~1.10155
  and the other 31 at ~0.99672 (ratio exp(0.1)); one Failed hop leaves
  ~0.90754/~1.00298 (ratio exp(-0.1)); the floor (0.01) does not bind. The
  3-node chain: A observes B as Answered and B observes C as Answered; C
  doesn't observe its own answer and its zero pad isn't updated. The
  unreachable test: A observes the refused connect as Failed. The tests
  assert only the answer/contributions and move the engines into spawned
  tasks, so the pads/observations are not asserted; the 0407 unit
  tests/convergence example cover the math/recovery, not the TCP relay's
  outcome choice. A pad-inspection test would need a kept engine
  handle/callback or a second request. The pad is updated before the
  client-relay write, so a client write failure still leaves the
  observation. Source inspection only; no engine/test/server/client/database
  was run; the arithmetic is derived, not executed. `0417` documents the
  imagination client API contract: `send`/`send_with` return
  `Ok(Message::Request)` for any request response, including
  `answer: None`; only a non-Request/transport/JSON/16 MiB error is Err.
  The Reticulum crate has `ReticulumCarrier::send` -> Option (any error ->
  None) and `Transport::send` -> generic TimedOut io error. The repo's
  client call sites are tests: integration full-stack/3-node, socket
  2-node/full-server/unreachable/IPFS-publish/HTTP/tunnel/UDP/custom assert
  Some or None/ID as appropriate; the full-server test checks only
  is_ok/elapsed; the IPFS retrieve test checks the request ID, not the
  answer; the Reticulum success test retries at the test level and asserts
  None for unknown/bad destination. No example/production client implements
  a retry/fallback/typed-refusal policy; `node.rs` is a server and
  `convergence.rs` is an engine-direct learning loop. The base transfer
  client has a different receipt/--out contract (0403). A client must add
  the policy; `answer: None` is ambiguous among NoRoute/TooManyHops/failed
  forward/relayed dead end, with contributions the only metadata. Source
  inspection only; no client/engine/test was run. `0418` documents the
  proposed pad-inspection test: no source test reads `engine.pad` after a
  real TCP forward; the current TCP tests move the `Arc<Mutex<Engine>>`
  into `serve_on` and keep only the response. Proposed test-only design:
  keep `Arc` clones outside, snapshot the pad, send, read after the
  response; assert the 0416 one-hop values for Answered (chosen/other
  ~exp(0.1), ~1.10155/~0.99672), Failed (~exp(-0.1), ~0.90754/~1.00298),
  and Forwarded (1.0 multiplier, effectively unchanged on an already
  normalized/floored pad); 3-node must show A/B gaining and C unchanged;
  the Forwarded scenario needs a downstream that refuses (empty
  neighbors/`None` resolver) so the upstream observes `Forwarded`, not a
  dead connect. Proposed, not present; the source repo is not modified and
  no test was run. 0407 unit tests/convergence cover the arithmetic/
  recovery directly. `0419` documents the typed-refusal model: the base
  transfer has a typed success/receipt and two-sided record (client
  verifies content/receipt/identity/expected server, records, returns
  `VerifiedFetch`; CLI writes `--out` only after success; server records
  before responding; non-success HTTP is `TransferError::Internal` with
  status/body, not the server's typed variants; the receipt has no
  status/reason/route; the write is a direct `std::fs::write`, not
  temp+rename). The engine has `answer: Option<Value>`, an internal
  `HandleOutcome` (`NoRoute`/`TooManyHops`), and `send_with` returns the
  request even when `answer: None`; `forward_and_observe` classifies
  `Answered`/`Forwarded`/`Failed`, but the wire has no refusal status. A
  client cannot tell origin `NoRoute`, origin forward failure, relayed
  `NoRoute`/`TooManyHops`, a failed forward after upstream hops, or a
  64-contribution budget stop. Proposed, not implemented: a distinct
  response/enum or response envelope with a reason taxonomy, a
  transport/client contract returning it, and a separate decision on
  durable refusal logging; the base receipt is a success-only content
  proof, and the engine's only dream log is answered-only/in-memory. The
  base record can outlive a client rejection; the engine has no equivalent
  refusal record. Proposed model, no source change; no client/engine/test
  was run. `0420` documents the multi-neighbor TCP pad/route test:
  `Engine::handle` computes the seed from its own contribution and calls
  `route` with the pre-forward pad; `route` (`engine.rs:259-294`) reads
  the first `neighbors.len()` slots, clamps negatives, floors relative to
  their mean, hashes `ROUTE_DOMAIN || seed`, and walks the cumulative
  weights. `forward_and_observe` (`socket.rs:617-654`) classifies the
  chosen next hop as `Answered`/`Forwarded`/`Failed`; `observe_hop`
  (`:571-584`) multiplies only the chosen slot, then normalizes/floors
  the whole pad. Current tests have one neighbor per relevant node
  (2-node `socket.rs:679-711`, 3-node `integration.rs:70-139`,
  unreachable `socket.rs:798-837`), and 0418 is one-neighbor; none
  asserts which neighbor was chosen or that the non-chosen neighbor was
  not contacted. Proposed, test-only design: keep the 0418 outer
  `Arc`/snapshot/read-after-response pattern; use a fixed `RandomSource`
  (the trait is public at `source.rs:15-18`; the example's
  `CounterSource` is the same idea) or compute the expected choice with
  `route` from the pre-send pad and the origin contribution's chain
  value. Four scenarios: A chooses between answerers B/D (B wins, D not
  contacted, B slot gains exp(0.1)); A chooses a forwarder B to answerer
  C (A/B/C, both choices asserted, D not contacted); A chooses a
  forwarder B whose downstream C refuses `NoRoute` (A/B answer None, A
  and B see `Forwarded` and are effectively unchanged on an already
  normalized/floored pad, D not contacted); A chooses a dead B while D
  is alive (response one contribution A/None, B slot gains exp(-0.1),
  D not contacted). Assert the first two slots are routing and the rest
  padding; assert the chosen/other ratio and mean, not the non-chosen
  slot's absolute pre-send value (normalization can rescale it); use
  f32-relative tolerance; keep the `Arc` clones outside and read after
  `send` returns; the 50ms sleep is not a readiness barrier. Proposed,
  not present; the source repo is not modified and no test was run.
  `0421` documents the multi-hop multi-choice pad/route test: 0420
  extended to two multi-choice nodes, A choosing between B/D and B
  choosing between C/E, with C/E leaves and D a non-chosen neighbor at
  A. The 3-node `integration.rs:70-139` has one neighbor per node, so it
  cannot distinguish the pad's choice from the only option. Proposed,
  test-only design: keep A and B `Arc<Mutex<Engine>>` clones outside
  `serve_on`, snapshot both pre-forward pads, and compute the expected
  choices with `route` from the pre-forward pads and the relevant
  contribution chain values (A's seed is A's own contribution, first in
  the response; B's is B's own, second). Fixed `RandomSource` values make
  the seeds reproducible; choose/verify the pads so the expected choices
  are B at A and C at B. Scenarios: (1) 2x2 Answered — A->B, B->C, C
  answers, E/D not chosen; response A/B/C, A/B chosen slots gain
  exp(0.1), D/E not contacted; (2) 2x2 Forwarded at the second hop — C
  has no neighbors/`None` resolver and returns `NoRoute`; B observes C
  `Forwarded` (1.0), relays unanswered to A, and A observes B `Forwarded`
  (1.0); response A/B answer None; D/E not contacted; chosen slots ~1.0
  on the already normalized/floored pad; (3) 2x2 Failed at the second hop
  — C dead; B observes `Failed` on C and penalizes C's slot by exp(-0.1),
  writes the local B request back unanswered; A reads an unanswered
  `Message::Request` and classifies B `Forwarded` (1.0), not Failed;
  response A/B answer None; B's ratio ~exp(-0.1), A's ~1.0; D/E not
  contacted. The failure asymmetry is the point: B observes the failed
  connect; A sees a forwarded unanswered response. Assert the first two
  slots at each node are routing and the rest padding; assert the
  chosen/other ratio and mean, not the non-chosen slot's absolute
  pre-send value (normalization can rescale it); f32-relative tolerance;
  the 50ms sleep is not a readiness barrier. Proposed, not present; the
  source repo is not modified and no test was run.
  `0422` documents the concrete typed-refusal client design: the engine
  client currently returns `Ok(Request)` even when `answer: None`;
  `HandleOutcome` (`NoRoute`/`TooManyHops`) and the carrier's
  `Forwarded`/`Failed` are internal and not on the wire. The base
  transfer has `TransferError`/status mapping and `VerifiedFetch`, but
  `fetch_and_verify` collapses non-success HTTP into `Internal`, and its
  receipt is a content/immediate-server proof with no
  status/reason/route. Proposed design: an `Outcome` enum (`Answered` vs
  `Refused` with `NoRoute`, `TooManyHops`, `ForwardFailed` with
  hop/kind, `Relayed` with inner reason/path, optional `Timeout`/
  `Internal`), an additive `send_typed` returning
  `Result<Outcome, TransportError>` (or a single error enum with a clear
  `Refused` variant), and a versioned response envelope (e.g.
  `Message::Response(TypedResponse)`) carrying `request_id`,
  outcome/reason, contributions, and optional origin/hop detail; the old
  `Message::Request`/`send_with` path remains for compatibility. The
  server must attach the final outcome; an intermediate relays the inner
  reason (optionally `Relayed` with `via`) while its pad observation
  stays `Forwarded` for a relayed refusal or `Failed` for a forward
  failure. The pad observation and client reason must stay separate: a
  relayed `NoRoute` is still a `Forwarded` hop (no pad change), and a
  failed connect is `Failed` at the node that attempted it. A `Timeout`
  reason needs a defined deadline scope; the current source has
  per-connection/per-hop timeouts, not an overall request deadline.
  Client policy (retry/fallback/logging) is application-level; the
  engine client only has an origin address, so fallback needs a
  higher-level registry/router, and the base transfer client also has no
  retry/fallback. Durability/observability is a separate choice: the
  answered-only/in-memory `DreamLog` would need extension or a new log if
  refusals are recorded; the base transfer's two-sided graph records are
  not required for a typed refusal. Proposed test matrix: origin
  `NoRoute`, `TooManyHops`, origin `ForwardFailed`, relayed
  `NoRoute`/`TooManyHops`, second-hop `ForwardFailed` (the attempting
  node gets `ForwardFailed` and penalizes its hop; the origin relays the
  inner reason), transport/protocol error (`Err`, not `Refused`), and a
  compatibility check that the old `send_with`/wire path still returns
  the current `Request` shape. The 0414/0415/0417 tests currently assert
  `answer: None`/contributions; a typed design would add reason
  assertions. Proposed, not present; the source repo is not modified and
  no test was run.
  `0423` documents the longer multi-hop multi-choice pad/route test:
  0420 covered one choice and 0421 a 2x2; 0423 extends to A choosing
  B/D, B choosing C/E, and C choosing F/G, with F/G leaves and D/E
  non-chosen answerers. Proposed, test-only design: keep A/B/C
  `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshot all three
  pre-forward pads, send one request, read all three after `send`
  returns, then abort. Expected choices are computed with `route` from
  the pre-forward pads and the contribution chain values (A's seed is
  A's own contribution, first; B's second; C's third); fixed
  `RandomSource` values make the seeds reproducible, and the
  pads/fixed sources should be chosen/verified so the expected choices
  are B at A, C at B, and F at C. Scenarios: (1) three-choice Answered —
  A->B, B->C, C->F, F answers; G answers but is not chosen; D/E
  non-chosen; response A/B/C/F, answer F; A/B/C chosen slots gain
  exp(0.1); D/E/G not contacted; chosen/other ratios ~exp(0.1), means
  ~1.0. (2) three-choice Forwarded at the last choice — F has no
  neighbors/`None` resolver and returns `NoRoute`; G answers but is not
  chosen; F relays unanswered to C; C observes F `Forwarded` (1.0),
  relays to B; B observes C `Forwarded` (1.0); B relays to A; A observes
  B `Forwarded` (1.0); response A/B/C/F with no answer (F's contribution
  is present because F refused); D/E/G not contacted; all chosen/other
  ratios ~1.0 on the already normalized/floored pad. (3) three-choice
  Failed at the last choice — F dead; C's connect to F fails, so C
  observes `Failed` on F, penalizes F's slot by exp(-0.1), and writes
  the local A/B/C request back unanswered; B observes C `Forwarded`
  (1.0, not Failed); A observes B `Forwarded` (1.0); response A/B/C with
  no answer; F is not in the contributions because the connection
  failed; D/E/G not contacted; C's ratio ~exp(-0.1), A/B's ~1.0. The
  asymmetry is the point: the failure is observed by C, the node that
  attempted the forward, while B/A only see forwarded unanswered
  responses; the Forwarded response includes F, while Failed stops at C.
  Assert the first two slots at each node are routing and the rest
  padding; assert the chosen/other ratio and mean, not the non-chosen
  slot's absolute pre-send value (normalization can rescale it);
  f32-relative tolerance; the 50ms sleep is not a readiness barrier;
  0407 covers floor/recovery. Proposed, not present; the source repo is
  not modified and no test was run.
  `0424` documents the client-side `answer: None` policy/test matrix:
  the engine client currently returns `Ok(Request)` even when
  `answer: None`; the `HandleOutcome` (`NoRoute`/`TooManyHops`) and the
  carrier's `Forwarded`/`Failed` are internal and not on the wire, and
  there is no client policy. The base `peer_fetch` writes `--out` only
  after `fetch_and_verify` succeeds (direct `std::fs::write`, not
  temp+rename) but maps any error to anyhow, has no typed refusal
  reason, and has no retry/fallback; non-success HTTP becomes
  `TransferError::Internal`, so the server's taxonomy is not surfaced.
  Proposed pure policy: `Action` (`UseAnswer`, `RetryOrigin { next }`,
  `Fallback { next }`, `Report(RefusalReason)`, `Abort(TransportError)`,
  `Escalate`) and a `PolicyContext` (origins, attempts, deadline,
  allow_fallback, max_attempts, backoff), with a pure
  `decide(outcome, context) -> Action`. `RetryOrigin { next }` means the
  next configured origin, not the same origin. `Answered` ->
  `UseAnswer`, no retry; the caller's write/commit/record happens only
  after success. `NoRoute` -> fallback/retry another origin if allowed,
  else report; no same-path retry by default. `TooManyHops` -> no blind
  same-path retry; only an explicitly allowed different
  budget/route/origin. `ForwardFailed` -> fallback/retry another origin
  if plausibly transient, else report hop/kind; distinguish `Connect`
  from `Write`/`Read`/`NotARequest`. `Relayed` -> surface the inner
  reason, then apply the inner rule. `Timeout` -> retry/fallback only
  with a retry budget/transient failure, else report; the deadline scope
  is a design Unknown. `Internal` -> report/abort by default.
  `Err(TransportError)` -> the default retryable category with
  backoff/timeout/max attempts, but no success side effect until a
  verified `Answered`; classify the error because a malformed/protocol
  response may not be safely retried. The pure policy can be unit-tested
  with injected outcomes; fallback needs a higher-level origin/neighbor
  registry/router because the engine client has one origin address. Test
  matrix: unit tests of `decide` with injected outcomes/contexts
  (zero/one/many origins, max attempts/deadline, each refusal reason,
  answered/transport split); a stub typed transport integration matrix
  to verify next-origin/fallback, no write/commit/record on refusal or
  transport error, stop at attempt/deadline, and refusal-vs-transport
  distinction; a compatibility test that old `send_with` still returns
  `Ok(Request)` with `answer: None`; and a base `peer_fetch` contrast
  test that `--out` is written only after success and is not
  created/overwritten on failure (fresh path; a pre-existing file would
  remain; the direct write is not atomic). The 0414/0415/0417 tests
  currently assert `answer: None`/contributions; a typed client/policy
  would add reason assertions. The 0420/0421/0423 pad/route tests are
  server/pad tests and do not exercise this policy. Proposed, not
  present; the source repo is not modified and no test was run.
  `0425` documents the four-choice multi-hop multi-choice pad/route
  test: 0420 covered one choice, 0421 a 2x2, and 0423 a three-choice
  chain. 0425 extends to A choosing B/X1, B choosing C/X2, C choosing
  D/X3, and D choosing E/X4, with E the chosen leaf and X1–X4
  non-chosen answerers; the chain is A->B->C->D->E. Proposed, test-only
  design: keep A/B/C/D `Arc<Mutex<Engine>>` clones outside
  `serve_on`, snapshot all four pre-forward pads, send one request, read
  all four after `send` returns, then abort. Expected choices are
  computed with `route` from the pre-forward pads and the contribution
  chain values (A's seed is A's own contribution, first; B's second;
  C's third; D's fourth); fixed `RandomSource` values make the seeds
  reproducible, and the pads/fixed sources should be chosen/verified so
  the expected choices are B at A, C at B, D at C, and E at D.
  Scenarios: (1) four-choice Answered — A->B, B->C, C->D, D->E, E
  answers; X1–X4 answer but are not chosen; response A/B/C/D/E, answer
  E; A/B/C/D chosen slots gain exp(0.1); X1–X4 not contacted;
  chosen/other ratios ~exp(0.1), means ~1.0. (2) four-choice Forwarded
  at the last choice — E has no neighbors/`None` resolver and returns
  `NoRoute`; X4 answers but is not chosen; E relays unanswered to D; D
  observes E `Forwarded` (1.0), relays to C; C observes D `Forwarded`
  (1.0); C relays to B; B observes C `Forwarded` (1.0); B relays to A;
  A observes B `Forwarded` (1.0); response A/B/C/D/E with no answer (E's
  contribution is present because E refused); X1–X4 not contacted; all
  chosen/other ratios ~1.0 on the already normalized/floored pad.
  (3) four-choice Failed at the last choice — E dead; D's connect to E
  fails, so D observes `Failed` on E, penalizes E's slot by exp(-0.1),
  and writes the local A/B/C/D request back unanswered; C observes D
  `Forwarded` (1.0, not Failed); B observes C `Forwarded` (1.0); A
  observes B `Forwarded` (1.0); response A/B/C/D with no answer; E is
  not in the contributions because the connection failed; X1–X4 not
  contacted; D's ratio ~exp(-0.1), C/B/A's ~1.0. The asymmetry is the
  point: the failure is observed by D, the node that attempted the
  forward, while C/B/A only see forwarded unanswered responses; the
  Forwarded response includes E, while Failed stops at D. Assert the
  first two slots at each node are routing and the rest padding; assert
  the chosen/other ratio and mean, not the non-chosen slot's absolute
  pre-send value (normalization can rescale it); f32-relative tolerance;
  the 50ms sleep is not a readiness barrier; 0407 covers floor/recovery.
  Proposed, not present; the source repo is not modified and no test was
  run.
  `JOURNAL.md` is the authoritative
  append-only record; this file is a short status only.

## Decisions

- Never `LOOP_DONE`. The check always exits 1.
- A drifted `latest` cell is fixed before any new mechanism.
- A false citation gets a new correction finding; existing findings are not
  rewritten.
- Re-audit `explained..latest` before treating a mechanism as covered.
- A mechanism is only called `Observed` when it was executed under recorded
  conditions; source reading is `Implemented` or `Documented intent`.

## Next three steps

1. Fetch every source branch and compare `origin/<branch>` with
   `specs/revisions.md`.
2. Choose the next real gap: a source file or area at the latest head with
   no finding, or a claim that no longer matches the current source.
3. Run `bash scripts/goal-check.sh` (it always exits 1 by design) and append
   the result and the next target to `JOURNAL.md`.
