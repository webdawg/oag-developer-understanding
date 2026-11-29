# 0310 — Anonymous report proof-of-work escalates per nonce

Claim `B-0310`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
each additional anonymous report under the same `corroboration_nonce` requires
four more BLAKE3 leading-zero bits. The first requires 16. The log checks the
proof at record time against the difficulty current at that moment, so one
actor cannot cheaply inflate a single event's corroboration count.

## Order of behavior

1. `AnonymousEvent::validate` enforces only two structural anonymity
   constraints: coarse location string at most 6 characters and `observed_at`
   rounded to a 300-second boundary.
2. `AnonymousEventLog::required_difficulty_bits(nonce)` uses the number of
   reports already stored under that nonce: `16 + 4 * existing_reports`.
3. `proof_of_work_hash` hashes a domain prefix plus `event_id`,
   `observed_at`, coarse `location`, `corroboration_nonce`, and the candidate
   `nonce` as little-endian bytes.
4. `ProofOfWork::solve` increments the nonce from zero until the hash has at
   least the required leading-zero bits. `satisfies` performs the same check
   for a submitted proof.
5. `record` validates the event, computes required bits for the current log
   state, verifies the proof, and only then appends the event and bumps
   sequence. An insufficient proof writes nothing.
6. A new nonce therefore starts cheap; each extra report under it costs more,
   while independent reports under different nonces pay the base cost.

## What is durable, rejected, and left behind

Durable on acceptance: the event in the log, its nonce bucket, and a bumped
sequence. Proof-of-work itself is not stored; the record carries the event and
the log's count is the evidence that work was paid.

Rejected: over-precise locations, unrounded timestamps, and insufficient
proof-of-work. Rejected submissions leave the log unchanged.

The hash binds event ID, time, location, nonce, and proof nonce; `kind` and
`severity` are not in the listed hash inputs. The source states proof-of-work
raises cost but cannot stop a well-resourced attacker. No proof was solved.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0310a | Implemented schema anonymity constraints | `crates/oag-mesh/src/anonymous_event.rs:184-216`, `309-328` |
| B-0310b | Implemented difficulty escalation | `crates/oag-mesh/src/anonymous_event.rs:243-259` |
| B-0310c | Implemented proof hash and solver | `crates/oag-mesh/src/anonymous_event.rs:261-307` |
| B-0310d | Implemented record-time check | `crates/oag-mesh/src/anonymous_event.rs:357-385` |
| B-0310e | New since explained commit | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/anonymous_event.rs` |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show` and a scoped diff. No proof was
solved or submitted.

## Change since the previously explained commit

`anonymous_event.rs` changed substantially between
`9f5d89e9fcf944dc16eff61f17543e83fc6ad20c` and
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`; the current proof-of-work model and
structural validation are documented at the new head. Finding 0304 records the
retention primitive for the same log.

## Next investigation

Trace `receive_anonymous_event` at the current head: body shape, validation and
relay order, what the HTTP response reveals, and how it interacts with blinded
dispatch.
