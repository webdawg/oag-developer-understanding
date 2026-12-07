# 0406 — Contribution randomness sources: the mixed-source 256-bin choice, the device fallback, and the default software path

**Claim.** `Engine::handle` draws each contribution's 32-byte value from a
`RandomSource` held in the engine; the source does not affect routing or the
pad directly, only the contribution value that is chained into the request.
The default is `SoftwareRandom` (`oag_crypto::random_bytes_32`), used by
`Engine::new` and by `NodeAdapter::load`. `MixedSource<F>` is a
caller-supplied mix: it always draws a software candidate, uses only
`candidate[0] as f32 / 255.0` and a strict `<` against the clamped
`random_probability` to choose between that candidate and a `real_data`
closure, and falls back to the candidate when the closure returns `None`.
The choice is a 256-bin approximation, not an exact probability: at
`random_probability = 1.0`, the 255 first-byte value still takes the real-data
branch; at `0.0`, it always asks for real data (or falls back). The closure
is called only in the real-data branch, and the source always consumes one
software draw. `HardwareRandom` is a placeholder that always falls back to
software; `DeviceRandom` reads exactly 32 bytes from a path (default
`/dev/hwrng`) and falls back to software on any open/read/short-read failure,
with no logging or retry. The mixed/hardware/device sources are exported and
tested, but the default node construction in the inspected source uses
`SoftwareRandom`; the convergence example uses a custom `CounterSource`. The
sources are a seam for real data or hardware, not a replacement for the
pad-learning path.

## Why it matters

A developer needs to know what fills a contribution's 32-byte value, how the
mixed source chooses between randomness and real data, why its "probability"
is approximate, what happens when real data is unavailable or the device is
missing, and which source the default node actually uses. The mixed source
is a seam, not the default: `NodeAdapter::load` and `Engine::new` use
`SoftwareRandom`, so the "sometimes real data" behavior is available only if
a caller constructs `Engine::with_source` with a `MixedSource` (or another
source). The device source is a seam for a hardware driver, not a working
`/dev/hwrng` integration; it falls back silently in code (the comment says
the fallback is documented, not logged). The source's output is the
contribution value; the pad is learned by `observe_hop`, not by the source.

## The trait and the engine's use

`RandomSource` (`source.rs:15-18`) is a public trait requiring `Debug` with one
method, `fn next(&mut self) -> [u8; 32]`. It is not `Send + Sync` in the trait
definition; the engine requires more:
`Engine.source` is `Box<dyn RandomSource + Send + Sync>` (`engine.rs:449-452`),
and `Engine::with_source` takes that boxed trait object (`:474-499`). A
concrete source therefore must be `Debug + Send + Sync` to be stored in the
engine. The `MixedSource<F>` implementation has no `Send + Sync` bound itself
(`source.rs:50-63`); the closure `F: FnMut() -> Option<[u8; 32]>` must be
`Send + Sync` for the box to coerce. The `Engine` is `Debug` when the source
is `Debug`; the mixed source implements `Debug` manually and omits the
closure (`:41-48`).

`Engine::handle` (`engine.rs:517-528`) calls `self.source.next()` once at the
start, before the resolver, and uses the returned `[u8; 32]` as the
contribution's `value` (hex-encoded in the `Contribution` at `:524-528`). The
`previous` chain value is computed from the last existing contribution or
`genesis_previous()` (`:518-528`). The source is not consulted for routing,
the pad, or the answer; the pad is changed by `observe_hop` (`:571-584`), not
by the source. The source is per-engine and is mutated by `handle` (`&mut self`),
so a stateful source such as the example's counter advances once per
contribution. The source does not know whether the value is random or real
data; it only supplies 32 bytes.

## `SoftwareRandom` and the default path

`SoftwareRandom` (`source.rs:20-28`) is a unit struct whose `next` returns
`oag_crypto::random_bytes_32()`. It is the default for `Engine::new`
(`engine.rs:468-471`) and for `NodeAdapter::load` (`node.rs:62-67`), which
builds the engine with `Box::new(SoftwareRandom)`. The test
`software_randomness_is_32_bytes` (`:131-137`) calls it twice and asserts the
two values differ; that is a test of the source, not a cryptographic
guarantee. The default node path therefore contributes software randomness
unless a caller explicitly constructs a different source.

## `MixedSource<F>`: the mix and its 256-bin choice

`MixedSource<F>` (`source.rs:30-63`) has a public `random_probability: f32`
and a public `real_data: F`, where
`F: FnMut() -> Option<[u8; 32]>`. The `RandomSource` implementation
(`fn next`) does, in order:

