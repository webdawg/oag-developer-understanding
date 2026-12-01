# 0346 — CI service job restart-verification method

Claim `B-0346`: at core `fb54e431332a030a566099c76fb2558084765422`,
the `check-service` CI job now proves the daemon's self-claim of restart
resilience, not just its startup. The job installs the shipped systemd unit,
starts it, fetches `/ping` and `/`, and runs `push_pull` over TCP and UDP.
None of those proves the daemon survives a restart; the new step captures a
hash from the running unit, stops the unit, starts it again, fetches the same
hash, and compares with `cmp`.

## Order of behavior

1. `curl -fsS -o /tmp/oag-hashes.txt http://127.0.0.1:7101/audio` captures the
   audio hash list from the running unit.
2. `hash=$(head -1 /tmp/oag-hashes.txt)` selects the first hash.
3. `curl -fsS -o /tmp/oag-before-restart.wav
   "http://127.0.0.1:7101/audio/$hash"` fetches the audio file before the
   restart.
4. `sudo systemctl disable --now oag-listend` stops the unit.
5. `sudo systemctl enable --now oag-listend` starts it again.
6. The readiness loop waits on `/ping` rather than sleeping, so a slow start
   fails instead of racing the fetch.
7. `cmp /tmp/oag-before-restart.wav /tmp/oag-after-restart.wav` compares the
   fetched bytes before and after the restart; a clean `cmp` proves the
   persisted store survived the restart.

## What is durable, rejected, and left behind

Durable: evidence that the daemon's self-claimed restart resilience holds
under a real systemd unit with a persistent store. The byte-identical `cmp`
proves the in-memory state (published audio) was persisted and restored.

Rejected: the pre-restart unit never fetches `/ping` or `/` as a claim of
survival; those are only about starting. The restart itself is the claim
being tested, not the startup.

The step-by-step is a test-harness method, not a code mechanism. The CI
service job (`check-service`) runs the new step as written; the method is
documented in `ENGINEERING_LOG.md` so future reviewers can re-run it.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0346a | Exact invocation sequence and `cmp` comparison | `git show f6b74306a7a8a77739ab145aa0dc1dcb8710089f` (diff of `ENGINEERING_LOG.md`) |
| B-0346b | Readiness loop waits on `/ping`, not a sleep | `git show f6b74306a7a8a77739ab145aa0dc1dcb8710089f` (diff of `ENGINEERING_LOG.md`) |
| B-0346c | Locally verified with a real user-level systemd unit and persistent store | `git show f6b74306a7a8a77739ab145aa0dc1dcb8710089f` (diff of `ENGINEERING_LOG.md`) |
| B-0346d | Test counts: 90 unit + 87 end-to-end, and 96 + 91 with `--features reticulum` | `git show f6b74306a7a8a77739ab145aa0dc1dcb8710089f` (diff of `ENGINEERING_LOG.md`) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show`. No target test or service was
executed by this writer.

## Change since the previously explained commit

The restart-verification method is new at `fb54e431`. The commit changed only
`ENGINEERING_LOG.md` (38 insertions). No source code changed; this finding
records the evidence for the restart claim.

## Next investigation

Commit `e3b8e2a` (`Records: CI proves the restart, not just the start`) is the
same topic in the next commit; it records the same method with slightly
different test counts. The next distinct mechanism after that is the
`f6b7430` method already documented in this finding.
