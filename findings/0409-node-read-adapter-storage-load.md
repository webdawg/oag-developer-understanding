# 0409 — The node read adapter: one-shot pad/peer loading from oag storage into the engine

**Claim.** `NodeAdapter::load` is the imagination layer's one-way read
adapter from a real `oag` SQLite database into an `Engine`. It opens the
database with `oag_storage::open_pool` (which can create/migrate the base
schema), reads this node's pad from `tensor_pads`, reads every peer from
`peers`, skips the node itself and any peer with no address, takes each
remaining peer's **first** address, and builds
`Engine::with_source(hex(node_peer_id), pad, neighbors, SoftwareRandom)`.
It writes nothing to the pad or peer tables, adds no migrations of its own,
and returns only the `Engine` (not the pool or a live connection). It is a
snapshot at load time: later base writes to the pad or peer list do not
update the imagination engine unless the application reloads. A missing pad
row yields an empty `Vec<f32>` before `Engine::with_source`; if neighbors
exist, `with_source` resizes that empty pad to a zero vector of the neighbor
count, so the effective engine pad is zero-filled rather than absent. A
missing pad with no neighbors leaves the pad empty. A peer with no address
is skipped, not an error; the node's own peer row is skipped. Acquire errors
become `NodeError::Sqlx(String)`; `open_pool`/query errors become
`NodeError::Storage`. There are no retries, timeouts, address validation, or
sorting; the storage row order becomes the neighbor order. The tests cover a
loaded pad/one-address peer and a missing pad/self/no-address case; they do
not cover a missing pad with neighbors.

## Why it matters

A developer wiring the imagination layer into a real node needs to know
exactly what is read, in what order, what is skipped, what becomes the
engine's pad/neighbor list, what identity string is used, and what the
adapter does and does not write or subscribe to. The adapter is the
layer-up connection: it reads the layer below, does not own the data, and
does not keep a live connection. The missing-pad-with-neighbors case is the
subtle one: the storage read yields an empty pad, but `Engine::with_source`
turns that into a zero-filled vector of the neighbor count, so the engine
has slots and routes uniformly rather than having no pad. The one-shot
snapshot behavior matters because the base writers remain the only writers;
the imagination adapter is not a change feed.

## The load sequence

`NodeAdapter::load(database: &Path, node_peer_id: &[u8; 32])`
(`node.rs:34-69`) does, in order:

1. `open_pool(database).await?` — open (possibly create/migrate) the base
   pool. The adapter comment (`:7-10`) says it does not add migrations;
   `open_pool` runs `oag`'s embedded migrations, which are idempotent.
2. `pool.acquire().await.map_err(|e| NodeError::Sqlx(e.to_string()))?` —
   acquire one connection. An acquire failure is the `Sqlx(String)` variant,
   with the error rendered as a string.
3. `tensor_pads::get(&mut conn, node_peer_id).await?.unwrap_or_default()` —
   read this node's pad. A missing row yields the default, which for this
   adapter is an empty `Vec<f32>` (the test compares it to
   `Vec::<f32>::new()`). The adapter comment says a node with no pad yet
   gets an empty one; the base `TensorPad::default` is described as zeroed,
   but the code path here uses the storage getter's default and the test
   asserts an empty vector.
4. `peers::list_peers(&mut conn).await?` — read all peer rows. For each row:
   - If `peer.peer_id.as_slice() == node_peer_id.as_slice()`, skip it (the
     node itself is not its own neighbor).
   - Else call `peers::list_addresses(&mut conn, &peer.peer_id).await?`,
     take the **first** address with `.into_iter().next()`, and push it.
     A peer with no addresses contributes nothing and is skipped, not an
     error. Only the first address is used; the rest are ignored. There is
     no address-type preference, deduplication, sorting, or reachability
     check.
5. Build `Engine::with_source(hex::encode(node_peer_id), pad, neighbors,
   Box::new(SoftwareRandom))`. The engine's `node_id` is the 64-character
   lowercase hex encoding of the raw 32-byte `PeerId`, not the
   `peer:<id>` canonical form. The source is hard-coded to `SoftwareRandom`;
   the adapter does not accept a different source. `with_source` seeds/
   resizes the pad to the neighbor count, replaces zeros with the seed,
   normalizes to mean 1.0, and floors the first `neighbors.len()` slots
   (0407 documents the pad seeding). It also sets `shard: None`; the adapter
   does not load a data shard.
6. Return `NodeAdapter { engine }`. The pool and connection are local to
   `load` and drop when it returns; the adapter stores only the `Engine`.
   There is no handle back to the database, no subscription, and no
   reload pointer.

The neighbor order is the order of `peers::list_peers` with each peer's
first address; the adapter does not sort. That order assigns pad slots and
determines which slots are "neighbors" versus padding in `with_source` and
`route`. The adapter does not read the peer's public key, role, or any
address metadata beyond the address string.

## Errors and failure leaves

`NodeError` (`node.rs:20-26`) has `Storage(#[from] oag_storage::StorageError)`
and `Sqlx(String)`. The mapping is:

- `open_pool` failure -> `Storage` (via `?` on the `open_pool` result).
- `pool.acquire` failure -> `Sqlx(e.to_string())`; the sqlx error is reduced
  to a string, so the variant does not retain the error type.
- `tensor_pads::get`, `peers::list_peers`, or `peers::list_addresses`
  failure -> `Storage` via `?`.

