# 0415 — The unreachable-next-hop test: refused connect, local unanswered reply, and the unobserved pad penalty

**Claim.** `crates/oag-imagination/src/socket.rs:798-837` contains the TCP
test `an_unreachable_next_hop_still_gets_a_response_not_a_hang`. It binds
and drops a listener to get a closed port, builds an engine `node-a` with
`[1.0; PAD_DIM]` and one neighbor `dead_addr`, serves it with a resolver
that returns `None`, sleeps 50 ms, sends `req-dead` under a 5-second
client timeout, and asserts the response has `answer: None`, exactly one
contribution with `node_id == "node-a"`, and that the call returned rather
than hanging. The path is: A appends its contribution, resolves to `None`,
routes to the only neighbor (the dead port), returns `RouteTo`;
`forward_and_observe` attempts `TcpStream::connect(dead_addr)`, which is
refused immediately, observes `Failed` for the dead neighbor, returns
`None`; `serve_on` then writes the **local** request back, so the client
gets an unanswered request with A's contribution and no downstream
contribution. The test proves the client-visible no-hang/refused-connect
behavior and the local contribution, but it does not inspect the engine's
pad, so the `Failed` penalty (`observe_hop` with `hop_failed_penalty()`)
is code behavior that this test does not assert. It exercises the
connect-refused branch, not a black-hole/read/write/non-Request failure,
and it is not a production client or a refusal-policy implementation.

## Why it matters

This is the test that closes the "unanswered request" question from 0414:
the client does get a response, not a hang, when the next hop is refused.
The response is the local request with A's contribution and no answer, which
is exactly the client-visible form of a failed forward. The test also shows
the boundary of the evidence: the engine is moved into the spawned
`serve_on` task, so the test cannot inspect the pad that `observe_hop`
should have changed. A developer reading the test should not conclude that
the `Failed` penalty is verified; it is inferred from the code and the
0407 math, not asserted here. The test is also limited to a refused
connection (closed port), not a black-hole address, a write/read timeout, a
non-Request response, or a client-relay write failure.

## The test's order

`socket.rs:798-837` (`#[cfg(test)] mod tests` starts at 656; the test is a
`#[tokio::test]`):

1. Bind `dead` to `127.0.0.1:0`, read its address, and drop the listener.
   The comment says a port that was bound and then dropped gives an
   immediate connection refusal, so the server falls through to answering
   the client itself rather than hanging.
2. Bind a fresh listener for the server, read its address, and build
   `Engine::new("node-a", vec![1.0; PAD_DIM], vec![dead_addr.clone()])`
   (`:808-812`). The engine has one neighbor (the dead address), a 32-slot
   pad of 1.0, an empty dream log, no shard, and `SoftwareRandom` from
   `Engine::new`.
3. Spawn `serve_on(engine, listener, Arc::new(FnResolver(|_| None)))`
   (`:813-820`) with the default limits (30 s inbound, 30 s upstream, 1024
   connections).
4. Sleep 50 ms (`:822`) — a fixed startup delay, not a readiness barrier.
5. `send(&addr, &request("req-dead"))` under a 5-second timeout
   (`:824-830`); unwrap the response. The `request` helper (defined at
   `:668-676`) has an empty contribution list, target `"target"`, empty
   payload, and no answer.
6. Assert `response.answer == None`, `response.contributions.len() == 1`,
   and `response.contributions[0].node_id == "node-a"` (`:831-835`).
7. Abort the server handle (`:836`); the test does not join it.

The test does not keep the engine or a handle to its pad; the engine is
moved into the spawned `serve_on` task. Even if the test wanted to inspect
the pad after the request, it would need a shared `Arc`/callback or a
separate engine handle; it does not have one. The test also does not assert
the elapsed time (only that the 5-second outer timeout did not fire), the
pad value, the `Failed` observation, or the absence of a second
contribution.

## The path and the pad

