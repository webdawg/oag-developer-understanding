# 0353 — oag-brain: the out-of-workspace attention pad exchanger

Claim `B-0353`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag-brain/` is a separate Cargo workspace root with its own `Cargo.toml`
(empty `[workspace]`) and its own `Cargo.lock`. It is not a member of the root
workspace, so root `cargo build --workspace`/`cargo test --workspace` do not
build or test it. It is a two-mode pad exchanger: a one-shot `--peer <url>`
client and a `--listen <addr>` axum server. The server implements fixed,
seeded scaled dot-product self-attention over exactly two 32-float pads —
this node's own row and the caller's row — writes its own resulting row back
to the local `tensor_pads` row, and returns the caller's resulting row. The
one-shot client writes the returned row as its own. The pad state this mechanism writes is only the local pad row; it reuses the base identity and database, though opening the DB can create/migrate it and loading an absent identity can create `identity.key`. The program signs nothing, creates no event, and does not participate in graph sync.

## Why it matters

This is the only mechanism in the project that performs a neural-network
computation, and it lives outside the main build/test graph. A reader who
sees the word "brain" in the source README needs to know that it is a
separate, optional process that exchanges pads over unauthenticated HTTP;
it is not wired into `oag serve`, does not create graph evidence, and does
not route by the pad. The finding also records the sync EMA as the other
writer, so the pad's apparent stability is not guaranteed.

## Order of behavior

### Startup and shared state

1. `main` parses `--data-dir` (default `./data`), `--listen` (default
   `127.0.0.1:19801`, used only when `--peer` is absent), and `--peer`
   (mutually exclusive with `--listen`) in `oag-brain/src/main.rs:16-29`.
2. It creates the data directory, loads or generates `identity.key`, and opens
   `oag.sqlite` with `oag_storage::open_pool`
   (`main.rs:36-41`). `open_pool` enables WAL journaling, foreign keys, a 5 s
   busy timeout, at most 8 connections, and runs all embedded migrations
   before returning (`crates/oag-storage/src/pool.rs:20-44`). Starting the
   brain on a fresh or older data dir can therefore create the base DB and
   apply migrations; it does not create graph rows by itself.
3. In `--peer` mode it reads its own pad, POSTs `{"pad": <own>}` to
   `{peer_url}/brain/exchange`, parses the response's `pad`, coerces it to
   32 values, writes it as its own row, prints the exchange and the resulting
   pad, and exits (`main.rs:43-66`).
4. Otherwise it builds a `Brain` (TensorFlow graph/session), binds the
   listener, and serves one route, `POST /brain/exchange`
   (`main.rs:68-74`, `server.rs:63-65`).

### The exchange on the server

1. The request type has only `pad: Vec<f32>`; the server reads no sender ID, nonce,
   timestamp, signature, or auth header (`server.rs:26-34`). The router adds
   no authentication, rate-limit, or timeout middleware (`server.rs:63-65`).
2. The handler acquires a connection, reads the row for `self_peer_id` (the
   32-byte Ed25519 peer ID from `identity.key`), and coerces both the stored
   and caller vectors to exactly 32 values with `TensorPad::from_values`
   (zero-pad or truncate) (`server.rs:40-51`). A missing row becomes 32
   zeros.
3. It runs `Brain::attend(own, caller)` (`server.rs:53-54`), which stacks
   the two pads as a 2x32 matrix: row 0 = own, row 1 = caller.
4. It writes the returned row 0 (own output) to the same `tensor_pads` row
   with the current Unix timestamp, then returns JSON
   `{"pad": <row 1>}` (the caller's output) (`server.rs:56-60`).
5. If the attention run, DB read, or DB write fails, it returns HTTP 500. The
   caller receives no programmed pad in that case. The write is the last
   mutation before the response; there is no separate transaction spanning
   the read, attention, and write.

### The one-shot client

1. It reads its own pad (`main.rs:44-47`), then
   `reqwest::Client::new().post(format!("{peer_url}/brain/exchange")).json(...)`,
   and awaits the response JSON (`main.rs:49-56`).
2. It parses `response["pad"]` as `Vec<f32>`, coerces it with
   `TensorPad::from_values`, and upserts it as its own row with the caller's
   timestamp (`main.rs:57-61`). If the request, transport, JSON parse, or
   upsert fails, it exits with an error; it does not print the success line
   before the upsert succeeds.
3. It does not verify the responder's identity, signature, or that the
   response came from the expected host beyond the URL it was given. The
   request carries no sender identity, so the responder cannot authenticate
   the caller. The client does not configure a request timeout; a black-holed
   peer can leave the one-shot waiting.
4. It prints `exchanged with <peer_url>` and the resulting pad only after
   the upsert (`main.rs:63-64`).

### The attention

- Fixed weights: `Wq`, `Wk`, and `Wv` are 32x32 `f32` matrices filled by a
  `ChaCha8Rng` seeded `0xA17_BEEF` with values uniform in `[-0.1, 0.1]`
  (`brain.rs:16-33`). Every process derives the same matrices; nothing is
  trained, and there is no optimizer, dataset, or learned parameter
  (`brain.rs:1-8`).
- `X` is 2x32. `Q = X·Wq`, `K = X·Wk`, `V = X·Wv`.
  `scores = Q·Kᵀ / sqrt(32)`, `weights = softmax(scores)`, and
  `output = weights·V` (`brain.rs:55-69`). `attend` returns row 0 and row 1
  of `output` (`brain.rs:78-93`).
- With two pads, each output row is a convex combination of the two `V` rows:
  softmax normalizes the two score values per row. Row 0 is the responder's
  new own pad; row 1 is the output for the caller's pad. The responder
  writes row 0 and returns row 1; the caller writes row 1 as its own. After
  one exchange the two nodes normally hold different vectors (each is the
  other's row from the same attention), not a shared consensus vector; they
  coincide only in special cases such as identical pads or symmetric score
  rows. Repeated exchanges use whatever pads are currently stored.
- The TensorFlow `Softmax` is applied to the 2x2 score matrix; the intended
  computation is a row-wise softmax over the two pads, so each output row
  sums to 1. The graph is built once per `Brain` and held for the process
  lifetime (`brain.rs:35-72`).

## What is durable, rejected, and left behind

Durable:

- One row per `peer_id` in `tensor_pads`:
  `peer_id BLOB PRIMARY KEY`, `pad_values BLOB NOT NULL` (little-endian
  `f32`s; 128 bytes when full), and `updated_at INTEGER NOT NULL`
  (Unix seconds) (`crates/oag-storage/migrations/0008_tensor_pad.sql:10-14`).
  The brain writes only the row for its own peer ID; the key leaves room for
  a future per-remote-peer row, but no current code writes another peer's
  row.
- The table is outside `clear_projection_tables`'s wipe list, so
  `oag rebuild` does not delete it
  (`crates/oag-storage/src/repo/rebuild.rs:1-32`). The pad survives process
  restart and graph rebuild.
- `oag_sync` is the other writer: after each sync round it reads the same
  row, builds a four-element signal from `applied`, `already_known`,
  `forks`, and `errors.len()` as `ln(count + 1)`, applies an EMA with
  learning rate 0.1, and upserts its own row
  (`crates/oag-sync/src/service.rs:461-484`). That write can overwrite a pad
  the brain just programmed; the brain does not coordinate with or read the
  sync writer's intent.
- `oag tensor show` reads the same row and prints JSON; a missing row prints
  32 zeros and does not write (`crates/oag-cli/src/commands.rs:455-464`).
  It is the only CLI read.

Rejected:

- A missing own pad is not an error; it is treated as zeros. The server can
  compute a nonzero pad from the zero pad plus the caller's pad.
- A caller pad of the wrong length is not rejected; `from_values` zero-pads
  or truncates to 32. A stored blob with extra bytes is silently truncated
  by `decode_values` (it reads complete 4-byte chunks) and then by
  `from_values`; a short blob is zero-padded. There is no length check at
  this layer.
- There is no authentication. Anyone who can reach the listen address can
  POST a pad and cause the responder to overwrite its own pad. The default
  bind is loopback, but `--listen 0.0.0.0:...` exposes it; the shown code
  has no token, origin check, or peer certificate. The responder also
  cannot tell which peer called, because the request carries no sender ID.
- The application sets no request timeout or rate limit on the server, and
  the one-shot client does not set a client timeout. A black-holed peer can
  leave the one-shot waiting; a slow client can occupy a connection. The
  shown code sets no application-level body or request limit; any framework
  default is outside this code.
- The exchange is read-compute-write with no transaction and no
  version/`updated_at` guard. If another writer changes the row between the
  read and the upsert — the sync writer, a second brain process on the same
  data dir, or the CLI — the last upsert wins and the lost update is not
  detected. SQLite locks individual statements, not the whole exchange. I did
  not run a concurrency test, so this is an inference from the code shape,
  not an Observed result.

Left behind:

- The programmed pad survives process restart and graph rebuild. There is no
  history: the table keeps only the current row. The code does not log the
  pad or the exchange.
- If the one-shot fails after the responder updated its pad, the responder's
  change is durable; the caller's is not. If the server fails before its
  upsert, neither side's new pad is written by that exchange; the caller
  still holds its old pad.
- Rebuilding the graph does not restore an old pad, and deleting a peer's
  identity does not delete its pad row by itself: the row is keyed by the
  old `peer_id`, and no current code removes it.

## What the spec hopes for but the code does not do

`spec/23` describes a larger evolution-layer story: the pad strengthens with
traffic and becomes a routing preference; pads can be combined or used as
data shards; the imagination layer is built around the pad; and heavy tests
snapshot pads into `traces/`. At `fb54e431` none of that is implemented in
the code paths:

- No production code outside `oag-brain`, `oag-sync`'s EMA, and `oag tensor show`
  reads or writes `tensor_pads`. `git grep -n tensor_pads origin/main`
  returns the storage repo, the migration, the sync writer, the CLI show,
  the brain, the spec/comment text, and test accesses; there is no router, no
  data serving, and no pad-combination code.
- The pad is not used to route anything. The only production writers are the
  sync EMA and the brain exchange; the only production readers are the
  brain, `oag tensor show`, and the sync writer's read-before-update.
- The spec's trace-collection paragraph is not present in the tracked
  `crates/*/src` or `oag-brain` source (`git grep -n traces` returns
  nothing). It is Documented intent/future, not Implemented behavior.
- The spec says the evolution layer has "no access to node/edge/assertion
  storage." The code opens the same SQLite pool, so it has a handle to the
  whole database, but the only queries in `oag-brain` are
  `tensor_pads::get`/`upsert`. The code path is limited to the pad; the
  database itself is shared and not scoped by the process.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0353a | Separate workspace root; excluded from the root member list; own lockfile | `oag-brain/Cargo.toml:1-29`; root `Cargo.toml:2-17`; `git ls-files oag-brain` |
| B-0353b | Two modes, one route, no auth/timeout middleware | `oag-brain/src/main.rs:16-29`, `36-74`; `oag-brain/src/server.rs:26-34`, `40-65` |
| B-0353c | Fixed seeded attention, 2x32 input, row 0/row 1 output | `oag-brain/src/brain.rs:16-33`, `45-73`, `78-93` |
| B-0353d | Pad row schema, little-endian encoding, upsert | `crates/oag-storage/migrations/0008_tensor_pad.sql:10-14`; `crates/oag-storage/src/repo/tensor_pads.rs:12-53` |
| B-0353e | Sync EMA writer, CLI show reader | `crates/oag-sync/src/service.rs:461-484`; `crates/oag-cli/src/commands.rs:455-464` |
| B-0353f | Rebuild does not wipe `tensor_pads` | `crates/oag-storage/src/repo/rebuild.rs:1-32` |
| B-0353g | No routing/data-pad/trace use; only pad access | `git grep -n tensor_pads origin/main`; `git grep -n traces origin/main -- 'crates/*/src' 'oag-brain'` |
| B-0353h | Spec describes the larger but unimplemented story | `spec/23-tensor-pad-and-evolution-layer.md:28-89`, `99-118` (Documented intent) |
| B-0353i | Source unit tests exist but were not run | `oag-brain/src/brain.rs:96-159` |

All source locations are at core
`fb54e431332a030a566099c76fb2558084765422`. Verification: source inspection only. No target test, server, or service was run; the source
unit tests in `brain.rs:96-159` were not executed, so their passing is
Unknown.

## Change since the previously explained commit

The `oag-brain` directory and its source are present at `fb54e431`; this is
the first finding to document the mechanism. The underlying tensor table
and the sync EMA were documented earlier by findings 0292 and 0327, but
those findings did not cover the brain's HTTP/exchange path. The `spec/23`
design was already in the tree, but it described the larger routing/data-pad
story that the code does not implement. No source head moved; the table in
`specs/revisions.md` is unchanged.

## Next investigation

The open question is the lost-update/interaction when `oag_sync` and the
brain share the row. The code shows no transaction or version guard, but a
two-process test against a real SQLite file would be needed to make that
Observed; it was not run. The next code paths to read for that are
`crates/oag-storage/src/pool.rs` (WAL/busy-timeout behavior) and
`crates/oag-sync/src/service.rs:461-484` (the other writer). The next
unexamined source area outside this finding is the mesh transport
authentication at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
which this finding does not touch.