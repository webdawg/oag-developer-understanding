# 0245 — Config resolution can start an embedded IPFS node

Claim `B-0245`: at core `fb54e431332a030a566099c76fb2558084765422`,
`IpfsSection::to_pinning_provider` is called during config resolution. The
`embedded` provider branch starts a real libp2p node and creates a blockstore
under `<data_dir>/ipfs`; `kubo` without `api_base_url` and any unknown provider
name degrade to `DisabledProvider`.

## Order of behavior

1. `kubo` with an `api_base_url` constructs a `KuboHttpProvider` using the
   optional API key. `kubo` without a base URL returns `DisabledProvider`.
2. `embedded` parses `embedded_listen_addrs`, defaulting to
   `/ip4/0.0.0.0/tcp/0/ws` — all interfaces, OS-chosen port. Malformed entries
   abort resolution.
3. It calls `EmbeddedIpfsProvider::new(data_dir/ipfs, listen_addrs).await`; a
   startup failure aborts resolution with an error.
4. Any other provider string, including the default `disabled`, returns
   `DisabledProvider`.
5. `config::resolve` calls this helper for `serve` and `doctor`; `resolve_crawler_config`
   calls it for one-shot crawl commands. A config check can therefore have a
   real network-listening side effect.

## What is durable, rejected, and left behind

Durable: the embedded provider's blockstore at `<data_dir>/ipfs/`, separate from
OAG's SQLite database. Rejected: invalid listen addresses and embedded startup
failure stop config resolution; incomplete Kubo config is not an error but a
disabled provider.

The default embedded address binds `0.0.0.0`, so enabling that provider exposes
a libp2p WebSocket listener on every interface unless the operator changes it.
No provider was started here.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0245a | Implemented provider selection | `crates/oag-cli/src/config.rs:339-379` |
| B-0245b | Implemented default listen address | `crates/oag-cli/src/config.rs:335-337` |
| B-0245c | Implemented resolver call sites | `crates/oag-cli/src/config.rs:779`, `847` |
| B-0245d | Implemented doctor use of resolve | `crates/oag-cli/src/commands.rs:780-793` |
| B-0245e | Unchanged since explained commit | `git diff 87f9e8c1..fb54e431 -- crates/oag-cli/src/config.rs` (no output) |

Verification: source inspection via `git show origin/main:<path>` and a scoped
diff. No IPFS node or CLI command was started.

## Change since the previously explained commit

Provider selection is unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. Finding 0244 records the resolver;
finding 0243 records doctor's side effects; this finding identifies the embedded
node as one of them.

## Next investigation

Trace `oag_ipfs::EmbeddedIpfsProvider::new` to document its bind behavior,
blockstore path treatment, and shutdown ownership.
