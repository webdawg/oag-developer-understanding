# 0390 — Cross-repository dependency boundaries and the test-only CONNECT tunnel

Claim `B-0390`: at the current heads of all six source repositories, the OAG
repositories' cross-repository edges are build/source links and one-shot
storage reads, not event-log runtime integration. `oag-mesh` and
`oag-imagination` git-depend on base `oag-core`, `oag-crypto`, and
`oag-storage` at locked revisions `59ccf3de95d211f9acaf1766d2083335bac32ccf`
and `4bdef2d00b706b9d210b9f2b1678978f94a2b4f1`, and their adapters read base
peers and tensor pads through `oag_storage::open_pool`; the inspected adapters
do not write base graph rows, although `open_pool` can run base migrations.
`oag-listend` and `oag-collisions` are standalone: they have no OAG dependency
and no OAG import in their source trees. `data-roads` is a proposal with no
implementation. No inspected repository reads another repository's event log
at runtime. The stack prose in `oag-listend/SPEC.md` is Documented intent, not
a data path.

Separately, oag-listend's documented "HTTP CONNECT tunnel" is not a daemon
carrier. The only CONNECT code is a minimal proxy inside
`crates/oag-listend/tests/tunnel.rs`; the runtime carriers are native TCP,
HTTP, UDP, Unix, and (opt-in) Reticulum, with IPFS as an outbound mirror and a
read path. The spec later itself calls the tunnel a client-side wrapper
(`SPEC.md:503-505`), but the top-level list (`SPEC.md:5-8`) presents it as part
of the service surface.

## What is actually connected

### oag-mesh to the base project

`oag-mesh/Cargo.toml:12-22` makes `oag-core`, `oag-crypto`, and
`oag-storage` git dependencies from `open-agent-graph` on branch `main`. The
comment on `oag-storage` says it is read-only access to the layer below:
the node's `identity.key` and the `peers`/`peer_addresses` tables, and
"Nothing here writes to the base project's storage."

`oag-mesh/src/node.rs:1-13` makes the same distinction in prose: the adapter
reads `identity.key` and the peer tables, the base writers (`oag-sync`) remain
the only writers of those, and the mesh's own stores live under
`<data-dir>/mesh/`. `MeshNodeAdapter::load` (`node.rs:47-86`) opens the base
database with `oag_storage::open_pool`, calls
`peers::list_peers` and `peers::list_addresses`, and returns dialable HTTP
URLs. `MeshNodeAdapter::save` (`node.rs:93-101`) writes only the mesh
directory. The module comment (`node.rs:12-13`) records that `open_pool` runs
the base project's embedded migrations, which are idempotent, but that the
mesh crate adds none of its own.

The mesh manifest is pinned to core revision
`59ccf3de95d211f9acaf1766d2083335bac32ccf` (`Cargo.lock:1190-1192`,
`1242-1244`), while the inspected core head is
`fb54e431332a030a566099c76fb2558084765422`. The build therefore uses the
locked revision, not the inspected head; the connection register records that
the relevant source matches, but the build does not track new core commits.

The mesh source tree has no `oag_events`, `event_origins`, `event_refs`, or
events-repository imports (`git grep` over `crates/oag-mesh/src` is empty).
It does import `oag_crypto` for signing and canonical JSON (`bridge.rs:21`,
`corroboration.rs:25`, `membership.rs:33`, `responder.rs:32`,
`transport.rs:38`) and `oag_storage` for the pool and peer reads (`node.rs:18-19`).

### oag-imagination to the base project

`oag-imagination-random-data-compute/Cargo.toml:13-23` makes the same three
git dependencies plus a path dependency on its own `oag-imagination` crate.
The comment says the layer reads tensor pads and peers from `oag`'s storage
rather than keeping its own copy: "a layer-up protocol connects through the
layer below."

`oag-imagination/src/node.rs:1-15` repeats the boundary: the adapter is not a
writer, the base writers (`oag-sync`, `oag-brain`) remain the only writers,
and `open_pool` runs base migrations idempotently. `NodeAdapter::load`
(`node.rs:34-69`) opens the base database, reads
`tensor_pads::get` for the node's pad, lists peers and each peer's first
address, and builds the engine from those. The production path has no write to
the base tables; `integration.rs:30-68` is a test that seeds a real base
database and then runs the engine over TCP.

The imagination manifest is pinned to core revision
`4bdef2d00b706b9d210b9f2b1678978f94a2b4f1` (`Cargo.lock:1388-1390`,
`1450-1452`), while the inspected core head is `fb54e431...`. As with mesh,
the build uses the locked revision.

The imagination source has no `oag_events`, `event_origins`, `event_refs`, or
events-repository imports (`git grep` over its two crates is empty). Its
cross-repository reads are `oag_storage::open_pool` plus
`peers`/`tensor_pads` (`node.rs:14-15`, `75-76`).

### oag-listend is standalone

