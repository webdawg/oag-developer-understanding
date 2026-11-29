# 0287 — Evidence redaction blanks the projection, not the event log

Claim `B-0287`: at core `fb54e431332a030a566099c76fb2558084765422`,
`list_evidence` simply maps projected rows to `Evidence` values. Redaction
changes those rows by setting `title` and `excerpt` to NULL, records a local
tombstone, and leaves the signed `ADD_EVIDENCE` event byte-for-byte in the
event log. The effect is local to this peer.

## Order of behavior

1. `list_evidence` selects every evidence row for an assertion ID and converts
   it with `row_to_evidence`; there is no hidden redaction filter because the
   projected row itself was already blanked.
2. `GraphService::redact_evidence` requires Admin, bounds the reason to 2048
   bytes, and opens `BEGIN IMMEDIATE`.
3. Inside the transaction it rejects an existing tombstone with
   `AlreadyRedacted`, then calls storage redaction using the evidence ID (the
   `ADD_EVIDENCE` event ID).
4. Storage runs `UPDATE evidence SET title = NULL, excerpt = NULL WHERE id = ?`
   and reports whether a row existed. `uri`, `content_hash`, `evidence_type`,
   timestamps, and metadata stay intact.
5. The service inserts a `redactions` tombstone with time and reason, then
   commits. A missing row becomes `NotFound`.
6. Rebuild replays events into projection tables and then reapplies redaction
   tombstones, so the blanked fields do not return after rebuild.

## What is durable, rejected, and left behind

Durable locally: NULL title/excerpt in the projected evidence row and a
tombstone with reason/time. The event log still contains the original free
text in `events.canonical_payload`; the module says nothing reads it back for
this purpose. Other peers keep their own copies because there is no per-event
replication revocation.

Rejected: missing Admin, overlong reason, repeated redaction, unknown evidence
ID, and transaction/storage errors. The `BEGIN IMMEDIATE` change prevents a
deferred read-then-write transaction from failing with `SQLITE_BUSY_SNAPSHOT`
when another connection commits between existence check and update.

The output of `list_evidence`, REST assertion views, MCP get-assertion, and
node-source sweeps all reflect the blanked projected row. No redaction command
was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0287a | Implemented evidence listing and row conversion | `crates/oag-storage/src/repo/assertions.rs:141-159`, `204-213` |
| B-0287b | Implemented storage blanking | `crates/oag-storage/src/repo/assertions.rs:186-202` |
| B-0287c | Implemented admin/tombstone transaction | `crates/oag-graph/src/redaction.rs:39-79` |
| B-0287d | Implemented local-only and event-log boundary | `crates/oag-graph/src/redaction.rs:1-16` |
| B-0287e | Implemented rebuild reapplication | `crates/oag-storage/src/repo/rebuild.rs:1-13`; finding 0216 |
| B-0287f | Changed transaction mode since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/redaction.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No redaction
or query was executed.

## Change since the previously explained commit

`redact_evidence` previously began a deferred transaction with `pool().begin()`;
the current code uses `begin_with("BEGIN IMMEDIATE")`. Finding 0056's event-history
boundary still holds; this finding records the projected-row mechanism and the
transaction change.

## Next investigation

Trace `oag_graph::redaction::redact_evidence` REST/MCP wrappers and
`redact_evidence`'s audit listing at the current head: who can call it, what
the response reveals, and how tombstones are exported.
