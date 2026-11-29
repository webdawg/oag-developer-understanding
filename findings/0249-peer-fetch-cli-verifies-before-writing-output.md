# 0249 — `peer fetch` verifies before writing its output file

Claim `B-0249`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag peer fetch` is a one-round-trip CLI client for the OAG transfer protocol.
It opens the caller's own graph to obtain identity and storage, sends one
signed request to the named peer with an operator-selected relay budget, and
writes an optional output file only after the response body and receipt pass
verification and the caller's local transfer record completes.

## Order of behavior

1. The `Fetch` subcommand takes `address`, `server_peer_id`, and `cid`; `--out`
   is optional, `--max-hops` defaults to `8`, and `--data-dir` defaults to
   `./data`.
2. `peer_fetch` parses `expected_server_peer_id` first. An unparseable value
   fails before any graph or network work.
3. It calls `open_graph(data_dir)`, which creates the data directory, loads or
   generates `identity.key`, opens/migrates `oag.sqlite`, and yields the local
   `PeerIdentity`.
4. It builds a `reqwest` client with a 10-second connect timeout and a 120-second
   total request timeout, then calls `fetch_and_verify` with an empty initial
   relay path.
5. `fetch_and_verify` makes a fresh 32-byte client nonce, signs a canonical
   transfer request, posts it to `<address>/oag/transfer/v1/fetch`, requires a
   success status, reads the receipt from `x-oag-transfer-receipt`, and reads
   the full response body before computing BLAKE3 and verifying the receipt.
   It checks receipt content hash, CID, client nonce, server key/ID pairing,
   signature, clock skew, and mutual receipt hash, plus that the signing server
   is exactly the expected peer ID.
6. Only after those checks does it call `record_transfer` as the client side.
   `peer_fetch` then writes `--out` if supplied and prints verification result,
   hashes, server peer ID, and byte count.

## What is durable, rejected, and left behind

Durable on success: the caller's local graph gets a `sent_to` assertion and
`service_receipt` evidence row (finding 0231), and the verified bytes are
written to `--out` if that flag was given. Without `--out`, only the graph write
and printed summary remain.

Rejected: an invalid expected peer ID, any non-success HTTP response, a missing
or malformed receipt header, body hash mismatch, receipt mismatch, wrong server
identity, stale timestamp, or graph write failure. Those failures occur before
the CLI's `std::fs::write`, so this function does not overwrite an output file
on a failed fetch. The transport timeouts bound waiting; they do not impose a
response-size cap, and the whole body is accumulated before verification
(findings 0068 and 0070).

Even a failed transfer leaves the data directory, `identity.key`, and migrated
SQLite file created by `open_graph`. A failure inside `record_transfer` may
leave a partial local graph write; this source does not show its atomicity, so
that detail is `Unknown`. No command was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0249a | Implemented CLI arguments and dispatch | `crates/oag-cli/src/main.rs:585-606`, `721-723` |
| B-0249b | Implemented CLI sequence and output | `crates/oag-cli/src/commands.rs:85-139` |
| B-0249c | Implemented local identity/storage side effect | `crates/oag-cli/src/commands.rs:8-13` |
| B-0249d | Implemented client timeouts | `crates/oag-api/src/state.rs:14`, `19`; `crates/oag-cli/src/commands.rs:105-110` |
| B-0249e | Implemented fetch, verification, and client record | `crates/oag-api/src/transfer.rs:417-510` |
| B-0249f | Added timeout since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-cli/src/commands.rs`, hunk at old line 102 |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No CLI
command, HTTP request, or graph write was executed.

## Change since the previously explained commit

`peer_fetch` previously used `reqwest::Client::new()`. The current code builds a
client with the shared peer-to-peer connect and total-request timeouts. The
argument shape, verification order, and output behavior are otherwise
unchanged. Findings 0068 and 0069 still hold: the body is read in full before
verification and neither the client nor the server sets a transfer-specific
byte cap.

## Next investigation

Trace `oag_cli::commands::gateway_query` at the current head: how the manually
invoked gateway command resolves configured peers, whether it writes graph
state, and how its output differs from the REST gateway endpoint.
