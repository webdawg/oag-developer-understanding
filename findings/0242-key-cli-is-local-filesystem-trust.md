# 0242 — Key CLI commands are local filesystem-trust operations

Claim `B-0242`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag key create`, `oag key list`, and `oag key revoke` open the data directory
directly rather than calling REST or MCP. They are operator commands protected
by filesystem access, not API-key-authenticated endpoints.

## Order of behavior

1. `key_create` parses `--actor-type` and every repeatable `--permission`;
   unknown strings fail locally. `--public-key` and `--key-proof` must be
   supplied together (clap enforces both-or-neither); the CLI checks 32-byte key
   and 64-byte signature lengths and builds a `PublicKeyProof`.
2. It calls `declare_actor`, then `create_key`. Without a public-key proof, the
   declared actor is keyless and event-scoped, so each create invocation yields
   a distinct actor ID (finding 0230). With a proof, repeated declarations of
   the same key converge on one actor.
3. `create_key` returns the raw `oagk_...` key; the CLI prints it once with
   actor ID and a warning that only its hash is stored.
4. `key_list` prints `ApiKeyInfo` as pretty JSON: key hash, actor ID,
   `Permission::as_str()` permissions, creation time, and optional revocation
   time. No raw key is available.
5. `key_revoke` takes the hash shown by `key_list`, calls `GraphService::revoke_key`,
   and prints a confirmation. Service validation rejects malformed or inactive
   hashes.

## What is durable, rejected, and left behind

Durable: `ActorDeclare`, `ACTOR_KEY_ADD`, and `ACTOR_KEY_REVOKE` events plus
projected actor/key rows. Rejected: unknown actor types or permissions, bad
proof byte lengths, and invalid/inactive revoke hashes. A raw key lost after the
one-time print cannot be retrieved from the CLI.

These commands use local file access in place of authentication; anyone able to
open the data directory can create or revoke keys. No server or CLI key command
was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0242a | Implemented command definitions | `crates/oag-cli/src/main.rs:481-521` |
| B-0242b | Implemented create/list/revoke | `crates/oag-cli/src/commands.rs:721-775` |
| B-0242c | Implemented service creation/revocation | `crates/oag-graph/src/service.rs:286-309`, `326-354` |
| B-0242d | Implemented audit listing | `crates/oag-storage/src/repo/actors.rs:186-221` |
| B-0242e | Unchanged since explained commit | `git diff 87f9e8c1..fb54e431 -- crates/oag-cli/src/commands.rs crates/oag-cli/src/main.rs` |

Verification: source inspection via `git show origin/main:<path>` and a scoped
diff. No key command was executed.

## Change since the previously explained commit

Key CLI behavior is unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. Findings 0239–0241 describe
bootstrap, authentication, and revocation; this finding records the operator
commands that expose them.

## Next investigation

Re-fetch on the next invocation, then choose the largest remaining gap from
the journal and revision table.
