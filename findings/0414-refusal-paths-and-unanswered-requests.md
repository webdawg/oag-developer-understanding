# 0414 — Refusal paths: `NoRoute`, `TooManyHops`, failed forwards, and unanswered requests

**Claim.** The engine/failure path has three refusal or failure behaviors —
`NoRoute` (empty neighbor list), `TooManyHops` (the 64-contribution
forwarding budget checked after the resolver), and a failed forward
(connect/write/read/non-Request failure in `forward_and_observe`) — but none
of them is serialized as a distinct status. The wire type is `Message::Request(Request)`; `Request`
has only `id`, `target`, `payload`, `contributions`, and `answer`.
`NoRoute` and `TooManyHops` are written back as a `Request` with
`answer: None` and the contributions collected so far; a failed forward
writes the **local** request back with the contributions up to the local
node and no answer. The client's `send`/`send_with` returns that
`Request` successfully (it only errors on I/O or a non-`Request`
message), so the caller must check `answer.is_none()`; the response alone
does not distinguish `NoRoute` from `TooManyHops`, a dead end at the end of
a chain, or a failed forward. The engine's own tests cover the budget
boundary (near-limit routes; at-limit appends its contribution and returns
`TooManyHops`; an answerable node answers even with a very long chain) but
the TCP integration chain test uses three hops and never exercises a
refusal. A failed forward observes `Failed` and does not relay the
upstream's partial response; a relayed unanswered response (the normal
`NoRoute`/`TooManyHops` propagation) is observed `Forwarded` (no pad change)
and passed to the client. The client-relay write result is ignored, so a
failed client write still returns `Some(())` and the connection drops.

## Why it matters

A developer implementing or using a client needs to know that "no answer"
is the only observable refusal on the TCP path: there is no
`NoRoute`/`TooManyHops`/error variant in the `Request` or `Message` wire
types. The engine's `HandleOutcome` is internal and matched by the TCP
server; it is not encoded in the `Request`. The contribution count and
contents are the only clues, and they are ambiguous: a `NoRoute` at the
origin and a failed forward at the origin both produce a local request with
no answer and one contribution, while a dead end at the end of a chain
produces the same unanswered request with more contributions. A
`TooManyHops` refusal carries the full 64 contributions. The pad-learning
signal differs: `NoRoute` and `TooManyHops` do not call `observe_hop` (the
engine refuses before a forward), a failed forward calls `Failed` (penalize),
and a relayed unanswered response calls `Forwarded` (no-op). A client that
retries blindly may amplify a refusal; a client that treats `answer: None`
as a normal response may mistake a dead end for a valid empty answer.

## The wire shape and the missing outcome

`engine.rs:31-55` defines `Request { id, target, payload, contributions,
answer }` and `Contribution { node_id, value, previous }`; `answer` is an
`Option<serde_json::Value>` filled by the node that can serve the target.
There is no `status`, `outcome`, `route`, or `error` field. The
`HandleOutcome` enum (`engine.rs:454-466`) is `Answered`, `RouteTo(String)`,
`NoRoute`, and `TooManyHops`; it is the engine/server's internal result and
is not `Serialize`/`Deserialize`. The `Message` enum (`socket.rs:41-47`) is
`Request(Request)`, `PadRequest(PadRequest)`, and `PadResponse(DataPad)`;
a refusal is a `Message::Request` with `answer: None`.

`send_with` (`socket.rs:104-123`) sends `Message::Request(request.clone())`,
reads one message, and returns `Ok(response)` only if it is a
`Message::Request`; any other message is an `io::Error` with "expected a
request response". A `Message::Request` with `answer: None` is a
successful return to the caller. The TCP `TcpTransport::send` (`:86-102`)
is a plain connect/write/read with no answer check. The client-side
consequence: `send(...).await` returning `Ok(request)` means the server
replied with a request, not that the request was answered; the caller must
inspect `request.answer`.

## The engine's refusal order

`Engine::handle` (`engine.rs:510-558`) does, in order:

