# 0305 — Mesh dispatch is blinded but snapshot-persisted

Claim `B-0305`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
responder subscriptions and inboxes are keyed by a responder-chosen random ID,
with no identity attached. Accepted anonymous events synchronously append to
matching inboxes; polling drains them. Contrary to the dispatch module's
"Not durable" comment, both structures are two of the seven stores written by
`save_to_dir` and restored by `from_dir`.

## Order of behavior

1. `ResponderSubscriptionRegistry::upsert` stores an `EventFilter` under the
   responder's chosen `subscription_id`, replacing any prior filter for that
   ID. `remove` deletes the subscription.
2. `POST /oag-mesh/v1/responder-subscriptions` registers/replaces the filter;
   `DELETE` removes it. Neither records a `PeerIdentity`. The ID is a
   capability: no stronger authorization is shown.
3. After an anonymous event passes validation/proof-of-work and is recorded,
   `receive_anonymous_event` reads subscriptions and appends the event to every
   matching inbox before returning `204`.
4. `EventFilter::matches` checks kind category, minimum severity, coarse
   location prefix, and `since`; `include_resolved` affects log search, not
   this inbox match call.
5. `GET /oag-mesh/v1/responder-inbox/{id}` drains and returns that ID's queued
   events. Unregistering removes the subscription only; it does not clear an
   existing inbox.
6. `save_to_dir` serializes `responder_subscriptions.json` and
   `responder_inbox.json` among seven stores and records their hashes in
   `commit.json`. `from_dir` loads both maps back through `from_subscriptions`
   and `from_inbox`.

## What is durable, rejected, and left behind

Durable when a caller invokes `save_to_dir`: subscription filters and queued
events survive restart. Nothing saves automatically on registration, event
delivery, or poll; a restart without a save loses the current in-memory state.
The module's blanket "in-memory, not durable" comment is stale relative to the
snapshot code.

Rejected: unregistering an unknown ID returns `404`. A poll of an unknown ID
returns an empty events list rather than an error. Invalid anonymous events are
rejected before dispatch, so they queue nothing.

This is not a push notification: the node learns the poller's network address
but not its identity, and nothing leaves the node until a poll. No endpoint was
called.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0305a | Implemented blinded registry/inbox | `crates/oag-mesh/src/dispatch.rs:22-88` |
| B-0305b | Implemented stale non-durability comment | `crates/oag-mesh/src/dispatch.rs:11-16` |
| B-0305c | Implemented register/unregister/poll endpoints | `crates/oag-mesh/src/transport.rs:722-753` |
| B-0305d | Implemented synchronous dispatch after record | `crates/oag-mesh/src/transport.rs:575-586` |
| B-0305e | Implemented snapshot save/load for both stores | `crates/oag-mesh/src/transport.rs:321-375`, `409-448`; finding 0158 |
| B-0305f | New since explained commit | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/dispatch.rs` |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show` and a scoped diff. No request
or save was executed.

## Change since the previously explained commit

`dispatch.rs` did not exist at
`9f5d89e9fcf944dc16eff61f17543e83fc6ad20c`; it is new at
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Finding 0160 describes the blinded
inbox capability; this finding adds the actual persistence boundary and records
the comment/code mismatch without rewriting that finding.

## Next investigation

Trace `oag_mesh::responder::ResponderAcknowledgmentLog` at the current head:
what nonce/state an acknowledgment binds, how latest-wins replacement works,
and how acknowledgments are persisted.
