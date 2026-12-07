# 0386 — Redaction/suppression authorization and read-visibility matrix

Claim `B-0386`: The redaction/suppression/evidence-read authorization
is a strict split: mutation and audit listing are `Admin`; evidence,
actor, and search reads are `graph:read`. `Permission` is
`GraphRead`/`GraphAssert`/`GraphVerify`/`GraphRetractOwn`/
`GraphCrawl`/`Admin`; `AuthContext::require` accepts the named
permission or `Admin`. API/MCP `authenticate` BLAKE3-hashes the raw
bearer key and finds an active `actor_keys` row; `authenticate_read`
requires `GraphRead`; the human UI uses `?key=` and requires
`GraphRead`. The redaction handlers/tools use `authenticate` and then
the service's `Admin` check; the evidence/actor/search reads use
`authenticate_read`/`graph:read`. The redactions/suppressions are not
joined into the evidence/actor read responses: a read-only key sees
the redacted evidence/actor object with NULL text/identity_uri and
no tombstone/reason; only the Admin `redact list`/`GET
/api/v1/redactions`/`graph_list_redactions` shows the tombstones and
reasons. Suppression is Admin to set/unset/list and is applied only
in the keyword search `NOT IN` filter; evidence/actor reads do not
check it. The CLI redactions use a synthetic local-operator
`AuthContext` with `Admin` (never persisted/looked up), while CLI
reads use local filesystem trust and no bearer auth; API/MCP use
real bearer keys. The CLI evidence/actor redactions require
`--force` in addition to the synthetic Admin; suppression does not;
the API/MCP redactions have no `--force`. The `--force` is a
muscle-memory guard; the Admin permission is the security boundary
(spec/17). The `redact list` combines evidence tombstones,
suppressed nodes, and actor `identity_uri` tombstones; the evidence
and actor read paths show the redacted objects but not the tombstone
or reason. The actor redaction blanks `identity_uri` only, leaves
`public_key`/`name`/`actor_type`, and is applied/reaplied by the
rebuild like evidence redaction (0375). The next policy questions
remain `Unknown`; the finding documents the implemented matrix, not
a proposed policy change.

## The permission/auth primitives

`crates/oag-core/src/actor.rs:71-100`,
`crates/oag-graph/src/service.rs:177-210`,
`crates/oag-api/src/auth.rs:7-30`,
`crates/oag-api/src/human.rs:62-67`,
`crates/oag-mcp/src/server.rs:87-102`:

- `Permission` is `GraphRead`, `GraphAssert`, `GraphVerify`,
  `GraphRetractOwn`, `GraphCrawl`, and `Admin`; the kebab-case
  strings are `graph:read`, `graph:assert`, `graph:verify`,
  `graph:retract-own`, `graph:crawl`, and `admin`. `AuthContext`
  carries an `ActorId` and a `Vec<Permission>`; `require` returns
  `PermissionDenied` unless the exact permission or `Admin` is
  present. `authenticate` BLAKE3-hashes the raw key, looks up an
  active `actor_keys` row, and returns the actor/permissions; raw
  keys are not persisted. The API/MCP share this service auth; the
  human UI authenticates the `?key=` value and requires
  `GraphRead`. The API redaction handlers use `authenticate` (then
  the service Admin check); the evidence/actor/search reads use
  `authenticate_read` (GraphRead). The MCP redaction tools use
  `authenticate` (then the service Admin check); the evidence/
  assertion reads use `authenticate_read` (GraphRead). The human
  pages use `authenticate_query` (GraphRead) and a `?key=` query
  parameter; there are no redaction actions in the human UI.
- The CLI redactions use `cli_admin_auth()`:
  `AuthContext { actor_id: derive(b"oag-cli:local-operator"),
  permissions: vec![Admin] }`, never persisted/looked up. The CLI
  redaction commands (evidence/actor redaction, suppression,
  redaction list) pass it; the CLI read commands
  (`oag assertion get`, `oag actor get`, etc.) open the graph and
  call the service directly with local filesystem trust, not a
  bearer key. The API/MCP use real bearer keys; the raw keys are
  hashed for storage/lookup. The human `?key=` is a graph:read key
  in the URL; the human UI has no redaction actions and the
  redactions list is not one of the `/ui/*` routes.

## The matrix

