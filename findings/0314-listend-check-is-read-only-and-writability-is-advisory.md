# 0314 — Listend `--check` is read-only; writability is advisory

Claim `B-0314`: at listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`,
`--check` opens the store without mutation, prints its report, and exits before
IPFS setup, carrier binds, generated audio, or startup mirroring. A separate
write probe warns when `--dir` is unwritable but does not stop the daemon.

## Order of behavior

1. `parse_args` implements all flags manually. Unknown flags, missing values,
   and unparsable numbers print usage to stderr and exit `2`; `--version` and
   `--help` print to stdout and exit `0`.
2. `say!`/`complain!` ignore stdout/stderr write errors, so a closed journal
   pipe cannot kill the daemon.
3. With `--dir`, `--check` calls `check_directory`; otherwise the daemon calls
   `with_directory`, which may create/prune the directory. Without `--dir`, an
   in-memory store is created.
4. The load report prints loaded/skipped/evicted counts plus truncation or
   timeout notes. In `--check` mode the process returns before IPFS setup,
   store sharing, carrier binds, generated sounds, or mirror work.
5. Outside check mode, a writable probe creates and removes
   `.oag-listend-write-probe` in `--dir`. Failure prints a note that every
   publish will be refused; the daemon continues serving what it holds.
6. Native, HTTP, and UDP non-loopback binds print an explicit exposure note.
   Signal handlers are registered before the first "listening" line.

## What is durable, rejected, and left behind

Durable: outside check, the probe file is briefly created then removed; a
failed removal is ignored. Check mode leaves the directory unchanged and, by
exiting early, contacts no IPFS node and binds no carrier.

Rejected by the process boundary: invalid arguments (`2`), a store that cannot
be opened (`1`), and a carrier bind failure (`1`). An unwritable store is not a
process rejection; it only makes inbound `accept` writes fail later.

The probe is deliberately behavioral rather than a mode-bit check, because
read-only mounts and ACLs are not visible in permission bits. A daemon on an
unwritable directory can still serve existing audio and generated in-memory
items. No daemon was started.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0314a | Implemented argument parser and output macros | `crates/oag-listend/src/main.rs:22-36`, `38-134` |
| B-0314b | Implemented check/load branch and early return | `crates/oag-listend/src/main.rs:262-323` |
| B-0314c | Implemented writable probe and advisory note | `crates/oag-listend/src/main.rs:176-195`, `302-310` |
| B-0314d | Implemented public-bind notes and signal timing | `crates/oag-listend/src/main.rs:197-203`, `221-261`, `331-370` |
| B-0314e | New since explained commit | `git diff aad2d9b2..b87dcac9 -- crates/oag-listend/src/main.rs` |

All source locations are at listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`.
Verification: source inspection via `git show` and a scoped diff. No daemon,
`--check`, or write probe was run.

## Change since the previously explained commit

At `aad2d9b2cc763239764fa8ba11ec7e871be00e11`, the main binary did not have the
read-only check branch or writable probe. Finding 0153 describes the loader
modes; this finding records the process-level consequences in `main`.

## Next investigation

Trace `oag_listend::mirror_existing_shared` at the current head: what it offers
after carriers are serving, how its budget is consumed, and how CID sidecars
prevent repeat adds.
