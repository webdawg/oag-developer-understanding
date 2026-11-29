# 0290 — Migrate commands force a future-proof storage rewrite

Claim `B-0290`: at core `fb54e431332a030a566099c76fb2558084765422`,
all five `oag migrate *` commands require `--force` even though every artifact
type is currently at schema version 1 with an empty migration chain. They call
the same synthetic local Admin context used by redaction, and today return
`AlreadyCurrent`.

## Order of behavior

1. `require_migrate_force` rejects a call without `--force`. Its message says
   conversion is a permanent storage mutation outside the event log and that
   normal reads already serve current-shape data through an automatic in-memory
   shim.
2. Each of `migrate_node`, `migrate_edge`, `migrate_assertion`,
   `migrate_evidence`, and `migrate_actor` then opens the local graph, parses
   its ID, and calls the corresponding graph method with `cli_admin_auth()`.
3. Graph service methods require Admin, load the projected row, and delegate
   to the repo's `migrate_to_current`.
4. `Versioned::migrate_to_current` walks declared migration steps until the
   target version is reached. `MIGRATIONS` is empty for every artifact type
   today, so a current row returns `AlreadyCurrent { version: 1 }`.
5. If a step produced a different version, the repo would update
   `schema_version` on the stored row. The CLI prints the resulting
   `MigrationOutcome` as pretty JSON.

## What is durable, rejected, and left behind

Durable today: nothing changes, because all rows are already current and no
steps exist. If a future schema step is added, this command would permanently
rewrite a projected row outside the signed event log; that is why the gate is
unconditional.

Rejected: missing `--force`, invalid IDs, missing rows, and Admin failures.
`open_graph` may still create identity/database files before an ID parse
failure. A version chain that cannot find a step for an old row returns that
row unchanged rather than panicking.

Reads do not need these commands: `migrate_to_current` is applied in memory by
row conversion. The explicit commands exist only to skip future conversions by
rewriting storage. No migrate command was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0290a | Implemented force gate and five CLI commands | `crates/oag-cli/src/commands.rs:657-719` |
| B-0290b | Implemented CLI arguments and dispatch | `crates/oag-cli/src/main.rs:354-403`, `663-677` |
| B-0290c | Implemented Admin graph methods | `crates/oag-graph/src/redaction.rs:175-223` |
| B-0290d | Implemented version traits and outcomes | `crates/oag-storage/src/versioning.rs:1-63` |
| B-0290e | Implemented empty migration chains | `crates/oag-storage/src/repo/nodes.rs:16-30`; `crates/oag-storage/src/repo/assertions.rs:215-268` |
| B-0290f | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-cli/src/commands.rs crates/oag-cli/src/main.rs` (no migrate hunk) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No command
was executed.

## Change since the previously explained commit

The migrate commands and versioning mechanism are unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. This finding records the current
force-before-open order and the fact that today's migration is a no-op.

## Next investigation

Trace `oag_cli::commands::identity_backup` and `identity_restore` at the current
head: file formats, overwrite rules, permissions, and what a restored identity
does to previously signed events.
