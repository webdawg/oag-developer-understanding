# 0277 — Corroboration surfaces return the full live struct

Claim `B-0277`: at core `fb54e431332a030a566099c76fb2558084765422`,
`GET /api/v1/edges/{id}/corroboration` and `oag edge corroboration` are thin
callers of `GraphService::get_edge_corroboration`. Neither caches nor filters
the result; both expose every serialized field of `EdgeCorroboration`.

## Order of behavior

1. REST authenticates with `graph:read`, parses the path as an `EdgeId`, calls
   the graph service, and returns `Json(corroboration)` directly.
2. CLI opens the local graph from `--data-dir`, parses the positional ID,
   calls the same service, and prints pretty JSON.
3. The returned struct contains `edge_id`, total/active/disputed assertion
   counts, distinct actor count, sorted `source_groups`, and the five separate
   signals: agreement, evidence strength, source independence, freshness, and
   identity assurance.
4. Every call recomputes from current projected assertions, evidence,
   observations, and actors; no cache is consulted in either adapter (finding
   0276 describes the computation).
5. The human roadmap page shows only a subset of those fields and formats the
   fractional signals, so it is not the same output contract as REST/CLI.

## What is durable, rejected, and left behind

Durable from the read handlers: nothing beyond the CLI's `open_graph` side
effects (data directory, identity file, migrated SQLite file). Each response
is a fresh derived view.

Rejected: invalid IDs, missing edges, bearer/permission failures on REST, and
storage errors. CLI errors display as anyhow command errors. A missing edge is
an error in `get_edge_corroboration`, not an empty struct.

The two surfaces differ in trust boundary: REST bearer auth is external;
CLI `open_graph` uses direct local trust, like other local commands. No REST
request or CLI invocation was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0277a | Implemented REST route and handler | `crates/oag-api/src/lib.rs:80-84`; `crates/oag-api/src/handlers.rs:158-167` |
| B-0277b | Implemented CLI command and dispatch | `crates/oag-cli/src/commands.rs:408-414`; `crates/oag-cli/src/main.rs:423-429`, `636-637` |
| B-0277c | Implemented full serialized struct | `crates/oag-graph/src/corroboration.rs:178-204`, `365-377` |
| B-0277d | Implemented live query with no adapter cache | `crates/oag-graph/src/corroboration.rs:206-378` |
| B-0277e | Implemented narrower human display | `crates/oag-api/src/human.rs:268-280` |
| B-0277f | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/handlers.rs crates/oag-cli/src/commands.rs crates/oag-cli/src/main.rs` (no corroboration hunk) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and scoped diffs. No command or
HTTP request was run.

## Change since the previously explained commit

The REST route/handler and CLI corroboration command are unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. The computation changed as
recorded in finding 0276; this finding identifies the surfaces that expose the
new result without transformation.

## Next investigation

Trace `oag_graph::authority` at the current head: how the authority cache is
built, what invalidates it, and how its per-node ranking differs from edge
corroboration.
