# 0413 — The TCP three-node chain: in-memory routing, forwarding, and observation

**Claim.** `crates/oag-imagination/src/integration.rs:70-139` is a test-only
end-to-end chain: three in-memory engines (`node-a`, `node-b`, `node-c`) are
served over separate TCP listeners with `serve_on`; `node-c`'s resolver
answers `"answer-from-c"` while `node-a`/`node-b` resolvers return `None`.
The test sends one request to A, waits 50 ms, and asserts the answer and
exactly three contributions in the order `node-a`, `node-b`, `node-c`. The
chain works because A's `Engine::handle` appends A, resolves to `None`,
routes to B, and returns `RouteTo`; A's `serve_on` calls
`forward_and_observe`, which opens a new TCP connection to B, sends the
cloned request, waits for B's response, classifies the hop as `Answered`
when the response has an answer or `Forwarded` otherwise (or `Failed` on
connect/write/read failure), observes the hop, and relays B's response to
A. B repeats the same path to C; C answers and returns the request with all
three contributions. The test exercises the engine's append/resolve/route
order and the TCP server's forward-and-observe relay, not the adapter,
storage, Reticulum, gather, the pad-learning effect or its values,
`NoRoute`/`TooManyHops`, or failure observations. It is a test, not production; it uses fixed 50 ms
startup sleeps and aborts the servers, and it does not inspect pads, chain
values, dreams, or the `RouteTo` outcome type.

## Why it matters

A developer needs to know what the three-node test actually proves: that the
engine can append a contribution, decide to route, and let the TCP server
relay the request to the next node; that the response carries every
node's contribution in order; and that `forward_and_observe` is the only
place the engine learns a hop outcome. It does not prove the layer-up
adapter, storage, Reticulum, file gather, or pad learning. The test also
shows the failure/observation boundary: a `Forwarded` response is relayed
even if the upstream did not answer, and a `RouteTo` that fails to connect/
write/read is observed as `Failed` and the original request is written back
unanswered. Those paths are not exercised by this test, so a reader should
not infer their behavior from the green chain assertion.

## The three nodes

`integration.rs:70-139` (`#[cfg(test)] mod tests` at line 8; `pub mod
integration;` in `oag-imagination/src/lib.rs:19`):

- `node-c`: `Engine::new("node-c", vec![0.0; PAD_DIM], vec![])` and a
  `FnResolver` returning `Some("answer-from-c")` for any target/payload.
  `Engine::new` (`engine.rs:469-471`) delegates to `with_source`
  (`:474-499`) with `SoftwareRandom`; the zero pad and empty neighbor list
  stay zero/empty (the seed is 0.0, the zero slots stay 0.0, normalization
  leaves a zero-sum pad, and the floor returns with no neighbors). C
  answers before it can route, so its pad is not used.
- `node-b`: `Engine::new("node-b", vec![1.0; PAD_DIM], vec![addr_c])` and a
  resolver returning `None`. `with_source` seeds/resizes/normalizes/floors
  the 32-slot pad; only the first of the 32 slots is a routing slot for the
  one neighbor, and it is 1.0, so `route` picks C.
- `node-a`: `Engine::new("node-a", vec![1.0; PAD_DIM], vec![addr_b])` and a
  resolver returning `None`; it routes to B.

Each engine is wrapped in `Arc<Mutex<_>>` and served with `serve_on` on
`127.0.0.1:0` (the test reads the assigned port). `serve_on` uses the
default `Limits` (`socket.rs:469-493`): 30 s inbound read, 30 s upstream,
and 1024 max connections. The test sleeps 50 ms after spawning all three
servers, then calls `send(&addr_a, &request("req-chain")).await.unwrap()`.
The request has an empty contribution list, target `"target"`, payload `{}`,
and no answer. The test asserts the answer, `contributions.len() == 3`, and
the exact `node_id` order `["node-a", "node-b", "node-c"]`; it does not
assert chain values, `previous` links, dreams, pads, or the `HandleOutcome`
values.

## The chain order

The engine's `handle` (`engine.rs:510-558`) does, per node:

1. Draw `source.next()` (32 bytes) and compute `previous` from the last
   contribution's chain value, or genesis if empty.
2. Append a `Contribution { node_id, value, previous }`.
3. Call the resolver with `Target::infer(&request.target)` and the payload.
   If it returns `Some(answer)`, set `request.answer`, record a clone in the
   dream log, and return `Answered`. C is the only resolver that answers.
4. If unresolved, compute the seed from the last contribution's chain value
   (or genesis). If `contributions.len() >= MAX_ROUTE_HOPS` (64, `engine.rs:78`),
   return `TooManyHops`; the check is after the resolver so an answerable
   node can answer regardless of chain length.
5. `route(&self.pad, &self.neighbors, &seed)`; on `Some(next)`, return
   `RouteTo(next)` without changing the pad; on `None`, return `NoRoute`.
   `handle` does not reinforce; `observe_hop` is the only pad-learning path
   (`:561-585`).

A's `serve_on` (`socket.rs:488-550`) receives the request, locks the engine,
calls `handle`, and on `RouteTo(next)` calls `forward_and_observe(next,
&request, &mut stream, &engine, limits.upstream)`; if that returns `Some`,
it returns without writing the original request again. On `Answered`,
`NoRoute`, or `TooManyHops`, it writes the mutated request back to the
client. A `PadRequest` returns the node's data pad; a `PadResponse` is
ignored.

`forward_and_observe` (`socket.rs:610-654`):

1. Connect to `next` under the upstream timeout. On failure, observe
   `Failed` and return `None` (the caller then writes the original request
   back unanswered).
2. Write a clone of the request under the upstream timeout. On failure,
   observe `Failed` and return `None`.
3. Read one message under the upstream timeout. On a non-`Request` or
   error/timeout, observe `Failed` and return `None`.
4. If the response has `answer.is_some()`, observe `Answered`; otherwise
   observe `Forwarded`. Note that `NoRoute`/`TooManyHops` responses (a
   `Request` with no answer) are classified `Forwarded`, not `Failed`, and
   are relayed to the caller.
5. Relay the response to the client and return `Some(())`.

So A appends A, routes to B; B's `forward_and_observe` appends B, routes to
C; C appends C, answers; C's `serve_on` writes the request with A/B/C
contributions and the answer back to B; B observes C as `Answered` and
relays; A observes B as `Answered` (the response has an answer) and relays
to the client. The test sees the final answer and the A/B/C order. The
`observe_hop` calls multiply the chosen neighbor's pad slot by the
answered gain (`exp(0.1)`), normalize, and floor the first
`neighbors.len()` slots (0407); the test does not read the pads after the
chain, so it does not show the learning effect. With one neighbor, the
observed gain multiplies the only slot and the routing remains that neighbor;
the test's assertion is about the path, not the learned weights.

## What the test does not prove

It does not use `NodeAdapter::load`, `oag_storage`, or a real oag database
in the chain test; the engines are constructed directly with manual pads
and neighbors. It does not use the Reticulum adapter, `gather_file`,
`serve_udp`, or any carrier other than the imagination TCP `serve_on`/`send`
pair. It does not exercise `NoRoute` (no engine with an empty neighbor
list that is asked to route), `TooManyHops` (three hops is far below 64),
`Failed` observations (all three nodes are up and reachable), multiple
neighbors, pad-based route choice among candidates, `observe_hop` values,
the dream log, or the `HandleOutcome` enum directly. The 50 ms sleep is a
fixed startup delay, not a readiness barrier; a slow machine could make the
test fail or flake even though the logic is correct. The test aborts the
three server handles at the end without joining them; the aborts are
asynchronous and the test returns without waiting for shutdown. The test
does not assert that the request ID or payload survives unchanged beyond
the answer/contributions, nor that the contribution values/chain links are
correct (the engine's own tests may cover some of that, but not this
integration test).

