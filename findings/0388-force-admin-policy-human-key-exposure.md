# 0388 — The `--force`/Admin policy and the human `?key=` read exposure

Claim `B-0388`: The redaction/suppression policy is asymmetric by
surface. The CLI evidence and actor redactions require `--force`
plus a synthetic local-operator `Admin` (`cli_admin_auth`); the
suppression commands and `redact list` use the same synthetic Admin
but no `--force`. The API/MCP redactions use a real bearer key and
the service `Admin` check and have **no `--force`**; the Admin
permission is the security boundary, while `--force` is a CLI
muscle-memory guard (spec/17). The human UI `/ui/search`,
`/ui/nodes/{id}`, and `/ui/assertions/{id}` authenticate a `?key=`
value with `GraphRead` (or Admin) and have **no redaction actions**
and no redactions-list route; they only read. The `?key=` is embedded
in the URL and every human link (`node_link`/`assertion_link`), so
the read key travels in browser history/referer/logs; the key is a
read key, not an Admin/redaction key, and the human UI cannot
redact, suppress, or list redactions. The `/ipfs-site/*` routes are
deliberately unauthenticated and are separate from the `/ui/*`
read pages. The human evidence/assertion pages render the evidence
row; redacted evidence has NULL title/excerpt and no redaction
flag/tombstone/reason, and the redactions list is Admin/API/MCP/CLI
only. The `--force`/Admin policy and the `?key=` exposure are
implemented as above; whether `--force` should be replicated to
API/MCP, whether the URL-key exposure is acceptable or should be
replaced by a session/cookie/POST, and whether the redactions
list/actor assurance exposure should change are `Unknown`; the
finding documents the implemented policy, not a proposed change.

## The `--force`/Admin guards by surface

`crates/oag-cli/src/commands.rs:563-655`,
`crates/oag-api/src/redaction.rs:28-88`,
`crates/oag-mcp/src/server.rs:594-677`,
`crates/oag-graph/src/redaction.rs:49-168`,
`crates/oag-core/src/actor.rs:71-100`:

- CLI: `redact_evidence` and `redact_actor_identity_uri` require
  `force` before calling the service with `cli_admin_auth()`; the
  suppression commands and `redact list` use the same synthetic
  Admin but do not require `--force`. The CLI evidence/actor
  redaction error messages explain that the local row is blanked,
  the command cannot be undone, and it cannot reach replicated
  copies; the suppression messages note reversibility. The CLI reads
  use local filesystem trust and no bearer key.
- API: `redact_evidence`, `redact_actor_identity_uri`,
  `suppress_node`, `unsuppress_node`, and `list_redactions` use
  `authenticate` (real bearer key) and the service Admin check; the
  redaction endpoints have no `--force` and no warning. The
  `redact_evidence`/actor redaction responses are `{"status":
  "accepted"}`; the list returns the combined tombstones.
- MCP: `graph_redact_evidence`, `graph_redact_actor_identity_uri`,
  `graph_suppress_node`, `graph_unsuppress_node`, and
  `graph_list_redactions` use `authenticate` (real bearer key) and
  the service Admin check; they have no `--force` and no warning.
  The tool descriptions say the redactions are Admin-only and
  irreversible at the tool level; the redactions list is the
  Admin-only audit view.
- The service methods require `Permission::Admin` (or an `AuthContext`
  carrying Admin); `AuthContext::require` accepts the named
  permission or Admin. The CLI synthetic `AuthContext` is
  `ActorId::derive(b"oag-cli:local-operator")` with `Admin` only;
  it is never persisted/looked up. The API/MCP `authenticate`
  BLAKE3-hashes the raw key and looks up an active `actor_keys` row.
- The `--force` flag is a CLI guard; the API/MCP redactions rely on
  the Admin key. The spec/17 says `--force` is a muscle-memory
  guard, not a security boundary; Admin is. The CLI redaction
  warning is the only printed warning; the API/MCP redactions have
  no equivalent warning. The `redact list` is Admin on all surfaces;
  the suppression set/unset/list is Admin; the evidence/actor reads
  are `graph:read`.

## The human `?key=` read exposure

`crates/oag-api/src/human.rs:57-75,198-232,290-360,420-470`,
`crates/oag-api/src/lib.rs:108-121`:

- `KeyQuery` has an optional `key`; `authenticate_query` requires a
  `?key=<api-key>`, calls `graph.authenticate`, and requires
  `GraphRead` (Admin also satisfies it via `AuthContext::require`).
  The human pages `/ui/search`, `/ui/nodes/{id}`, and
  `/ui/assertions/{id}` call it. The `node_link`/`assertion_link`
  helpers append `?key={key}` to every node/assertion link, so the
  key travels in the URL and in subsequent links. The human UI has
  no redact/suppress/list-redactions route or action; it is a
  browsing surface. The `/ipfs-site/*` routes are deliberately
  unauthenticated and separate (lib.rs comments), not the `/ui/*`
  read pages.
