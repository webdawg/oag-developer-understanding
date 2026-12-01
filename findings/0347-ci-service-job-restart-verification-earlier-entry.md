# 0347 — CI service job restart-verification method (earlier log entry)

Claim `B-0347`: at core `fb54e431332a030a566099c76fb2558084765422`,
the earlier `Log:` entry (`e3b8e2ab8df7fdf07182da0eef5839e24309bd92`) already
recorded the restart-verification method: the service job proved starting
the unit (`/ping`, `/`, `push_pull` over TCP and UDP), then captured a hash
from the running unit, stopped it, started it again, and compared the bytes.
This covered the claim the daemon makes about itself rather than assuming it.

## Order of behavior

1. `check-service` job installs the shipped unit.
2. Job starts the unit and verifies startup via `/ping`, `/`, and `push_pull`
   over TCP and UDP.
3. Job reads the daemon's own claim about itself: it captures a hash from the
   running unit.
4. Job stops the unit (`systemctl disable --now` / `enable --now`).
5. Job starts the unit again.
6. Job fetches the same hash and compares the bytes with the pre-restart
   fetch; a clean `cmp` proves the persisted store survived the restart.
7. Job verifies locally against a real user-level systemd unit with a
   persistent store: publish, fetch before, stop, start, fetch after,
   `cmp` clean, listing still has the item.

## What is durable, rejected, and left behind

Durable: the 90 unit + 87 end-to-end test counts and the claim that the
restart-verification method covers the daemon's self-claim about survival.
This is the earlier, simpler log entry; the later `Log:` entry
(`f6b7430`, finding 0346) expanded it with the `/ping`-readiness loop and the
`Remaining defects` section.

Rejected: the pre-restart startup checks (`/ping`, `/`, `push_pull` over
TCP/UDP) do not prove survival; the restart itself is the claim being
tested, and the earlier entry stated that plainly.

The earlier entry lacked the `Remaining defects` section that the later
`Log:` entry added (prune hook's residual cold-generation case, Reticulum
interop, per-syscall bound). Finding 0346 documents the later, expanded
version.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0347a | Full commit message and test counts | `git show e3b8e2ab8df7fdf07182da0eef5839e24309bd92` |
| B-0347b | No library change; 90 unit + 87 end-to-end; 96 + 91 with reticulum | `git show e3b8e2ab8df7fdf07182da0eef5839e24309bd92` |
| B-0347c | Same mechanism as finding 0346, earlier entry | `git show e3b8e2ab8df7fdf07182da0eef5839e24309bd92` vs `f6b7430` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show`. No target test or service was
executed by this writer.

## Change since the previously explained commit

The restart-verification method at `fb54e431` now has two log entries:
`e3b8e2a` (earlier, 90 + 87 tests) and `f6b7430` (later, expanded with
readiness loop and remaining defects). Finding 0346 documents the later,
expanded version; this finding documents the earlier, simpler entry.
