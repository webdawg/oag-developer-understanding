# 0243 — `oag doctor` validates config but is not read-only

Claim `B-0243`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag doctor` reports config, directory, identity, and database health, but the
check itself creates the data directory, generates `identity.key` if absent, and
runs core migrations by opening the SQLite pool. Its actor-presence sub-check is
the one failure it swallows.

## Order of behavior

1. With `--config`, doctor calls `config::resolve` with the same path and data
   directory `oag serve` would use; without it, it reports defaults.
2. It calls `create_dir_all(data_dir)`, so a missing directory is created.
3. It calls `PeerIdentity::load_or_generate(data_dir/identity.key)`, so a missing
   identity is generated and printed as the peer ID.
4. It calls `open_pool(data_dir/oag.sqlite)`, which applies embedded migrations,
   then builds a `GraphService` and reports whether any actor exists.
5. Any config, writable-directory, identity, or database-open failure sets
   `ok = false`; the final command prints `healthy` and succeeds only if all
   those checks passed, otherwise it bails.

## What is durable, rejected, and left behind

Durable side effects can include a new data directory, a new private identity
file, and a migrated database. Doctor does not create the bootstrap admin key;
it only reports `none yet (fresh peer)` when no actors exist.

The actor-presence query uses `unwrap_or(false)`, so a failure there is rendered
as a fresh peer and does not make doctor unhealthy. No doctor command was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0243a | Implemented doctor sequence | `crates/oag-cli/src/commands.rs:777-845` |
| B-0243b | Implemented mutating helpers | `crates/oag-crypto/src/identity.rs:21-29`; `crates/oag-storage/src/pool.rs:13-28` |
| B-0243c | Implemented actor-presence fallback | `crates/oag-cli/src/commands.rs:824-831` |
| B-0243d | Unchanged since explained commit | `git diff 87f9e8c1..fb54e431 -- crates/oag-cli/src/commands.rs` |

Verification: source inspection via `git show origin/main:<path>` and a scoped
diff. No doctor command, migration, or key generation was executed.

## Change since the previously explained commit

Doctor behavior is unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. Finding 0239 records the bootstrap
key that doctor deliberately does not mint.

## Next investigation

Trace `oag_cli::config::resolve` at the newer commit to document which TOML
sections are merged, which defaults are applied, and what errors doctor and
serve share.
