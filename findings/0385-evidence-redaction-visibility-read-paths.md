# 0385 — Evidence redaction visibility in the read paths: the separate tombstone, NULL text, and no redaction flag

Claim `B-0385`: The evidence redaction tombstone is a separate
Admin-only table, keyed by the evidence event id, with
`redacted_at` and an optional `reason`; the evidence read paths do
not join or filter it. `redact_evidence` nulls `title`/`excerpt` on
the `evidence` row and inserts a `redactions` row in one
`BEGIN IMMEDIATE` transaction, returning `AlreadyRedacted` on a
repeat and `NotFound` when the evidence row is missing. The evidence
read paths (`list_evidence`, `find_sources`, `/assertions/{id}`,
`graph_get_assertion`, `oag assertion get`, the human views) return
the evidence row with `title: None`/`excerpt: None` and no
`redacted` flag or tombstone reference. A read-only caller therefore
cannot distinguish evidence that was redacted from evidence that
never had a title/excerpt, and cannot see the tombstone or its
reason through the evidence read response; only the Admin
`redact list`/`GET /api/v1/redactions`/`graph_list_redactions`
shows the tombstone and reason. The `redactions` table has an FK to
`events` (the evidence id is the `ADD_EVIDENCE` event id), not to
`evidence`; it is excluded from the projection clear list and the
rebuild reapplies the tombstone, while the evidence row is wiped and
replayed. Suppression is separate: `search_suppressions` is node-level
and affects only the keyword search `NOT IN` filter; the evidence
read paths do not check it, so a suppressed node’s evidence is still
returned. The evidence FTS (if it were queried) would see the
redacted row’s NULL title/excerpt and its remaining URI/content
metadata, but no inspected source queries it. The
`redact_evidence` service does not check whether the evidence already
had NULL title/excerpt; the update affects the row (rows_affected > 0)
and a tombstone is inserted even if there was no text to blank, so a
"redacted" tombstone can exist for an evidence item that already had
no free text. The finding documents the visibility gap and the
already-NULL-text edge; it does not propose or implement a
redaction-flag/filter change.

## The redaction mechanism and tombstone

`crates/oag-graph/src/redaction.rs:39-79`,
`crates/oag-storage/src/repo/redactions.rs:14-57`,
`crates/oag-storage/migrations/0006_redactions.sql:7-18`:

- `redact_evidence(auth, evidence_id, reason)` requires
  `Permission::Admin`, checks the reason length, opens
  `BEGIN IMMEDIATE`, checks `redactions_repo::exists` (returns
  `AlreadyRedacted`), calls `assertions::redact_evidence` (the
  `UPDATE evidence SET title = NULL, excerpt = NULL WHERE id = ?`,
  returning `rows_affected > 0` or `NotFound` if zero), inserts the
  `redactions` row with the evidence id, the current time, and the
  optional reason, and commits. The evidence id is the `ADD_EVIDENCE`
  event id; the tombstone key is the same id.
- The `redactions` table is `(event_id BLOB PRIMARY KEY REFERENCES
  events(event_id), redacted_at INTEGER NOT NULL, reason TEXT)`.
  The FK is to `events`, not to `evidence`; the schema comment says
  `event_id` doubles as the evidence row’s id and the signed event
  is never modified. The table is excluded from
  `clear_projection_tables`; the rebuild replays the event log and
  reapplies each tombstone, counting the tombstone list length
  (`redactions_reapplied`), not rows changed (0381). The original
  content remains in the immutable event log/other peers/backups;
  the local `evidence` row is redacted and the tombstone makes the
  local redaction survive rebuild.
- The `Redaction` audit struct is `{event_id, redacted_at, reason}`.
  `redact list`/`GET /api/v1/redactions`/`graph_list_redactions`
  combine `redactions`, `suppressed_nodes`, and
  `actor_redactions` in one Admin-gated JSON; the evidence read
  paths return the evidence object, not this audit object. The
  `redact_evidence` operation itself returns `{"status":"accepted"}`
  (API/MCP) or a CLI message; it does not return the evidence or the
  tombstone to a caller. The API/MCP/CLI `redact evidence` is
  Admin-gated; the evidence read paths are `graph:read`.

## The evidence read paths do not join the tombstone