1. Draw a source value, compute `previous` from the last contribution's
   chain value (or genesis), and append the contribution.
2. Resolve. On `Some(answer)`, set `answer`, record a dream clone, return
   `Answered`. This happens before the hop budget, so an answerable node
   answers regardless of chain length.
3. If `contributions.len() >= MAX_ROUTE_HOPS` (64), return `TooManyHops`.
   The node's own contribution is already in the request; the budget bounds
   forwarding, not recording. The test at `engine.rs:691-728` pins this:
   with `MAX_ROUTE_HOPS - 2` incoming contributions, the node appends one
   and returns `RouteTo` (length `MAX_ROUTE_HOPS - 1`); with
   `MAX_ROUTE_HOPS - 1`, it appends one, reaches 64, and returns
   `TooManyHops` with 64 contributions.
4. `route(&self.pad, &self.neighbors, &seed)`. `route` (`:263-294`) returns
   `None` only when `neighbors.is_empty()`; otherwise it floors the raw
   weights, computes a BLAKE3(`ROUTE_DOMAIN || seed`) point, and walks the
   cumulative weights, returning the last neighbor on overflow. With
   non-empty neighbors it always returns `Some`, so `NoRoute` is effectively
   the empty-neighbor refusal. On `Some(next)`, return `RouteTo(next)`
   without changing the pad; on `None`, return `NoRoute`.

The engine's own tests (`engine.rs:691-749`) also cover the answerable
long chain: `MAX_ROUTE_HOPS + 500` incoming contributions with a resolver
that answers returns `Answered` and sets the answer, proving the budget
bounds forwarding, not answering. The TCP chain test
(`integration.rs:70-139`) has three hops and a terminal answerer, so it
does not reach either refusal.

## What the TCP server does with each outcome

`serve_on` (`socket.rs:488-550`) handles a `Message::Request`:

- Locks the engine and calls `engine.handle`.
- If `HandleOutcome::RouteTo(next)`, calls
  `forward_and_observe(next, &request, &mut stream, &engine,
  limits.upstream)`. If it returns `Some`, it returns without writing the
  original request; the upstream response has already been relayed by
  `forward_and_observe`. If it returns `None`, it falls through and writes
  the **original** `request` back (the local request, with the local
  contribution and no answer).
- If the outcome is `Answered`, `NoRoute`, or `TooManyHops`, it writes the
  mutated `request` back (answer set for `Answered`; no answer for the
  refusals).

`forward_and_observe` (`socket.rs:610-654`):

1. Connect to `next` under the upstream timeout. Failure -> observe
   `Failed` and return `None`.
2. Write the cloned request under the upstream timeout. Failure -> observe
   `Failed` and return `None`.
3. Read one message under the upstream timeout. A non-`Message::Request`
   or I/O/timeout -> observe `Failed` and return `None`.
4. If the response has `answer.is_some()`, observe `Answered`; otherwise
   observe `Forwarded`. Then relay the response to the client with
   `let _ = write_message(client, ...)`, ignoring the write result, and
   return `Some(())`.

The consequences:

- `NoRoute` at the current node: the engine returns `NoRoute` after
  appending its contribution; the server writes the mutated request back.
  The client sees an unanswered `Request` with the current contribution
  chain (for the origin, one contribution). No `observe_hop` is called for
  this node; there was no forward.
- `TooManyHops` at the current node: the engine appends its contribution,
  sees the limit, returns `TooManyHops`; the server writes the mutated
  request back. The client sees an unanswered `Request` with 64
  contributions (if the refusal is at the origin of the forwarded chain) or
  the accumulated count. No `observe_hop` is called at the refusing node;
  the upstream hops observed their downstream response as `Forwarded` (if
  the refusal was relayed) and did not penalize the path.
- A failed forward at a node: `forward_and_observe` observes `Failed` for
  the next hop and returns `None`; the server writes the **local** request
  back. The client sees an unanswered `Request` with the contributions up
  to the local node, not the downstream's partial response. The failed
  neighbor is penalized; the upstream hops that forwarded to this node
  observed a `Forwarded` response (if the local node returned one) or a
  `Failed`/connection failure if the local server did not answer.
