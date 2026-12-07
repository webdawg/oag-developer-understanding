# 0408 — The alternate carriers: HTTP CONNECT, the IPFS publish/read pair, the HTTP API, and the UDP loop

**Claim.** `socket.rs` defines a small set of carriers around the same
`Transport` trait and a `ReticulumCarrier` seam. `ProxiedTransport` tunnels
another carrier through an HTTP CONNECT proxy: it sends
`CONNECT host:port HTTP/1.1`, requires a 200 status line, then runs the
normal 4-byte-length JSON message exchange over the tunnel. `HttpIpfsPublisher`
POSTs a multipart file to `<api>/api/v0/add` and returns the API's `Hash`;
`PublishingIpfsTransport` publishes a message and answers with
`{"cid": ...}` while ignoring the destination address. `IpfsTransport` treats
the address as a CID, fetches the bytes through a `CidFetcher`, and parses
them as a `Message`; it is the read half. `HttpTransport` POSTs JSON to
`<address>/oag-imagination/v1/message` and parses the JSON reply.
`UdpTransport` sends one JSON datagram and waits for one reply, with
`MAX_DATAGRAM_BYTES = 65_507`; `serve_udp_on` loops over datagrams, silently
drops unparseable ones, handles only `Message::Request`, ignores the
`HandleOutcome`, and sends the mutated request back to the peer, so it is for
local answers, not multi-hop forwarding. `ReticulumCarrier` is a trait seam
with no implementation in the inspected imagination source. The carriers are
seams/composition, not a new protocol; the engine's routing logic is
unchanged. The UDP server has no TCP-style connection limit, pre-accept
semaphore, or per-request deadline; it has a datagram receive buffer and a
parse-and-continue loop.

## Why it matters

A developer needs to know which carriers exist, what each one does with the
address and the message, where the address is ignored or reinterpreted, what
fails and what is swallowed, and which carriers are actually implemented
versus seams. The IPFS pair is a write half and a read half with different
addressing semantics (publish ignores the destination; fetch treats the
address as a CID). The proxy carrier tunnels the existing message framing
rather than speaking HTTP after CONNECT. The UDP carrier is connectionless
and local-answer-only; it does not forward routed requests the way the TCP
server does. The `ReticulumCarrier` is a trait, not a working carrier in this
crate. The UDP server's silent drops and ignored outcome are the failure
surfaces a developer needs to know before using UDP as a deployment carrier.

## The carriers at a glance

| Carrier | Address meaning | Message handling | Main failure |
| --- | --- | --- | --- |
| `ProxiedTransport` | target address, scheme stripped | CONNECT tunnel, then normal framed JSON | tunnel not 200, connect/read/write error |
| `HttpIpfsPublisher` | IPFS HTTP API base | multipart `file` part to `/api/v0/add`, returns `Hash` | transport/non-success/parse/missing `Hash` -> `None` |
| `PublishingIpfsTransport<P>` | ignored | publish, answer `{"cid": ...}` on a `Request` | publish failure -> io error |
| `IpfsTransport<F>` | CID | fetch bytes by CID, parse as `Message` | fetch `None` -> NotFound, bad JSON -> InvalidData |
| `HttpTransport` | base URL | POST JSON to `/oag-imagination/v1/message`, parse JSON reply | transport/non-success/parse error |
| `UdpTransport` | UDP `host:port` | one JSON datagram out, one datagram in | bind/connect/send/recv/parse error |
| `ReticulumCarrier` | destination | trait seam only | no implementation in this crate |

## The proxy carrier

`ProxiedTransport` (`socket.rs:148-197`) is `new(proxy)` plus the `Transport`
implementation. `send` does:

1. Strip a leading `http://` or `https://` from the target address
   (`target`), leaving `host:port` for the CONNECT request. The stripping is
   `trim_start_matches` applied twice, so it removes a leading scheme once;
   it does not parse userinfo, paths, or ports.
2. `TcpStream::connect(&self.proxy)` and write
   `CONNECT {target} HTTP/1.1\r\nHost: {target}\r\n\r\n`.
3. Read up to 1,024 bytes, lossy-convert to a string, and require the
   response to start with `HTTP/1.1 200` or `HTTP/1.0 200`. Any other
   status, a short read that does not contain a 200 status line, or a read
   error returns an io error ("tunnel was not established" for a non-200).