The engine's `handle` (`engine.rs:510-558`) appends A's contribution, calls
the resolver (None), checks the budget (1 contribution, below 64), calls
`route` with the one neighbor and the last chain value, and returns
`RouteTo(dead_addr)`. The TCP `serve_on` (`socket.rs:488-550`) calls
`forward_and_observe(next, &request, &mut stream, &engine, 30s)`. That
function (`:610-654`) attempts `TcpStream::connect(dead_addr)` under the
upstream timeout. Because the listener was dropped, the connect is refused
immediately; the `else` branch at `:624-628` calls
`engine.lock().await.observe_hop(next, HopOutcome::Failed)` and returns
`None`. `serve_on` falls through to `write_message(&mut stream, &Message::Request(request))`
with the original local request (A's contribution, no answer). The client's
`send_with` returns that `Message::Request`; the test asserts the answer is
`None` and the single contribution is A.

The `Failed` observation calls `Engine::observe_hop` (`engine.rs:561-585`):
it finds the dead neighbor's index (0), multiplies that slot by
`hop_failed_penalty()` (`exp(-HOP_STEP)` with `HOP_STEP = 0.1`, so about
0.9048 before normalization), normalizes the pad, and floors the first
`neighbors.len()` slots (`PAD_FLOOR_FRAC = 0.01` of the mean). With one
neighbor and a 32-slot pad, the first slot is reduced and the rest are
rescaled; the exact values depend on the implementation and are not
asserted. The 0407 finding documents the gain/penalty/floor/normalize
math and the convergence example; this test does not repeat or assert that
math. The pad is in-memory and dies with the engine when the spawned task
is aborted; the test sees only the wire response.

The other failure branches are not exercised by this test: a connect that
succeeds but a write/read failure (black hole, midstream reset, upstream
timeout), a non-`Message::Request` response, and the client-relay write
failure. The test's comment explicitly says the refused connect is the
case ("connecting is refused immediately"), so it is a narrow, deterministic
failure, not a general network-failure test. The 0414 finding listed these
branches as unaudited; this test resolves the refused-connect branch only.

## The successful counterpart

The same file's `a_request_travels_over_tcp_and_carries_the_chain_back`
(`:679-711`) is the successful two-node chain: `node-b` has
`vec![0.0; PAD_DIM]` and no neighbors and a resolver returning
`Some("answer-from-b")`; `node-a` has `vec![1.0; PAD_DIM]` and neighbor
`addr_b` and a resolver returning `None`; after a 50 ms sleep, the test
sends to A and asserts `response.answer == Some("answer-from-b")` and
`response.contributions.len() == 2`, then aborts both handles. It does not
inspect the pads or the `Answered` observations either. It is a 2-node
chain; the 3-node `integration.rs` test (0413) adds the middle hop and
asserts the exact A/B/C order. Neither the 2-node TCP test nor the 3-node
integration test inspects pads or observations; the 0407 unit tests and
the convergence example cover the pad math, not the TCP relay's choice of
outcome.

## Client-side answer handling

The inspected examples/tests treat `answer` explicitly on the paths they
exercise:

- The successful socket/integration/Reticulum loopback tests assert
  `response.answer == Some(...)` and, for the chain tests, the exact
  contribution order/count.
- The unreachable-next-hop test asserts `response.answer == None` and the
  local contribution; it does not retry, fall back, or report a typed
  refusal.
- The `examples/node.rs` is a server, not a client; the `examples/
  convergence.rs` is a pad-learning example (0407), not a refusal-handling
  client. No inspected example or test defines a general `answer: None`
  policy such as retry, fallback to another resolver/neighbor, or an
  error code. The `send`/`send_with` API returns the `Request` with
  `answer: None` as a normal `Ok` value, so the caller must add that
  policy. The 0414 finding's client-visible analysis stands; 0415 adds the
  one TCP test that exercises the refused-forward `None` response.

The 0414 test-coverage caveat is now narrowed: the refused-connect failure
branch is covered by `socket.rs:798-837`; the write/read/non-Request
branches, the client-relay write failure, the relayed `NoRoute`/
`TooManyHops` propagation, and the pad/observation assertions remain
uninspected or unasserted. This finding does not claim the other branches
are covered.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0415a | The unreachable-next-hop test: dead listener/drop, `node-a` engine with one dead neighbor, `None` resolver, 50 ms sleep, 5 s client timeout, `answer: None`/one contribution assertions, abort | `crates/oag-imagination/src/socket.rs:798-837` |
| B-0415b | The successful two-node TCP chain test and its answer/contribution assertions | `crates/oag-imagination/src/socket.rs:679-711` |
| B-0415c | The engine `handle`/`route`/`observe_hop` path and the `Failed` penalty code; the pad math is documented in 0407 | `crates/oag-imagination/src/engine.rs:510-585`; finding 0407 |
| B-0415d | The test-only nature of the module, the `Engine::new`/`SoftwareRandom` defaults, and the 0414 refusal/client-visible context | `crates/oag-imagination/src/socket.rs:656-676`; `crates/oag-imagination/src/engine.rs:469-499`; finding 0414 |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep` against the commit. No test, engine, server, client, or
database was run. The imagination head is unchanged from 0414.

## Labels

- **Implemented:** the test's dead-listener setup, one-neighbor engine,
  `None` resolver, 50 ms sleep, 5-second client timeout, send, the
  `answer: None`/one-contribution assertions, and the abort; the
  `forward_and_observe` connect-failure branch and `Failed` observation;
  the `serve_on` local-request writeback; the successful two-node chain
  test's setup/assertions; the client-visible unanswered-request form.
- **Documented intent / recorded experiment result:** the test comments
  ("A port that was bound and then dropped: connecting is refused
  immediately, so the server falls through to answering the client itself
  rather than hanging"; "No answer -- the hop never came back -- but the
  chain still carries this node's own contribution, so the client can see
  how far the request got"), the 0407 pad-math comments, and the source
  tests' expectations.
- **Inferred:** that the refused connect exercises the `connect` failure
  branch (not a timeout/black hole); that the engine observes `Failed` and
  the pad slot is multiplied by `hop_failed_penalty()` and normalized/
  floored; that the engine is moved into the spawned task so the pad cannot
  be inspected; that the test does not cover write/read/non-Request/client-
  relay failures or the relayed dead-end propagation; and that the inspected
  examples/tests have no general `answer: None` policy.
- **Unknown:** whether the test should inspect the pad/observation (it
  cannot with the current moved engine); whether a refused connect is
  sufficient coverage for the failure paths; whether the other failure
  branches have tests elsewhere in the repository; what a production client
  should do on `answer: None` (retry, fallback, or surface); and whether
  the 50 ms startup sleep is an acceptable CI pattern. The finding does not
  propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0414. 0415 documents the unreachable-next-hop test named by
0414's next investigation and narrows 0414's test-coverage caveat to the
refused-connect branch. The engine budget tests, the TCP chain test, and
this test are source-inspected, not executed. It does not supersede
0401-0414.

## Next investigation

Named next file/symbol: a test that inspects the pad after a real TCP
forwarded/answered/failed hop — for example keeping an `Arc<Mutex<Engine>>`
handle (or a callback) so the test can read `engine.pad`/`neighbors` after
`forward_and_observe`, and asserting the `Answered`/`Failed` multiplier and
floor — or a client-side `answer: None` policy in a real client (retry,
fallback, or typed refusal) in the examples/tests. The refused-connect test
is closed; the next mechanism is the observation/learning assertion or the
client's unanswered-request policy.
