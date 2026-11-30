# 0323 — Imagination targets are inferred, then pluggably resolved

Claim `B-0323`: at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`,
a request's JSON target is converted to a typed `Target` by prefix inference,
then offered to an async `Resolver`. Returning `None` means "route onward";
there is no target validation beyond the inference prefixes and no resolver is
required to honor the inferred kind.

## Order of behavior

1. `Target::infer` maps strings beginning `http://`/`https://` to `Url`,
   `Qm`/`bafy`/`bafk` to `Cid`, and `oagp_` to `Peer`. Other strings become
   `Query`; all other JSON values become `Other`.
2. `Engine::handle` calls the resolver with the inferred target and the
   request payload. An `Some(value)` answer is stored on the request and the
   dream is recorded.
3. `LocalResolver` answers `Store` or `Query` only when an exact key is in its
   map. It ignores payload and other target kinds.
4. `CompositeResolver` tries resolvers in insertion order and returns the
   first `Some`. All returning `None` leaves the request routable.
5. `UrlResolver` handles only `Target::Url`: a GET failure or body read failure
   becomes `None`; an HTTP error status becomes a JSON answer with that status
   and null body; a success becomes status plus text body.
6. `CidResolver` handles only `Target::Cid` through a `CidFetcher`. The built-in
   `HttpGatewayFetcher` GETs `<gateway>/ipfs/<cid>` and returns bytes on success
   or `None` on transport/non-success failure.
7. `FnResolver` adapts a synchronous closure, primarily for tests and simple
   cases.

## What is durable, rejected, and left behind

Durable from resolution: the answer JSON on the request and, if the node
answered, the bounded dream-log entry. Resolvers themselves keep only their own
local maps/clients.

Rejected silently: transport failures and non-success gateway fetches become
`None`, so the engine routes onward. A mismatched target kind is also `None`.
A prefix-inferred `Cid` is not parsed or validated here; a bogus `Qm...` string
is passed to the fetcher as-is.

The inference is convenience, not trust: a resolver may ignore the inferred
variant. No resolver, URL, or CID fetch was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0323a | Implemented target enum and prefix inference | `crates/oag-imagination/src/target.rs:1-55` |
| B-0323b | Implemented resolver trait and engine call | `crates/oag-imagination/src/target.rs:57-64`; `crates/oag-imagination/src/engine.rs:517-534` |
| B-0323c | Implemented local/composite resolvers | `crates/oag-imagination/src/target.rs:66-136` |
| B-0323d | Implemented URL/CID resolvers and gateway fetcher | `crates/oag-imagination/src/target.rs:138-286`; finding 0155 |
| B-0323e | Implemented closure resolver | `crates/oag-imagination/src/target.rs:182-203` |
| B-0323f | Unchanged since explained commit | `git diff 7b7dcb8e..73fadb3c -- crates/oag-imagination/src/target.rs` (no output) |

All source locations are at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`.
Verification: source inspection via `git show` and a scoped diff. No request was
sent.

## Change since the previously explained commit

`target.rs` is unchanged from
`7b7dcb8eae70b2df2fa1329fdb7b2dd928e76d29` to
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; only scripts differ. Finding 0155
records the plain HTTP GET; this finding records the typed inference and
resolver selection around it.

## Next investigation

Trace `oag_imagination::target::verify_receipt` at the current head: domain,
nonce binding, content hash binding, and how its verification result is used by
the imagination layer.