4. If the tunnel is up, `write_message` the request and `read_message` the
   reply over the same stream.

It does not parse the proxy response headers beyond the status line, does not
handle proxy authentication, does not loop to read a full header block, and
does't support a proxy response split across more than the 1,024-byte read
without a second read. The tunnel carries the normal
`write_message`/`read_message` framing (4-byte big-endian length plus JSON),
not HTTP after CONNECT. The test `a_message_travels_through_an_http_connect_tunnel`
(`socket.rs:994-1031`) uses a minimal proxy that reads the CONNECT, connects
to the target, returns `HTTP/1.1 200 Connection Established`, and
bidirectionally copies; the target answers with a framed message. The test
is source-inspected, not executed.

## The IPFS publisher and the two IPFS transports

`IpfsPublisher` (`socket.rs:199-206`) is a `Send + Sync` seam:
`publish(message) -> Option<String>` (the CID). The base
`PinningProvider` or an IPFS client is meant to adapt to it. The imagination
crate does not depend on the IPFS crate.

`HttpIpfsPublisher` (`:208-245`) posts a multipart form with one file part
named `file` and filename `message` to
`{api}/api/v0/add` (trailing slash trimmed). It serializes the `Message` to
JSON, sends it, returns `None` on a transport error or non-success status,
parses the JSON body, and returns the string at `Hash`. It does not set a
timeout, verify the CID, pin, or inspect the API's errors beyond the
`Hash` field. The test `a_message_is_published_to_ipfs_and_returns_its_cid`
(`:940-971`) uses a minimal HTTP API that accepts the request and returns
`{"Hash": "QmPublished"}`; the transport's answer is
`{"cid": "QmPublished"}`. The test is source-inspected, not executed.

`PublishingIpfsTransport<P: IpfsPublisher>` (`:247-284`) is the write half.
`send` ignores the `address`, calls `publisher.publish(message)`, and on
`None` returns an io error ("publish failed"). On success it clones the
message and, if it is a `Message::Request`, sets `answer =
{"cid": cid}`; it returns the cloned message. It does not forward the
message to a destination; the publish is the side effect. The address is
deliberately unused. It only injects the CID for a `Request`; for other
message variants it returns the message unchanged without an answer.

`IpfsTransport<F: CidFetcher>` (`:286-321`) is the read half. `send` treats
the `address` as a CID, calls `fetcher.fetch(address)`, and on `None` returns
an io error of kind `NotFound` ("CID not found"). It parses the fetched bytes
as a `Message` and returns it; invalid JSON returns an io error of kind
`InvalidData`. It ignores the input `_message`. It does not verify the CID
itself; the `CidFetcher` seam is responsible for fetching, and the base
`PinningProvider` can plug in without the IPFS crate. The test
`a_message_is_retrieved_from_ipfs_by_cid` (`:1033-1083`) uses a minimal
gateway and a `GatewayFetcher` that GETs `{gateway}/ipfs/{cid}` and returns
the body; the transport returns the published request. The test is
source-inspected, not executed. The `IpfsTransport`/`HttpIpfsPublisher`
pair is complementary, not a single automatic carrier: one publishes and
answers with a CID, the other fetches by CID and returns the stored message.

## The HTTP API carrier

`HttpTransport` (`socket.rs:323-364`) posts the `Message` as JSON to
`{address}/oag-imagination/v1/message` (trailing slash trimmed). A transport
error is an io error; a non-success status is an io error containing the
status; an invalid JSON reply is an io error of kind `InvalidData`. It does
not set a timeout, inspect response headers, or retry. The test
`a_message_travels_over_http` (`:973-992`) uses a minimal HTTP endpoint and
asserts the answer. The test is source-inspected, not executed. This is the
carrier for talking to an HTTP API (the base project's REST surface is the
motivation in the comment), not a generic HTTP proxy.

## The UDP carrier and server

