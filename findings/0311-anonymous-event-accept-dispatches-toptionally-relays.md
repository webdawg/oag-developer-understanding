# 0311 — Anonymous event acceptance dispatches then optionally relays

Claim `B-0311`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`POST /oag-mesh/v1/anonymous-event` validates and records the report, then
synchronously queues it into matching blinded inboxes, then optionally forwards
the same verified report to a configured one-hop relay. Relay failure is logged
but does not change the `204`.

## Order of behavior

1. `receive_anonymous_event` is a thin wrapper over `record_anonymous_event`;
   the onion endpoint's final hop calls the same function.
2. The event and proof are cloned before `AnonymousEventLog::record`, which
   structurally validates the event, computes current difficulty, checks
   proof-of-work, and appends on success.
3. Failure returns `400` with a JSON `error`. No dispatch or relay runs.
4. On success, the code takes read lock on subscriptions and write lock on the
   inbox, appends the event to every filter that matches, and releases both
   before continuing. A responder polling afterward sees the event.
5. If `anonymous_event_relay_target` is configured, the node POSTs the cloned
   event/proof to that target with the bounded HTTP client. A failure logs a
   warning only.
6. The response is `204` with no body. The direct endpoint does not hide the
   submitter's network address from the receiving node; the relay only changes
   what the *target* sees.

## What is durable, rejected, and left behind

Durable on success: the event in the local log and matching inbox entries,
which become durable only if `save_to_dir` runs. A successful relay also leaves
a copy at the target, which performs its own record/dispatch/relay logic.

Rejected: structural validation or proof-of-work failure via `record`. Such a
submission leaves no local event, no inbox entry, and no relay attempt.
Dispatch and relay have no rollback semantics once record succeeded.

The relay is one hop, not a mix network; the source explicitly treats hiding
the original submitter from the first receiver as an unbuilt gap. No submission
was sent.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0311a | Implemented direct endpoint wrapper | `crates/oag-mesh/src/transport.rs:559-564` |
| B-0311b | Implemented record/dispatch/relay order | `crates/oag-mesh/src/transport.rs:566-599` |
| B-0311c | Implemented validation/proof record step | `crates/oag-mesh/src/anonymous_event.rs:357-385`; finding 0310 |
| B-0311d | Implemented dispatch matching | `crates/oag-mesh/src/dispatch.rs:66-78`; finding 0305 |
| B-0311e | Implemented network-limitations comment | `crates/oag-mesh/src/transport.rs:550-558` |
| B-0311f | New since explained commit | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/transport.rs` |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show` and a scoped diff. No request
was sent.

## Change since the previously explained commit

At `9f5d89e9fcf944dc16eff61f17543e83fc6ad20c`, the endpoint only recorded the
event. The current commit adds blinded dispatch and the optional one-hop relay,
with best-effort failure semantics for both follow-on actions.

## Next investigation

Trace `oag_mesh::onion` key derivation and `build_onion` at the current head:
what each layer encrypts, how the next hop is chosen, and how the exit relay
recovers the submission.
