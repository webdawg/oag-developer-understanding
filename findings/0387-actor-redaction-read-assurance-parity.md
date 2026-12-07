# 0387 — Actor-specific redaction read/assurance parity

Claim `B-0387`: Actor `identity_uri` redaction is the actor analog of
evidence redaction, with a separate tombstone and a presence-only
assurance effect. `redact_actor_identity_uri` requires Admin,
checks the reason length, opens `BEGIN IMMEDIATE`, checks the actor
tombstone (`ActorAlreadyRedacted`), updates
`actors.identity_uri = NULL` (`NotFound` if zero rows), inserts the
`actor_identity_uri_redactions` tombstone, and commits. `get_actor`
reads the actor row with `actors::get_by_id` and does **not** join
the tombstone: the API/MCP/CLI actor read returns the actor with
NULL `identity_uri` and no redacted flag/reason. Only the Admin
`list_actor_redactions`/`redact list` shows the tombstone/reason.
The actor tombstone table has no FK to `actors` (actors are
wiped/replayed), is excluded from the projection clear list, and the
rebuild reapplies it, counting `actor_redactions_reapplied` as the
tombstone list length, not rows changed (0375/0381). The assurance
`identity_assurance_score` is presence-only: public key + URI 1.0,
key only 0.7, URI only 0.3, neither 0.0. Redaction nulls the URI, so
key+URI drops 1.0 -> 0.7 and URI-only drops 0.3 -> 0.0; key-only and
bare actors are unchanged. `get_edge_corroboration` computes the
**mean** of `identity_assurance_score` across distinct actors, not
the max; a redacted actor lowers an edge’s `identity_assurance` if it
was a distinct actor. The assurance is computed on demand, not
stored; the actor read response does not include it, while the edge
corroboration response includes `identity_assurance`. The `redact
list` shows the tombstone/reason, not the assurance. The spec/17
explicitly calls the assurance drop an expected side effect, not a
correctness break. The actor redaction is local-only; the original
URI remains in the `ActorDeclare` event/other peers/backups. The
repeat/unknown errors are Admin-only; the actor read does not
expose them. The already-NULL-URI edge applies: the update affects
the row and inserts a tombstone even if `identity_uri` was already
NULL, and the actor read still shows NULL with no flag. The actor
read does not filter redacted actors. The `redact list`
composition includes actor_redactions; the actor-specific list is
Admin; the actor read is `graph:read`. The next policy questions
remain `Unknown`; the finding documents the implemented parity, not
a proposed exposure/filter change.

## The actor redaction and read path

`crates/oag-graph/src/redaction.rs:98-148`,
`crates/oag-graph/src/service.rs:311-314`,
`crates/oag-storage/src/repo/actors.rs` (the `get_by_id` path),
`crates/oag-storage/src/repo/actor_redactions.rs:13-59`,
`crates/oag-storage/migrations/0014_actor_identity_uri_redactions.sql:19-23`,
`crates/oag-api/src/handlers.rs:35-48`,
`crates/oag-mcp/src/server.rs:209-230`,
`crates/oag-cli/src/commands.rs:359-367`:

- `redact_actor_identity_uri(auth, actor_id, reason)` requires
  `Admin`, checks the reason length, opens `BEGIN IMMEDIATE`, checks
  `actor_redactions_repo::exists` (`ActorAlreadyRedacted`), calls
  `actors::redact_identity_uri` (`UPDATE actors SET
  identity_uri = NULL WHERE actor_id = ?`, zero rows ->
  `NotFound`), inserts the `actor_identity_uri_redactions` row with
  the actor id, `redacted_at`, and optional reason, and commits.
  The actor id is the key; the tombstone is separate from the actor
  row.
- `get_actor(actor_id)` calls `actors::get_by_id` and returns
  `Option<Actor>`; it does not join
  `actor_identity_uri_redactions`. The API `/actors/{id}` uses
  `authenticate_read` (GraphRead) and returns
  `{"actor": actor}`; the CLI `oag actor get` opens the graph and
  calls `get_actor`; the MCP `graph_get_actor` uses
  `authenticate_read` (GraphRead) and returns the actor. After a
  redaction, the actor has `identity_uri: None` and no redacted
  flag/reason. The Admin `list_actor_redactions` returns the
  tombstones; the `redact list` combines them with evidence
  tombstones and suppressed nodes. The actor read does not filter
  redacted actors and does not include the tombstone or reason.
