# 0241 — Key revocation is a signed event and an audit flag

Claim `B-0241`: at core `fb54e431332a030a566099c76fb2558084765422`, revoking
an API key commits an `ACTOR_KEY_REVOKE` event. Projection sets `revoked_at` on
the matching active key row. The key remains in `list_keys` for audit; only
authentication stops accepting it.

## Order of behavior

1. `GraphService::revoke_key` requires a hex-encoded 32-byte key hash, returning
   `InvalidInput` otherwise.
2. It calls `find_active_key`; if no active row matches, it returns `NotFound`
   rather than silently succeeding on a typo or already-revoked key.
3. It commits `ActorKeyRevoke` with the active row's actor ID, the hash, and the
   current time. No raw key is involved.
4. `project_actor_key_revoke` decodes the hash and calls `actors::revoke_key`,
   which executes `UPDATE actor_keys SET revoked_at = ? WHERE key_hash = ? AND
   revoked_at IS NULL`. A no-op is not an error during replay.
5. `list_keys` returns every issued key ordered by `created_at`, with
   `revoked_at` set or null and permissions in `Permission::as_str()` form.
   Raw keys are never returned.

## What is durable, rejected, and left behind

Durable: the signed revocation event, the timestamp on the key row, and the
audit listing. Rejected: malformed hash input and an unknown/inactive hash at
the service layer. A repeated revocation is tolerated in projection but is not
accepted as a fresh service operation.

Authentication uses `find_active_key`, so the revoked row no longer produces an
`AuthContext` (finding 0240). Revocation does not delete old events, assertions,
or data signed while the key was active. No key was revoked in this pass.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0241a | Implemented service revocation | `crates/oag-graph/src/service.rs:326-354` |
| B-0241b | Implemented projection and storage update | `crates/oag-events/src/projector.rs:405-421`; `crates/oag-storage/src/repo/actors.rs:228-239` |
| B-0241c | Implemented audit listing | `crates/oag-storage/src/repo/actors.rs:186-221` |
| B-0241d | Implemented auth filter | `crates/oag-storage/src/repo/actors.rs:162-184` |
| B-0241e | Unchanged since explained commit | `git diff 87f9e8c1..fb54e431 -- crates/oag-graph/src/service.rs crates/oag-events/src/projector.rs crates/oag-storage/src/repo/actors.rs` |

Verification: source inspection via `git show origin/main:<path>` and a scoped
diff. No key was revoked.

## Change since the previously explained commit

Key revocation is unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. Finding 0239 records key creation;
finding 0240 records authentication; this finding records the transition between
them.

## Next investigation

Re-fetch on the next invocation, then choose the largest remaining gap from
the journal and revision table.
