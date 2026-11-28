# 0240 — API-key auth hashes the key and admin bypasses permission checks

Claim `B-0240`: at core `fb54e431332a030a566099c76fb2558084765422`,
`GraphService::authenticate` BLAKE3-hashes the presented raw key, looks up an
active `actor_keys` row, and returns an `AuthContext` with that actor and parsed
permissions. An unknown or revoked key is `InvalidApiKey`; `admin` satisfies
every `require` check.

## Order of behavior

1. REST extracts the `Authorization: Bearer <key>` value; MCP does the same
   from request parts. Both pass the raw string to this service method.
2. `authenticate` hashes the full raw string with BLAKE3 and calls
   `find_active_key`, whose SQL requires `revoked_at IS NULL`.
3. The stored permission JSON array is parsed with `Permission::parse`; unknown
   strings are dropped by `filter_map`, leaving only recognized permissions.
4. A matching row becomes `AuthContext { actor_id, permissions }`. No row
   becomes `InvalidApiKey`.
5. `AuthContext::require(p)` succeeds if `p` is present or the context contains
   `Permission::Admin`; otherwise it returns `PermissionDenied(p.as_str())`.

## What is durable, rejected, and left behind

Durable: no auth state is written. Rejected: malformed/missing bearer headers at
transports, invalid keys, revoked keys, and insufficient permission. A key whose
stored permissions are all unknown authenticates successfully with an empty
permission set.

`admin` is a permission like any other in the stored array, not a separate
actor field. Revocation is projected from `ACTOR_KEY_REVOKE` events into
`revoked_at`, so a revoked key stops matching this query without deleting audit
history. No authentication request was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0240a | Implemented service auth | `crates/oag-graph/src/service.rs:177-210` |
| B-0240b | Implemented active-key lookup | `crates/oag-storage/src/repo/actors.rs:162-184` |
| B-0240c | Implemented REST/MCP extraction | `crates/oag-api/src/auth.rs:7-23`; `crates/oag-mcp/src/server.rs:45-52` |
| B-0240d | Implemented revocation projection | `crates/oag-events/src/projector.rs:405-421`; `crates/oag-graph/src/service.rs:326-354` |
| B-0240e | Unchanged since explained commit | `git diff 87f9e8c1..fb54e431 -- crates/oag-graph/src/service.rs crates/oag-storage/src/repo/actors.rs crates/oag-api/src/auth.rs` |

Verification: source inspection via `git show origin/main:<path>` and a scoped
diff. No key was presented or verified.

## Change since the previously explained commit

Authentication behavior is unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`; the service diff adds counters and
proof helpers, not this path. Finding 0239 records how the first admin key was
minted; this finding records how any key is accepted.

## Next investigation

Re-fetch on the next invocation, then choose the largest remaining gap from
the journal and revision table.
