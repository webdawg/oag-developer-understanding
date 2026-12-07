# 0389 — Redact-list composition, actor-assurance exposure, and the human ?key= replacement

Claim `B-0389`: The Admin `redact list` composition is
`redactions` (evidence tombstones) + `suppressed_nodes` +
`actor_redactions` (actor tombstones); it does not include actor
assurance. The actor assurance is computed on demand and appears
only in the edge-corroboration response (`identity_assurance`, the
mean across distinct actors), not in the actor read (`get_actor`
returns the actor with NULL `identity_uri` and no assurance) and not
in the Admin redact list (the actor tombstone is
`actor_id`/`redacted_at`/`reason`). The actor read and edge
corroboration are `graph:read`; the redact list/actor redactions
list are Admin. The human `/ui/*` pages use `?key=` and
`authenticate_query` (`GraphRead`, Admin also satisfies it); there is
no session/cookie/POST, the links append the key, the `/ipfs-site/*`
routes are separately unauthenticated, and the human UI has no
redaction/redactions-list/assurance exposure. The `redact list` is
Admin/API/MCP/CLI only. The policy questions remain `Unknown`:
whether the Admin list should include the assurance, whether the
actor read/edge corroboration should expose a redacted flag, and
whether the human `?key=` should be replaced by a
session/cookie/POST/flow. The finding documents the implemented
exposure, not a proposed policy change.

## The redact-list composition and its contents

`crates/oag-graph/src/redaction.rs:81-148`,
`crates/oag-api/src/redaction.rs:40-54`,
`crates/oag-mcp/src/server.rs:612-629`,
`crates/oag-cli/src/commands.rs:627-639`,
`crates/oag-storage/src/repo/redactions.rs:52-57`,
`crates/oag-storage/src/repo/search_suppressions.rs:48-64`,
`crates/oag-storage/src/repo/actor_redactions.rs:43-59`:

- `list_redactions` returns every `redactions` tombstone
  (`event_id`/`redacted_at`/`reason`); `list_suppressed_nodes`
  returns every `search_suppressions` row (`node_id`/
  `suppressed_at`); `list_actor_redactions` returns every
  `actor_identity_uri_redactions` row
  (`actor_id`/`redacted_at`/`reason`). All three are Admin-gated.
- `redact list`/`GET /api/v1/redactions`/`graph_list_redactions`
  combine them into `{"redactions": [...], "suppressed_nodes":
  [...], "actor_redactions": [...]}`. The combined list includes
  actor tombstones; it does not include actor assurance, the actor
  row’s `identity_uri` presence, or a redacted flag. The actor
  tombstone’s `actor_id` lets an Admin caller join to the actor, but
  the combined list itself does not expose the assurance or a
  redacted-status flag on the actor object. The evidence/actor
  read paths do not join the tombstones (0385/0386/0387).
- The `redact list` is the only tombstone/reason exposure; the
  evidence/actor read paths show the redacted object with NULL
  fields and no flag. The human UI has no `redact list` route; it
  only renders the evidence/assertion/actor data.

## Where actor assurance is and is not exposed

`crates/oag-graph/src/corroboration.rs:144-157,178-204,344-375`,
`crates/oag-graph/src/service.rs:311-314`,
`crates/oag-api/src/handlers.rs:35-48`,
`crates/oag-api/src/handlers.rs` (edge corroboration route),
`crates/oag-mcp/src/server.rs:209-230`,
`crates/oag-cli/src/commands.rs:359-367`:

- `identity_assurance_score` is presence-only: key+URI 1.0, key only
  0.7, URI only 0.3, neither 0.0. It is not stored on the `Actor`.
- `get_edge_corroboration` computes `identity_assurance` as the mean
  across distinct actors (not max); the response includes
  `identity_assurance`. The actor read (`get_actor`) returns the
  actor with NULL `identity_uri` after redaction and no assurance;
  the API `/actors/{id}`, MCP `graph_get_actor`, and CLI
  `oag actor get` are `graph:read`/local. The edge corroboration
  endpoint is also a graph:read surface and includes the assurance
  mean. The Admin redact list includes actor tombstones but not the
  assurance; the actor tombstone has no assurance field. The human
  UI does not show the actor assurance or the redact list.
- The actor redaction nulls the URI, so the assurance drops
  1.0 -> 0.7 (key+URI) or 0.3 -> 0.0 (URI-only); the edge mean
  moves if the actor is a distinct actor. The spec/17:67-69 calls
  the drop an expected side effect. The actor redaction is
  local-only; the original URI remains in the `ActorDeclare`
  event/other peers/backups. The `redact list` shows the
  tombstone/reason, not the assurance; the actor read shows NULL
  identity_uri, not the assurance. The edge corroboration shows the
  mean, not the individual actor’s assurance (unless the caller
  joins the distinct actor ids to the actor read). The `redact
  list`/actor redactions list is Admin; the actor read/edge
  corroboration are graph:read. The human UI is read-only and does
  not show the assurance or the redactions list.

## The human ?key= replacement boundary

`crates/oag-api/src/human.rs:57-75,198-232,290-360,420-470`,
`crates/oag-api/src/lib.rs:108-121`:

- `KeyQuery { key: Option<String> }`; `authenticate_query` requires a
  `?key=<api-key>`, calls `graph.authenticate`, and requires
  `GraphRead` (Admin also satisfies it via `AuthContext::require`).
  The `/ui/search`, `/ui/nodes/{id}`, and `/ui/assertions/{id}`
  handlers call it. `node_link`/`assertion_link` append
  `?key={key}` to every link. There is no session, cookie, or POST
  credential path in the human UI; the `?key=` is the only
  credential. The `/ipfs-site/*` routes are separately
  unauthenticated and are not the `/ui/*` read pages. The human UI
  has no redaction/redactions-list/assurance route; it only renders
  the evidence/assertion/actor data.
