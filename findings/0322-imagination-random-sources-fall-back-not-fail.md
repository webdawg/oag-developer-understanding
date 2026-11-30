# 0322 — Imagination random sources fall back instead of failing

Claim `B-0322`: at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`,
a node's contribution source is a pluggable `RandomSource` returning 32 bytes.
The implementations never report failure: hardware and real-data sources fall
back to software randomness, and the mixed source uses one random candidate for
both its selection decision and its fallback value.

## Order of behavior

1. `RandomSource::next(&mut self) -> [u8; 32]` has no error type, so callers
   always receive a contribution value.
2. `SoftwareRandom` calls `oag_crypto::random_bytes_32`.
3. `MixedSource<F>` first draws a random candidate. It maps `candidate[0] / 255`
   to a probability and compares it with `random_probability.clamp(0, 1)`.
   If the candidate falls in the random range, it is returned; otherwise the
   closure `real_data()` is called and its `None` falls back to the same
   candidate.
4. `HardwareRandom` carries only a diagnostic `kind` label and currently
   returns software randomness. Its comment calls it a seam for muon detectors
   or other drivers, not a driver.
5. `DeviceRandom` defaults to `/dev/hwrng`, opens the configured path, and
   `read_exact`s 32 bytes. Any open/read failure—including a short device—falls
   back to `oag_crypto::random_bytes_32`.
6. Tests use `/dev/urandom`, a temporary exact-byte file, and a missing device
   to cover read and fallback paths.

## What is durable, rejected, and left behind

Durable: nothing in this module. The chosen 32 bytes become one contribution in
the request chain; no source identity or provenance is recorded there.

Rejected: nothing by `next`—missing hardware, short reads, and empty real-data
providers are converted into software randomness. The source comments say the
fallback is documented rather than silent, but the shown `next` path emits no
runtime log; the documentation is in the comment and tests.

This is not a beacon: a node can predict its own contribution. The module
explicitly leaves real hardware interfaces and protocol-level definition of
"randomness" unresolved. No source was called.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0322a | Implemented trait and software source | `crates/oag-imagination/src/source.rs:1-28` |
| B-0322b | Implemented mixed selection and fallback | `crates/oag-imagination/src/source.rs:30-63` |
| B-0322c | Implemented hardware seam | `crates/oag-imagination/src/source.rs:65-89` |
| B-0322d | Implemented device read and fallback | `crates/oag-imagination/src/source.rs:91-125` |
| B-0322e | Implemented tests and stated non-beacon boundary | `crates/oag-imagination/src/source.rs:127-196` |
| B-0322f | Unchanged since explained commit | `git diff 7b7dcb8e..73fadb3c -- crates/oag-imagination/src/source.rs` (no output) |

All source locations are at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`.
Verification: source inspection via `git show` and a scoped diff. No source
call or test was run.

## Change since the previously explained commit

`source.rs` is unchanged from
`7b7dcb8eae70b2df2fa1329fdb7b2dd928e76d29` to
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; only scripts differ. Finding 0111
covers source-failure scoring at the engine level; this finding records the
source implementations themselves.

## Next investigation

Trace `oag_imagination::target` resolver inference at the current head: how a
request's JSON target becomes a `Target`, and what local/mocked resolvers do.