1. Draw `candidate = oag_crypto::random_bytes_32()` unconditionally.
2. Compute `p = candidate[0] as f32 / 255.0`. Only the first byte of the
   candidate controls the branch; the other 31 bytes are not used for the
   decision.
3. Clamp `random_probability` to `0.0..=1.0` and test `p < threshold`.
4. If the test is true, return `candidate` (the software random value).
5. If false, call `(self.real_data)()`; if it returns `Some(value)`, return
   that value; if it returns `None`, return `candidate` (the fallback).

The comment (`:31-34`) says "With probability `random_probability` it returns
software randomness; otherwise it asks `real_data` for a value, falling back
to randomness if the provider has none." The implementation is a 256-bin
approximation of that sentence because `p` can only take the 256 values
`0/255, 1/255, ..., 255/255` and the comparison is strict `<`. The effective
random probability is the number of first-byte values whose `p` is below the
clamped threshold, divided by 256. Consequences:

- At `random_probability = 0.0`, `p < 0.0` is false for every `p`, so the
  source always calls `real_data` (or falls back to the candidate if the
  closure returns `None`). The test `a_mixed_source_can_pass_real_data`
  (`:139-146`) uses `0.0` and a closure returning `[7u8; 32]`, so it always
  gets the real value.
- At `random_probability = 1.0`, `p < 1.0` is false only when
  `candidate[0] == 255` (p = 1.0); the other 255 first-byte values return
  the candidate. So there is a 1/256 chance of taking the real-data branch
  even at "always random." The implementation does not special-case 1.0.
- For an intermediate threshold, the count is the number of first-byte values
  below it; the result is quantized to 1/256 steps, and the strict `<` can
  put a boundary value on the real-data side. The exact probability is not
  `random_probability` in general; the comment's wording is the intent, and
  the code is the 256-bin approximation.
- The candidate is drawn even when the real-data branch is taken, and it is
  the fallback if `real_data` returns `None`. A source that takes the
  real-data branch consumes one software draw plus whatever the closure
  costs, not zero software draws. The closure is not called on the random
  branch.
- The probability is clamped at use, not at construction; the field is
  public. A value outside `0.0..=1.0` behaves as 0.0 or 1.0. A NaN is not
  normalized by `f32::clamp`; `p < NaN` is false, so a NaN probability
  would take the real-data branch (or fall back). That is an edge case of
  the public field, not a checked invariant.
- The manual `Debug` prints `random_probability` and
  `finish_non_exhaustive`; the closure is not printed. The `real_data`
  closure is caller-supplied and uninterpreted; the source does not know
  whether the 32 bytes are meaningful data or just another value.

The source tests: `a_mixed_source_can_pass_real_data` (`:139-146`) uses
probability 0.0 and a fixed real value; `a_mixed_source_falls_back_when_real_data_is_empty`
(`:148-156`) uses probability 0.0 and `None`, and ignores the result but
exercises the fallback. These are source tests, inspected not executed.

## `HardwareRandom` and `DeviceRandom`: the hardware seams

`HardwareRandom` (`source.rs:65-89`) is a placeholder with a public `kind:
String` label (default `"unconfigured"`). Its `next` always returns
`oag_crypto::random_bytes_32()`; the comment says the hardware interface is
still to be figured out and a driver replaces `next` with a hardware read.
The `kind` is for logging/diagnostics and is not used by the fallback. It
implements `Default` and `Debug`; it is a seam, not a hardware driver.

`DeviceRandom` (`source.rs:91-125`) is a hardware source backed by a byte
device: the default path is `/dev/hwrng` (`:102-106`), and `new(path)`
accepts any path (`:108-112`). Its `next` (`:114-125`) does:

1. Create a 32-byte output array initialized to zeros.
2. Try `std::fs::File::open(&self.path)`.
3. If the open succeeds, try `read_exact(&mut out)`. If both succeed, return
   the 32 bytes.
4. If the open fails, the read fails, or the read is short (fewer than 32
   bytes), return `oag_crypto::random_bytes_32()` as the fallback.

It does not distinguish a missing device from a permission error from a short
read; all fall back. It does not retry, does not return an error, and does not
log the fallback in the inspected code. The source comment says "the fallback
is documented rather than silent" (`:94-96`); the documentation is the source
comment, not a log call. The test `a_device_source_reads_the_device_or_falls_back`
(`:164-174`) uses `/dev/urandom` and a missing path; the test
`a_device_source_reads_exactly_the_device_bytes` (`:176-196`) writes 32 bytes
to a temp file and expects them, then writes 4 bytes and expects a 32-byte
value that is not all zeros (the fallback). The `DeviceRandom` is `Clone`,
`Debug`, and has a `Default` path; it is exported from `lib.rs:43`.