- A relayed unanswered response from a downstream dead end:
  `forward_and_observe` reads a `Message::Request` with no answer, observes
  `Forwarded` (no pad change), and relays it. The client sees the
  downstream's unanswered request, with the downstream's contribution
  included. This is how `NoRoute`/`TooManyHops` propagates; the hops before
  the dead end are not penalized, and the dead-end node itself did not
  observe a hop (it refused).
- A response that is not a `Message::Request` (for example a `PadResponse`
  from a mismatched/corrupt peer) is treated as a read failure: observe
  `Failed`, return `None`, and write the local request back. The client
  sees the local unanswered request, not the foreign message.

The client-relay write (`let _ = write_message(client, ...)` in
`forward_and_observe`) and the non-route write (`let _ =
write_message(&mut stream, ...)` in `serve_on`) are ignored on the success
path; the `TcpTransport` write propagates its error with `?`. If writing to
the client fails, the server still returns/`Some(())` and the connection
drops; the client may see a reset/timeout rather than a clean unanswered
request. The `serve_on` read of the inbound message uses
`read_message`, which enforces the 16 MiB `MAX_MESSAGE_BYTES` and returns
`InvalidData` on a bad length/JSON; a too-large or malformed inbound
message drops the connection before the engine runs (the spawned task
returns). In `forward_and_observe`, outbound `write_message`/`read_message`
errors are the `Failed` paths above; in `TcpTransport::send`, they
propagate to `send`.

## Client-visible behavior

A client that uses `send`/`send_with` and checks only `is_ok()` cannot tell
an answer from a refusal. It must check `response.answer.is_none()`; even
then, the response does not say which refusal occurred. The contribution
list is the only clue:

- One contribution and no answer at the origin: `NoRoute` at the origin, or
  a failed forward at the origin (the local request was written back). The
  engine never sets an answer to `None` on the answer path; an answer is
  `Some`.
- More contributions and no answer: a dead end downstream (`NoRoute` or
  `TooManyHops` relayed) or a failed forward after some upstream hops
  (the local request written back by the failed node, which includes the
  upstream contributions). The exact contribution count can distinguish a
  64-contribution `TooManyHops` from a shorter dead end, but not the
  reason.
- A failed forward at the origin writes the local request (one
  contribution); a `NoRoute` at the origin also writes one contribution. The
  client cannot distinguish those two without out-of-band topology
  information.

The `Message` enum has no refusal variant, so a client that wants to
distinguish `NoRoute`/`TooManyHops`/failed forward must add an out-of-band
convention or inspect the engine/logs; the current wire format does not
carry it. The engine's `HandleOutcome` is not serialized. This is a
design/behavior fact, not a bug claim; the finding records it and leaves
the policy as Unknown/Inferred.

## What the source tests cover

The engine tests (`engine.rs:691-749`) cover the budget boundary and the
answerable long chain:

- `a_request_at_the_hop_budget_is_not_forwarded`: with
  `MAX_ROUTE_HOPS - 2` incoming contributions, `handle` returns `RouteTo`
  and the request has `MAX_ROUTE_HOPS - 1` contributions; with
  `MAX_ROUTE_HOPS - 1`, it returns `TooManyHops` and the request has
  `MAX_ROUTE_HOPS` contributions. The comment says the chain length is
  checked after the node adds its own contribution, so the node forwards
  only while the chain it would pass on is under the budget; the refusal
  still records the node's participation.
- `the_hop_budget_does_not_stop_a_node_that_can_answer`: with
  `MAX_ROUTE_HOPS + 500` incoming contributions and an answerable resolver,
  `handle` returns `Answered` and sets the answer. The comment says the
  budget bounds forwarding, not answering.

