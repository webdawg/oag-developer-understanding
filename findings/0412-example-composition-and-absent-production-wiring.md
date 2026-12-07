# 0412 — The example composition and the absent production wiring in the imagination repo

**Claim.** In the imagination repository, the only application-level node
composition is `crates/oag-imagination/examples/node.rs`, and it is an
example, not a binary or service. It takes
`<oag.sqlite> <node-peer-id-hex> <listen-addr>`, decodes the peer ID,
loads the adapter from the real `oag` database with
`NodeAdapter::load`, extracts the engine's `node_id` and neighbor count,
wraps the engine in `Arc<Mutex<_>>`, builds a five-resolver
`CompositeResolver` in the order Local, Store, Url, Cid, Peer, logs to
stderr, and calls `socket::serve`, which runs the TCP server forever. The
resolver list is hardcoded: `LocalResolver::new()` (empty), `StoreResolver::new()`
(in-memory), `UrlResolver::new()` (default), `CidResolver::new(
HttpGatewayFetcher::new("https://ipfs.io"))` (hardcoded public gateway), and
`PeerResolver::new(HttpPeerFetcher::new(
oag_crypto::PeerIdentity::generate()))` (a freshly generated identity per
run). There is no `src/main.rs`, no `[[bin]]`, no application configuration
file (only `.cargo/config.toml` build settings), no Reticulum seed/uplink,
no `gather_file` path, no engine persistence, no custom source or shard, no
graceful shutdown, and no metrics. The Reticulum crate has no
example or binary; its only composition is the loopback test. The
`oag-imagination/src/integration.rs` is a test-only TCP composition, not
production. The example's comments claim the composite is "assembled from
the resolvers the node happens to have" and that the peer fetch goes
through `oag`'s transfer protocol; the code shows a hardcoded resolver
list, an in-memory store, a public IPFS gateway, and a fresh peer identity,
not the node's configured peers or the oag store.

## Why it matters

A developer who wants to run the imagination layer needs to know the only
supported way to start it in this repository, what it does and does not
wire, which resolvers are used and in what order, what the peer fetcher's
identity is, and why this is not a production service. The example is the
closest thing to a node, but it is not a binary and it hardcodes two
deployment choices (the public IPFS gateway and the peer fetcher's freshly
generated identity). The resolver composition is the main behavior: the
order determines which resolver can answer first, and the example's order
means an empty local map and an in-memory store usually fall through to
URL/CID/Peer. The absence of a binary/config/Reticulum/gather path is the
production boundary: a developer must add those, not assume the example is
deployed.

## The example's order

`examples/node.rs` (`:1-55`) is a `#[tokio::main]` example. Its doc comment
(`lines 3-12`) gives the exact invocation:

```text
cargo run --example node -- <oag.sqlite> <node-peer-id-hex> <listen-addr>
```

It says the adapter reads the node's tensor pad and peer list from the `oag`
database, the engine serves imagination requests over TCP, and the resolver
is a composite of a local map, a store, a URL fetch, a CID fetch through an
IPFS gateway, and a peer fetch through `oag`'s transfer protocol. It says
"Nothing is configured here -- the adapter reads the layer below, and the
composite is assembled from the resolvers the node happens to have."

The code (`:23-55`):

1. Skips the program name and reads three positional args; a missing first
   arg panics with the usage message, missing second/third panic with their
   own messages, and extra args are ignored. It decodes the peer-ID hex into
   a `[u8; 32]` with `hex::decode_to_slice`; a bad length or hex returns
   the error.
2. Calls `NodeAdapter::load(Path::new(&database), &id).await?`; this is the
   0409 adapter (one-shot storage read, no writes). It clones the engine's
   `node_id` and `neighbors.len()` for logging, then moves the engine into
   `Arc::new(Mutex::new(adapter.engine))`.
3. Builds a `CompositeResolver::new()` and adds, in order:
   - `LocalResolver::new()` — empty in-memory map (0402);
   - `StoreResolver::new()` — in-memory `Arc<Mutex<HashMap>>` (0402), not
     the oag storage;
   - `UrlResolver::new()` — default constructor (0402);
   - `CidResolver::new(HttpGatewayFetcher::new("https://ipfs.io"))` —
     hardcoded public gateway, no verify/pin/timeout (0402);
   - `PeerResolver::new(HttpPeerFetcher::new(
     oag_crypto::PeerIdentity::generate()))` — a fresh peer identity per
     process (0402/0403).
4. Logs `oag-imagination: node <node_id> listening on <listen> (<neighbor
   count> neighbor(s))` to stderr.
5. Calls `socket::serve(engine, &listen, resolver).await?`; per 0401 this
   serves TCP forever (one message per connection) and does not return on a
   normal client disconnect; the example has no shutdown path.

The resolver order is the `CompositeResolver` order: first `Some` wins, and
there is no per-resolver timeout or parallel execution (0402). Because
`LocalResolver` starts empty and `StoreResolver` is a separate in-memory
map, most targets fall through to URL/CID/Peer. The example does not read
the oag storage into the resolver's store; the `StoreResolver` is its own
in-memory map, so the comment "a store (reads and writes)" describes the
resolver type, not the oag store. The `PeerResolver` is the only component
that uses the transfer protocol, and it uses `HttpPeerFetcher::fetch` (the
non-receipt path), so the example's peer answers do not go through
`fetch_with_receipt`/receipt verification (0402/0403).

The peer fetcher identity deserves its own note: `oag_crypto::PeerIdentity::generate()`
creates a new identity on every run. It is not the adapter's `node_peer_id`
and is not loaded from the oag database. The `HttpPeerFetcher` signs the
transfer request with this identity; the imagination `PeerResolver` calls
`fetch` and drops the receipt, so this example's peer path does not perform
receipt verification (0402/0403). The local node's transfer identity is
ephemeral. Whether that is acceptable depends on whether the transfer
protocol or peer policy requires a stable requester identity; the example
does not document it. The finding records the code behavior and
leaves the policy as Unknown/Inferred, not a recommendation.