- The actor tombstone table is `(actor_id BLOB PRIMARY KEY,
  redacted_at INTEGER NOT NULL, reason TEXT)` with **no FK to
  `actors`**; the schema comment explains that actors are wiped and
  replayed by rebuild, so an FK would make the clear delete fail
  while the tombstone survives. The table is excluded from
  `clear_projection_tables`; the rebuild replays the actor and
  reapplies the tombstone, returning `actor_redactions_reapplied` as
  the tombstone list length (not rows changed). The original URI
  remains in the `ActorDeclare` event/other peers/backups; the local
  actor row is redacted. The redaction is local-only and not an
  event. The repeat/unknown errors are Admin-only; the actor read
  does not expose them. The already-NULL-URI edge: the update
  affects the row and inserts a tombstone even if the URI was
  already NULL; the actor read still shows NULL with no flag.

## The assurance effect

`crates/oag-graph/src/corroboration.rs:144-157,178-204,344-375`:

- `identity_assurance_score(actor)` is a pure presence function:
  `(public_key.is_some(), identity_uri.is_some())` -> (true, true)
  1.0, (true, false) 0.7, (false, true) 0.3, (false, false) 0.0.
  It is not stored on the `Actor`; it is computed when corroboration
  is requested. The `Actor` struct has no assurance field (0374).
- Redaction nulls `identity_uri`, so a key+URI actor drops from 1.0
  to 0.7; a URI-only actor drops from 0.3 to 0.0; a key-only or
  bare actor is unchanged. The spec/17:67-69 explicitly calls this
  an expected side effect, not a correctness break.
- `get_edge_corroboration` computes `identity_assurance` as the mean
  of `identity_assurance_score` across `distinct_actors` (not the
  max), with 0.0 when there are no distinct actors. A redacted actor
  that is a distinct actor lowers the edge’s `identity_assurance`
  (the mean moves toward the redactor’s lower score); the edge
  corroboration response includes the `identity_assurance` field.
  The actor read response does not include assurance; the
  `redact list` shows the tombstone/reason, not the assurance. The
  assurance is a ranking signal, not an authorization gate (0374).
- The edge corroboration uses currently-active assertions, evidence,
  verification, and distinct actors; the actor assurance is one of
  several signals, not a global reputation. The redaction’s effect
  is therefore on the actor’s presence signal and any edge mean that
  includes the actor, not on the actor’s existence or the edge’s
  assertions.

## The `redact list` composition and authorization

`crates/oag-api/src/redaction.rs:40-54`,
`crates/oag-mcp/src/server.rs:612-629`,
`crates/oag-cli/src/commands.rs:627-639`,
`crates/oag-graph/src/redaction.rs:81-148`:

- `list_redactions` (evidence tombstones), `list_suppressed_nodes`,
  and `list_actor_redactions` are all Admin-gated; the `redact
  list`/`GET /api/v1/redactions`/`graph_list_redactions` combine them
  into `{"redactions": [...], "suppressed_nodes": [...],
  "actor_redactions": [...]}`. The actor-specific tombstones are
  present in the combined list; the evidence/actor read paths do not
  join them. The actor read is `graph:read`; the actor redactions
  list and the actor redact operation are Admin. The `redact
  actor-identity-uri` CLI requires `--force` plus the synthetic
  Admin; the API/MCP actor redaction has no `--force` and uses a real
  admin key. The `redact list` is Admin; the actor read is
  `graph:read`. The actor redaction is local-only; the original URI
  remains in the event log/other peers/backups. The evidence-FTS
  no-query boundary stands; the actor has no FTS role.

## Labels and the remaining Unknown

- `Implemented`: the actor redaction Admin/transaction/
  ActorAlreadyRedacted/NotFound/NULL update/tombstone insert; the
  `get_actor` no-tombstone-join read and the API/MCP/CLI read
  surfaces; the actor tombstone schema/no-FK/exclusion/rebuild
  reapply/tombstone-list count; the `redact list` composition and
  Admin/graph:read split; the presence-only
  `identity_assurance_score`, the 1.0 -> 0.7 / 0.3 -> 0.0 drops,
  the mean (not max) edge aggregation, and the on-demand/no stored
  assurance; the local-only/original-URI retention; and the
  already-NULL-URI edge. Source-level facts only; no target test,
  server, migration, or client was run.
