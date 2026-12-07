# 0411 — The Reticulum adapter: seed-derived identity, chunked framing, and request/answer only

**Claim.** The separate `oag-imagination-reticulum` crate implements the
imagination layer's `ReticulumCarrier` and `Transport` seams on top of the
`reticulum` crate. `ReticulumTransport::connect(uplink_tcp, identity_seed)`
derives a Reticulum identity from a seed string, spawns a `TcpClient` on the
uplink, and holds a long-lived announce receiver. A send serializes on a
`send_lock`, parses the destination address, waits up to 30 seconds for the
destination's announce, opens a link and waits up to 15 seconds for it to
activate, frames the message as JSON plus a 4-byte big-endian length prefix
(8 MiB maximum), chunks it at 1400 bytes, sends one packet per chunk, and
waits up to 15 seconds for a reassembled reply. `ReticulumCarrier::send`
returns `Option<Message>` and maps every error to `None`; `Transport::send`
maps `None` to a generic `io::Error` of kind `TimedOut` with the message
"reticulum send failed". `serve`/`serve_on` announce the
`("oag-imagination", "engine")` destination on a TCP interface every 5
seconds, keep a per-link `Reassembler`, and answer only `Message::Request`
by locking the engine, calling `engine.handle` in place, and sending the
mutated request back in 1400-byte chunks. The server does not forward
`RouteTo` or any other non-`Request` message, and the crate does not
implement the TCP server's multi-hop forwarding or `gather_file` behavior.
The seed is not stored by `ReticulumTransport`; `local_address(seed)`
recreates the identity from the supplied seed, so the caller must pass the
same seed that was used at connect. The crate is test-only in this pass; no
Reticulum network, engine, test, server, or client was run.

## Why it matters

A developer needs to know how the imagination layer leaves the TCP world
without a new application protocol: how identity is derived, how a large
message survives a small Reticulum packet, what a send waits for, what a
failure returns, what the server actually answers, and what it does not do.
The adapter is a carrier, not a node: it moves one request/response and does
not implement routing, relay, gathering, or persistence. The seed-identity
and `local_address` behavior is the subtle part; the request/answer-only
server boundary is the other. The separate `oag-imagination/src/integration.rs`
is a test-only end-to-end composition using the TCP `serve_on`/`send`, not
the Reticulum adapter, and should not be read as Reticulum production
wiring.

## Framing and limits

`CHUNK_SIZE` is `1400` bytes (`lib.rs:52-54`); `MAX_MESSAGE_BYTES` is
`8 * 1024 * 1024` (`lib.rs:56-59`); the length prefix is 4 bytes
big-endian (`lib.rs:61`). The comments say the 1400-byte chunk is chosen to
stay under a Reticulum packet's plaintext capacity once link encryption
overhead is accounted for, and to match the base project's Reticulum
transport. The framing is the engine's own JSON `Message` with a length
prefix, unchanged by the carrier.

`encode_message` (`lib.rs:113-123`) serializes the message to JSON, rejects
a body over 8 MiB with `FramingError::MessageTooLarge`, prepends the
big-endian length, and returns the framed bytes. `decode_message`
(`lib.rs:125-138`) rejects fewer than 4 bytes (`ShortLengthPrefix`), a
declared length over 8 MiB (`DeclaredTooLarge`), a payload shorter than the
declared length (`ShortPayload`), and a JSON parse error (`Json`).

`Reassembler` (`lib.rs:140-176`) accumulates chunks per link on the server
and per request on the client. It returns `Ok(None)` while it has fewer than
4 bytes or fewer than `4 + declared` bytes, `Err(DeclaredTooLarge)` if the
declared length exceeds 8 MiB, and `Ok(Some(frame))` once the full frame is
available; it drains exactly the frame and keeps any following bytes in the
buffer. The comment says one reassembler per link is sufficient because the
protocol is strict request/response.

## Client path

`ReticulumTransport` (`lib.rs:178-189`) holds:

- `Arc<RnTransport>` — the Reticulum transport;
- `Mutex<broadcast::Receiver<AnnounceEvent>>` — the announce receiver, held
  from construction so an announce is not missed by subscribing too late;
- `Mutex<()>` — the send lock;
- `announce_wait` — a duration, default `ANNOUNCE_WAIT = 30s`
  (`lib.rs:63-64`).

