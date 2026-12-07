# 0355 — Shared `tensor_pads` row: two writers, separate autocommit statements, last committed upsert wins

Claim `B-0355`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag-brain` and `oag_sync` write the same `tensor_pads` row for a node's
own peer ID. The brain server does a `SELECT`, runs attention, then a
separate `UPSERT`; the one-shot client does a `SELECT`, releases the
connection, does an HTTP round trip, then acquires a new connection and
does a separate `UPSERT`; the sync writer does a `SELECT`, computes an EMA,
and does a separate `UPSERT`. None of the three opens a transaction, none
checks `updated_at` or any version before writing, and the sync writer
swallows its read and write errors. The result is last committed upsert
wins: whichever writer commits last replaces the row, and the earlier
writer's computed pad is lost. The sync writer can also turn a read failure
into a pad derived from zeros and can fail its write invisibly. The
consequence is `Inferred` from the code shape; no two-process test was run.

## Why it matters

The pad is the state that `oag-brain` exists to program and that `oag_sync`
nudges after every sync round. The source README/spec describe the brain
as sharing the same `--data-dir` with a paired `oag serve` process, so the
normal pairing is exactly two writers: the brain process and the base
process's sync loop. A reader who assumes the brain's programmed pad
survives the next sync round, or that the sync EMA is blended with the
brain's update, is wrong: the row holds one value, and the last writer
decides which one. The pad is a heuristic memory, not graph evidence, so a
lost update does not corrupt events or assertions, but the brain's intended
value is not durable as a separate fact. The error handling is also
asymmetric: the brain tells its caller about a write failure, while the
sync writer does not.

## Order of behavior

### The shared database

1. Both the brain and the base node open the same `oag.sqlite` with
   `oag_storage::open_pool` (`oag-brain/src/main.rs:39-41`;
   `crates/oag-storage/src/pool.rs:13-28`). That helper enables WAL
   journaling, foreign keys, a 5 s busy timeout, at most 8 pooled
   connections, and runs the embedded migrations. It does not serialize
   writers beyond SQLite's own one-writer rule, and it does not provide a
   transaction across application calls.
2. The row schema is `peer_id BLOB PRIMARY KEY`,
   `pad_values BLOB NOT NULL`, `updated_at INTEGER NOT NULL`
   (`crates/oag-storage/migrations/0008_tensor_pad.sql:10-14`). There is
   no version or sequence column. `updated_at` is written by the writer's
   clock and is not read by the inspected writers; it is not a conflict
   guard.

### The brain server

1. `exchange` acquires a connection
   (`oag-brain/src/server.rs:44`).
2. It calls `tensor_pads_repo::get` for its own peer ID
   (`server.rs:46-49`). This is a single `SELECT` statement; the code does
   not begin a transaction.
3. It runs `Brain::attend` between the read and the write
   (`server.rs:50-54`). The TensorFlow computation is outside any
   database transaction.
4. It calls `tensor_pads_repo::upsert` on the same connection
   (`server.rs:56-58`). The storage function is a single
   `INSERT ... ON CONFLICT(peer_id) DO UPDATE SET pad_values =
   excluded.pad_values, updated_at = excluded.updated_at`
   (`crates/oag-storage/src/repo/tensor_pads.rs:36-53`). It has no
   `WHERE` version check, no compare-and-swap, and no merge.
5. The `SELECT` and the `UPSERT` are separate statements. The code does not
   wrap them in `BEGIN`/`COMMIT`; the attention computation happens
   between them. The connection is held, but no application transaction is
   held across the compute. Another writer can commit between the two
   statements; the later `UPSERT` overwrites the row regardless of what
   the brain read.
6. If the read, attention, or upsert fails, the handler returns HTTP 500
   (`server.rs:44-58`). The response body is only sent after the upsert,
   so a 500 means the caller did not receive a programmed pad. The server
   does not retry the upsert and does not re-read before writing.

### The one-shot client

1. It acquires a connection and reads its own pad
   (`oag-brain/src/main.rs:44-47`).
2. It drops that connection (`main.rs:47`), builds a `reqwest::Client::new()`
   with no configured timeout, POSTs the pad to `{peer_url}/brain/exchange`,
   and parses the response (`main.rs:49-56`). The network round trip is
   outside any database transaction and outside the original read.
3. It acquires a new connection and upserts the returned pad as its own
   row (`main.rs:60-61`). The upsert is the same unconditional
   `ON CONFLICT` update.
4. If the read, transport, JSON parse, or upsert fails, the one-shot exits
   with an error before printing success. If the upsert fails after the
   responder already updated its own pad, the responder's change is
   durable and the caller's is not. The client does not compare
   `updated_at`, retry, or re-read the row after the response.

### The sync writer

1. `observe_sync_outcome` acquires a connection
   (`crates/oag-sync/src/service.rs:470`), reads the same row
   (`service.rs:472`), and coerces the result to 32 values
   (`service.rs:473`).
2. It builds a four-element signal from the sync summary and applies an
   EMA with learning rate 0.1 (`service.rs:475-481`).
3. It upserts the result (`service.rs:483`) with the same unconditional
   `ON CONFLICT` update. It does not begin a transaction and does not
   compare `updated_at`.
4. The read is wrapped as `.await.ok().flatten()` (`service.rs:472`). If
   the read returns an error, it is treated as `None`; a missing row also
   yields `None`. Either way the writer uses the default zero pad,
   computes the EMA from zeros plus the sync signal, and upserts. That
   can replace a valid pad with a value derived from zeros rather than
   from the pad that was there.
5. The upsert result is discarded with `let _ = ...` (`service.rs:483`).
   A write failure is invisible to the sync round. The function returns
   `()`; it is called at `service.rs:456` without a returned status, and
   the sync summary still reports success. The sync writer has no
   retry and no conflict report.

### The write itself

1. SQLite permits one writer at a time; the `busy_timeout` is 5 s
   (`pool.rs:17-19`). A second writer waits for the write lock up to that
   limit. The exact interleaving of the two writers is timing-dependent.
2. If a writer's `UPSERT` commits first, the other writer's later
   `UPSERT` replaces it. There is no SQL `WHERE` that rejects the older
   write and no `RETURNING` comparison in the application. The final row
   is the last committed `UPSERT`, not a merge of the two computations.
3. If the brain's attention is slow, the window between its `SELECT` and
   `UPSERT` is the attention computation. If the one-shot client is used,
   the window includes the HTTP round trip. The sync writer's window is
   its read-to-upsert interval. All three can overlap.

## What is durable, rejected, and left behind

Durable:

- Whichever writer commits last owns the row. The table has one row per
  peer ID and no history, so the earlier value is gone after the later
  upsert. Rebuilding the graph does not restore it: `tensor_pads` is
  outside `clear_projection_tables`'s wipe list
  (`crates/oag-storage/src/repo/rebuild.rs:1-32`), and nothing writes a
  pad history.
- The brain's programmed pad and the sync's EMA are both local values.
  A later sync round reads whatever row is present, computes a new EMA
  from it, and writes it; a later brain exchange reads whatever row is
  present, computes attention, and writes its row. Each writer's next
  value is based on the current row at its read, not on the other
  writer's intention.
- A process crash between a writer's read and upsert leaves the old row
  (or another writer's committed row); the unfinished computation is not
  stored. A crash after a successful upsert leaves that value. The upsert
  is a single statement, so a committed row is not half-written.

Rejected:

- No update is rejected as stale. There is no version check, no
  `updated_at` comparison, no `If-Match`, and no merge. The sync's read
  error is not rejected either; it is converted into a zero-pad
  computation and overwrite attempt.
- The sync's write failure is not rejected at the sync boundary; it is
  discarded. The sync summary does not include a pad-write failure.
- The brain's write failure is rejected at the HTTP boundary (500), but
  the caller cannot distinguish "the row still has the old value" from
  "another writer changed it just before the failure"; the response is
  only a status code.

Left behind / failure scenarios:

- Brain reads old pad, sync reads old pad, sync commits, brain commits:
  the final row is the brain's pad computed from the old pad. The sync's
  update is lost. The brain's value may still be a reasonable attention
  output, but it does not include the sync's signal.
- Sync reads old pad, brain reads old pad, brain commits, sync commits:
  the final row is the sync's EMA computed from the old pad. The brain's
  update is lost. The sync value may be a reasonable blend of the old pad
  and the sync signal, but it does not include the brain's attention
  output.
- One-shot client reads old pad, releases the connection, another writer
  changes the row, client receives a response computed from its old pad,
  and commits: the final row is the client's stale-derived response. The
  other writer's update is lost. The network window makes this easier to
  hit than the server's compute window.
- Sync read fails: the writer uses zeros, computes an EMA from zeros plus
  the sync signal, and upserts. A valid pad is replaced by a value that
  does not contain the old pad's information. The sync round still
  succeeds.
- Sync upsert fails: the sync round still succeeds and the row remains
  whatever it was (or another writer's value). The failure is not logged
  or returned by `observe_sync_outcome`.
- Brain server upsert fails: the handler returns 500; the caller gets no
  programmed pad. The row may still have been changed by another writer
  in the meantime, but the brain did not commit its value.
- One-shot upsert fails after the responder updated: the responder's pad
  is durable; the caller's pad is not updated. The one-shot exits with an
  error and does not print the success line.

Impact:

- The pad is a heuristic memory, not event, assertion, or graph state. A
  lost update does not corrupt the signed event log or any graph table.
- The loss is of a learned/programmed value. The final pad is one
  writer's stale-derived computation, not a merge. Which writer wins is
  timing-dependent; the code gives no guarantee that the brain's update
  survives a sync round or that the sync's update survives a brain
  exchange.
- Because the pad is not used for routing or data serving in the current
  code (finding 0353), this does not currently change graph retrieval. It
  would matter more if the pad were used for routing, as the larger
  `spec/23` story envisions.

## Evidence labels

- Implemented: the two writers, the separate `SELECT`/`UPSERT` statements,
  the absence of a transaction or version guard, the unconditional
  `ON CONFLICT` update, the sync read-error-to-zero conversion, the
  sync write-error swallow, and the brain's 500/error-exit paths are all
  visible in the cited source.
- Inferred: that concurrent execution produces a lost update and that the
  last committed upsert wins. That follows from the separate statements,
  the unconditional upsert, and SQLite's one-writer rule, but no
  two-process test was run.
- Unknown: the exact frequency and timing of a lost update in a real
  deployment; the test would require two processes against a real SQLite
  file, which was not run. Whether a given interleaving loses an update
  depends on scheduling and SQLite lock timing.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0355a | Shared pool settings: WAL, 5 s busy timeout, max 8, migrations | `crates/oag-storage/src/pool.rs:13-28` |
| B-0355b | Row schema has no version column; `updated_at` is just a timestamp | `crates/oag-storage/migrations/0008_tensor_pad.sql:10-14` |
| B-0355c | `get`/`upsert` are separate statements; upsert is an unconditional overwrite | `crates/oag-storage/src/repo/tensor_pads.rs:25-53` |
| B-0355d | Brain server: acquire, `get`, attend, separate `upsert`; no transaction | `oag-brain/src/server.rs:40-60` |
| B-0355e | One-shot: read and drop connection, network, new connection, separate upsert | `oag-brain/src/main.rs:43-61` |
| B-0355f | Sync writer: `get` with `.ok()`, zero default, EMA, upsert with `let _` | `crates/oag-sync/src/service.rs:467-484` |
| B-0355g | Sync call site ignores the result; the function returns `()` | `crates/oag-sync/src/service.rs:456`, `467-484` |
| B-0355h | Rebuild does not wipe the table, so a lost update is not restored | `crates/oag-storage/src/repo/rebuild.rs:1-32` |

All source locations are at core
`fb54e431332a030a566099c76fb2558084765422`. Verification: source inspection only. No target test, server, or service was run. The
concurrency conclusion is `Inferred`, not `Observed`.

## Change since the previously explained commit

Finding 0353 documented the brain and the sync writer separately and
labelled the lost update as an inference from the absence of a guard.
Finding 0355 closes that inference at the source level by showing the
exact statement boundaries, the sync error handling, and the absence of
any version check. No source head moved; the table in
`specs/revisions.md` is unchanged.

## Next investigation

The next candidate is the mesh transport peer authentication in
`oag-mesh/src/transport.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
which this pass did not re-read. If that is closed, the remaining open
question for this subsystem is whether the lost update is observable in a
two-process run; that would require executing a test, which this
documentation pass does not do, so it stays `Inferred`/`Unknown` here.