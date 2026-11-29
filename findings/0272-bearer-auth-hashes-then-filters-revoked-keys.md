# 0272 — Bearer auth hashes the key, then rejects revoked rows

Claim `B-0272`: at core `fb54e431332a030a566099c76fb2558084765422`,
REST and MCP extract a literal `Bearer ` header value, hash it with BLAKE3,
and ask the graph service for an active `actor_keys` row with that hash. The
returned actor ID and parsed permissions form an `AuthContext`; each operation
then requires a specific permission or admin.

## Order of behavior

1. `oag_api::auth::authenticate` reads `Authorization`, requires `to_str`, and
   strips the exact prefix `Bearer `. A missing or malformed header becomes
   `InvalidApiKey`.
2. `GraphService::authenticate` BLAKE3-hashes the raw string, acquires a
   connection, and calls `find_active_key`.
3. storage selects `WHERE key_hash = ? AND revoked_at IS NULL`. A revoked or
   unknown hash yields `None` and `InvalidApiKey`.
4. The stored JSON permission strings are parsed; unrecognized strings are
   dropped by `filter_map`. The row's actor ID and remaining permissions become
   `AuthContext`.
5. `authenticate_read` additionally requires `GraphRead`. `AuthContext::require`
   accepts an exact permission or `Admin`, otherwise returns `PermissionDenied`.
6. REST maps `InvalidApiKey` to `401`, `PermissionDenied` to `403`, storage
   failures to a generic `500`. MCP performs the same graph authentication after
   its own bearer extraction and records the resolved actor ID on the tool span.

## What is durable, rejected, and left behind

Durable from this request path: only the tracing span's `actor_id`; no key
usage timestamp or auth event is written. The raw key is never stored; only its
hash was stored at creation time.

Rejected: malformed headers, unknown hashes, revoked keys, and missing
permissions. Unknown permission strings in an active row are silently omitted
rather than causing an error. An admin permission satisfies every checked
permission in this context. No bearer key was presented or evaluated.

Authentication happens before most handlers parse IDs or bodies, so those
failures also precede verification and other service counters. MCP shares the
same `GraphService::authenticate` even though its header extraction lives in
the MCP crate.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0272a | Implemented REST bearer extraction and read requirement | `crates/oag-api/src/auth.rs:7-30` |
| B-0272b | Implemented graph hash lookup | `crates/oag-graph/src/service.rs:195-210` |
| B-0272c | Implemented active-key SQL and permission parsing | `crates/oag-storage/src/repo/actors.rs:157-184` |
| B-0272d | Implemented permission/admin check | `crates/oag-graph/src/service.rs:177-193` |
| B-0272e | Implemented REST error statuses | `crates/oag-api/src/error.rs:15-43` |
| B-0272f | Implemented MCP bearer extraction and shared auth | `crates/oag-mcp/src/server.rs:45-52`, `87-102` |
| B-0272g | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/auth.rs crates/oag-graph/src/service.rs` (no auth hunk) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and scoped diffs. No
authenticated request was made.

## Change since the previously explained commit

The authentication path is unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`; the service diff adds metrics
counters and unrelated evidence behavior. Findings 0240 and 0241 still hold;
this finding records the exact request-time order and REST/MCP sharing.

## Next investigation

Trace `oag_api::human::authenticate_query` at the current head: how human UI
routes accept a key, which permission they check, and what an unauthenticated
UI request returns.