| Operation / surface | Permission / auth | Redaction visibility | Suppression visibility |
| --- | --- | --- | --- |
| Evidence redact (`oag redact evidence`, `POST /evidence/{id}/redact`, `graph_redact_evidence`) | Admin (CLI: synthetic + `--force`; API/MCP: real admin key; no `--force`) | Operation returns status only; evidence row is NULL title/excerpt; no evidence/tombstone in the response | Not affected |
| Evidence read (`list_evidence`, `/assertions/{id}`, `graph_get_assertion`, `oag assertion get`, human assertion/node pages) | `graph:read` (CLI local) | Evidence row with NULL title/excerpt, no `redacted` flag, no tombstone/reason | Not filtered |
| Evidence redactions list (`redact list`, `GET /redactions`, `graph_list_redactions`) | Admin | Tombstones with `event_id`/`redacted_at`/`reason` | Combined with suppressed nodes and actor redactions |
| Suppress/unsuppress (`oag redact suppress-node`/`unsuppress-node`, `POST /nodes/{id}/suppress|unsuppress`, `graph_suppress_node`/`graph_unsuppress_node`) | Admin (CLI: synthetic, no `--force`; API/MCP: real admin key) | Not affected | Sets/removes `search_suppressions`; keyword search `NOT IN` only |
| Suppression list (`redact list` / `GET /redactions` / `graph_list_redactions`) | Admin | — | Suppressed node ids with `suppressed_at` |
| Search (`GraphService::search`/`search_after`, `/api/v1/search`, MCP `graph_search`, CLI `oag search`, human `/ui/search`) | `graph:read` | Not applied | Suppression filter `NOT IN` applied |
| Actor redact (`oag redact actor-identity-uri`, `POST /actors/{id}/redact-identity-uri`, `graph_redact_actor_identity_uri`) | Admin (CLI: synthetic + `--force`; API/MCP: real admin key; no `--force`) | Operation returns status only; actor `identity_uri` NULL; public_key/name/actor_type intact; no actor/tombstone in the response | Not affected |
| Actor read (`get_actor`, `/actors/{id}`, `oag actor get`, human actor pages if any) | `graph:read` (CLI local) | Actor with NULL `identity_uri`; no tombstone/reason | Not filtered |
| Actor redactions list (`redact list` / `GET /redactions` / `graph_list_redactions`) | Admin | Actor tombstones with `actor_id`/`redacted_at`/`reason` | Combined |
| Redactions list (`redact list` / `GET /redactions` / `graph_list_redactions`) | Admin | Evidence tombstones + actor tombstones + suppressed nodes | Combined JSON |

The evidence/actor read paths are the same shape: they read the
projection row (evidence with NULL title/excerpt, actor with NULL
`identity_uri`) and do not join `redactions`/`actor_identity_uri_
redactions`. The `redact list` is the only place the tombstones and
reasons are exposed, and it is Admin. The keyword search is the only
place `search_suppressions` is enforced; evidence/actor reads do not
filter suppressed nodes. The `redact list` combines the three
categories, but the evidence/actor read responses do not include the
corresponding tombstones.

## The `--force`/Admin distinction and the already-NULL-text edge

`crates/oag-cli/src/commands.rs:563-655`, `crates/oag-graph/src/redaction.rs:49-168`,
`crates/oag-api/src/lib.rs:91-107`, `crates/oag-mcp/src/server.rs:594-677`:

- The CLI evidence/actor redactions require `--force` plus the
  synthetic Admin; the suppression commands do not require
  `--force`; the API/MCP redactions have no `--force` and rely on
  the Admin key. The spec/17 says the `--force` flag is a
  muscle-memory guard, not a security boundary; Admin is. The
  CLI synthetic admin is never persisted/looked up; it only carries
  `Admin` through the service checks. A real authenticated actor
  reaches the same checks via REST/MCP. The CLI reads use local
  filesystem trust, not a key; the API/MCP reads use a real
  `graph:read` key. The human UI uses `?key=` and `graph:read`.
- `redact_evidence` does not read the current title/excerpt; the
  update still reports `rows_affected > 0` and inserts a tombstone
  when the evidence row exists, even if both were already NULL. The
  evidence read path still shows NULL text and no flag; the Admin
  tombstone list shows the tombstone/reason. The `AlreadyRedacted`
  check prevents a second tombstone for the same id, but not a
  tombstone for an already-NULL-text evidence that never had one.
  The actor redaction has the same shape: it updates
  `identity_uri` to NULL and inserts the actor tombstone; if the URI
  was already NULL, the update affects the row and a tombstone is
  inserted, and the actor read shows NULL `identity_uri` with no
  flag. The actor tombstone has no FK to `actors` (actors are
  wiped/replayed), and the rebuild reapplies it (0375/0381).
- The evidence/actor redactions are local-only; the original content
  remains in the immutable event log/other peers/backups; the
  tombstone is a local operator decision, not an event. Suppression
  is likewise local-only; it is not in the event log and is not
  replicated. The evidence/actor reads and the search all operate on
  the local projection; the `redact list` is local. The original
  content is not removed from the event log/other peers/backups; the
  redaction only blanks the local projection row and records the
  tombstone.

## Labels and the remaining Unknown

