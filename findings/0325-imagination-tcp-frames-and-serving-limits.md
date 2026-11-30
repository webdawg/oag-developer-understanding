# 0325 — Imagination TCP frames bound one exchange per connection

Claim `B-0325`: at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`,
the TCP carrier sends one length-prefixed JSON `Message` per direction. The
server acquires a connection permit before accepting, bounds the inbound read
and upstream forwarding each to 30 seconds, and returns the caller's request
unanswered when a forwarded hop fails.

## Order of behavior

1. `Message` is a tagged enum with `Request`, `PadRequest`, and `PadResponse`.
2. `write_message` serializes JSON, writes a 4-byte big-endian length, then the
   body. `read_message` reads the length, rejects a declared length above 16 MiB
   before allocating the body, then `read_exact`s and parses JSON.
3. `TcpTransport::send` connects to the address, writes one message, and reads
   one reply. `send_with` accepts only `Message::Request` as the reply; other
   variants become `InvalidData`.
4. `serve_on_with_limits` creates a semaphore with the configured maximum
   connections (default 1024) and acquires a permit *before* `accept`. A full
   server stops accepting instead of queueing sockets nobody reads.
5. Each spawned task has a 30-second inbound read timeout. Read errors and
   timeouts drop the connection with no log line.
6. A `Request` goes through `Engine::handle`. If it routes onward,
   `forward_and_observe` bounds connect, write, and reply read by the 30-second
   upstream timeout and records the hop outcome. A successful upstream reply is
   relayed to the caller; a failed hop falls through to writing the current
   request back unanswered.
7. `PadRequest` returns this node's local `DataPad`; `PadResponse` from a client
   is ignored.

## What is durable, rejected, and left behind

Durable: no transport state. Accepted requests mutate the engine's pad and
possibly its dream log; pad requests read current engine state.

Rejected: declared oversize frames, malformed JSON, inbound read timeouts,
wrong reply variants, and upstream I/O timeouts. The error surface is
`std::io::Error`; no typed carrier error distinguishes these causes. A failed
upstream hop leaves the request's contribution chain intact and returns it
unanswered so the caller can choose another path.

The unauthenticated listener's availability bounds are the semaphore, frame cap,
and timeouts. No TCP server or client was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0325a | Implemented message framing and caps | `crates/oag-imagination/src/socket.rs:25-72` |
| B-0325b | Implemented TCP transport and reply type check | `crates/oag-imagination/src/socket.rs:74-123` |
| B-0325c | Implemented serving limits and accept order | `crates/oag-imagination/src/socket.rs:448-497` |
| B-0325d | Implemented request/pad routing and upstream fallback | `crates/oag-imagination/src/socket.rs:497-550`; `610-654` |
| B-0325e | Unchanged since explained commit | `git diff 7b7dcb8e..73fadb3c -- crates/oag-imagination/src/socket.rs` (no output) |

All source locations are at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`.
Verification: source inspection via `git show` and a scoped diff. No listener or
client was executed.

## Change since the previously explained commit

The TCP carrier is unchanged from
`7b7dcb8eae70b2df2fa1329fdb7b2dd928e76d29` to
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; only scripts differ. Findings 0193
and 0194 describe pad gathering and transport-seam reinterpretation; this
finding records the shared TCP frame and serving-bound mechanism.

## Next investigation

Trace `oag_imagination::socket::UdpTransport` and `serve_udp_on` at the current
head: datagram size, message shape, and what the UDP server does not do.