The `DeviceRandom` is the first real implementation of the hardware seam; the
`HardwareRandom` is the placeholder. Neither is used by `NodeAdapter::load` or
`Engine::new` in the inspected source. The `MixedSource` is also not used by
the default node construction; the convergence example defines its own
`CounterSource` (`examples/convergence.rs:39-52`) and passes it to
`Engine::with_source` (`:65-70`) so a run is reproducible. The exported
sources are available to a caller, but the default production path is
software randomness.

## What is durable, rejected, and left behind

The source is stateless except for the caller's closure or a stateful
implementation; the engine owns it and mutates it per contribution. There is
no persistence of the source state or of the choice between random and real
data. The contribution value is stored in the request/contribution chain
(hex-encoded), so the source's output is durable only as part of that chain
while the request exists; the source itself is not. A `MixedSource` with a
fallback never fails: if `real_data` returns `None`, the candidate is used.
A `DeviceRandom` never fails the engine: any device/read error falls back to
software randomness. A `HardwareRandom` never uses hardware in the inspected
code. The source does not validate the real-data value's meaning or length;
it is a 32-byte array by type, and the closure is trusted to supply one. The
source's output is not authenticated as random or real; the chain value
hashes it, but nothing labels it. The `MixedSource` probability is an
approximation, not a guarantee; a caller relying on an exact rate should not
use it without measuring. The default software path is the only one used by
the inspected node construction.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0406a | `RandomSource`, `SoftwareRandom`, `MixedSource`, `HardwareRandom`, `DeviceRandom`, the mixed-source implementation, and the source tests | `source.rs:15-196` |
| B-0406b | The engine's source field, `with_source`/`new`, the `handle` contribution draw, and the default `SoftwareRandom` construction | `engine.rs:449-499, 517-528` |
| B-0406c | The node adapter's `SoftwareRandom`, the convergence example's `CounterSource` and `with_source`, and the public export | `node.rs:62-67`, `examples/convergence.rs:39-70`, `lib.rs:43` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep`. No source, engine, example, test, server, or client was
run. The source tests are inspected, not executed. The imagination head is
unchanged from 0405.

## Labels

- **Implemented:** the `RandomSource` trait; `SoftwareRandom`;
  `MixedSource`'s draw/decision/real-data/fallback logic and its 256-bin
  quantization; the manual `Debug`; `HardwareRandom`'s software fallback;
  `DeviceRandom`'s 32-byte read/open/short-read fallback and default path;
  the engine's source field and `handle` draw; the default `SoftwareRandom`
  in `Engine::new`/`NodeAdapter::load`; the public exports. The source
  tests' assertions are Documented intent/recorded results, not executed
  here.
- **Documented intent / recorded experiment result:** the module comments
  about the pluggable source, the mixed source's "sometimes real data"
  intent, the hardware placeholder/fallback comments, the device fallback
  being "documented rather than silent," and the source tests' expectations.
- **Inferred:** that the mixed source's effective probability is the
  256-bin count described here; that the NaN case takes the real-data branch
  (from `f32` comparison semantics and the unvalidated public field); that
  the device fallback being unlogged is a scope/implementation choice rather
  than an intentional silent failure; and that the mixed/hardware/device
  sources are seams rather than the default production path.
- **Unknown:** whether a caller is intended to use `MixedSource` or
  `DeviceRandom` in production; whether the mixed-source probability should
  be exact rather than quantized; whether the device fallback should log or
  retry; whether `HardwareRandom`'s `kind` should drive a real driver; and
  whether the source state (or the random/real choice) should be persisted.
  The finding does not propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0405. 0406 documents the contribution randomness source that
0405's next investigation named; it does not supersede 0401-0405.

## Next investigation

Named next file/symbol: the pad-learning path
`Engine::observe_hop`/`reinforce`/`hop_answered_gain`/`hop_failed_penalty`/
`HOP_STEP`/`PAD_FLOOR_FRAC` in `engine.rs` (and the convergence example's
measurement), especially how the multiplicative update, normalization, and
floor bound recovery. The source/randomness gap is closed; the next mechanism
is how the pad learns from `HopOutcome` and how the floor bounds
unlearning.