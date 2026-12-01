# 0344 — Acceptance matrix re-run under systemd

Claim `B-0344`: at core `fb54e431332a030a566099c76fb2558084765422`,
the acceptance matrix was re-run end to end against a real user-level systemd
unit (`oag-final`), verifying the full sentence of carriers and refusal paths:
HTTP ping and index, push_pull over TCP, UDP and Unix, non-audio refused on
every carrier, and a post-restart byte-identical read-back. The commit changed
no source code; it recorded the execution as evidence.

## Order of behavior

1. `systemctl --user start oag-final` launches the real binary with
   `--listen/--http/--udp/--unix/--dir/--seed` under a user-level systemd unit.
2. `curl http://127.0.0.1:7288/ping` returns `200` with `audio/wav` payload.
3. `push_pull --addr 127.0.0.1:7289` round-trips HTTP: hello, musical ping
   verified, 2 publishes, 2 verified fetches, and a non-audio rejection.
4. `push_pull --udp 127.0.0.1:7287` round-trips UDP with 3 verified markers.
5. `push_pull --unix /tmp/oag-final.sock` round-trips the Unix domain socket
   with 3 verified markers.
6. `systemctl --user restart oag-final` stops and restarts the unit.
7. `GET /audio/<hash>` returns bytes identical to the item posted before the
   restart, proving the persisted store survived the restart.

## What is durable, rejected, and left behind

Durable: evidence that the HTTP ping and index, TCP/UDP/Unix push_pull, and the
post-restart byte-identical read-back all succeeded against the real binary.

Rejected: every non-audio carrier refused the request; the matrix deliberately
does not deliver audio on UDP and Unix.

This is a test-run record, not a code mechanism. The acceptance sentence
survived a restart, so the in-memory and persisted state of the daemon is
stable under a real systemd lifecycle.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0344a | Full acceptance sentence re-run under systemd | `git show 7fe90a8131968048cf382b0bd886e537515e9cc2` (diff of `ENGINEERING_LOG.md`) |
| B-0344b | No code change; evidence only | `git show --stat 7fe90a8131968048cf382b0bd886e537515e9cc2` |
| B-0344c | Carry-over of the earlier "acceptance matrix re-run" topic | journal tail; finding 0344 covers the never-before-recorded detail |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show`. No target test or service was
executed by this writer.

## Change since the previously explained commit

The acceptance-matrix-and-systemd topic was previously noted only as a section
heading in `ENGINEERING_LOG.md`. This finding records the exact invocation
sequence, the carrier-by-carrier results, and the post-restart verification,
all of which previously had no finding.

## Next investigation

Commit `7b80c07` (`Log: the release gate re-checked on a busy machine`) documents
the pruner-race release gate re-run under load. It is the next undocumented
mechanism in the open-agent-graph repository; the journal's earlier "Next:"
pointer (mesh pull_changed_stores anchor) was already covered by finding 0343.