- `Implemented`: the `Permission` enum, `AuthContext::require`,
  `authenticate`/`authenticate_read`/human query auth, the
  `redact_evidence`/`redact_actor_identity_uri`/`list_*` Admin
  checks, the evidence/actor read paths' graph:read/no-tombstone
  behavior, the suppression Admin set/unset/list and the keyword-only
  `NOT IN`, the CLI synthetic admin/`--force`, the API/MCP real
  bearer keys/no `--force`, the human `?key=` graph:read/no redaction
  actions, the `redact list` combined shape, and the
  already-NULL-text update/tombstone edge. Source-level facts only;
  no target test, server, migration, or client was run.
- `Documented intent`: the spec/17 redaction/suppression scope and
  the `--force`-is-not-security-boundary statement; the docs/api
  endpoint/permission descriptions; and the test claims for
  redaction/permission/read/list (source evidence, not executed).
- `Inferred`: that a read-only caller sees the redacted object but
  not the tombstone/reason (the read paths have no join/flag and the
  list is Admin; no end-to-end authorization matrix was executed);
  that a `graph:read` key is denied the redactions list/mutations
  and a non-read key is denied the evidence/actor reads (the
  `require`/handler checks are clear, but no live 401/403 matrix was
  run); that the CLI synthetic admin is not a real principal (the
  code creates it and never persists/looks it up; no auth-store
  inspection was needed); and that the already-NULL-text actor/evidence
  tombstone edge occurs (the update/insert code is clear, but no
  synthetic already-NULL-text redaction was executed).
- `Unknown`: whether read-only callers should see a redacted flag/status
  without the reason; whether the evidence/actor read paths should
  filter redacted rows; whether the suppression should hide
  evidence/actor reads (it currently does not); whether the API/MCP
  should have a `--force`/warning; whether the CLI synthetic admin
  is the intended local-trust model; whether the human UI should
  expose redaction status; and whether the `redact list` reason
  should ever be visible to a non-Admin key. The finding documents
  the implemented matrix, not a proposed policy change.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0386a | Permission enum/`AuthContext::require`/`authenticate`/`authenticate_read`/human `?key=`/API and MCP auth paths; synthetic CLI admin and local read trust | `oag-core/src/actor.rs:71-100`; `oag-graph/src/service.rs:177-210`; `oag-api/src/auth.rs:7-30`; `oag-api/src/human.rs:62-67`; `oag-mcp/src/server.rs:87-102`; `oag-cli/src/commands.rs:563-655` |
| B-0386b | The matrix: evidence/actor redact Admin (`--force` CLI), evidence/actor read graph:read/no tombstone, redactions list Admin, suppression Admin/list/keyword-only, search graph:read, human/CLI/API/MCP shapes | `oag-graph/src/redaction.rs:49-168`; `oag-api/src/lib.rs:91-107`; `oag-mcp/src/server.rs:594-677`; `oag-cli/src/commands.rs:583-655`; `oag-api/src/handlers.rs:89-128`; `oag-mcp/src/server.rs:333-379`; `oag-cli/src/commands.rs:379-396` |
| B-0386c | The already-NULL-text tombstone edge, actor/evidence local-only tombstone, rebuild reapplication, FTS no-query boundary | `oag-graph/src/redaction.rs:49-168`; `0006_redactions.sql:14-18`; `0014_actor_identity_uri_redactions.sql:19-23`; `oag-storage/src/repo/rebuild.rs:18-43`; 0375/0381/0383 |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422` unless a different
source branch is named. Verification: source inspection and
`git grep` only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0385 documented the evidence redaction tombstone, the
no-join/no-flag evidence read responses, the Admin-vs-read
authorization asymmetry, the already-NULL-text edge, and the
search-only suppression non-filtering. This finding closes the
journal’s authorization-boundary follow-up: it records the
`Permission`/`AuthContext::require`/auth-path primitives, the full
evidence/actor redaction and suppression matrix (Admin mutation/list
vs graph:read read; CLI synthetic/local vs API/MCP real bearer;
`--force` vs Admin), the combined `redact list`, the actor
`identity_uri` parity with evidence, the local-only tombstone
nature, and the remaining policy Unknowns. It does not implement a
flag/filter/policy change. No source head moved; the revision table
is unchanged.

## Next investigation

Named next file/symbol: the actor-specific redaction read/assurance
parity — `GraphService::redact_actor_identity_uri`,
`actors::redact_identity_uri`,
`actor_identity_uri_redactions`, `get_actor`, `list_actor_redactions`,
the API/MCP/CLI actor redaction tools, and the `redact list`
composition — to document whether the actor read path joins the
tombstone (it does not), how the post-redaction
`identity_assurance_score` change is exposed, and whether the
`redact list` composition is complete for actor redactions. The
evidence-specific visibility matrix is 0385; the actor parity and
assurance effect are the remaining follow-up; the
evidence-FTS intended-use remains the separate Unknown.
