# 0410 — Full file gather: 32-way fan-out, first-error return, and the datapad handoff

**Claim.** `gather_file_with` fans out one `PadRequest { pad_id: String::new() }`
per node over a shared `Arc<dyn Transport>`, with at most
`MAX_CONCURRENT_GATHERS = 32` tasks in flight via a `Semaphore` and a
`JoinSet`. Each task acquires a permit, sends the empty-pad-id request, and
returns the response; the collector loops over `join_next`, maps a task join
error or transport error to `DataPadError::Transport`, requires every
response to be `Message::PadResponse` (anything else is `NotAPad`), and
pushes the pad. Only after all tasks complete does it call
`datapad::gather(manifest, &pads)` (manifest `pad_ids` -> shards, with the
`CountMismatch { actual: index }` behavior from 0405) and then
`datapad::reconstruct(manifest, shards)` (count/order/hash errors from 0405).
Any error returns immediately; the `JoinSet` is dropped with the remaining
tasks, so the result is all-or-nothing and the reported error is the first
failing completion observed, not necessarily the lowest-index node. The pads
vector is in completion order, but `datapad::gather` selects by pad ID, so
that order does not matter. The function does not put manifest pad IDs in the
requests (the server ignores them and returns the local pad), does not
deduplicate nodes, does not cap the total number of nodes (only concurrency),
and does not set an outer gather timeout. Extra nodes/pads are ignored by
`datapad::gather`; missing pads cause `CountMismatch`. `gather_file` is the
same path with `TcpTransport`.

## Why it matters

A developer needs to know how a 1,000-pad file gather stays bounded, what
happens when one peer is slow, dead, wrong, or returns a non-pad, which error
wins when several fail, whether a partial file can escape, and how the
manifest's pad IDs are restored after the fan-out. The key points are the
32-way semaphore (concurrency, not total work), the empty-pad-id request
(which relies on the server returning the local pad and `datapad::gather`
selecting by manifest ID), the immediate `NotAPad`/error returns, the
completion-order collection, and the two-stage datapad validation. The
function does not write a partial file; it returns the reconstructed bytes or
an error. The early return and `JoinSet` drop are the failure leaves: the
remaining tasks are abandoned, and any network side effects already performed
are not rolled back by this function.

## The fan-out

`MAX_CONCURRENT_GATHERS` is `32` (`socket.rs:552-559`). The comment says a
file split across the default 1,000 pads would otherwise cost a thousand
sequential round-trips; the gather is all-or-nothing because `datapad::gather`
needs every shard, so fan-out is the only lever, and the cap bounds how many
peers are asked at once so a large manifest does not mean a thousand
simultaneous connections.

`gather_file_with` (`socket.rs:566-607`):

1. Creates `Semaphore::new(MAX_CONCURRENT_GATHERS)` in an `Arc`.
2. Creates a `JoinSet`.
3. For each `node` in `nodes`, clones the `Arc<dyn Transport>`, the node
   string, and the semaphore `Arc`, and spawns a task that:
   - acquires a permit (`semaphore.acquire().await`), mapping a semaphore
     error to `DataPadError::Transport(e.to_string())`;
   - sends `Message::PadRequest(PadRequest { pad_id: String::new() })` to the
     node, mapping a transport error to `DataPadError::Transport(e.to_string())`;
   - returns the response `Message`.
4. Creates `pads` with `Vec::with_capacity(nodes.len())` (an allocation hint;
   the final order is completion order, not manifest order).
5. Loops `while let Some(result) = handles.join_next().await`:
   - `result` is `Result<Result<Message, DataPadError>, JoinError>`. The
     outer `map_err(|e| DataPadError::Transport(e.to_string()))?` maps a
     task panic/join failure to `Transport`; the inner `?` propagates the
     task's `DataPadError` (transport or semaphore) unchanged.
   - If the message is `Message::PadResponse(pad)`, push it.
   - Any other message (`Request`, `PadResponse` variant differences, etc.)
     returns `Err(DataPadError::NotAPad)` immediately.
6. After the loop, calls `datapad::gather(manifest, &pads)?`; this returns
   shards in manifest order or a `CountMismatch` for a missing pad/pad
   without a shard (the `actual` is the manifest index, per 0405).
7. Calls `datapad::reconstruct(manifest, shards)?`; this returns
   `CountMismatch` if the shard count differs, `OutOfOrder` for a gap/
   duplicate index after sorting, or `HashMismatch` if the blake3 hash does
   not match `file_id` (0405).
8. Returns the reconstructed bytes.

The function does not use the manifest's `pad_ids` in the outgoing
`PadRequest`; it sends an empty `pad_id` to every node. The server's
`serve_on_with_limits` ignores the requested `pad_id` and returns the node's
local data pad (0401); `datapad::gather` then maps the manifest's
`pad_ids` to the collected pads by `pad_id`. That is why the empty request is
the current protocol: the carrier asks every node for its local pad, and the
manifest selects.

## Error mapping and ordering

| Source | Result |
| --- | --- |
| `Semaphore::acquire` error | `DataPadError::Transport(e.to_string())` |
| `Transport::send` error | `DataPadError::Transport(e.to_string())` |
| `JoinSet` task join/panic error | `DataPadError::Transport(e.to_string())` |
| Response is not `Message::PadResponse` | `DataPadError::NotAPad` |
| Missing pad or pad with no shard in `datapad::gather` | `CountMismatch { declared: manifest.shard_count, actual: manifest index }` |
| `datapad::reconstruct` shard count mismatch | `CountMismatch { declared: manifest.shard_count, actual: shards.len() }` |
| Reconstruct gap/duplicate index | `OutOfOrder { index, expected }` |
| Reconstruct hash mismatch | `HashMismatch` |