`crates/oag-graph/src/assert.rs:371-381`,
`crates/oag-graph/src/sources.rs:7-27`,
`crates/oag-api/src/handlers.rs:89-128`,
`crates/oag-mcp/src/server.rs:333-379`,
`crates/oag-cli/src/commands.rs:379-396`,
`crates/oag-api/src/human.rs:334-355,430-455`,
`oag-core/src/evidence.rs:69-83`:

- `list_evidence(assertion_id)` is
  `SELECT * FROM evidence WHERE assertion_id = ?` and maps the rows
  to `Evidence` with `title`/`excerpt` as `Option<String>`; there is
  no `redactions` join, no `redacted` field, and no reason.
- `find_sources(node)` traverses edges touching the node, their
  assertions, and their evidence via the same `list_evidence`; it
  returns the same flat `Evidence` values. It has no `redactions`
  join and no suppression check.
- `/assertions/{id}` returns the assertion plus evidence,
  observations, disputes, and retractions; the evidence array is the
  same `Evidence` values. `graph_get_assertion` returns the same
  object. `oag assertion get` returns assertion plus evidence only.
  The human evidence view is rendered from the evidence row; the
  redaction tombstone is a separate Admin view.
- The `Evidence` struct’s `title`/`excerpt` are `Option<String>`; a
  redacted row and an evidence row that never had a title/excerpt
  both serialize as `null`. The evidence row’s other fields
  (`evidence_type`, `uri`, `content_hash`, `observed_at`,
  `retrieved_at`, `metadata`) remain; the `id`/`assertion_id` remain.
  The evidence read response does not include the `redactions` tombstone,
  the `redacted_at`, or the `reason`. The `redactions` tombstone is
  visible only through the Admin `redact list`/`GET
  /api/v1/redactions`/`graph_list_redactions` (and the `redact
  evidence` operation’s success/error, which does not return the
  evidence).
- The authorization asymmetry: the evidence read paths require
  `graph:read`; the redactions list/redact operation require
  `admin`. A read-only caller with the evidence id can see the
  evidence row (with NULL title/excerpt) but not the tombstone or
  reason; an Admin caller can see both, but the evidence read
  response itself still does not include the tombstone. The
  `redactions` table has no FK to `evidence` (the evidence is a
  projection table; the FK is to the never-wiped `events` table), so
  the read paths have no natural join key in the evidence row other
  than the evidence id itself.

## The already-NULL-text edge and suppression

`crates/oag-graph/src/redaction.rs:49-79`,
`crates/oag-storage/src/repo/redactions.rs:29-42`,
`crates/oag-storage/src/repo/search_suppressions.rs:19-46`,
`crates/oag-storage/migrations/0006_redactions.sql:20-31`:

- `redact_evidence` does not read the current `title`/`excerpt`; it
  unconditionally updates them to NULL and inserts the tombstone
  when the evidence row exists. If the evidence already had NULL
  title/excerpt (never provided, or previously redacted without a
  tombstone in an inconsistent state), the update still reports
  `rows_affected > 0`, and the tombstone is inserted. The evidence
  read path still shows NULL text and no flag, so the tombstone does
  not distinguish "had text and lost it" from "never had text"; the
  tombstone itself says a redaction was recorded, but the evidence
  object does not. The service’s `AlreadyRedacted` check prevents a
  second tombstone for the same evidence id, but not a tombstone for
  an already-NULL-text evidence that never had one.
- `search_suppressions` is node-level and its only read use is the
  keyword search `NOT IN` filter in `nodes::search`/`search_after`
  (0379/0380). The evidence read paths do not query
  `search_suppressions`; a suppressed node’s evidence is still
  returned by `/assertions/{id}`, `/nodes/{id}/sources`, and the
  corresponding CLI/MCP/human views. Suppression is a
  search-result omission, not evidence visibility. The
  `redact list` shows suppressed nodes separately; the evidence
  read paths do not filter them.
- The evidence FTS (if an evidence search existed) would be built
  from the redacted row’s `title`/`excerpt` (NULL) and remaining
  `uri`; the `redact_evidence` update fires `evidence_fts_au`, so
  the index would reflect the redacted text. No inspected source
  queries `evidence_fts` (0383); this is a boundary note, not an
  implemented evidence search.

## Labels and the remaining Unknown