`connect` (`lib.rs:191-211`) creates `PrivateIdentity::new_from_name(seed)`,
creates `RnTransport::new(TransportConfig::new("oag-imagination", &identity, false))`,
spawns a `TcpClient` on the uplink TCP address with the transport's iface
manager, and takes the announce receiver. It does not dial the destination
directly and does not wait for an announce. The comment says the seed must
be stable across restarts or the node's address changes and peers can no
longer reach it; the natural seed is the owning oag peer's id.

`with_announce_wait` (`lib.rs:213-221`) overrides the 30-second announce
wait. `local_address(seed)` (`lib.rs:223-232`) creates a new identity from
the supplied seed and returns the address hash of the destination
(`oag-imagination`, `engine`). `ReticulumTransport` does not store the seed or a copy of the identity for
this purpose; `local_address` creates a new identity from the supplied seed.
A caller that passes a different seed gets a different address. The loopback test passes the server seed
(`loopback.rs:53`).

`wait_for_announce` (`lib.rs:234-253`) locks the announce receiver and waits
up to `announce_wait` for an announce whose destination description's
`address_hash` equals the target. It ignores lagged broadcast events; a
closed receiver returns `None`, which becomes `NoAnnounce`. A timeout or no
matching announce returns `NoAnnounce(target.to_hex_string())`.

`request` (`lib.rs:255-314`) does, in order:

1. Acquire `send_lock`, serializing the whole exchange (the comment says two
   concurrent sends would interleave replies on the same link).
2. Parse the destination with `parse_address` (`lib.rs:344-349`), which
   trims and calls `AddressHash::new_from_hex_string`; a parse failure is
   `BadAddress`.
3. Wait for the destination's announce.
4. Get the link from the transport and read its ID.
5. Subscribe to out-link events and wait up to 15 seconds for a
   `LinkEvent::Activated` for that link ID, ignoring other events and lag;
   a closed event stream or timeout is `LinkNotActivated(link_id)`.
6. Encode the message and split it into 1400-byte chunks. For each chunk,
   call `link.data_packet(chunk)`, mapping a build failure to
   `Framing(FramingError::Packet(...))`, and call `send_packet` **without
   checking its result**.
7. Wait up to 15 seconds for a reply on the same link with a fresh
   `Reassembler`. On `LinkEvent::Data`, push the payload; when a complete
   frame is available, decode it as `Message` and return. On
   `LinkEvent::Closed` or a closed stream, return `LinkClosed`; on a timeout,
   `ReplyTimeout`. Other link IDs and `Activated` events are ignored.

The client has no retry, no per-chunk acknowledgment, no application-level
relay forwarding, and no durable queue. It relies on the Reticulum link for delivery and on
the server's eventual reply. A failed `send_packet` is ignored; the client
then waits for a reply and can still time out. The reply is decoded as one
`Message`; a frame that is not a complete message waits, and a malformed
frame returns the framing/JSON error.

`ReticulumCarrier::send` (`lib.rs:317-325`) calls `request` and returns
`Some(message)` or `None` for every error. `Transport::send`
(`lib.rs:330-342`) calls the carrier and maps `None` to
`std::io::Error::new(ErrorKind::TimedOut, "reticulum send failed")`. The
error reason (no announce, link not activated, reply timeout, framing, link
closed, bad address) is not surfaced to either caller; both collapse to
`None` or a generic timed-out `io::Error`. The loopback test's
unknown-destination case asserts `None` and that the call returns under its
own timeout, not a specific error (`loopback.rs:84-108`).

## Server path

`serve` (`lib.rs:351-381`) creates the identity from the seed, a
`RnTransport` with app name `oag-imagination`, spawns a `TcpServer` on
`listen_tcp` with the transport's iface manager, adds the
(`oag-imagination`, `engine`) destination, wraps the transport in an `Arc`,
and calls `serve_on`. The comment says it runs forever, like
`oag_imagination::socket::serve_on`, and is intended to be spawned alongside
a node's other servers. It does not bind the imagination engine's own TCP
port; the TCP interface is the Reticulum uplink/interface, and the engine is
reachable over Reticulum links to that destination.

`serve_on` (`lib.rs:383-483`):

1. Logs the destination address hash.
2. Spawns a detached announcer loop: send an announce for the destination,
   sleep 5 seconds, repeat. The send result is not handled (the loop ignores
   it); the loop keeps running for the life of the process.
3. Creates `HashMap<AddressHash, Reassembler>` (one per link) and subscribes
   to in-link events.
