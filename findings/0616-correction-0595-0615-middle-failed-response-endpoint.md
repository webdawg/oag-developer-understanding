# 0616 — Correction: the middle-Failed response ends at the engine that observed Failed (0595–0615)

## Claim

0595, 0597, 0599, 0601, 0603, 0605, 0607, 0609, 0611, 0613, and 0615 each name the **dead chosen next** as the endpoint of the client response and then say that same node is absent. That is internally inconsistent and wrong. When a middle engine `E` observes `Failed` on its chosen next `D`, `D` never receives the request successfully and never contributes; `E` writes its own local request (which includes `E`'s contribution) back unanswered, and the client response ends at `E`, not at `D`. The correct response for each of 0595–0615 is **A..E**, with `D` absent. The hop/contribution counts printed in those findings are already the counts for `A..E`; only the endpoint name is wrong by one node. 0593 is the control: its response endpoint (`CY`, the engine that observed `Failed`) is correct.

## Why it matters

A developer reading these findings would believe the client response contains a contribution from a node that was never contacted, and would also believe that node is absent. The response length and the hops the client actually traversed are therefore misstated by one in eleven files. The correction changes the endpoint name, not the counts: `A..E` has one fewer node than `A..D`, so `A..E` has one fewer hop and one fewer contribution, exactly the numbers already printed. The correction also clarifies the durable fact: the failed next contributes nothing, and the engine that gives up is the last contribution.

## The protocol that fixes the endpoint

Read from oag-imagination `origin/master` `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`:

- `socket.rs:523-540` — the server handler calls `engine.handle(&mut request, ...)`; when the outcome is `RouteTo(next)`, it calls `forward_and_observe(&next, &request, ...)`. If that returns `None`, the handler writes the original `request` back to the client (`write_message(&mut stream, &Message::Request(request))`).
- `engine.rs:517-558` — `handle` first pushes this engine's own `Contribution` onto `request.contributions`, then routes. So the request written back by a failing engine contains that engine's contribution and no contribution from the next it could not reach.
- `socket.rs:617-654` — `forward_and_observe` returns `None` without relaying when the connect, write, or read fails or the upstream reply is not a `Message::Request`; it first calls `engine.lock().await.observe_hop(next, HopOutcome::Failed)`. It does not create or fabricate a contribution for `next`.
- `engine.rs:571-584` — `observe_hop` applies `HopOutcome::Failed` as `hop_failed_penalty()` to the chosen slot and normalizes; it does not add a neighbor or a contribution.
- The chain relay then treats the answer-less response as `Forwarded` (the upstream `forward_and_observe` sees `response.answer.is_none()` and calls `observe_hop(next, HopOutcome::Forwarded)`), so the final response still ends at `E` and every upstream hop records `Forwarded` (1.0), not `Failed`.

So the client sees `A..E` with `answer: None`; `D` has no contribution and is absent. This is why 0593 (`CY` observed `Failed` on `CZ`, response `A..CY`, `CZ` absent) was already correct, and why the same text in 0595–0615 that says "writes the local `A..E` request back unanswered" is right while the later "The response is `A..D`" phrase is wrong.

## The affected findings and the corrected endpoints

| Finding | Engine that observed `Failed` (`E`) | Dead chosen next (`D`) | Correct response | Claimed response | Printed hops/contributions (belong to A..E) |
| --- | --- | --- | --- | --- | --- |
| 0595 | DA (105th) | DB (106th) | A..DA (105 nodes) | A..DB | 104 hops / 105 contributions |
| 0597 | DC (107th) | DD (108th) | A..DC (107 nodes) | A..DD | 106 / 107 |
| 0599 | DE (109th) | DF (110th) | A..DE (109 nodes) | A..DF | 108 / 109 |
| 0601 | DG (111th) | DH (112th) | A..DG (111 nodes) | A..DH | 110 / 111 |
| 0603 | DI (113th) | DJ (114th) | A..DI (113 nodes) | A..DJ | 112 / 113 |
| 0605 | DK (115th) | DL (116th) | A..DK (115 nodes) | A..DL | 114 / 115 |
| 0607 | DM (117th) | DN (118th) | A..DM (117 nodes) | A..DN | 116 / 117 |
| 0609 | DO (119th) | DP (120th) | A..DO (119 nodes) | A..DP | 118 / 119 |
| 0611 | DQ (121st) | DR (122nd) | A..DQ (121 nodes) | A..DR | 120 / 121 |
| 0613 | DS (123rd) | DT (124th) | A..DS (123 nodes) | A..DT | 122 / 123 |
| 0615 | DU (125th) | DV (126th) | A..DU (125 nodes) | A..DV | 124 / 125 |

The pattern is identical in each file: the claim line, the "Why it matters" sentence, the Scenario 4 response list, the assertions, and the labels all end at `D`, while the same file's "writes the local `A..E` request back unanswered" and "`D` … absent" use `E` and `D` correctly. The base scenarios in these files (last-choice `Failed` at the leaf, which ends the response at the leaf's predecessor, e.g. `FL` for 0595) are not affected; the defect is confined to the middle-Failed Scenario 4 endpoint. 0593 is not affected: its Scenario 4 response is `A..CY`, the engine that observed `Failed` on `CZ`.

