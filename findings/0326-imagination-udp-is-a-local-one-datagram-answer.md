# 0326 — Imagination UDP is a local one-datagram answer

Claim `B-0326`: at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`,
the UDP carrier sends one JSON `Message` datagram and reads one reply. Its
server answers only `Request` messages locally and discards the engine's routing
outcome; it does not forward multi-hop over UDP and does not observe hop quality.

## Order of behavior

1. `UdpTransport::send` serializes the `Message` to JSON with no length prefix,
   binds an ephemeral `0.0.0.0:0` socket, connects to the address, sends one
   datagram, and parses one reply datagram as JSON.
2. `MAX_DATAGRAM_BYTES` is 65,507. The send path has no explicit pre-send size
   check; a transport send error is propagated. The receive path allocates one
   fixed-size buffer.
3. `serve_udp_on` allocates a 65,507-byte buffer and loops on `recv_from`.
   Malformed JSON is silently skipped.
4. Only `Message::Request` is processed. `PadRequest` and `PadResponse` are
   ignored, unlike the TCP server.
5. The engine's `handle` outcome is discarded. Whatever the request looks like
   after this node's contribution and possible answer is serialized back to the
   sending peer. A `RouteTo` outcome is not acted on.
6. No `forward_and_observe`, timeout, semaphore, or per-peer task is used on
   this path. A `recv_from` error propagates out of the serve loop.

## What is durable, rejected, and left behind

Durable: only the engine's local state changes caused by `handle`; the carrier
itself stores nothing and records no hop outcome. A resolver answer is returned
in the datagram.

Rejected silently: malformed JSON datagrams and non-`Request` messages.
Transport send failures from replying are ignored with `let _`. An oversized
datagram may be truncated by the operating system before JSON parsing; no
explicit application-level oversize branch is shown, so that precise failure
path is `Inferred`.

The module comment says multi-hop routing over UDP would require the deployment
to forward the reply itself. The executable server confirms that boundary by
dropping `RouteTo`. No UDP socket was opened or datagram sent.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0326a | Implemented UDP transport and datagram cap | `crates/oag-imagination/src/socket.rs:382-411` |
| B-0326b | Implemented UDP server loop and local-only request handling | `crates/oag-imagination/src/socket.rs:413-446` |
| B-0326c | Implemented TCP contrast with forwarding/observation | `crates/oag-imagination/src/socket.rs:497-550`, `610-654`; finding 0325 |
| B-0326d | Unchanged since explained commit | `git diff 7b7dcb8e..73fadb3c -- crates/oag-imagination/src/socket.rs` (no output) |

All source locations are at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`.
Verification: source inspection via `git show` and a scoped diff. No UDP server
or client was run.

## Change since the previously explained commit

The UDP carrier is unchanged from
`7b7dcb8eae70b2df2fa1329fdb7b2dd928e76d29` to
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; only scripts differ. Finding 0325
records the TCP path; this finding records the deliberately smaller UDP path.

## Next investigation

Re-fetch and choose the next largest gap from the journal and revision table;
the base repository's event projector and rebuild paths remain possible targets.
