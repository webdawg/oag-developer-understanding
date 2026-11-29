# 0303 — Mesh link quality orders peers but never excludes them

Claim `B-0303`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`LinkQualityLedger` learns from whether interactions with a peer delivered a
usable answer. It keeps an EMA score per address and uses it only to order
peers best-first. Unseen peers start neutral, zero-score peers are asked last,
and no configured peer is removed.

## Order of behavior

1. `LinkQuality::new(now)` starts with attempts 0, successes 0, score
   `UNKNOWN_PEER_SCORE = 0.5`, and the current wall-clock second.
2. `record(delivered, now, alpha)` increments attempts, increments successes
   when delivered, and updates `score = (1-alpha)*score + alpha*1-or-0`.
   Default alpha is `0.1`, the same value as the base tensor pad.
3. `success_ratio` reports raw successes/attempts separately from the smoothed
   score; it is `None` before any observation.
4. `ordered(peers)` assigns each configured address its stored score or 0.5,
   stable-sorts descending with `total_cmp`, and returns every input exactly
   once. Equal scores preserve configuration order.
5. Route search and anti-entropy use this ordering before spending fan-out
   budget or starting a sequential pull. A failed pull records `false`; a
   completed merge records `true`.
6. The ledger is a `RwLock<HashMap<...>>` in memory. The module explicitly
   declines to add an eighth persisted store because restart relearning is
   cheap and would otherwise change the commit-marker set.

## What is durable, rejected, and left behind

Durable: nothing across restarts. The snapshot is read-only process state for
reporting/ordering. A restart returns all peers to neutral ordering.

Rejected: none by the ledger itself—it does not filter addresses. A peer at
0.0 remains in `ordered()` at the end. The record call cannot reject an outcome;
it accepts one boolean observation with a caller-supplied timestamp.

This measures liveness, not honesty: a peer that answers with garbage scores
the same as one that answers correctly. Corroboration, not this module, judges
content. No interaction was recorded.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0303a | Implemented per-peer EMA record and ratio | `crates/oag-mesh/src/link_quality.rs:35-87` |
| B-0303b | Implemented ledger record/ordering | `crates/oag-mesh/src/link_quality.rs:89-146` |
| B-0303c | Implemented in-memory and liveness boundaries | `crates/oag-mesh/src/link_quality.rs:1-30` |
| B-0303d | Implemented consumers | `crates/oag-mesh/src/transport.rs:950-968`, `1696-1715`; finding 0162 |
| B-0303e | New since explained commit | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/link_quality.rs` |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show` and a scoped diff. No mesh
interaction was executed.

## Change since the previously explained commit

`link_quality.rs` did not exist at
`9f5d89e9fcf944dc16eff61f17543e83fc6ad20c`; it is new at
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Finding 0162 records its use in
ordering; this finding records the score/update semantics and non-persistence.

## Next investigation

Trace `oag_mesh::anonymous_event::AnonymousEventLog` retention/pruning at the
current head: what expires, who can trigger it, and what remains in snapshots
after removal.
