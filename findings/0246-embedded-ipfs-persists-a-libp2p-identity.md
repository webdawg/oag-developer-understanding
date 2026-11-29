# 0246 — Embedded IPFS persists its own libp2p identity

Claim `B-0246`: at core `fb54e431332a030a566099c76fb2558084765422`,
`EmbeddedIpfsProvider::new` does more than bind a listener. Before starting the
node it loads or creates a 32-byte libp2p secret in `<repo_path>/libp2p.key`,
uses that key for the node's libp2p identity, and passes `repo_path` to the
`rust-ipfs` builder as this node's repository/blockstore directory. The same
struct exposes an explicit `shutdown(self)` that calls `exit_daemon`; ordinary
CLI use never calls it because the provider is stored behind
`Arc<dyn PinningProvider>`.

## Order of behavior

1. `new` calls `load_or_create_keypair(&repo_path)` synchronously. That helper
   reads `repo_path.join("libp2p.key")`: a 32-byte file is accepted, a file of
   any other length is refused, and a missing file is filled from `OsRng`.
   On creation it writes the raw bytes and then, on Unix, sets mode `0600`.
   Other read errors, write errors, and permission-setting errors become
   `IpfsError::Embedded`.
2. It builds the node with `DefaultIpfsBuilder::with_keypair(keypair)`, not
   `DefaultIpfsBuilder::new()`. A key rejected by the builder maps to
   `IpfsError::Embedded`.
3. It sets the repository path to the same `repo_path`, enables the default
   components, TCP, WebSocket, and mDNS, then adds the caller's listen
   multiaddrs unchanged and awaits `start()`. Builder/start failure maps to
   `IpfsError::Embedded`; success wraps the `Ipfs` handle in the provider.
4. The provider itself supplies no listen default: an empty vector means no
   supplied listener. The all-interface, ephemeral-port WebSocket default is
   added earlier by `IpfsSection::to_pinning_provider` (finding 0245). With
   `/ip4/0.0.0.0/tcp/0/ws`, the OS chooses the port during bind; the actual
   address is read later from `listening_addresses`, which retries up to 20
   times at 50 ms while the list is empty, then appends `/p2p/<peer-id>` when
   absent.
5. `shutdown(self)` consumes the provider and calls `exit_daemon()`. The
   comments state that dropping the handle alone is insufficient because the
   repository lock remains held; explicit shutdown releases it.

## What is durable, rejected, and left behind

Durable: `libp2p.key` and the `rust-ipfs` repository under `repo_path`. The
source comments explicitly separate this libp2p key from OAG's `PeerIdentity`;
sharing it would turn the node's dial address into an OAG identity assertion.
The key therefore keeps the embedded node's dial identity stable across restarts
without changing the peer's graph-signing identity.

Rejected: a wrong-length key is not regenerated; it aborts startup and remains
on disk for the operator to fix. A builder/start error also aborts config
resolution with a wrapped "failed to start embedded IPFS node" error. This code
does not show cleanup of a partially constructed node on that error path, and
no handle survives for a later shutdown call.

Directory handling is a failure boundary. `new` does not create `repo_path`
before writing `libp2p.key`. The config path passes `<data_dir>/ipfs` and does
not create that subdirectory before calling `new`; `oag serve` resolves config
before `serve::run` creates even the top-level `data_dir`. If the subdirectory
does not exist, the key write fails before the builder sees the blockstore
path. This is an inference from the shown call order and `std::fs::write`, not
an executed failure. A clone of the provider held as `Arc<dyn PinningProvider>`
cannot select `shutdown` because the trait has no shutdown method; `serve`
places clones in both the crawler and `AppState`, and no CLI call site invokes
the concrete method. Process exit, not graceful provider shutdown, is the
lifecycle shown for normal commands.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0246a | Implemented construction and repository path | `crates/oag-ipfs/src/embedded.rs:87-114` |
| B-0246b | Implemented key load/create and failure paths | `crates/oag-ipfs/src/embedded.rs:12-63` |
| B-0246c | Implemented bind sequence | `crates/oag-ipfs/src/embedded.rs:97-113` |
| B-0246d | Implemented and documented explicit shutdown | `crates/oag-ipfs/src/embedded.rs:121-129` |
| B-0246e | Implemented bound-address read | `crates/oag-ipfs/src/embedded.rs:131-166` |
| B-0246f | Implemented config path and call order; inferred missing-directory failure | `crates/oag-cli/src/config.rs:350-375`, `755-779`; `crates/oag-cli/src/main.rs:618-620`; `crates/oag-cli/src/serve.rs:13-14` |
| B-0246g | Implemented trait/state ownership; inferred CLI lifecycle | `crates/oag-ipfs/src/provider.rs:9-40`; `crates/oag-cli/src/serve.rs:93-109`; `git grep -n 'shutdown()' origin/main -- crates` |
| B-0246h | Documented intent to separate the libp2p key from OAG identity | `crates/oag-ipfs/src/embedded.rs:15-27` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show origin/main:<path>` and `git grep`.
No embedded node, CLI command, server, or test was executed.

## Change since the previously explained commit

At `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`, `new` called
`DefaultIpfsBuilder::new()`, had no explicit key file, no `shutdown`, and no
fetch timeout (`crates/oag-ipfs/src/embedded.rs:29-47` at that commit). By
`fb54e431332a030a566099c76fb2558084765422`, it persists a 32-byte libp2p key,
uses `with_keypair`, consumes the provider in `shutdown`, and routes `fetch`
through a 60-second timeout (`crates/oag-ipfs/src/embedded.rs:12-63`, `97-129`,
`169-220`). The listener configuration described by finding 0072 is unchanged;
the libp2p identity behavior described there was not stated and has materially
changed. The relevant scoped diff is
`git diff 87f9e8c1c2bc...fb54e431 -- crates/oag-ipfs/src/embedded.rs`.

## Next investigation

Trace `oag_api::ipfs_site::bootstrap_page` at the current head and re-check
finding 0073: what the public page puts in the browser globals, how the dial
multiaddr is selected, and whether recent IPFS changes altered that boundary.