`oag-listend/Cargo.toml:1-20` is a one-member workspace whose only
dependencies are `blake3`, `thiserror`, and `tokio`. The crate manifest adds
an optional `reticulum` crate (`=0.1.0`) for its opt-in carrier. There is no
path or git dependency on `open-agent-graph`, `oag-core`, `oag-storage`, or
any other OAG crate.

A scoped `git grep` for `oag_core`, `oag_storage`, `oag_events`, and the
other OAG crate names over `oag-listend/crates` returns no hits. The only
repository-wide OAG-looking hits are prose: `SPEC.md:138-146` ("Layer 0,
open-agent-graph holds the evidence..."; "oag-listend is the serving surface
above all of them. It is a consumer of the layers below and a writer to none
of them") and `scripts/README.md:8-10` (the same build-artifact pruner is
copied into five repositories). The pruner is a Python build tool, not a
runtime dependency.

The prose is a model, not a data flow. `SPEC.md:136-146` places
oag-listend above layers 0/1/imagination/collisions and says it is a consumer
of the layers below. Nothing in the code reads an OAG event, peer table,
tensor pad, collision result, or mesh store. The daemon's state is its own
audio store plus optional IPFS CID sidecars. The `SPEC.md:80-82` reference to
"the same carrier seam the imagination layer already uses
(`socket::Transport` -- TCP, UDP, HTTP, an HTTP CONNECT tunnel, IPFS,
Reticulum)" is an analogy: oag-listend's seam is its own `AudioStore` plus
per-carrier session/HTTP/UDP handlers; it does not import
`oag-imagination::socket` or any analogous type. The README's "six ways to
reach the audio" (`README.md:194-206`) also describes ways to reach the audio,
not an inbound carrier set: IPFS is a mirror/read path, not a write carrier.

### oag-collisions is standalone

`oag-collisions/Cargo.toml:1-14` has only `blake3`, `serde`,
`serde_json`, and `thiserror`. A scoped `git grep` for OAG crate names over
`oag-collisions/crates` returns no hits. `CollisionIndex` (`lib.rs:401-623`)
is a new inference mechanism for the project to build on (0350); the
aberration module is a separate experiment (0195). Neither is wired into
core, mesh, or any other OAG crate. The crate has no runtime adapter, no
storage import, and no event path.

### data-roads is a proposal

`data-roads` has no Cargo manifest, source directory, test, or service
implementation; its README and RFC/proposal are the only tracked content
(0033, 0034). It proposes use of OAG events and mesh distribution, but there
is no executable dependency or runtime connection to inspect.

### No event-log reads

A scoped search for `oag_events`, `event_origins`, `event_refs`,
`events_repo`, and `events::` over the mesh, imagination, listend, and
collisions source trees returns no hits. The base-storage links read
`peers`/`peer_addresses` (mesh, imagination) and `tensor_pads` plus peers
(imagination); they do not read the events graph. The adapters are
load/save snapshots, not streaming subscriptions: a mesh or imagination node
sees a base peer list or pad when it loads, not a live event stream from the
base project. `open_pool` can create or migrate the base schema as a side
effect of opening the database, but the inspected adapters do not write graph
rows.

The shared build pruner is not a connection: `scripts/README.md:8-10` says
the same three files are copied into five repositories for disk pruning, and
the pruner is Python standard library with no OAG API.

## The CONNECT tunnel is test-only

The oag-listend spec's status paragraph says the daemon has "five carriers"
plus "an HTTP CONNECT tunnel that reaches that same surface through a proxy"
(`SPEC.md:5-8`). The spec later says "the HTTP CONNECT tunnel (a client-side
wrapper, so nothing to build)" (`SPEC.md:503-505`). The code follows the
latter statement:

- `crates/oag-listend/tests/tunnel.rs:1-6` is an integration test whose
  purpose is to reach the daemon by asking a proxy to open a tunnel.
- `tests/tunnel.rs:21-56` defines a minimal in-test CONNECT proxy: it answers
  `CONNECT <target>`, connects to the target, returns
  `HTTP/1.1 200 Connection Established`, and pipes bytes both ways.
- `tests/tunnel.rs:73-130` starts a real `ListendServer` and the proxy on
  loopback, sends `Hello`, `Publish`, `Fetch`, and verifies the bytes. It is
  a test harness, not a daemon feature.
- There is no CONNECT handler in `src/`, no proxy/tunnel argument in
  `main.rs:38-56` or `main.rs:136-161`, and no `CONNECT` branch in the HTTP
  carrier. `main.rs:325-437` binds the native, HTTP, UDP, Unix, and optional
  Reticulum carriers and the IPFS publisher; a tunnel is not among them.
- The only CONNECT code in the whole repository is the test proxy. The
  daemon can be reached through an external HTTP proxy, but it does not
  implement the proxy or the tunnel itself.

So the top-level spec sentence conflates a test harness with a service
carrier. The README's "six ways" list is closer to the runtime surface
(native, HTTP, UDP, Unix, IPFS mirror/read, optional Reticulum), but it
should not be read as saying the daemon implements a CONNECT tunnel.

