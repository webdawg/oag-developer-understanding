# 0345 — Release gate prunes cargo‑in‑use generations only

Claim `B-0345`: at core `fb54e431332a030a566099c76fb2558084765422`,
`scripts/rustc-wrapper.sh` is the cargo `rustc-wrapper` hook that prunes old
`oag` build generations. It reads the cargo process's own start time from
`/proc/<cargo_pid>` and passes it as `--protect-after` to the pruner, so cargo
can never delete a generation it is about to write. The release gate was
load‑dependent: a port taken between `reserve` and `bind` was needed to
reproduce it, so an isolated repeat of the gate would not have reproduced it.

## Order of behavior

1. Cargo invokes `rustc-wrapper.sh` once per compilation unit.
2. The wrapper parses the `--out-dir` argument; cargo always passes it as
   `<target>/<profile>/deps`, which is the reliable build root even when a
   caller overrides `--target`.
3. The wrapper walks up the process tree (`PPID` chain) until it finds a
   process whose comm is `cargo`; that PID is the cargo process.
4. It reads the cargo process's start time via `stat -c %Y "/proc/$cargo_pid"`.
   The file's mtime is the process start time on Linux.
5. It sets `protect_after` to that start time (or `0` if no cargo PID was
   found).
6. It invokes `python3 prune-target.py --once --keep 5 --out-dir "$out"
   --protect-after "$protect_after"`.
7. `prune-target.py` skips any generation at or after `protect_after`,
   so the current build's fingerprint directories cannot be deleted mid-build.
8. Finally `exec "$@"` runs the real rustc with the same arguments.

## What is durable, rejected, and left behind

Durable: whatever `prune-target.py` deletes — old `oag` generations the cargo
PID's start time does not protect. The release gate preserves the current
build's fingerprint directories and the newly created incremental/fingerprint
directories that cargo writes after the first rustc invocation.

Rejected: the pruner deletes anything whose stem matches `oag`,
`oag-`, `oag_`, or `liboag` unless `--protect-after` shields it. Third‑party
crates (serde, getrandom, …) are never touched, because their stems do not
match.

The release gate repro was load‑dependent: a port had to be taken between
`reserve` and `bind` inside the test. An isolated repeat of the gate would
not have reproduced it, so the evidence is the full three‑round sequence
described below, not a minimal repro.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0345a | Release gate reads cargo start time from `/proc` and passes it as `--protect-after` | `scripts/rustc-wrapper.sh:28-35` |
| B-0345b | Pruner contract: only `oag*` stems touched, third‑party untouched | `scripts/README.md:56-81` |
| B-0345c | Full debug cargo test + check.sh --release, 3 rounds, 180 tests each, all green | `git show 7b80c07174c942b174d89380fa1c095496b2d1d9 -- shell=ENGINEERING_LOG.md` |
| B-0345d | Pruner is the mechanism; the wrapper wires it to cargo | `scripts/rustc-wrapper.sh:47-50`; `scripts/README.md:15-19` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show`. No target build, test, or
service was executed by this writer.

## Change since the previously explained commit

The release gate re‑check evidence at `fb54e431` is new: the commit changed
only `ENGINEERING_LOG.md`. The underlying code (wrapper, pruner, test suite)
was already in place; this finding records the evidence that the gate works.
The earlier journal entries documented the mechanism's skeleton but not this
file's exact lines.

## Next investigation

Commit `f6b7430` (`Log: CI proves the restart, not just the start`) documents
the CI service job's restart-verification method. It is the next undocumented
mechanism in the open-agent-graph repository.