The correction does not change the chain topology, the expected choices, the dead/non-chosen classification, the pad arithmetic, or the fact that only `E` observes `Failed` and all upstreams observe `Forwarded` (1.0). It changes one endpoint name and the contribution-sequence length that should be read with it.

## Labels

- **Observed:** none new. No test, engine, server, or client was run. The source lines cited were read with `git show origin/master:...` at the fixed source head; they describe code that is present, not an executed experiment.
- **Implemented:** the `serve_on_with_limits` fallback write-back (`socket.rs:523-540`), the `forward_and_observe` failure path (`socket.rs:617-654`), the `Engine::handle` contribution-before-route order (`engine.rs:517-558`), and `observe_hop`'s `Failed` penalty without adding a contribution (`engine.rs:571-584`). These are code paths present at the cited commit, not run here.
- **Documented intent:** the comments in `forward_and_observe` and `serve_on_with_limits` about degrading without dropping and returning the request unanswered rather than hanging.
- **Proposed:** none for this correction; the correction itself is a documentation conclusion from the cited code. The earlier chain designs in 0595–0615 remain Proposed as designs.
- **Inferred:** that the response endpoint is `E` rather than `D`, from the code order (contribution added before routing; write-back of the original request; no fabricated contribution for `D`) and from 0593's already-correct example.
- **Unknown:** whether the source team has a test asserting this endpoint (the current source tests inspected have one neighbor per relevant node and do not cover a long middle-Failed chain); whether any of the 0595–0615 files' other text (e.g., the long Scenario 4 list) contains additional endpoint slips beyond the response name; whether the correction should be applied to the files by the source team or only recorded here (this repo does not rewrite history). No test/engine/server/client/database was run.

## Change since 0615

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. This correction records a defect found by comparing the 0595–0615 text against the cited protocol code; 0595–0615 remain committed unchanged, and 0615 remains the latest chain finding. The corrected endpoints are `A..DA`, `A..DC`, `A..DE`, `A..DG`, `A..DI`, `A..DK`, `A..DM`, `A..DO`, `A..DQ`, `A..DS`, and `A..DU` for 0595, 0597, 0599, 0601, 0603, 0605, 0607, 0609, 0611, 0613, and 0615 respectively; the dead chosen next in each case is absent. It does not supersede 0436/0437/0443–0594 or 0439–0442, and it does not change the chain designs. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: (recorded after the run)`, exit 1 by design.

## Next investigation

Named next file/symbol: a corrected 189th-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The next finding should also audit every middle-Failed response endpoint against `socket.rs:523-540` and `engine.rs:517-558` so no future file names the dead chosen next as the response end. The corrected 188th-choice middle Failed at DU design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.
