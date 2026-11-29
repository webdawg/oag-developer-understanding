# 0252 — The NTP front end fails silent to the client

Claim `B-0252`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag serve` starts a UDP NTP front end only when `[gateway.ntp].listen_addr` is
set and the state passes the quorum-capability check. Each valid mode-3 packet
gets its own task and a reply built from the gateway's verified time. If
resolution fails, the server deliberately sends no packet and logs the reason;
it never falls back to the host's unverified clock.

## Order of behavior

1. `serve` checks `require_quorum_capable` before spawning the front end. It
   prints the listening line before the spawned task actually binds the UDP
   socket, then moves a cloned `AppState` into the task. A bind error is logged
   by the task and does not abort `serve`.
2. `run_ntp_front_end` binds the UDP address, allocates a 512-byte buffer, and
   loops on `recv_from`. Receive errors are logged and the loop continues.
3. A datagram is ignored unless `ntp_wire::parse_client_request` accepts it:
   at least 48 bytes and low mode bits equal to 3. The accepted transmit
   timestamp is captured for the response's origin field.
4. Each accepted request clones the state and socket into a new Tokio task and
   calls `resolve_for_front_end` with `GatewayService::Ntp`. That resolver uses
   cache, peer quorum, direct upstream, or relay before returning a verified
   estimate.
5. An NTP result is converted to a 48-byte mode-4 reply and sent back to the
   datagram's source. A wrong-shaped HTTP result is discarded. Any resolver
   error logs a warning and sends nothing.
6. The reply advertises stratum 2 and reference ID `OAGG`; reference, receive,
   and transmit timestamps all carry the verified estimate, while origin
   echoes the client's transmit timestamp (finding 0198).

## What is durable, rejected, and left behind

Durable: only the process-lifetime UDP socket and any in-memory gateway cache
entry produced by a quorum resolution. No graph event or file is written by
the front-end loop.

Rejected: undersized packets, non-mode-3 packets, receive errors for that
datagram, and anything that cannot be resolved to a verified NTP result. A
failed upstream query, failed quorum, or exhausted relay causes silence to the
client, which the source says makes a normal NTP client time out and try another
server. Send errors are logged after a reply is built.

The startup order leaves an operator-visible gap: the "listening" message is
printed before bind, so a bind failure is only visible in the task's error log.
No per-client rate limiter is wired into this loop; the gateway peer query path
has its own limiter for signed peer requests (finding 0018), which is a
different protocol surface from raw UDP NTP. No packet was sent or received.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0252a | Implemented serve wiring and pre-bind print | `crates/oag-cli/src/serve.rs:149-159` |
| B-0252b | Implemented UDP receive, parse gate, and per-request task | `crates/oag-api/src/gateway.rs:844-859` |
| B-0252c | Implemented silent-failure policy | `crates/oag-api/src/gateway.rs:860-877` |
| B-0252d | Implemented accepted/rejected NTP packet shape | `crates/oag-api/src/ntp_wire.rs:53-82`, `84-104` |
| B-0252e | Implemented quorum-capability guard | `crates/oag-api/src/gateway.rs:490-504` |
| B-0252f | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/gateway.rs crates/oag-cli/src/serve.rs` (no NTP front-end hunk) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No UDP bind,
NTP query, or gateway resolution was executed.

## Change since the previously explained commit

The NTP front-end loop, `serve` wiring, and NTP codec are unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. The gateway diff only moves the
HTTP-only IPv4 preference helper into `oag-crawler`. Finding 0198 still
describes the wire codec; this finding describes its runtime caller and failure
policy.

## Next investigation

Trace `oag_api::gateway::http_front_end_handler` at the current head: how the
target URL is reconstructed from the request path and query, what response
metadata survives into the reverse proxy, and what failure statuses outside
clients can observe.