- The human evidence view maps the evidence `uri`/`title`/`excerpt`/
  `content_hash`; a redacted evidence row has NULL title/excerpt,
  so the page shows blank/null evidence text with no redaction flag
  or tombstone. The human assertion page shows the assertion,
  evidence, observations, disputes, retractions, and actor name/type/
  id; it does not join `redactions` or
  `actor_identity_uri_redactions`. The `redact list` is not a
  `/ui/*` route; only the Admin `redact list`/`GET
  /api/v1/redactions`/`graph_list_redactions` shows tombstones and
  reasons. The actor redaction nulls `identity_uri`; the human
  assertion page shows the actor name/type/id, not a redaction flag;
  the actor redactions list is Admin. The human UI does not expose
  the redactions list or the actor assurance.
- The `?key=` exposure: the key is a `GraphRead` (or Admin) key in
  the URL query, and the human links propagate it. It may appear in
  browser history, referer headers, proxy/server logs, and shared
  URLs. The blast radius of a read key is read access (search/node/
  assertion/actor reads), not redaction/suppression mutations, which
  require Admin and are not in the human UI. If the operator uses an
  Admin key in the human URL, the human UI still has no redaction
  actions; the Admin key would be exposed more broadly, but the UI
  itself does not mutate. The human UI is a convenience read surface,
  not an Admin console. The `/ipfs-site/*` pages are separately
  unauthenticated and are not the `/ui/*` key-protected pages.

## The policy boundary and the remaining Unknown

- Implemented: the CLI `--force` guards and synthetic Admin; the
  suppression/no-`--force` CLI commands; the API/MCP real Admin key
  and no `--force`; the Admin security boundary; the human
  `?key=`/`authenticate_query` graph:read path; the link key
  propagation; the human no-redaction-actions/no-redactions-list
  route; the human evidence/actor rendering of the redacted object
  with NULL fields/no tombstone; and the separate `/ipfs-site/*`
  unauthenticated routes. Source-level facts only; no target test,
  server, migration, or client was run.
- `Documented intent`: the spec/17 `--force`-is-not-security-
  boundary and CLI synthetic-admin statements; the docs/api
  endpoint/permission/human-UI descriptions; and the test claims
  for redaction/permission/read/list (source evidence, not
  executed).
- `Inferred`: that the read-key exposure’s blast radius is read-only
  because the human UI has no redaction actions and the redaction
  endpoints require Admin (the routes/service checks are clear, but
  no live URL-key/referer/log experiment was run); that an Admin key
  used in the human URL would still be read-only in the human UI
  (the UI has no redaction routes; the key’s Admin scope is not
  exercised by the human pages); and that the human evidence page
  shows NULL title/excerpt for a redacted row (the evidence view
  maps the row; no rendered-HTML test was run).
- `Unknown`: whether `--force` should be replicated to API/MCP or the
  Admin key is the only intended guard; whether the human `?key=`
  exposure is acceptable or should be replaced by a
  session/cookie/POST/flow; whether the human UI should expose
  redaction status or the redactions list to an Admin key; whether
  the `redact list`/actor assurance exposure policy should change;
  and whether the key-in-URL propagation should be restricted
  (e.g. `Referrer-Policy`, no-log, or a different link scheme). The
  finding documents the implemented policy, not a proposed change.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0388a | CLI `--force`/synthetic Admin, suppression/no-`--force`, `redact list`; API/MCP real Admin/no `--force`; Admin permission boundary | `oag-cli/src/commands.rs:563-655`; `oag-api/src/redaction.rs:28-88`; `oag-mcp/src/server.rs:594-677`; `oag-graph/src/redaction.rs:49-168`; `oag-core/src/actor.rs:71-100` |
| B-0388b | Human `?key=`/`authenticate_query` graph:read, link key propagation, no redaction actions/list route, evidence/actor rendering of NULL/no tombstone, `/ipfs-site` separate | `oag-api/src/human.rs:57-75,198-232,290-360,420-470`; `oag-api/src/lib.rs:108-121`; 0385/0387 |
| B-0388c | The implemented policy and the remaining `--force`/key-exposure policy Unknowns; no Executed policy change | 0385/0386/0387; spec/17 |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422` unless a different
source branch is named. Verification: source inspection and
`git grep` only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0387 documented the actor redaction read/assurance parity.
This finding closes the journal’s `--force`/Admin policy and human
`?key=` follow-up: it records the CLI `--force`+synthetic Admin vs
the API/MCP real Admin/no-`--force` asymmetry, the Admin security
boundary and the `--force` muscle-memory guard, the human
`?key=`/`authenticate_query` graph:read path and link key
propagation, the human no-redaction-actions/no-redactions-list
route, the human rendering of redacted evidence/actor objects with
NULL fields and no tombstone/flag, the separate unauthenticated
`/ipfs-site/*` routes, and the remaining `--force`/key-exposure
policy Unknowns. It does not implement a policy/UI/auth change. No
source head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the `redact list`/actor assurance exposure
policy and the human `?key=` replacement — the `list_redactions`/
`list_actor_redactions`/combined JSON, the actor assurance
computation/exposure, the human `authenticate_query`/`KeyQuery`/
link helpers, and the docs/spec permission statements — to document
whether the Admin list should include the assurance, whether the
actor read/edge corroboration should expose a redacted flag, and
whether the human `?key=` should be replaced by a
session/cookie/POST/flow. The `--force`/Admin policy and human
`?key=` exposure are 0388; the actor read/assurance parity is
0387; the evidence-FTS intended use remains the separate Unknown.