The first test, `the_full_stack_runs_against_a_real_oag_database`
(`integration.rs:29-68`), is the companion: it creates a temp oag database,
upserts a pad and a peer with address `127.0.0.1:9000`, loads the adapter,
serves with a resolver that always answers, sends one request, asserts the
answer and the first contribution's `node_id` is the hex node id, aborts,
and removes the temp dir. That test exercises the adapter/storage read and
the single-node TCP answer, but its resolver answers immediately, so the
engine's neighbor/route path is not used there. The two tests together
cover the adapter/storage read and the three-node in-memory chain, but
neither exercises a failed hop, `NoRoute`, `TooManyHops`, Reticulum, or
gather.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0413a | The three-node chain test: node construction, pads/neighbors, resolvers, 50 ms sleep, send, answer/contribution assertions, aborts | `crates/oag-imagination/src/integration.rs:70-139` |
| B-0413b | `Engine::new`/`with_source`, `handle` (append, resolver, `MAX_ROUTE_HOPS` after resolver, route, no reinforcement), `observe_hop`, `MAX_ROUTE_HOPS` | `crates/oag-imagination/src/engine.rs:78`, `:442-499`, `:510-585` |
| B-0413c | `serve_on`/`serve_on_with_limits` (one message per connection, `RouteTo` -> `forward_and_observe`, else write back; `PadRequest` -> data pad) and `forward_and_observe` (connect/write/read timeouts, `Answered`/`Forwarded`/`Failed`, relay) | `crates/oag-imagination/src/socket.rs:448-550`, `:610-654` |
| B-0413d | The companion full-stack test (real oag DB, adapter load, single-node answer) and the `pub mod integration` declaration | `crates/oag-imagination/src/integration.rs:1-68`; `crates/oag-imagination/src/lib.rs:19` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep` against the commit. No test, engine, server, client, or
database was run. The imagination head is unchanged from 0412.

## Labels

- **Implemented:** the test's three engines/resolvers/listeners and the
  assertions; the engine append/resolve/route order and no-reinforcement
  rule; the `MAX_ROUTE_HOPS` check after the resolver; the TCP
  `serve_on`/`forward_and_observe` path; the `Answered`/`Forwarded`/
  `Failed` classification; the relay; the 50 ms sleep and abort behavior;
  the companion full-stack test's adapter/storage read and single-node
  answer.
- **Documented intent / recorded experiment result:** the test comments
  ("Node C answers; B and A only route onward"), the module doc
  ("End-to-end: a real oag database, the adapter, and the engine over
  TCP"), the engine comments about no reinforcement in `handle` and
  `observe_hop` being the learning signal, and the source tests'
  expectations.
- **Inferred:** that the test exercises the engine's `RouteTo`/forward path
  rather than only the TCP dispatch (the A/B engines have neighbors and
  return `None` from their resolvers); that the final response's
  contributions are appended in traversal order; that a
  `NoRoute`/`TooManyHops` upstream is classified `Forwarded` and relayed;
  that the 50 ms sleep is not a readiness guarantee; and that the test does
  not cover the pad-learning effect because it does not read pads.
- **Unknown:** whether the test is intended to be a stable CI gate given the
  fixed sleep; whether the `NoRoute`/`TooManyHops` `Forwarded`
  classification is intentional; whether `forward_and_observe` should
  distinguish a further route from a dead end; whether the test should
  assert chain values/previous links/dreams/pads; and whether a production
  wiring outside this repo uses the same three-engine pattern. The finding
  does not propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0412. 0413 documents the TCP 3-node chain named by 0412's
next investigation and does not supersede 0401-0412. The test is
test-only; the adapter/storage and Reticulum findings remain separate.

## Next investigation

Named next file/symbol: the engine's `observe_hop`/pad learning under real
TCP forwarding in `engine.rs:561-585` combined with
`socket.rs:617-654`, or the `NoRoute`/`TooManyHops`/failure paths that the
chain test does not exercise (for example a missing/unreachable neighbor,
a resolver that returns no answer after the limit, and the resulting
`Forwarded`-vs-`Failed` classification and client-visible unanswered
request). The chain is closed; the next mechanism is the observation/learning
loop or the refusal paths.
