# 0239 — First-run bootstrap prints the only copy of the admin key

Claim `B-0239`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag serve` creates a bootstrap admin only when the graph has no actors at all.
It declares a `Service` actor named `admin`, mints a random `oagk_...` key,
prints that raw key once to stdout, and stores only its BLAKE3 hash through a
signed `ACTOR_KEY_ADD` event.

## Order of behavior

1. At startup, `has_any_actor()` counts actors. If zero, `bootstrap_admin`
   declares `ActorType::Service` with name `admin`.
2. `GraphService::create_key` generates 32 random bytes, formats them as
   `oagk_<hex>`, and hashes the full string with BLAKE3.
3. It commits `ActorKeyAdd` with actor ID, key hash, and `["admin"]`; projection
   stores the hash and permissions in `actor_keys`.
4. The CLI prints the raw key once with instructions to use it as
   `Authorization: Bearer <key>`. Future API auth hashes presented keys and
   compares against stored hashes.
5. If any actor already exists, bootstrap does not run. An empty actor table is
   the only trigger; an existing non-admin actor does not get an automatic
   admin key.

## What is durable, rejected, and left behind

Durable: the key hash, actor/key association, permission array, and signed
event. The raw key is not stored and cannot be recovered from the database;
losing the printed line requires minting another key through available local
commands. A failed declaration or key event prevents the raw key from being
printed because `?` returns before the print block.

This is a local bootstrap path, not an API registration route. No key material
is included in this finding or repository. No server or actor was created here.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0239a | Implemented bootstrap trigger and one-time print | `crates/oag-cli/src/serve.rs:38-41`, `279-296` |
| B-0239b | Implemented raw key generation and event | `crates/oag-graph/src/service.rs:286-309` |
| B-0239c | Implemented hash-only storage | `crates/oag-storage/src/repo/actors.rs:133-155` |
| B-0239d | Implemented auth-time hash check | `crates/oag-storage/src/repo/actors.rs:162-184` |
| B-0239e | Unchanged since explained commit | `git diff 87f9e8c1..fb54e431 -- crates/oag-cli/src/serve.rs crates/oag-graph/src/service.rs` |

Verification: source inspection via `git show origin/main:<path>` and a scoped
diff. No key was generated and no server was run.

## Change since the previously explained commit

Bootstrap key behavior is unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`; the serve diff only adds
replication-byte counter wiring (finding 0237). Finding 0222 records permission
strings; this finding records how the first admin key exists.

## Next investigation

Trace `oag_graph::service::GraphService::authenticate` to document key hashing,
active-key filtering, and permission checks used by REST/MCP.