## What is durable, rejected, and left behind

Durable: the manifest pins and imports above; the mesh adapter's read of
`identity.key` and peer rows; the imagination adapter's read of `tensor_pads`
and peers; the test tunnel's local proxy and in-memory store. The mesh/imagination
builds use the locked base revisions, so a new core commit does not move
their build until the lock changes.

Rejected by inspection: any claim that oag-listend or oag-collisions imports
or calls an OAG crate; any claim that mesh or imagination reads the base
event log; any claim that the CONNECT tunnel is a daemon carrier. The
inspected adapters also do not write base graph rows, but they are not a
substitute for a runtime event subscription: a base peer-list change is
visible only on the next adapter load.

Left behind: the spec's top-level carrier list still includes the CONNECT
tunnel as if it were a service surface, and the "Place in the stack" prose
still places oag-listend above layers it does not read. Those are
Documented-intent mismatches, not code behavior. No source repository was
modified.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0390a | Mesh git dependencies on base core/crypto/storage; read-only comment | `oag-mesh/Cargo.toml:12-22`; locked core `59ccf3de...` in `Cargo.lock:1190-1192`, `1242-1244` |
| B-0390b | Mesh adapter reads identity and peers; saves only mesh dir; no events imports | `oag-mesh/src/node.rs:1-13,47-101`; `git grep` empty for `oag_events`/`event_origins`/`event_refs` |
| B-0390c | Imagination git dependencies and path adapter; locked core `4bdef2d0...` | `oag-imagination-random-data-compute/Cargo.toml:13-23`; `Cargo.lock:1388-1390`, `1450-1452` |
| B-0390d | Imagination adapter reads tensor pads and peers; test seeds base DB; no events imports | `oag-imagination/src/node.rs:1-15,34-69`; `integration.rs:30-68`; `git grep` empty |
| B-0390e | oag-listend is a one-member workspace with only external dependencies; no OAG import in `crates` | `oag-listend/Cargo.toml:1-20`; `crates/oag-listend/Cargo.toml:1-19`; `git grep` over `crates` empty |
| B-0390f | oag-listend SPEC stack prose is intent; no OAG data read; `socket::Transport` is analogy | `SPEC.md:136-146,80-82`; `README.md:194-206` |
| B-0390g | oag-collisions has only external dependencies and no OAG import | `oag-collisions/Cargo.toml:1-14`; `git grep` over `crates` empty |
| B-0390h | data-roads has no implementation | 0033/0034; file inventory |
| B-0390i | CONNECT code is a test-only proxy; no src handler or proxy flag | `tests/tunnel.rs:1-6,21-56,73-130`; `main.rs:38-56,136-161,325-437`; `SPEC.md:5-8,503-505` |
| B-0390j | No event-log imports across the four source trees with OAG dependencies | scoped `git grep` commands; empty results |

Verification: source inspection via `git show origin/<branch>:<path>` and
scoped `git grep` at the current heads. No target test, server, migration,
or client was run. The source heads are unchanged from the 0389 fetch:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

## Labels

- **Implemented:** the manifest imports and git pins; the mesh and imagination
  adapter reads and their own save paths; the absence of OAG imports in the
  standalone crates; the test-only CONNECT proxy and its use by the test;
  the absence of a runtime CONNECT handler or proxy flag; the scoped
  no-event-import results.
- **Documented intent:** the SPEC/README stack prose, the "same carrier seam"
  analogy, the "consumer of the layers below" claim, the top-level CONNECT
  list, and the test-count/acceptance claims (not executed).
- **Inferred:** that the adapters' load/save behavior means no runtime event
  subscription; that the standalone crates' absence of imports means no
  current OAG integration; that the test-only tunnel is not a carrier.
- **Unknown:** whether a real CONNECT tunnel carrier was planned and removed,
  whether the locked core revisions are deliberate pins or simply stale, and
  whether any future branch will add an event-log or mesh/imagination
  runtime link. The finding does not propose one.

## Change since the previously explained commit

The source heads did not move since 0389. Findings 0181-0191 document the
oag-listend audio surface, carriers, mirror, and lifecycle; 0350 and 0195
document the CollisionIndex and aberration experiment; 0033 and 0034 document
Data Roads as a proposal; 0313 and 0332 document the mesh base-to-mesh
adapter; 0028 and 0192-0194 document the imagination storage read, data pads,
transport seams, and forwarding. This finding does not supersede those
mechanisms. It adds the dependency-boundary audit and the connection
register's confirmed non-connections, and it records the CONNECT tunnel
claim/test-only distinction that those mechanism findings did not make.

## Next investigation

The oag-collisions ranking experiments — `crates/oag-collisions/examples/ranking_margin.rs`
and `crates/oag-collisions/examples/ordering.rs` — to document what they
measure and whether they are example-only. 0350 references them in comments
but does not record the experiment outputs; the connection-register
non-connections are 0390.