These are source-inspected tests, not executed. The TCP chain test
(`integration.rs:70-139`) uses three hops and does not exercise `NoRoute`,
`TooManyHops`, or a failed forward; it does not inspect the pads or the
`HandleOutcome` values. The inspected engine budget tests and the TCP chain
test do not cover the `forward_and_observe` failure branches (connect/
write/read/non-Request) or the client-relay write; the socket.rs tests were
not audited for a failed-forward/client-relay case. The 0413 finding covers
the successful chain; 0414 covers the refusal/observation boundary that it
leaves untested.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0414a | `Request`/`Contribution` fields (no outcome/status), `HandleOutcome` variants, `MAX_ROUTE_HOPS`, `handle` append/resolve/budget/route/no-reinforcement, `route`'s empty-neighbor `None`, and the budget/answerable tests | `crates/oag-imagination/src/engine.rs:31-78`, `:259-294`, `:454-558`, `:691-749` |
| B-0414b | `Message` variants, `send`/`send_with` answer-agnostic behavior, `serve_on` outcome handling and local-request writeback, `forward_and_observe` connect/write/read failures, `Answered`/`Forwarded`/`Failed`, ignored client-relay write | `crates/oag-imagination/src/socket.rs:41-47`, `:86-123`, `:488-550`, `:610-654` |
| B-0414c | The three-chain test uses three hops and does not exercise refusals; the companion full-stack test is a single-node answer | `crates/oag-imagination/src/integration.rs:29-139` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep` against the commit. No engine, test, server, client, or
database was run. The imagination head is unchanged from 0413.

## Labels

- **Implemented:** the `Request`/`Message` wire types without a status
  field; the engine's append/resolve/budget/route order and no-reinforcement
  rule; the near/at-limit `RouteTo`/`TooManyHops` behavior and the
  answerable-long-chain `Answered` behavior; `route`'s empty-neighbor
  `None` and always-`Some` with neighbors; the TCP `serve_on` outcome
  handling and local-request writeback; `forward_and_observe`'s connect/
  write/read/non-Request `Failed` path, `Answered`/`Forwarded`
  classification, relay, and ignored client-relay write; the
  `NoRoute`/`TooManyHops`-as-unanswered-request and `Forwarded`-propagation
  behavior; the source tests' budget/answerable expectations.
- **Documented intent / recorded experiment result:** the engine comments
  that the budget bounds forwarding, not recording or answering; the
  `forward_and_observe` comment that an answered chain strengthens, an
  unreachable one weakens, and a forwarded-but-unanswered one is left
  alone; the test comments about the check after the node's contribution
  and the budget not stopping an answer; and the source tests' expectations.
- **Inferred:** that `NoRoute` is effectively the empty-neighbor refusal
  (with non-empty neighbors `route` always returns `Some`); that the client
  cannot distinguish the refusal reasons from the wire response; that a
  failed forward at the origin and a `NoRoute` at the origin both produce a
  one-contribution unanswered request; that the upstream hops before a
  relayed dead end observe `Forwarded` and are not penalized; and that the
  ignored client-relay write can turn a clean refusal into a reset/timeout.
- **Unknown:** whether the missing status/outcome field is intentional and
  whether clients are expected to infer refusals from `answer: None` and
  contribution counts; whether the engine should distinguish `NoRoute` from
  `TooManyHops` on the wire; whether a `TooManyHops` refusal should include
  an explicit reason; whether the client-relay write should be retried or
  the failure surfaced; and whether the `Forwarded` classification of a
  dead end is intended or should penalize the path. The finding does not
  propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0413. 0414 documents the refusal/observation boundary named
by 0413's next investigation and does not supersede 0401-0413. The engine
budget tests and the TCP chain test are source-inspected, not executed.

## Next investigation

Named next file/symbol: the pad-learning effect under real TCP forwarding —
`engine.rs:561-585` (`observe_hop` gains/penalties/floor/normalize) combined
with `socket.rs:617-654` (which hop gets which outcome in the chain), or
the client-side handling of `answer: None` in the examples/tests (for
example whether any client checks the answer or treats it as a normal
response). The refusal paths are closed; the next mechanism is the
observation/learning loop or the client's unanswered-request policy.