`UdpTransport` (`socket.rs:382-408`) is one datagram in, one datagram out.
`send` serializes the message to JSON, binds an ephemeral UDP socket
(`0.0.0.0:0`), connects to the address, sends the JSON, allocates a receive
buffer of `MAX_DATAGRAM_BYTES` (65,507), receives one datagram, and parses
it as a `Message`. It does not reuse a socket, set a timeout, or pre-check
the serialized send length. The comment (`:382-386`) says datagrams are
capped at the UDP payload limit and a larger message is an error rather than
a silent truncation; the code relies on the UDP send/recv path for that
rather than an explicit length check, so the exact behavior for an oversized
message is OS/stack-dependent. The receive buffer is one datagram; a
fragmented or coalesced datagram is not reassembled by this code.
`MAX_DATAGRAM_BYTES` is 65,507 (`:410-411`).

`serve_udp` (`:413-421`) binds the given address and calls
`serve_udp_on`. `serve_udp_on` (`:423-446`) loops:

1. Receive one datagram into a `MAX_DATAGRAM_BYTES` buffer; get `(len, peer)`.
2. Parse the datagram as `Message`. On a parse error, `continue` (drop the
   datagram silently, no response, no log).
3. If the message is `Message::Request(mut request)`, lock the engine
   (`Arc<Mutex<Engine>>`), call `engine.handle(&mut request, &*resolver)`,
   and discard the `HandleOutcome`. Then serialize the mutated
   `Message::Request(request)` and `send_to` it back to `peer`; if the
   serialization or send fails, the result is ignored (`let _ = ...`).
4. Any other message variant (`PadRequest`, `PadResponse`) is dropped: the
   UDP loop only responds to a `Message::Request`, and it does not answer
   pad requests or return pads.

The UDP server therefore does not forward a routed request. The engine may
return `RouteTo(next)` with a contribution added and no answer; the server
ignores the outcome and sends the mutated request back to the original peer,
which may see a request rather than an answer. The comment (`:382-386`)
says UDP is for the local answer and a deployment needing multi-hop routing
over UDP would forward the reply to the client itself; the code does not
implement that forwarding. It also does not handle `PadRequest`/`PadResponse`,
so the UDP carrier is not a drop-in replacement for the TCP pad-gather
path. It has no `Limits`/timeouts/max-connections/pre-accept semaphore: no
per-datagram deadline, no connection count (UDP has no connections), and no
backpressure beyond the receive buffer. The `MAX_DATAGRAM_BYTES` buffer is
the only inbound size cap; the TCP `MAX_MESSAGE_BYTES` (16 MiB) does not
apply to UDP.

The test `a_request_travels_over_udp` (`:1085-1104`) binds a UDP socket,
starts `serve_udp_on` with an engine with no neighbors and a resolver that
answers `"udp-answer"`, waits 50 ms, sends a request with
`send_with(&UdpTransport, ...)`, asserts the answer, and aborts the server.
The test is source-inspected, not executed. It exercises the local-answer
path only; it does not exercise a routed request, a `PadRequest`, an
unparseable datagram, or an oversized message.

## The Reticulum seam

`ReticulumCarrier` (`socket.rs:366-380`) is a `Send + Sync` trait:
`send(destination, message) -> Option<Message>`. The comment says the base
project's Reticulum transport (`oag-reticulum`) is meant to adapt to it, the
imagination layer does not depend on the Reticulum crate, and the base
Reticulum transport currently carries `oag/sync`'s hello/events/peers calls;
the adapter would be the same transport with a different handler. There is
no `ReticulumCarrier` implementation in the inspected imagination source;
the other carriers implement `Transport`, not this trait. The trait is a seam
for a Reticulum-specific carrier, not a working path in this crate. The
`Transport` trait and `ReticulumCarrier` are both exported from `lib.rs`/the
socket module, so a caller can supply an implementation, but the inspected
code does not.

## What is durable, rejected, and left behind

