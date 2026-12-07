# 0417 — The imagination client API contract and the absent unanswered-request policy

**Claim.** The imagination repository's client surface is `send`/`send_with`
over a `Transport` (TCP, Reticulum, IPFS, HTTP, UDP, or a custom carrier)
plus the separate `ReticulumCarrier::send` -> `Option<Message>` API. The
API returns a `Message::Request` with `answer: None` as a normal `Ok` (or
`None` for the Reticulum carrier); it does not distinguish `NoRoute`,
`TooManyHops`, a relayed dead end, or a failed forward, does not retry or
fall back, and does not surface a typed refusal. The repository's call
sites are tests: the successful tests assert `Some` (or the request ID for
the IPFS retrieve), the unreachable test asserts `None` and the local
contribution, the full-server test checks only `is_ok()`/elapsed time, and
the Reticulum test retries at the test level and asserts `None` for an
unknown/bad destination. No example or production client implements a
retry/fallback/typed-refusal policy; `examples/node.rs` is a server and
`examples/convergence.rs` is a pad-learning loop that calls the engine
directly, not the TCP client. A client must add the policy, and the wire
format gives it no refusal reason beyond `answer: None` and the
contribution count/contents.

## Why it matters

A developer using the imagination engine as a client needs to know that
`send(...).await` returning `Ok` means "the server replied with a request",
not "the request was answered". The `answer` field is the only answer
signal, and `None` is ambiguous: it can be `NoRoute`, `TooManyHops`, a
failed forward, a relayed dead end, or a server that dropped the answer.
The contribution list is the only metadata; the `HandleOutcome` and the
engine's internal route state are not serialized. The call-site audit
shows the tests' differing strictness (Some assertions, a None assertion,
an `is_ok()`-only assertion, and an ID-only assertion), which is a useful
map of what the current suite actually guarantees. The absence of a
client policy is the gap: a production client needs a decision (retry,
fallback, surface, or treat as a valid empty answer), and the API does not
provide one.

## The client API contract

`Message` (`socket.rs:41-47`) is `Request(Request)`, `PadRequest(PadRequest)`,
and `PadResponse(DataPad)`. `Request` (`engine.rs:31-45`) has `id`, `target`,
`payload`, `contributions`, and `answer: Option<Value>`; there is no
status/outcome/route/error field. `HandleOutcome` (`engine.rs:454-466`) is
internal and not serialized.

`Transport` (`socket.rs:78-84`) is a trait with `send(address, message) ->
io::Result<Message>`. `TcpTransport` (`:86-102`) is a plain
connect/write/read: `TcpStream::connect`, `write_message`, `read_message`.
It has no client-side timeout, retry, answer check, or fallback. The
server's 30 s inbound/upstream limits are server-side (0401/0414); the
client must wrap its own `timeout` if it wants a deadline.

`send` (`:104-108`) calls `send_with(&TcpTransport, address, request)`.
`send_with` (`:110-123`) clones the request, sends
`Message::Request(request.clone())`, and matches the response:

- `Message::Request(response)` -> `Ok(response)`, **regardless of
  `response.answer`** (including `None`);
- any other `Message` -> `Err(io::Error` kind `InvalidData`, "expected a
  request response")`;
- transport errors propagate from `?` (connect/write/read/`read_message`
  JSON/too-large).

`read_message` (`:54-64`) enforces the 16 MiB `MAX_MESSAGE_BYTES`
(`socket.rs:25-26`) and returns `InvalidData` for a larger declared length
or bad JSON; `write_message` (`:66-72`) propagates serialization/I/O
errors. A client that wants a timeout must wrap the call (the tests do at
`socket.rs:785-787` and `:824-830`).

The Reticulum crate has two boundaries. `ReticulumCarrier::send`
(`oag-imagination-reticulum/src/lib.rs:317-325`) returns
`Option<Message>` and maps every error to `None`. `Transport::send`
(`:330-342`) calls the carrier and maps `None` to
`io::Error` kind `TimedOut` with the message "reticulum send failed".
So a Reticulum client using `send_with`/`Transport` gets a generic
timed-out io error, while a client using `ReticulumCarrier::send` gets
`None`; neither distinguishes no-announce/link-closed/reply-timeout. The
loopback test uses `ReticulumCarrier::send` directly (`:49-123`), not
`send_with`.

`gather_file_with` (`socket.rs:572-607`) is a separate client: it sends
`PadRequest` messages with `Transport::send`, requires every response to be
`Message::PadResponse` (else `DataPadError::NotAPad`), and calls
`datapad::gather`/`reconstruct`; it does not use `send`/`send_with` and
does not inspect `answer`. Its error mapping is 0410.