## What is durable, rejected, and left behind

The example persists nothing. The engine's pad/peers are the adapter's
one-shot snapshot (0409); the dream log is in memory with the crate
defaults (0404); the resolver's local/store maps are empty/in-memory; the
engine's shard is `None`; the source is `SoftwareRandom` from the adapter;
there is no custom source, no shard, no application configuration, and no
reload. The example
does not call `gather_file` or `gather_file_with` (there is no manifest or
node argument), does not use the Reticulum crate or a seed/uplink, does not
set the dream-log bounds (the defaults apply), and does not set a resolver
timeout or a global deadline. It does not handle signals; the process runs
until it is killed. The TCP server's behavior (one message per connection,
no forwarding in the adapter, etc.) is 0401; the example only composes it.

A missing first arg panics with the usage message; missing second/third
args panic with their own messages; extra args are ignored. A bad hex peer
ID returns the hex error; a bad database/load returns `NodeError` converted
to `Box<dyn Error>` by `?`; a resolver failure is handled by the resolver
chain (0402), not by the example; the server runs until killed. There is no
startup validation that the database is an oag DB, that the peer ID is a
real peer, that the listen address is free, or that the resolvers can
reach anything. The example's "nothing is configured" is accurate for
configuration but not for the hardcoded gateway and fresh identity; those
are deployment choices baked into the example.

The Reticulum crate (`crates/oag-imagination-reticulum`) has no example or
binary. Its only composition is `tests/loopback.rs`, which constructs an
engine with a local resolver, calls `serve` and `ReticulumTransport::connect`,
and runs one request; the `serve`/`ReticulumTransport` APIs are library
wiring, not a runnable service. The `oag-imagination/src/integration.rs` is
test-only (`#[cfg(test)] mod tests` at line 8) and uses TCP `serve_on`/`send`
with a real oag database and a three-node chain; it is not the example and
not production. There is no file in this repository that wires the Reticulum
adapter into a runnable node, and no file that wires `gather_file` into a
service; those are library APIs plus tests.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0412a | The example's doc comment, args, `NodeAdapter::load`, engine wrapping, five-resolver `CompositeResolver`, hardcoded IPFS gateway, fresh `PeerIdentity::generate()` for the peer fetcher, stderr log, and `socket::serve` forever | `crates/oag-imagination/examples/node.rs:1-55` |
| B-0412b | The crate has no binary target; the package is a library; the examples are the only runnable compositions | `crates/oag-imagination/Cargo.toml:1-17`; root `Cargo.toml:1-36`; tree (`examples/node.rs`, `examples/convergence.rs`, no `src/main.rs`) |
| B-0412c | The Reticulum crate has no example/binary; the loopback test is its only composition; the imagination `integration.rs` is test-only TCP | `crates/oag-imagination-reticulum/tests/loopback.rs:1-123`; `crates/oag-imagination/src/integration.rs:1-139`; `crates/oag-imagination/src/lib.rs:19` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep` against the commit. No example, engine, database, resolver,
server, or client was run. The imagination head is unchanged from 0411.

## Labels

- **Implemented:** the example's three positional args and hex decode;
  `NodeAdapter::load`; the engine `Arc<Mutex<_>>` wrapper; the five-resolver
  `CompositeResolver` in the order Local, Store, Url, Cid, Peer; the
  hardcoded `https://ipfs.io` gateway; the fresh
  `oag_crypto::PeerIdentity::generate()` for the peer fetcher; the stderr
  log; the `socket::serve` call; the absence of `src/main.rs`/`[[bin]]`/config/
  Reticulum/gather/persistence/source/shard/shutdown/metrics in the
  imagination crate/repo.
- **Documented intent / recorded experiment result:** the example's doc
  comment claims (real oag storage, TCP serving, the composite of five
  resolvers, the peer fetch through oag's transfer protocol, "nothing is
  configured", the composite assembled from the resolvers the node has);
  the `integration.rs` and loopback test descriptions; the source tests'
  expectations.
- **Inferred:** that the example is not a production service because it is
  an `examples/` target with hardcoded deployment choices and no
  configuration/shutdown/persistence; that the fresh peer identity is
  ephemeral per run and not the adapter's node ID; that the in-memory
  `StoreResolver` is not the oag store; that the hardcoded public gateway is
  not a deployment configuration; and that the example's peer path does not
  verify receipts because `PeerResolver` uses `fetch` (0402/0403).
- **Unknown:** whether a production binary or service is planned outside this
  repository; whether the fresh peer identity is intentional or a gap;
  whether the hardcoded IPFS gateway is acceptable; whether the in-memory
  store is intended for the example; what configuration a deployment would
  need; and whether the Reticulum/gather paths are expected to be wrapped in
  a binary by another crate. The finding does not propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0411. 0412 documents the example composition and the absent
production wiring named by 0411's next investigation and does not supersede
0401-0411. The Reticulum crate has no example/binary; its loopback test is
the only composition, and the imagination `integration.rs` is a test-only
TCP composition.

## Next investigation

Named next file/symbol: the TCP three-node chain semantics in
`crates/oag-imagination/src/integration.rs` (`:70-139`): the node-a/b/c
construction, the `FnResolver` that returns `None` on A/B and an answer on C,
the expected three contributions and order, and whether the test exercises
the engine's `RouteTo`/forward path or only the TCP `serve_on` dispatch and
in-memory routing. The example composition is closed; the next mechanism is
the TCP 3-node chain or a production wiring outside this repository.
