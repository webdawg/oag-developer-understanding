# 0289 — CLI redaction uses a synthetic local admin

Claim `B-0289`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag redact *` commands authorize through filesystem access to the data
directory, not an API key. They construct an in-process `AuthContext` with a
derived local-operator actor ID and `Permission::Admin`, then call the same
`GraphService` methods as REST and MCP.

## Order of behavior

1. `cli_admin_auth` returns `ActorId::derive(b"oag-cli:local-operator")` with
   only `Permission::Admin`. The comment says this context is never persisted
   or looked up; it exists to pass the service's existing Admin checks.
2. `redact_evidence` and `redact_actor_identity_uri` require `--force` before
   any graph work, with an explicit warning that the local blanking is
   irreversible and cannot reach replicated copies.
3. Those commands then call `open_graph` (creating data directory, identity,
   and migrated database as needed), parse the ID, and invoke the graph
   redaction method with the synthetic admin context.
4. `redact_list` calls the three admin-checked list methods and prints the same
   three-key JSON shape used by REST and MCP.
5. `suppress-node` and `unsuppress-node` parse IDs and call the reversible
   search-suppression methods; they do not require `--force`.
6. Successful mutations print a short status line rather than the resulting
   graph row.

## What is durable, rejected, and left behind

Durable: only the same local tombstones and suppression rows created through
REST/MCP. The synthetic actor ID is not stored as an actor and appears in no
key table. `open_graph` can still create local identity/database files even
when a later ID parse fails.

Rejected: missing `--force` for irreversible commands, invalid IDs, and graph
errors such as already-redacted or not-found. Suppression commands are the
reversible exception, as their help text states.

This is a different trust boundary from the bearer-token paths, not a weaker
service check: all three surfaces converge on the same Admin-enforcing graph
methods. No redaction command was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0289a | Implemented synthetic admin context | `crates/oag-cli/src/commands.rs:563-581` |
| B-0289b | Implemented force gates and mutation commands | `crates/oag-cli/src/commands.rs:583-625`, `641-655` |
| B-0289c | Implemented audit list shape | `crates/oag-cli/src/commands.rs:627-639` |
| B-0289d | Implemented CLI arguments and dispatch | `crates/oag-cli/src/main.rs:307-352`, `650-662` |
| B-0289e | Implemented shared service checks | `crates/oag-graph/src/redaction.rs:39-96` |
| B-0289f | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-cli/src/commands.rs crates/oag-cli/src/main.rs` (no redaction hunk) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No command
was executed.

## Change since the previously explained commit

The CLI redaction commands and synthetic admin context are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. Finding 0197's shared-service
boundary still holds; this finding records the local-operator authorization
mechanism and force gates.

## Next investigation

Trace `oag migrate *` at the current head: artifact types, `--force` gates,
what the current no-op version upgrades return, and why these are not signed
events.