- `Implemented`: the `redact_evidence` Admin check/reason check/
  transaction/`AlreadyRedacted`/`NotFound`/NULL update/tombstone
  insert; the `redactions` schema/FK-to-events/exclusion from the
  clear list/rebuild reapply/count; the `Redaction` audit struct and
  the Admin redactions list; the evidence read paths’ `SELECT`/traversal
  with no `redactions` join/filter; the `Evidence` Option fields and
  the absence of a redacted flag; the evidence read vs redactions
  Admin authorization; the `redact_evidence` no text check/
  rows_affected-based tombstone insertion; the
  `search_suppressions` node/search-only scope and the evidence
  read paths’ no suppression check; and the evidence FTS no-query
  boundary. Source-level facts only; no target test, server,
  migration, or client was run.
- `Documented intent`: the spec/17 redaction scope and the
  `redact list`/`GET /redactions` audit view; the docs/api
  evidence/redaction endpoints; and the test claims for
  redaction/read/list (source evidence, not executed).
- `Inferred`: that a read-only caller cannot distinguish redacted
  evidence from never-textual evidence from the evidence response
  (the Option fields and no join/flag are clear; no end-to-end
  caller observation was run); that the tombstone/reason is visible
  only through the Admin redactions list (the separate Admin gate and
  the evidence read paths are clear, but no authorization matrix was
  executed); that a redaction of an already-NULL-text evidence still
  inserts a tombstone (the update/insert code is clear, but no
  synthetic already-NULL-text redaction was executed); and that a
  suppressed node’s evidence is still returned (the evidence read
  paths have no suppression check, but no suppression/read traversal
  was executed).
- `Unknown`: whether the evidence read paths should join the
  `redactions` tombstone and expose a redacted flag (and, if so,
  whether the reason should be exposed to `graph:read` callers or
  only Admin); whether they should filter redacted evidence entirely;
  whether a read-only caller should see redaction status without the
  reason; whether `redact_evidence` should refuse when the evidence
  already had NULL title/excerpt to avoid a misleading tombstone;
  and whether the evidence FTS/any future evidence search should
  treat the redacted row’s NULL text/URI differently. The finding
  does not implement a flag/filter/change.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0385a | `redact_evidence` Admin/transaction/AlreadyRedacted/NotFound/NULL update/tombstone insert; `redactions` schema/FK-to-events/clear-list exclusion/rebuild reapply/count | `oag-graph/src/redaction.rs:39-79`; `oag-storage/src/repo/redactions.rs:14-57`; `0006_redactions.sql:7-18`; 0381 |
| B-0385b | Evidence read paths with no `redactions` join/filter; Evidence Option fields; flat/per-assertion/CLI/human surfaces; Admin vs graph:read authorization | `oag-graph/src/assert.rs:371-381`; `oag-graph/src/sources.rs:7-27`; `oag-api/src/handlers.rs:89-128`; `oag-mcp/src/server.rs:333-379`; `oag-cli/src/commands.rs:379-396`; `oag-api/src/human.rs:334-355,430-455`; `oag-core/src/evidence.rs:69-83` |
| B-0385c | Already-NULL-text tombstone edge; suppression node/search-only and evidence read non-filtering; evidence FTS no-query boundary | `oag-graph/src/redaction.rs:49-79`; `oag-storage/src/repo/search_suppressions.rs:19-46`; `0006_redactions.sql:20-31`; 0379/0380/0383 |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422` unless a different
source branch is named. Verification: source inspection and
`git grep` only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0384 documented the evidence retrieval traversal, the flat
vs per-assertion context, and the absence of suppression/redaction
filters; it noted that redacted evidence is still returned with NULL
text and the tombstone is separate. This finding closes the
journal’s visibility follow-up: it documents the `redactions`
tombstone’s Admin-only/separate shape, the evidence event id key and
FK-to-events, the no-join/no-flag evidence read responses, the
read-only vs Admin authorization asymmetry, the already-NULL-text
tombstone edge, and the suppression/search-only non-filtering. It
does not implement a redaction flag/filter/change. No source head
moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the redaction/suppression visibility policy
and authorization boundary — the `redactions` table/repo,
`GraphService::redact_evidence`/`list_redactions`, the evidence read
paths (`list_evidence`/`find_sources`/`get_assertion`), the
`search_suppressions` table and the keyword-only filter, and the
Admin/`graph:read` authorization — to document whether a read-only
caller should see redaction status without the reason, whether the
read paths should filter redacted evidence, whether the tombstone
should be joined into the evidence read response, and whether
`redact_evidence` should refuse an evidence that already had NULL
title/excerpt. The suppression visibility edge and the
already-NULL-text tombstone are the remaining policy questions; the
evidence-FTS intended-use remains the separate Unknown.