## Call-site audit

| Site | API | What it asserts | `answer: None` handling | Retry/fallback |
| --- | --- | --- | --- | --- |
| `integration.rs:62-64` full-stack real-oag-DB test | `send(...).await.unwrap()` | `answer == Some("answer")`; first contribution is the hex node id | None: the unwrap only fails on I/O/non-Request; the subsequent `Some` assertion would fail if the answer were missing | None |
| `integration.rs:125-133` 3-node chain | `send(...).await.unwrap()` | `answer == Some("answer-from-c")`; 3 contributions in A/B/C order | None: the `Some` assertion is the only guard | None |
| `socket.rs:705-707` 2-node TCP chain | `send(...).await.unwrap()` | `answer == Some("answer-from-b")`; 2 contributions | None: the `Some` assertion is the only guard | None |
| `socket.rs:785-793` full-server/limit test | `timeout(5s, send(...)).await` | `is_ok()` and elapsed >= 200 ms (the second client waits for the stalled first to release the only connection) | None: it does not inspect the answer at all; an unanswered response would still satisfy `is_ok()` | None |
| `socket.rs:824-835` unreachable next hop | `timeout(5s, send(...)).await.expect(...).unwrap()` | `answer == None`; 1 contribution `node-a`; the call returned | Yes: this is the only client test that treats `None` as the expected result; it does not retry/fallback | None |
| `socket.rs:962-969` IPFS publish | `PublishingIpfsTransport::send(...).await.unwrap()`, match `Message::Request` | `answer == Some({"cid": "QmPublished"})` | None | None |
| `socket.rs:983-990` HTTP | `HttpTransport::send(...).await.unwrap()`, match `Message::Request` | `answer == Some("over http")` | None | None |
| `socket.rs:1021-1028` HTTP CONNECT tunnel | `ProxiedTransport::send(...).await.unwrap()`, match `Message::Request` | `answer == Some("via tunnel")` | None | None |
| `socket.rs:1077-1081` IPFS retrieve | `IpfsTransport::send(...).await.unwrap()`, match `Message::Request` | `request.id == "req-ipfs"` only | None: it does not assert the answer; the gateway returns the published request (which had no answer), so this is an ID/echo check, not an engine-answer check | None |
| `socket.rs:1101-1102` UDP | `send_with(&UdpTransport, ...).await.unwrap()` | `answer == Some("udp-answer")` | None | None |
| `socket.rs:1132-1133` custom in-memory | `send_with(&InMemory, ...).await.unwrap()` | `answer == Some("in-memory")` | None | None |
| `oag-imagination-reticulum/tests/loopback.rs:57-81` success | `ReticulumCarrier::send` in a retry loop (200 ms sleep, 45 s outer timeout) | `Some` reply; answer `Some("answered over reticulum")`; 1 contribution `server-node` | None: the loop treats `None` as "try again" until the 45 s timeout; it does not fall back to another destination | Test-level retry only; the carrier itself has no retry |
| `oag-imagination-reticulum/tests/loopback.rs:94-107` unknown destination | `ReticulumCarrier::send` | `None`; elapsed < 10 s (announce wait 2 s) | Yes: `None` is the expected soft failure | None |
| `oag-imagination-reticulum/tests/loopback.rs:117-123` bad address | `ReticulumCarrier::send` | `None` | Yes: `None` is the expected soft failure | None |

The examples: `examples/node.rs:23-54` is a server (load adapter, build
resolvers, call `socket::serve`); it never calls `send`/`send_with`.
`examples/convergence.rs:32-...` is a pad-learning loop using
`Engine::with_source`/`handle`/`observe_hop`/`reinforce` directly, not the
TCP client. No production client in the repository calls `send` or
`send_with`; the call sites above are all tests (plus the
`gather_file_with` PadRequest path, which is separate).

The base project's transfer client (`oag-api`/`oag-cli`, 0403) has a
different contract: it verifies a receipt and writes `--out` only after
success. It is not the imagination engine client and does not apply to the
engine's `answer: None`; the imagination `PeerResolver`/`HttpPeerFetcher`
is a resolver-side transfer client (0402/0403), not the engine-response
client. A developer conflating the two would miss that the imagination
client has no receipt/outcome type at all.

## What the API does and does not give a client

Given `Ok(request)` with `answer: None`, the client can inspect:

- `request.contributions.len()` and the contribution `node_id`/`value`/
  `previous` values. A one-contribution unanswered request at the origin is
  consistent with `NoRoute` or a failed forward; a longer chain is
  consistent with a relayed dead end or a failed forward after upstream
  hops. A 64-contribution request is consistent with `TooManyHops` (or a
  64-node dead end), but the wire has no reason field. The client cannot
  distinguish `NoRoute` from `TooManyHops`, or a failed forward from a
  relayed dead end, without out-of-band topology/knowledge.
- `request.id`, `target`, and `payload` are echoed/mutated; they do not
  encode the refusal.
- The engine's `HandleOutcome` and pad are not in the response. The
  `NoRoute`/`TooManyHops` variants exist only in the server's internal
  match; the wire writes a `Request` with `answer: None`.

There is no retry helper, no fallback neighbor/resolver selection, no
deadline in the API, no typed refusal, and no acknowledgment/retry on the
server. A client that retries the same request after `TooManyHops` will
likely get the same refusal unless the chain/pad changed; after a transient
failed forward, a retry may succeed; after a relayed dead end, retrying the
same node may repeat the dead end. The client would need its own policy and
topology knowledge. The `Transport` trait only moves one message; the
`ReticulumCarrier` adds the Option/None soft-failure behavior. The
`gather_file_with` client has its own all-or-nothing/error contract (0410),
not the request/answer contract.

The tests' differing strictness is itself a finding: the successful tests
assert `Some` (or the ID for the IPFS retrieve), the unreachable test
asserts `None` and treats it as expected, and the full-server test checks
only that the second client is eventually served (`is_ok()`/elapsed), so it
would not notice an unanswered response. The IPFS retrieve test checks the
request ID, not the answer, because the gateway returns the published
request (which had no answer); it is a carrier round-trip check, not an
engine-answer check. The Reticulum success test retries at the test level,
which is a client-side policy, but it is test-only and does not fall back.

## Labels

- **Implemented:** the `Message`/`Request` wire types without a status
  field; the `Transport`/`TcpTransport`/`send`/`send_with` contract
  (Ok for any `Message::Request`, including `answer: None`; InvalidData for
  a non-Request; transport/I-O/JSON/too-large errors); the 16 MiB read
  cap; the Reticulum `ReticulumCarrier::send` Option and `Transport::send`
  TimedOut mapping; the `gather_file_with` PadRequest/NotAPad contract; the
  call-site assertions and the absence of retry/fallback/policy in the
  inspected examples/tests; the base transfer client's different
  receipt/outcome contract (0403).
- **Documented intent / recorded experiment result:** the doc comments that
  `send` returns "its response -- the answer plus the metadata chain" and
  that `send_with` is the carrier seam; the test comments about the
  unreachable hop returning a response rather than hanging, the Reticulum
  soft failure, and the 200 ms/45 s retry; and the source tests'
  expectations.
- **Inferred:** that the call-site audit is complete for the imagination
  crate (the only `send`/`send_with`/`Transport::send` request clients are
  the tests and `gather_file_with`); that no example/production client
  implements a policy; that `None`/`answer: None` is ambiguous among
  `NoRoute`, `TooManyHops`, a failed forward, a relayed dead end, and a
  server bug; that the full-server test would not notice an unanswered
  response; and that the IPFS retrieve test is an ID/echo check, not an
  engine-answer check.
- **Unknown:** what a production client should do on `answer: None`
  (retry, fallback, surface, or treat as valid); whether a status/outcome
  field or a typed refusal is planned; whether the contribution count is
  sufficient for a client to distinguish refusals; whether the base
  transfer receipt path should be reused for a typed engine refusal; whether
  the Reticulum `None` vs TCP `Ok(None)` distinction is intentional; and
  whether the test-level Reticulum retry should be moved into a reusable
  client. The finding does not propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0416. 0417 documents the client-side unanswered-request
policy named by 0416's next investigation and does not supersede
0401-0416. The pad-inspection test remains the other branch of that next
investigation.

## Next investigation

Named next file/symbol: the pad-inspection test that keeps the
`Arc<Mutex<Engine>>`/engine handle (or a callback) and reads `engine.pad`
after a real TCP forward, asserting the one-hop gain/penalty and floor for
`Answered`/`Failed`/`Forwarded` — or, if a client policy is to be built,
the base transfer receipt client's error/outcome handling in
`oag-api`/`oag-cli` (0403) as a possible typed-refusal model. The
client-side policy is closed; the next mechanism is the pad-inspection
test or a typed-refusal model.
