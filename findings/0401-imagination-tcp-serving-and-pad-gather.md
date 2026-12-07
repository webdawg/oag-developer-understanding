# 0401 — Imagination's TCP serving loop and pad gathering: one message per connection, local pads, and an unbounded engine path

**Claim.** `crates/oag-imagination/src/socket.rs` is a thin TCP carrier for the
imagination engine, and its serving loop is the path that turns a wire request
into an engine contribution, a resolver answer, or a forwarded hop. Each
connection carries exactly one message exchange. A `Request` is handled by
`Engine::handle`, which appends this node's contribution, tries the resolver,
and either answers or returns `RouteTo(next)`; the carrier then forwards the
same request to the next node and relays the reply, observing the hop so the
engine can learn. A `PadRequest` returns the node's **local** data pad; the
`pad_id` field is not honored by this path. `gather_file_with` fans out
`PadRequest`s to the nodes with at most 32 in flight, collects the local pads,
and lets `datapad::gather`/`reconstruct` select by the manifest's `pad_ids`.
The server is TCP-only for forwarding: `serve`'s `forward_and_observe` uses
`TcpStream` directly, not the `Transport` trait. The inbound read and the
upstream forward are each timed out at 30 seconds, but the engine's
`handle`/resolver path is not wrapped in a `Limits` timeout; the
`max_connections` semaphore bounds concurrency, not duration.

## Why it matters

A developer wiring the imagination engine needs to know that the TCP server is
a one-message-per-connection front end, not a stream protocol; that pad
gathering is a collect-all-and-select-by-manifest design rather than a
per-pad request; that the `pad_id` field is a seam that the current serve path
does not use; and that the timeout bounds cover the wire read and the
forwarded hop, not the resolver or the engine's own work. The pad gather is
all-or-nothing: one unreachable node fails the whole file, and the manifest's
pad IDs, not the request's `pad_id`, decide which pads are needed.

## The wire and the one-message loop

The wire shape is a 4-byte big-endian length prefix followed by a JSON
`Message` (`socket.rs:6-10,54-72`). `Message` is `Request(Request)`,
`PadRequest(PadRequest { pad_id })`, or `PadResponse(DataPad)` (`:41-52`).
`read_message` reads exactly four bytes, rejects a length above
`MAX_MESSAGE_BYTES` (16 MiB), allocates the body, and parses JSON
(`:54-63`). `write_message` serializes, writes the length, then the body
(`:66-72`). A peer that sends a malformed or oversized body gets an
`io::Error`, not a partial message.

`serve` binds an address and calls `serve_on`, which calls
`serve_on_with_limits` with `Limits::default()` (`:451-493`). The defaults are
`inbound_read = 30s`, `upstream = 30s`, and `max_connections = 1024`
(`:34-39,460-484`). `serve_on_with_limits` creates a semaphore and, **before
accepting**, acquires a permit; the permit moves into the spawned task and is
held until that connection finishes (`:497-549`). If the semaphore is closed,
the loop returns `Ok(())`; otherwise a full server stops taking new
connections rather than queuing them unread. This bounds concurrency, not the
duration of a held permit.

For each connection the task reads one message with the inbound timeout
(`:514-521`). A read error or timeout drops the connection with no log line.
The dispatch is:

- `Message::Request(mut request)`: lock the engine and call
  `engine.handle(&mut request, &*resolver)` (`:522-540`). If the outcome is
  `RouteTo(next)`, call `forward_and_observe(next, &request, &mut stream, &engine,
  limits.upstream)`; if it returns `Some`, the reply has been relayed and the
  task returns. If it returns `None`, the loop falls through and writes the
  mutated `request` back to the client. For `Answered`, `NoRoute`, or
  `TooManyHops`, the same write-back happens.
- `Message::PadRequest(_)`: ignore the incoming `pad_id`, lock the engine, read
  `engine.data_pad()`, and write `Message::PadResponse(pad)` (`:542-545`).
