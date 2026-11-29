# 0286 — FTS indexes are trigger-maintained external content

Claim `B-0286`: at core `fb54e431332a030a566099c76fb2558084765422`,
`0001_init.sql` creates two FTS5 external-content tables. `nodes_fts` indexes
node name, description, and canonical identifier; `evidence_fts` indexes
evidence title, excerpt, and URI. Triggers keep both in sync on insert, delete,
and update. The current source has no query against `evidence_fts`.

## Order of behavior

1. `nodes_fts` declares `content = 'nodes'` and `content_rowid = 'rowid'` with
   three indexed columns. It stores index terms, not a second copy of node
   rows.
2. `nodes_fts_ai` inserts the new row's fields on node insert.
   `nodes_fts_ad` sends FTS5 a `delete` command using the old row's fields.
   `nodes_fts_au` deletes the old values and inserts the new ones.
3. `evidence_fts` mirrors that structure with title, excerpt, and URI over the
   `evidence` table.
4. Projection writes that insert/update/delete `nodes` or `evidence` therefore
   drive index maintenance through SQLite triggers, including replay during
   `oag rebuild`.
5. Application search queries target `nodes_fts` only. A source-wide grep finds
   `evidence_fts` only in the migration that defines it and its triggers.

## What is durable, rejected, and left behind

Durable: the FTS index entries live in SQLite alongside the external-content
tables. No application code directly writes them; a trigger failure would be
part of the underlying table statement's failure.

Rejected: rows suppressed through `search_suppressions` are filtered in the
search query, not removed from the FTS index. Aliases, node metadata, actor
names, and evidence metadata are not indexed by these declarations.

An external-content FTS index relies on delete triggers being given the old
field values; the migration does that explicitly. This finding does not claim
that evidence search exists—the index is defined but unused by the inspected
application code. No database operation was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0286a | Implemented nodes FTS schema and triggers | `crates/oag-storage/migrations/0001_init.sql:165-196` |
| B-0286b | Implemented evidence FTS schema and triggers | `crates/oag-storage/migrations/0001_init.sql:198-221` |
| B-0286c | Implemented node search consumer | `crates/oag-storage/src/repo/nodes.rs:157-188`, `252-292` |
| B-0286d | Confirmed evidence-FTS non-use | `git grep -n 'evidence_fts' origin/main -- crates` (migration only) |
| B-0286e | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-storage/migrations/0001_init.sql` (no output) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show`, `git grep`, and a scoped diff.
No SQL migration or query was executed.

## Change since the previously explained commit

The FTS schema and triggers are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. This finding records the current
index boundary and the confirmed absence of an evidence-FTS consumer.

## Next investigation

Trace `oag_storage::repo::assertions::list_evidence` at the current head: how
redacted evidence is filtered, which fields are blanked versus omitted, and
whether the full event history still exposes the original content.