4. Loops:
   - `Lagged(skipped)` — warn with the skipped count and continue; the
     per-link reassembler is not reset or resynchronized.
   - `Closed` — return `Err(Serve("link events closed"))`.
   - `Activated` — insert a fresh `Reassembler` for that link.
   - `Closed` — remove that link's reassembler.
   - `Data(payload)` — get or create the link's reassembler; push the
     payload. A framing error warns, removes the link's reassembler, and
     continues; a complete frame is decoded as `Message`.
     - If the message is a `Message::Request(mut request)`, lock the engine,
       call `engine.handle(&mut request, resolver.as_ref())`, discard the
       return value, and use the mutated request as the reply.
       - If the message is any other variant (`Response`, `RouteTo`, etc.),
         ignore it (`_ => continue`). The server does not forward a
         `RouteTo` or act on other message kinds.
     - Find the in-link by `event.id`; if it is gone, continue.
     - Encode the reply. On encoding failure, warn and send nothing.
     - Split the reply into 1400-byte chunks; for each, build a data packet
       and send it. If a packet build fails, warn and break the chunk loop
       (earlier chunks may already have been sent). `send_packet` results
       are not checked.

The server does not implement `RouteTo` forwarding, relay behavior, gather
coordination, or persistence. A request the engine cannot answer is still
returned as the mutated request (with the engine's answer/route state), not
forwarded by this carrier. The loopback test uses a single engine with no
neighbors and a local resolver, so it exercises local answering only
(`loopback.rs:41-81`). The separate `oag-imagination/src/integration.rs`
test is test-only (`#[cfg(test)] mod tests` at line 8), uses the TCP
`serve_on`/`send` pair, a real oag database, `NodeAdapter::load`, and a
three-node chain (`integration.rs:29-139`); it is not the Reticulum path
and does not run in this pass.

## Error mapping and failure leaves

| Source | Result |
| --- | --- |
| `parse_address` fails | `ReticulumError::BadAddress` |
| No announce within `announce_wait` (default 30s) | `ReticulumError::NoAnnounce` |
| Link not activated within 15s, or stream closed before activation | `ReticulumError::LinkNotActivated` |
| `link.data_packet` build failure | `ReticulumError::Framing(FramingError::Packet(...))` |
| `send_packet` failure | ignored; client continues and may time out |
| Reply timeout after 15s | `ReticulumError::ReplyTimeout` |
| Link closed or stream closed during reply | `ReticulumError::LinkClosed` |
| Framing/decode error on the reply | `ReticulumError::Framing` via the `From<FramingError>` conversion; the outer timeout maps only elapsed time to `ReplyTimeout` |
| `ReticulumCarrier::send` | any of the above -> `None` |
| `Transport::send` | `None` -> `io::Error` kind `TimedOut`, message "reticulum send failed" |
| Server: framing error on a request | warn, drop that link's reassembler, continue |
| Server: malformed request JSON | warn, continue (reassembler not reset) |
| Server: non-`Request` message | ignore, continue |
| Server: reply encode failure | warn, send nothing |
| Server: reply packet build failure | warn, break the chunk loop (partial reply possible) |
| Server: in-link stream closed | `Err(Serve("link events closed"))` |
| Server: lagged events | warn and continue; per-link reassembler not reset |

The client collapses every error to `None` at the carrier boundary, so the
caller cannot distinguish "no announce" from "link closed" from "reply
timeout" without inspecting the transport's internals (which are private).
The `Transport` boundary makes it worse: a generic timed-out `io::Error`.
The server does not resend a partial reply and does not reset a reassembler
after a malformed request or a lag; a lag can leave a buffer that later
chunks complete into the wrong frame, and the code only notices when the
frame does not decode (then it warns and continues, leaving the buffer).
The client does not retry a `None`; the loopback test retries at the test
level, not in the carrier.

## What is durable, rejected, and left behind

The adapter is stateless across calls except for the transport, announce
receiver, send lock, and (on the server) the per-link reassembler map and the
announce loop. The client does not persist the seed, address, or messages;
the seed is a caller-provided string and must be stable for identity. The
server does not persist requests or replies; the engine's dream log and pads
are the engine's own in-memory state (0404/0407). There is no durable
queue, no replay, no acknowledgment, and no cleanup path for the detached
announcer loop or the reassembler map on shutdown (the process owns the
lifetime). A failed send leaves no partial message from the caller's view
(the carrier returns `None`), but on the wire a partial reply or partial
chunk sequence may have been sent; the client may see a timeout rather than
a clean rejection. A server-side malformed message may consume or corrupt
that link's reassembler; the code removes it on a framing error but not on a
JSON/decode error or a lag.

Rejected: bad destination address, no announce, link not activated, reply
timeout, link closed, framing/JSON errors on the reply, and a server-side
framing error (which drops that link's reassembler). The server does not
retry a malformed request, does not answer `RouteTo`, and does not forward
other message kinds. The client does not retry a failed send. The adapter
does not enforce a per-message deadline beyond the announce/link/reply waits,
does not cap the number of concurrent sends (the send lock serializes them,
so they queue), and does not expose the underlying Reticulum error.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0411a | Crate identity, framing, `Reassembler`, `ReticulumTransport` (connect, `with_announce_wait`, `local_address`, `wait_for_announce`, `request`), `ReticulumCarrier`/`Transport` impls, `parse_address`, `serve`, `serve_on`, announce loop, per-link reassemblers, request-only handling | `crates/oag-imagination-reticulum/src/lib.rs:1-483` |
| B-0411b | Loopback tests: one request over a real Reticulum link, unknown destination fails softly, bad address is clean | `crates/oag-imagination-reticulum/tests/loopback.rs:1-123` |
| B-0411c | The crate's dependencies and the fact that it is a separate adapter crate; the test-only TCP `integration.rs` composition | `crates/oag-imagination-reticulum/Cargo.toml:1-14`; `crates/oag-imagination/src/integration.rs:1-139`; `crates/oag-imagination/src/lib.rs:19` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep` against the commit. No Reticulum network, engine, test,
server, or client was run. The loopback and integration tests are inspected,
not executed. The imagination head is unchanged from 0410.

## Labels

- **Implemented:** the seed-derived identity, the 1400-byte chunks and
  8 MiB limit, the 4-byte big-endian framing, the per-link/per-request
  reassemblers, the 30/15/15-second waits, the send lock, the announce
  subscription, the `ReticulumCarrier`/`Transport` impls and their
  `None`/timed-out mapping, the server's 5-second announce loop, the
  per-link reassembler map, the request-only handling, the in-place
  `engine.handle` call, the reply chunking, and the missing-forwarding
  behavior.
- **Documented intent / recorded experiment result:** the comments that the
  1400-byte chunk is under the encrypted packet capacity and matches the
  base project's Reticulum transport, that the seed must be stable, that the
  transport is serialized because concurrent sends would interleave replies,
  that the server announces every 5 seconds so a late subscriber is not
  waiting a full interval, and that the loopback test uses a real link with
  no graph/TCP engine carrier/public network. The loopback test's
  expectations are source tests, not executed here.
- **Inferred:** that `local_address(seed)` must be given the same seed used
  at connect (the transport does not store the seed); that a different seed
  yields a different address; that the server's request-only handling means
  a multi-hop route is not performed by this carrier; that a lag or malformed
  request can leave a reassembler buffer that later chunks may complete
  incorrectly; that ignored `send_packet` results can produce a partial reply
  and a client-side timeout; and that the `parse_address` doc's
  slash-delimited tolerance is delegated to `AddressHash::new_from_hex_string`
  without the crate stripping slashes itself.
- **Unknown:** whether `AddressHash::new_from_hex_string` accepts the
  slash-delimited display form (the doc comment says it does; the crate does
  not strip slashes); whether the seed-stability requirement is enforced
  anywhere; whether the server is expected to forward `RouteTo` in a future
  version; whether the ignored `send_packet` results are intentional
  (Reticulum-level retransmission) or a gap; whether a per-message deadline
  beyond the three waits is intended; and whether the detached announcer
  loop and reassembler map need a shutdown path. The finding does not
  propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0410. 0411 documents the `oag-imagination-reticulum`
adapter named by 0410's next investigation and does not supersede
0401-0410. The separate `oag-imagination/src/integration.rs` is a
test-only TCP composition; it does not supersede the Reticulum adapter or
the TCP server findings.

## Next investigation

Named next file/symbol: the production wiring that composes `NodeAdapter::load`,
the engine, the chosen carrier (`serve` over TCP or Reticulum, or
`gather_file` for files), and the resolver/identity setup — for example the
binary/example entry points and any configuration that selects the seed,
uplink/listen address, and resolver. The Reticulum adapter is closed; the
next mechanism is the production composition or the TCP 3-node chain
semantics in `integration.rs`.