- `Message::PadResponse(_)`: do nothing (`:546`).

`Engine::handle` appends a `Contribution` for this node before trying the
resolver; the `previous` value is the last contribution's chain value, or
genesis for the first (`engine.rs:517-528`). It then tries
`resolver.resolve(&Target::infer(&request.target), &request.payload)`
(`:530-534`). On an answer it stores it and returns `Answered`. If there is no
answer, it checks `request.contributions.len() >= MAX_ROUTE_HOPS` (64)
**after** the resolver attempt and returns `TooManyHops` without routing
(`:536-546`). Otherwise it routes with `route(&self.pad, &self.neighbors,
&seed)`, where the seed is the current chain value, and returns `RouteTo(next)`
or `NoRoute` (`:548-557`). The engine deliberately does not reinforce here:
it cannot know whether the hop was good until the carrier observes the reply
(`:510-516,548-554`). `observe_hop` is the only pad-learning call: `Answered`
multiplies the neighbor's slot by `exp(0.1)`, `Forwarded` does nothing,
`Failed` multiplies by `exp(-0.1)`, then normalizes and re-applies the routing
floor (`engine.rs:561-584`; `HopOutcome` at `:301-315`).

`forward_and_observe` (`socket.rs:617-654`) is hardcoded TCP: it connects to
`next` with the upstream timeout, writes the request, reads one
`Message::Request`, and classifies the reply as `Answered` if
`response.answer.is_some()` or `Forwarded` otherwise. It observes the hop,
relays the response to the client, and returns `Some(())`. A connect, write,
or read failure — or any upstream message that is not a `Message::Request` —
observes `Failed` and returns `None`; the client then receives its own mutated
request, with the current contribution and the partial chain, and no answer.
The timeout covers the upstream connect, write, and read, not the engine's
`handle`/resolver at either end.

## The pad gather

`gather_file` is `gather_file_with` over a `TcpTransport` (`:561-564`).
`gather_file_with` (`:566-607`) creates a semaphore of
`MAX_CONCURRENT_GATHERS` (32), a `JoinSet`, and one task per node. Each task
acquires a permit, sends
`Message::PadRequest(PadRequest { pad_id: String::new() })` through the
transport, and returns the response. The tasks are joined; every response must
be a `Message::PadResponse`, otherwise the function returns `NotAPad`. The
collected pads are passed to `datapad::gather(manifest, &pads)` and then
`datapad::reconstruct(manifest, shards)`. The manifest order is restored by
`datapad::gather`, which builds a pad-ID map and walks `manifest.pad_ids` in
order; the completion order of the `JoinSet` does not matter. The gather is
all-or-nothing: one transport error, one non-pad response, one missing manifest
pad, or one shard-count/order/hash failure aborts the whole reconstruction.

The important implementation detail is the **empty `pad_id`**. `gather_file_with`
sends an empty `PadRequest.pad_id` to every node, and `serve_on_with_limits`
ignores the `pad_id` in the `Message::PadRequest` branch, returning the node's
local `data_pad()`. `Engine::data_pad` returns `DataPad { pad_id: self.node_id,
values: self.pad.clone(), shard: self.shard.clone() }`
(`engine.rs:501-508`). So the server cannot honor a request for a specific
remote pad in this path; the client asks every node for its local pad, and the
manifest's `pad_ids` select which collected pads are used. The `PadRequest`
field is a seam for a future specific-pad carrier, but the current TCP serve
and the current gather do not wire it as a selector. If the node list does not
contain the exact pads named in the manifest, `datapad::gather` returns
`CountMismatch`; if it contains them but the shards are wrong,
`datapad::reconstruct` returns `CountMismatch`, `OutOfOrder`, or
`HashMismatch`. Extra pads whose IDs are not in the manifest are collected but
not used.

