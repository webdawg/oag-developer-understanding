# 0288 — Redaction surfaces are thin admin wrappers

Claim `B-0288`: at core `fb54e431332a030a566099c76fb2558084765422`,
REST and MCP expose redaction by authenticating a bearer key, parsing IDs, and
calling `GraphService` methods that enforce `Permission::Admin` themselves.
Neither surface adds business logic. The audit listing combines three
admin-checked service reads into one three-array response.

## Order of behavior

1. REST `redact_evidence`, `redact_actor_identity_uri`, `suppress_node`, and
   `unsuppress_node` call `authenticate`, parse the path ID, and invoke the
   corresponding graph method with an optional reason body where applicable.
2. MCP tools perform the same sequence through their own bearer extractor and
   `authenticate` helper, with `invalid_params` for malformed IDs.
3. Each graph method checks Admin before touching storage. Redaction methods
   also bound the reason, use `BEGIN IMMEDIATE`, and record tombstones;
   suppression methods add or remove a live `search_suppressions` row.
4. `list_redactions` in both surfaces calls three separate graph methods and
   returns `redactions`, `suppressed_nodes`, and `actor_redactions`. Each call
   checks Admin independently.
5. Mutating endpoints return only `{"status":"accepted"}`. Failures come from
   authentication, parsing, or the graph service.

## What is durable, rejected, and left behind

Durable: the same local tombstones and suppression rows described by finding
0287, regardless of REST/MCP/CLI entry point. No new audit event or signed
operation is created by the wrapper.

Rejected: invalid bearer keys, malformed IDs, non-admin callers, repeated
redactions, missing targets, and overlong reasons. MCP maps these to
`ErrorData`; REST maps graph errors through `ApiError`.

Redaction is local-only: the module comment says there is no mechanism to
recall data already replicated to another peer. Suppression is reversible;
evidence and actor-URI redactions are irreversible at the tool level. No
redaction endpoint was called.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0288a | Implemented REST wrappers and module boundary | `crates/oag-api/src/redaction.rs:1-88` |
| B-0288b | Implemented MCP redaction tools | `crates/oag-mcp/src/server.rs:594-650` |
| B-0288c | Implemented service Admin checks | `crates/oag-graph/src/redaction.rs:39-79`, `81-96`, `141-148` |
| B-0288d | Implemented admin graph auth mapping | `crates/oag-mcp/src/server.rs:20-33`, `87-102`; `crates/oag-api/src/error.rs:15-43` |
| B-0288e | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/redaction.rs crates/oag-mcp/src/server.rs` (no redaction hunk) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No endpoint
or tool was invoked.

## Change since the previously explained commit

The REST redaction module and MCP redaction tools are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. Finding 0197 already identifies
them as thin admin wrappers; this finding re-confirms the current head and
records the three-read audit shape.

## Next investigation

Trace `oag_cli::commands::redact_*` at the current head: local synthetic admin
context, command outputs, and how `oag redact list` compares to REST/MCP audit
JSON.