The pads vector is in completion order. `datapad::gather` builds a
`pad_id` -> `DataPad` map and walks `manifest.pad_ids`, so the completion
order does not affect the shard order; the manifest order is restored. The
`Vec::with_capacity(nodes.len())` is only a capacity hint.

The loop returns on the first error it observes. `join_next` yields tasks in
completion order, so the reported error is the first failing completion, not
necessarily the first spawned or lowest-index node. If several tasks fail,
the others are still running when the early return happens; the `JoinSet`
is dropped at function exit. Tokio's `JoinSet` drop aborts its tasks
(Inferred from the Tokio API; the source does not comment on the abort). The
already-completed pads in `pads` are discarded with the local vector; no
partial file is returned. The transport calls already made are not rolled
back by this function; if a carrier has side effects (logging, caching,
publishing), they are outside the datapad/gather contract.

There is no deduplication of `nodes`. Duplicate node entries create duplicate
tasks and duplicate pad responses; `datapad::gather` maps by `pad_id`, so
duplicate node entries are usually redundant rather than incorrect, unless
the manifest itself references duplicate pad IDs (then the same shard can be
gathered twice and the reconstruct order/count checks may fail). The
function does not require `nodes.len() == manifest.pad_ids.len()`; extra
nodes' pads are ignored by `gather`, and missing pads cause `CountMismatch`.
The semaphore bounds concurrency, not the total number of tasks: a manifest
with N nodes spawns N tasks (at most 32 in flight). There is no outer
gather timeout; any timeout must come from the transport. The function does
not use `manifest.shard_size` or validate the manifest's `shard_count`
against `pad_ids.len()` before the fan-out; the datapad functions do the
relevant checks after collection.

## What is durable, rejected, and left behind

The gather is a pure read/collection operation in the datapad layer: it sends
requests, collects pads, and returns bytes or an error. It does not write the
file, the manifest, the pads, or any graph state. The only side effects are
the network sends already performed; a failed early return discards the
collected pads and abandons the remaining tasks. The caller owns the output
bytes and the manifest; the function does not persist either. The semaphore
and JoinSet are local and drop with the call. The function does not cache
pads or reuse them across gathers.

Rejected: a transport failure, a join/panic, a semaphore acquisition failure,
a non-pad response, a missing pad/missing shard, a shard count mismatch, an
out-of-order/duplicate shard index, or a hash mismatch all return the
corresponding `DataPadError` and no bytes. The function does not retry a
failed node, does not substitute another node for a missing pad, and does not
fill a missing shard with an empty guess. The datapad layer is explicitly
not erasure coding and not redundant (0405); a missing shard is an error.
The function does not validate the manifest before fanning out; the task
count is `nodes.len()`, not the manifest's pad count, so a malformed manifest
does not change the fan-out size but can cause a datapad error after
collection rather than a pre-flight rejection. The function does not enforce an upper
bound on the number of nodes or the total task count; `MAX_CONCURRENT_GATHERS`
bounds only in-flight sends.

The socket tests documented in 0401 cover a two-node gather and a
custom-transport gather; they were not audited for every error mapping in
this table (for example, a task panic, a semaphore acquisition failure, or a
manifest with duplicate pad IDs). Those are code-path/Unknown items, not
executed results.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0410a | `MAX_CONCURRENT_GATHERS`, `gather_file`, and the full `gather_file_with` fan-out/semaphore/JoinSet/response matching/datapad handoff | `socket.rs:552-607` |
| B-0410b | The datapad gather/reconstruct error semantics used by the handoff | finding 0405, `datapad.rs:111-149` |
| B-0410c | The server's local-pad response to an empty `pad_id` and the TCP dispatch context | finding 0401, `socket.rs:536-548` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep`. No gather, transport, node, test, server, or client was
run. The source tests are inspected, not executed. The imagination head is
unchanged from 0409.

## Labels

- **Implemented:** the 32-permit semaphore, the one-task-per-node spawn, the
  empty-pad-id `PadRequest`, the join/transport/semaphore error mapping, the
  `PadResponse`-only acceptance, the completion-order collection, the
  `datapad::gather`/`reconstruct` handoff, and the all-or-nothing early
  returns. The source tests' assertions are Documented
  intent/recorded results, not executed here.
- **Documented intent / recorded experiment result:** the comments about the
  1,000 sequential round-trips, the all-or-nothing requirement, the 32-way
  cap, the manifest-order restoration by `datapad::gather`, and the source
  tests' expectations.
- **Inferred:** that the early return drops the `JoinSet` and aborts the
  remaining tasks (Tokio `JoinSet` drop behavior, not a source comment); that
  the reported error is the first failing completion rather than a
  deterministic lowest-index error; that duplicate node entries are usually
  redundant rather than incorrect; and that the empty `pad_id` is the
  intended request protocol for this gather.
- **Unknown:** whether the caller expects a specific error precedence when
  multiple nodes fail; whether duplicate nodes or manifest pad IDs should be
  rejected; whether an outer gather timeout or a total-node cap is intended;
  whether the transport-level timeouts are sufficient for a 1,000-pad gather;
  and whether the empty-pad-id request should be replaced by a
  specific-pad request. The finding does not propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0409. 0410 documents the full gather fan-out/error mapping
named by 0409's next investigation and does not supersede 0401-0409.

## Next investigation

Named next file/symbol: the `integration.rs` Reticulum/IPFS wiring (the
adapter/integration between the imagination engine and the Reticulum or IPFS
carriers), or the production wiring that calls `NodeAdapter::load` and
`serve`/`gather_file` together. The full gather is closed; the next mechanism
is the integration wiring or the production composition.