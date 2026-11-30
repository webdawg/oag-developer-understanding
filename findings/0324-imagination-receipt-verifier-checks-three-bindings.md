# 0324 — Imagination's receipt verifier checks three bindings

Claim `B-0324`: at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`,
`target::verify_receipt` checks client nonce, content hash, and server
signature over canonical unsigned receipt bytes with the transfer-receipt
domain. It does not check peer ID/key pairing, receipt hash, or timestamp, and
the built-in `PeerResolver` does not call it.

## Order of behavior

1. `Receipt` has the unsigned base-project fields plus a hex server signature.
2. `verify_receipt(receipt, client_nonce, content, server_public_key)` first
   compares `client_nonce` to the receipt's hex-encoded client nonce.
3. It compares `content_hash` to `oag_crypto::blake3_content_hash(content)`.
4. It canonicalizes the unsigned receipt, decodes the signature as exactly 64
   bytes, and verifies it with
   `OAG:TRANSFER_RECEIPT:v1:` against the caller-provided verifying key.
5. Failures are typed as client-nonce mismatch, content-hash mismatch, bad
   signature encoding, bad signature, JSON/internal errors, or hex errors.
6. `HttpPeerFetcher::fetch_with_receipt` parses `x-oag-transfer-receipt` into a
   `Receipt` and returns it with body bytes; plain `fetch` drops the receipt.
   `PeerResolver` uses plain `fetch` and returns peer/CID/length/body JSON.
7. A source-wide search finds `verify_receipt` used only in its tests, not by
   `PeerResolver` or any resolver path.

## What is durable, rejected, and left behind

Durable: nothing from verification. A caller that invokes it gets `Ok(())` or a
typed error; no graph row or local state changes.

Rejected: nonce mismatch, hash mismatch, invalid signature encoding, signature
failure, canonicalization failure, and malformed hex. Not rejected by this
function: a receipt whose `server_peer_id` does not match the supplied key, a
receipt whose `receipt_hash` is inconsistent with the two nonces and content
hash, and a receipt with an implausible `served_at`. Those checks exist in the
core transfer verifier but are not shown here.

The module comment says the receipt is "verified here rather than trusted";
the executable scope is the three checks above, and the built-in peer resolver
does not invoke them at all. No fetch or verification was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0324a | Implemented receipt structs and error type | `crates/oag-imagination/src/target.rs:288-324` |
| B-0324b | Implemented three verifier checks | `crates/oag-imagination/src/target.rs:326-354` |
| B-0324c | Implemented peer fetch and header parsing | `crates/oag-imagination/src/target.rs:461-514` |
| B-0324d | Implemented PeerResolver use of plain fetch | `crates/oag-imagination/src/target.rs:378-415` |
| B-0324e | Confirmed verifier non-use | `git grep -n 'verify_receipt' origin/master -- crates` (tests only) |
| B-0324f | Unchanged since explained commit | `git diff 7b7dcb8e..73fadb3c -- crates/oag-imagination/src/target.rs` (no output) |

All source locations are at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`.
Verification: source inspection via `git show`, `git grep`, and a scoped diff.
No request or verification was run.

## Change since the previously explained commit

`target.rs` is unchanged from
`7b7dcb8eae70b2df2fa1329fdb7b2dd928e76d29` to
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; only scripts differ. Finding 0323
records the resolver seam; this finding records the receipt verifier's exact
scope and non-use.

## Next investigation

Re-fetch and choose the next largest gap; imagination's `datapad` and `socket`
carriers have remaining unexamined seams at the current head.