- `Documented intent`: the spec/17 actor redaction scope and the
  assurance-drop-as-expected-side-effect statement; the docs/api
  actor redaction/read endpoints; and the test claims for actor
  redaction/rebuild/read/list (source evidence, not executed).
- `Inferred`: that a read-only caller sees the redacted actor but
  not the tombstone/reason (the actor read has no join/flag and the
  list is Admin; no end-to-end authorization matrix was executed);
  that the already-NULL-URI tombstone insertion occurs (the update/
  insert code is clear, but no synthetic already-NULL-URI
  redaction was executed); and that the redacted actor lowers an
  edge mean only when it is a distinct actor (the mean code is
  clear, but no corroboration-after-redaction test was executed).
- `Unknown`: whether the actor read/edge corroboration should expose
  a redacted flag or the assurance; whether the `redact list` should
  include the assurance; whether the actor read should filter
  redacted actors; whether `redact_actor_identity_uri` should refuse
  an already-NULL URI; whether the assurance drop is intended (the
  spec says it is an expected side effect); and how the actor
  redaction interacts with a later same-key declaration/new URI (the
  projector `INSERT OR IGNORE` does not restore the URI; 0374/0375).
  The finding documents the implemented parity, not a proposed
  exposure/filter/change.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0387a | Actor redaction Admin/transaction/AlreadyRedacted/NotFound/NULL update/tombstone insert; `get_actor` no-tombstone-join; API/MCP/CLI read surfaces | `oag-graph/src/redaction.rs:98-148`; `oag-graph/src/service.rs:311-314`; `oag-storage/src/repo/actor_redactions.rs:13-59`; `0014_actor_identity_uri_redactions.sql:19-23`; `oag-api/src/handlers.rs:35-48`; `oag-mcp/src/server.rs:209-230`; `oag-cli/src/commands.rs:359-367` |
| B-0387b | Presence-only assurance, 1.0 -> 0.7 / 0.3 -> 0.0 drops, mean (not max) edge aggregation, on-demand/no stored assurance, actor read no assurance | `oag-graph/src/corroboration.rs:144-157,178-204,344-375`; 0374/0375 |
| B-0387c | `redact list` composition, Admin/graph:read split, local-only tombstones, rebuild/no-FK/reapply, already-NULL-URI edge, FTS no-query boundary | `oag-api/src/redaction.rs:40-54`; `oag-mcp/src/server.rs:612-629`; `oag-cli/src/commands.rs:627-639`; `oag-storage/src/repo/rebuild.rs:18-43`; 0375/0381/0383 |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422` unless a different
source branch is named. Verification: source inspection and
`git grep` only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0386 documented the redaction/suppression authorization and
visibility matrix, including the actor `identity_uri` parity with
evidence and the no-tombstone actor read. This finding closes the
journal’s actor-specific follow-up: it documents the actor redaction
transaction/tombstone/rebuild/no-FK/reapply and the actor read path’s
no-join/no-flag behavior, the presence-only
`identity_assurance_score` and the post-redaction 1.0 -> 0.7 / 0.3 ->
0.0 drops, the mean (not max) edge aggregation and the on-demand/no
stored assurance, the `redact list` composition and Admin/graph:read
split, the local-only/original-URI retention, and the already-NULL-URI
edge. It does not implement an exposure/filter/change. No source
head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the `--force`/Admin policy for API/MCP and
the human `?key=` exposure — the CLI `--force` guards
(`redact_evidence`/`redact_actor_identity_uri`), the API/MCP
redaction handlers/tools (no `--force`), the human
`authenticate_query`/`?key=` path, and the docs/spec permission
statements — to document whether `--force` should be replicated to
API/MCP or the Admin key is the only intended guard, whether the
human URL key exposure is acceptable for the read surfaces, and
whether the `redact list`/actor assurance exposure policy changes.
The actor read/assurance parity is 0387; the evidence-FTS intended
use remains the separate Unknown.