The source tests inspect this path, but they were not run by this writer:
`a_file_is_gathered_from_two_nodes_and_reconstructed` builds two engines with
different shards and a manifest of `node-a`/`node-b`, and
`gathering_fans_out_with_a_bounded_concurrency` uses a tracking transport to
assert a peak of 32 (`socket.rs:839-938`). The `PadRequest` empty ID is why
the gather works at the level of "collect local pads and select by manifest"
rather than "request the shard named by the manifest."

## The timeout and scope gap

The `Limits` doc says, "`Timeouts` make each connection finite, but not their
number" (`:460-464`). That is true for the inbound read and the upstream
forward, but not for `Engine::handle`/resolver: `serve_on_with_limits` wraps
only `read_message` in `limits.inbound_read` (`:516-521`). Once the message is
read, the engine lock and the resolver are called without a timeout; a resolver
that never returns holds the semaphore permit, the task, and the connection.
The `max_connections` bound still caps how many such tasks can exist, but not
how long they can last. The upstream path is bounded by `limits.upstream` for
the forward connect/write/read, and the engine at the far end has its own
resolver behavior, but the carrier does not impose a total per-request deadline
that includes the local handle/resolver. This is a code-reading gap, not an
observed hang; the source has no test that blocks the resolver.

Two scope asymmetries are also visible:

- `serve` is TCP-only. Its forwarding uses `TcpStream` directly
  (`:624-652`), not the `Transport` trait. `gather_file_with` can use any
  `Transport` (the test uses a tracking carrier), but a custom transport can
  gather; it cannot replace the TCP server's forwarding. The `Transport` trait
  is a send-side seam, not a server abstraction.
- The engine is described as transport-agnostic (`socket.rs:74-84`), but the
  TCP server is a concrete carrier. Reticulum, IPFS, and tunnel transports
  have their own servers/carriers; this file's `serve` is the TCP one. The
  `Message` enum and the engine's `HandleOutcome` are shared, but the
  forwarding loop is not.

There is no graceful shutdown, no signal handling, and no logging in the serve
loop; it runs until the process ends. The `JoinSet` in gather is dropped on an
early error, which aborts the outstanding gather tasks; the serve loop's
per-connection tasks are detached and hold their permit until they finish.

## What is durable, rejected, and left behind