There are no retries, per-query timeouts, or fallbacks for a query error. A
missing pad row is not an error; it is the default. A peer with no address
is not an error; it is skipped. A peer with an address is included even if
the address is unreachable or malformed as a socket address; the adapter
does not validate it, and the eventual carrier attempt will fail. A
partial/unknown schema is not specially detected: if the required tables or
columns are missing, the relevant query returns a `Storage` error; if the
tables exist but are empty, the adapter successfully returns an engine with
an empty pad and/or no neighbors. Because `open_pool` can create/migrate a
fresh database, a fresh path can yield an empty engine rather than a
"not an oag node" error.

The missing-pad + neighbors case is the subtle one. The storage read yields
`Vec::<f32>::new()`. `Engine::with_source` computes `seed_weight` 0.0,
resizes the pad to `neighbors.len()` with 0.0, replaces zeros with the seed
(0.0, so they stay 0.0), tries to normalize (sum 0, so it leaves the pad
alone), and floors the first `neighbors.len()` slots (mean 0, so it leaves
them alone). The effective engine pad is therefore a zero vector of length
`neighbors.len()`, not an empty pad. `route` sees a uniform zero pad, applies
its own `max(mean * 0.01, 1e-12)` floor, and routes uniformly. The test
`a_node_with_no_pad_starts_empty_and_peers_without_addresses_are_skipped`
has no neighbors, so it asserts an empty pad; it does not exercise
missing-pad-with-neighbors. The finding records the code path and the test
gap.

The adapter does not write the pad, the peer list, or the address table. It
does not update the engine when the base changes. The `Engine` is in memory;
the database remains the source of truth. The adapter holds no pool or
connection after return, so there is no long-lived read transaction and no
automatic refresh. The application must call `load` again (or construct an
engine another way) to pick up changes. This is consistent with the
load/save-snapshot posture recorded in 0390 and 0401, not a streaming
subscription.

## What is stored, durable, and rejected

The adapter stores nothing outside the returned `Engine`: no cache, no pool
handle, no connection, no migration state of its own. The base SQLite
database remains the stored pad/peer/address data. The `Engine`'s pad,
neighbors, `node_id` (hex), shard (`None`), and source (`SoftwareRandom`)
are the adapter's output; the `NodeAdapter` is a thin wrapper around the
engine. The engine is not persisted by this adapter; a restart of the
imagination process requires another `load` (or another engine construction)
to rebuild it from storage.

Rejected/skipped:

- The node's own peer row is skipped, so there is no self-neighbor.
- Peers with zero addresses are skipped; they are not errors and not
  placeholders.
- Only the first address per peer is used; additional addresses are ignored.
- A missing pad is not rejected; it becomes the default (empty before
  `with_source`, zero-filled to the neighbor count after).
- An address that is syntactically valid but unreachable is included; the
  failure surfaces later at routing/carrier time, not at load.
- A query error is rejected as `Storage`; an acquire error is `Sqlx(String)`.
  There is no fallback to an empty engine on a query error.

The adapter does not validate that the database is an `oag` database beyond
what the storage queries do. A fresh database that `open_pool` migrates but
that has no pad/peer rows loads an empty engine (or a zero-filled pad with
neighbors) rather than failing. The adapter does not load a data shard; the
engine's `shard` is `None`. The adapter does not load a custom source;
`SoftwareRandom` is hard-coded. It does not load the base node's listening
address or any server configuration; those are the application's concern.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0409a | `NodeError`, `NodeAdapter`, and the full `load` sequence: pool/connection, pad read, peer/address reads, self/no-address skips, `Engine::with_source` with `SoftwareRandom`, hex node id, return | `node.rs:20-69` |
| B-0409b | Source tests for the loaded pad/one-address peer and the missing-pad/self/no-address skips | `node.rs:72-124` |
| B-0409c | The storage/snapshot posture and the one-shot read adapter; the base-writer/no-writer statement | `node.rs:1-18`, finding 0390, finding 0401 |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep`. No database, pool, migration, engine, test, server, or
client was run. The source tests are inspected, not executed. The
imagination head is unchanged from 0408.

## Labels

- **Implemented:** the `NodeError` variants and mapping; the `NodeAdapter`
  wrapper; the `load` sequence (`open_pool`, acquire, pad read, peer list,
  first-address selection, self skip, `Engine::with_source` with
  `SoftwareRandom`, hex node id, return); the one-shot/no-write/no-
  subscription behavior; the default empty pad and the self/no-address
  skips. The source tests' assertions are Documented
  intent/recorded results, not executed here.
- **Documented intent / recorded experiment result:** the adapter comments
  that it is not a writer, not a migration, and only reads; the missing-pad
  empty-pad comment; the `TensorPad::default`/zeroed wording; the
  load/save-snapshot posture in 0390/0401; and the source tests'
  expectations.
- **Inferred:** that the storage getter's default is an empty `Vec<f32>` in
  this adapter (the test asserts it); that `with_source` zero-fills a missing
  pad to the neighbor count (from the code at 0407); that the first-address
  order is the storage order and not a preference; and that the adapter's
  lack of schema validation means a fresh migrated DB yields an empty engine
  rather than a "not found" error.
- **Unknown:** whether a missing pad with neighbors should be an error or an
  empty/zero pad; whether the first address is the intended address policy;
  whether the adapter should load a shard or a custom source; whether the
  application is expected to reload periodically; and whether the
  `Sqlx(String)` loss of error type is intentional. The finding does not
  propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0408. 0409 documents the node read adapter named by 0408's
next investigation and does not supersede 0401-0408.

## Next investigation

Named next file/symbol: the full `gather_file_with` fan-out/error mapping in
`socket.rs:552-607`, including the semaphore/JoinSet behavior, the
`NotAPad`/`Transport` mapping, and the `datapad::gather`/`reconstruct`
handoff; or the `integration.rs` Reticulum/IPFS wiring. The node read
adapter is closed; the next mechanism is the full gather error mapping or
the integration wiring.