- The human evidence view maps `uri`/`title`/`excerpt`/
  `content_hash`; redacted evidence has NULL title/excerpt and no
  redaction flag/tombstone/reason. The human assertion page shows
  the assertion/evidence/observations/disputes/retractions/actor
  name/type/id, not the redactions list or actor assurance. The
  actor redaction nulls `identity_uri`; the human UI shows no
  redaction flag. The `redact list` is Admin/API/MCP/CLI only.
- The key-in-URL exposure: the key may appear in browser history,
  referer headers, proxy/server logs, and shared URLs; the human
  links propagate it. The blast radius of a GraphRead key is read
  access, not redaction/suppression mutations (Admin-only, not in
  the human UI). If an Admin key is used, the human UI still has no
  redaction actions; the key’s Admin scope is not exercised by the
  human pages. The policy Unknowns are whether the Admin list should
  include the assurance, whether the actor read/edge corroboration
  should expose a redacted flag, and whether the human `?key=` should
  be replaced by a session/cookie/POST/flow; the key-in-URL
  propagation could be restricted (Referrer-Policy/no-log/different
  link scheme). The finding documents the implemented exposure, not
  a proposed change.

## Labels and the remaining Unknown

- `Implemented`: the redact-list composition/Admin gate; the actor
  tombstone fields and the absence of assurance from the list; the
  presence-only assurance, the on-demand computation, the mean
  edge aggregation, and the actor-read/edge-corroboration exposure
  asymmetry; the human `?key=`/GraphRead path, the link key
  propagation, the no-session/cookie/POST path, the human
  no-redaction/no-list/no-assurance route, the NULL/no-flag
  evidence rendering, and the separate /ipfs-site routes. Source-level
  facts only; no target test, server, migration, or client was run.
- `Documented intent`: the spec/17 redaction/assurance statements,
  the docs/api/human-UI descriptions, and the test claims for the
  redact list/read/assurance (source evidence, not executed).
- `Inferred`: that the Admin list’s actor tombstones are the only
  actor-redaction exposure for a non-actor-read caller (the list is
  Admin and the actor read is graph:read; no end-to-end exposure
  matrix was run); that the human key-in-URL blast radius is read
  only (the human UI has no mutation routes; no live URL/referer/log
  experiment was run); and that the human evidence page shows
  NULL/no-flag for a redacted row (the evidence view maps the row;
  no rendered-HTML test was run).
- `Unknown`: whether the Admin redact list should include the actor
  assurance or a redacted-status flag; whether the actor
  read/edge corroboration should expose a redacted flag or the
  assurance; whether the human `?key=` should be replaced by a
  session/cookie/POST/flow; whether the key-in-URL propagation
  should be restricted; and whether the redact list/actor assurance
  exposure policy should change. The finding documents the
  implemented exposure, not a proposed change.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0389a | Redact-list composition/Admin gate; tombstone fields; no assurance in the list; actor tombstone/actor read/edge corroboration exposure | `oag-graph/src/redaction.rs:81-148`; `oag-api/src/redaction.rs:40-54`; `oag-mcp/src/server.rs:612-629`; `oag-cli/src/commands.rs:627-639`; `oag-storage/src/repo/{redactions,search_suppressions,actor_redactions}.rs` |
| B-0389b | Presence-only assurance, on-demand computation, mean edge aggregation, actor read no assurance, edge corroboration includes assurance, human UI no assurance | `oag-graph/src/corroboration.rs:144-157,178-204,344-375`; `oag-graph/src/service.rs:311-314`; `oag-api/src/handlers.rs:35-48`; `oag-mcp/src/server.rs:209-230`; `oag-cli/src/commands.rs:359-367`; 0387 |
| B-0389c | Human ?key=/GraphRead, link key propagation, no session/cookie/POST, no redaction/list/assurance route, NULL/no-flag evidence, separate /ipfs-site | `oag-api/src/human.rs:57-75,198-232,290-360,420-470`; `oag-api/src/lib.rs:108-121`; 0386/0388 |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422` unless a different
source branch is named. Verification: source inspection and
`git grep` only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0388 documented the --force/Admin policy and the human
?key= exposure. This finding closes the journal’s redact-list/
actor-assurance exposure follow-up: it records the exact
redact-list composition (evidence/suppressed/actor tombstones, no
assurance), the actor tombstone fields and the absence of a
redacted-status flag, the presence-only/on-demand assurance and the
mean edge aggregation, the actor-read/edge-corroboration exposure
asymmetry (assurance only in edge corroboration), the human
?key=/GraphRead path and link key propagation, the no
session/cookie/POST path, the human no-redaction/no-list/no-assurance
route, the NULL/no-flag evidence rendering, the separate /ipfs-site
routes, and the remaining exposure/replacement Unknowns. It does not
implement an exposure/replacement/policy change. No source head
moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the cross-repository connection register and
the other source repositories’ mechanisms — `flows/connection-
register.md`, the six source branches, and the relevant
`oag-mesh`/`oag-listend`/`oag-collisions`/`oag-imagination`/
data-roads symbols — to verify the documented cross-repo
connections/non-connections and find the next uncovered mechanism
beyond the open-agent-graph deep dive. The redact-list/actor-assurance
exposure is 0389; the evidence-FTS intended use remains the separate
Unknown.