Durable in this file: none of the socket state. The engine's pad, neighbors,
dream log, and shard live in the `Engine` passed in; `socket.rs` does not own or
persist that state, but it mutates it through `Engine::handle` and
`observe_hop` (contributions, dreams, and the pad's routing weights). A
`PadRequest` returns a clone of the local `DataPad`; the server does not store
the request. A forwarded request is the same mutable `Request` with the
current contribution appended; the upstream appends its own. The final response
carries the chain back, so the client sees every hop that contributed.

Rejected or failed:

- Oversized or malformed frames: `read_message` returns `InvalidData`; the
  connection is dropped.
- Inbound read timeout: the connection is dropped with no log.
- Forward connect/write/read timeout or a non-`Request` upstream reply:
  `observe_hop(Failed)`, no relay, and the client gets its own mutated request
  back with no answer.
- `NoRoute`/`TooManyHops`: the client gets the request with the current
  contribution and no answer. The `TooManyHops` check happens after the
  resolver attempt, so a node that can still answer will answer even at the
  hop budget.
- A `PadRequest` returns the local pad regardless of the requested `pad_id`.
  A client asking for a remote pad by ID cannot do that through this path.
- A gather with a missing pad, a non-pad response, a shard count/order problem,
  or a hash mismatch returns the corresponding `DataPadError`; there is no
  retry and no partial-file fallback.
- An incoming `PadResponse` to a TCP server is a no-op. It is not a request
  the server answers.

The `MAX_ROUTE_HOPS` budget bounds the chain length, not the total bytes. The
outer `MAX_MESSAGE_BYTES` (16 MiB) is the frame cap; the engine has no
visited-set, so a two-node cycle can consume contributions until the 64-hop
budget is reached. The comment at `engine.rs:67-78` explains that the budget
bounds the amplification that would otherwise grow the message until the
frame cap rejected it.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0401a | `Message`/`PadRequest`, 4-byte JSON framing, 16 MiB cap, `TcpTransport`, `send_with` | `socket.rs:41-123` |
| B-0401b | `serve`, `serve_on`, `serve_on_with_limits`: defaults, pre-accept semaphore, inbound read timeout, dispatch, engine handle, route/forward/write-back, `PadRequest` local-pad response, incoming `PadResponse` no-op | `socket.rs:448-550` |
| B-0401c | `forward_and_observe`: direct TCP connect/write/read, outcome classification, hop observation, relay, failure fallback | `socket.rs:610-654` |
| B-0401d | `gather_file`/`gather_file_with`: 32-concurrency semaphore, `JoinSet`, empty `PadRequest.pad_id`, `PadResponse` collection, `NotAPad`, `datapad::gather`/`reconstruct` | `socket.rs:552-607` |
| B-0401e | `Engine::handle` contribution/resolver/`MAX_ROUTE_HOPS`/route/no-reinforce, `data_pad`, `observe_hop` pad update and floor | `engine.rs:440-584` |
| B-0401f | Tests for two-node gather, bounded fan-out, inbound timeout, unreachable hop; source inspection only | `socket.rs:656-1153` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep`. No server, node, test, migration, or client was run. The
imagination head is unchanged from the 0400 fetch.

## Labels

- **Implemented:** the 4-byte JSON framing and 16 MiB cap; the one-message
  serve loop; the pre-accept connection semaphore; the inbound read and
  upstream forward timeouts; the engine contribution/resolver/route sequence;
  the `MAX_ROUTE_HOPS` check after the resolver; the direct-TCP forward and
  `HopOutcome` observation; the local-pad response to `PadRequest`; the
  incoming `PadResponse` no-op; the 32-way gather fan-out; the
  empty-`pad_id` gather request; the `NotAPad`/`CountMismatch`/
  `OutOfOrder`/`HashMismatch` failures.
- **Documented intent / recorded experiment result:** the `Limits` doc's
  "Timeouts make each connection finite" claim, the transport-agnostic engine
  comment, the `MAX_ROUTE_HOPS` amplification rationale, and the source tests'
  described behavior. These are source comments/tests, not observations from
  this invocation.
- **Inferred:** that a resolver that never returns can hold a permit and
  connection indefinitely; that the server cannot select a specific remote pad
  by `pad_id` in the current path; that the gather is all-or-nothing by design
  rather than an oversight; and that the TCP-only forwarding is a scope limit
  of this carrier, not an engine limitation.
- **Unknown:** whether the resolver can block in a deployment and how long;
  whether the empty-`pad_id` gather is the intended protocol or a seam that a
  future carrier will use differently; whether a custom `Transport` is expected
  to serve as well as send; and whether the missing per-request engine deadline
  is a bug or a deliberate choice. The finding does not propose a source change.

## Change since the previously explained commit

The imagination head did not move since 0400. Findings 0192 and 0194 document
`datapad` and the transport seams; 0324-0326 document the receipt verifier and
the TCP/UDP frame limits. 0401 adds the serving loop itself: the
one-message-per-connection dispatch, the engine/route/observe path, the local
pad response and empty-`pad_id` gather, the 32-way fan-out, the direct-TCP
forwarding, and the timeout scope gap. It does not supersede 0192, 0194, 0324,
0325, or 0326.

## Next investigation

Named next file/symbol: `crates/oag-imagination/src/target.rs`, specifically
`Target::infer`, the `Resolver` trait, and the `LocalResolver`/`FnResolver`
seams (the 0322 next investigation). That path decides what a request's JSON
target becomes and how the resolver answer is produced; it is the missing
input to the `Engine::handle`/resolver step documented here. If that is
closed, the next gap is the dream log and receipt verification interaction
(`Engine::dreams`, `verify_receipt`) rather than another transport carrier.