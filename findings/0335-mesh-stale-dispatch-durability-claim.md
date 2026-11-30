# 0335 — Stale doc comment: responder dispatch persistence claim

Claim `OAG-MESH-ERRATA-001`: the doc comment in `dispatch.rs` at `45f9fa8a`
(`crates/oag-mesh/src/dispatch.rs`) says the subscription registry and inbox
are in-memory and "not durable: a restart loses them." That statement is stale.
Commit `0b21f3c` added persistence for `responder_subscriptions.json` and
`responder_inbox.json`, and `persistence.rs` (`STORE_FILES`) lists both files as
part of the six-store snapshot. The commit log agrees: `0b21f3c` named the gap
and landed the fix the same day.

## What the code actually does

- `ResponderSubscriptionRegistry::from_subscriptions` and
  `ResponderInbox::from_inbox` are the rebuild-from-disk helpers.
- `MeshState::save_to_dir` writes seven store files, including the two dispatch
  maps; `load_from_dir` reads them back via `from_subscriptions` and
  `from_inbox`.
- `persistence.rs` `STORE_FILES` lists `responder_subscriptions.json` and
  `responder_inbox.json` alongside the five original stores.

## The stale text

The doc comment in `dispatch.rs` says:

> Not durable: both the subscription registry and the inbox are in-memory, so a
> restart loses them; a responder re-registers and re-searches the log.

That described the pre-`0b21f3c` state. After `0b21f3c`, the maps are reloaded
from `responder_subscriptions.json` and `responder_inbox.json`. The inbox is
still drained on read (not acked), so a crash between a save and a drain is the
only loss window; events are never lost from the log itself.

## Why it was misfiled

The spec (`spec/14-responder-dispatch.md`) named "not durable" as a gap, and
`0b21f3c` closed it. The doc comment was never updated to reflect the fix. The
rest of the module's semantics are unchanged: subscriptions are anonymous
(random id), replaceable, and the node never learns the responder's identity;
nothing leaves the node until the responder polls.

## Bearing on the original claim

The responder dispatch mechanism now has durable state. A restarted mesh node
reloads subscriptions from disk and re-reads the inbox from disk, preserving
what it learned between runs.

## Evidence

Source: `crates/oag-mesh/src/dispatch.rs` and `crates/oag-mesh/src/persistence.rs`
at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.

- `dispatch.rs` doc comment (stale): "Not durable: both the subscription
  registry and the inbox are in-memory, so a restart loses them."
- `dispatch.rs` at same commit: `from_subscriptions`, `from_inbox`.
- `persistence.rs` at same commit: `STORE_FILES` includes
  `responder_subscriptions.json` and `responder_inbox.json`.

## Open items

- The doc comment was not updated after `0b21f3c`. A follow-up edit is needed
  to correct the stale text.
- The commit `0b21f3c` referenced 157 tests (up from 156: one new test in
  `transport.rs`); the subscriber/inbox mapping code is exercised by `dispatch.rs`
  unit tests for the pure logic.
- No automated round-trip save/load integration test was added for the responder
  maps; the persistence contract is verified by the `persistence.rs` tests and
  the `STORE_FILES` compatibility check.