The carriers are stateless apart from their clients/configuration:
`HttpIpfsPublisher`/`HttpTransport` hold a `reqwest::Client`, `ProxiedTransport`
holds a proxy string, `PublishingIpfsTransport`/`IpfsTransport` hold a
publisher/fetcher, `UdpTransport` is a unit struct that binds an ephemeral
socket per send. Nothing is persisted. A failed proxy CONNECT returns an io
error and no tunnel; a failed publish returns `None` from the publisher and
an io error from `PublishingIpfsTransport`; a failed CID fetch returns a
`NotFound` io error; a bad JSON reply returns `InvalidData`; a non-success
HTTP status returns an io error with the status. The UDP server silently
drops unparseable datagrams, ignores `HandleOutcome`, ignores send/serialization
failures, and does not respond to non-`Request` messages. The UDP server does
not forward routed requests or answer pad requests. The `ReticulumCarrier`
trait has no implementation in the inspected crate. The carriers do not
change the engine: they move a `Message` and return a `Message`; the routing,
pad, resolver, and dream-log behavior is the engine's (0401-0407).

The IPFS pair's tests use minimal local HTTP servers/gateways, not a real
IPFS node; they prove the framing/JSON/CID-answer path, not pinning,
content addressing, or gateway behavior. The proxy test uses a minimal
CONNECT proxy; it does not test proxy auth, header parsing edge cases, or a
real HTTP proxy. The HTTP test uses a minimal endpoint; it does not test
timeouts, retries, or the base API's full router. The UDP test uses a
local-answer resolver and aborts the server; it does not test routed
requests, pad requests, oversized datagrams, or unparseable input.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0408a | `ProxiedTransport`, `IpfsPublisher`/`HttpIpfsPublisher`, `PublishingIpfsTransport`, `IpfsTransport`, `HttpTransport`, `ReticulumCarrier`, `UdpTransport`, `MAX_DATAGRAM_BYTES`, `serve_udp`/`serve_udp_on` | `socket.rs:148-446` |
| B-0408b | Source tests for the IPFS publish/CID answer, the HTTP carrier, the CONNECT tunnel, the CID fetch, and the UDP local answer | `socket.rs:940-1104` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep`. No carrier, proxy, IPFS node/gateway, HTTP server, UDP
server, test, or client was run. The source tests are inspected, not
executed. The imagination head is unchanged from 0407.

## Labels

- **Implemented:** the proxy CONNECT/request-over-tunnel path; the
  `IpfsPublisher` trait and `HttpIpfsPublisher` multipart add/`Hash` parse;
  `PublishingIpfsTransport`'s publish-and-CID-answer behavior; the
  `IpfsTransport` CID-fetch/parse behavior; `HttpTransport`'s
  JSON POST/parse behavior; the `UdpTransport` send/recv path;
  `serve_udp`/`serve_udp_on`'s loop, silent parse-drop, Request-only
  handling, ignored outcome, and mutated-request response; the
  `ReticulumCarrier` trait (no implementation); the public exports. The
  source tests' assertions are Documented intent/recorded results, not
  executed here.
- **Documented intent / recorded experiment result:** the carrier comments
  about tunneling, the IPFS write/read halves, the HTTP API motivation, the
  UDP local-answer-only/forwarding caveat, the `MAX_DATAGRAM_BYTES` cap and
  "larger message is an error" intent, and the source tests' expectations.
- **Inferred:** that the oversized-UDP send is OS/stack-dependent because
  there is no explicit pre-check; that the 1,024-byte CONNECT response read
  is a practical limit rather than a full header parser; that the proxy
  carrier's lack of auth/header-loop handling is a scope limit; that the
  UDP server's silent drops and ignored outcome are intentional local-answer
  semantics rather than a bug; and that the `ReticulumCarrier` is an
  unimplemented seam.
- **Unknown:** whether UDP is intended for routed/multi-hop use with a
  separate forwarder; whether the UDP server should handle `PadRequest`/
  `PadResponse`; whether the oversized-UDP behavior should be an explicit
  error; whether the proxy carrier should support auth/full header parsing;
  whether the IPFS publishers should set timeouts/verify CIDs; and whether a
  Reticulum implementation is planned. The finding does not propose a source
  change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0407. 0408 documents the alternate carriers named by 0407's
next investigation and does not supersede 0401-0407.

## Next investigation

Named next file/symbol: the full `gather_file_with` fan-out/error mapping in
`socket.rs:552-607` and the `NodeAdapter::load` storage/pad path in
`node.rs`, or the `integration.rs` Reticulum/IPFS wiring. The alternate
carriers are closed; the next mechanism is the full gather error mapping or
the node storage integration.