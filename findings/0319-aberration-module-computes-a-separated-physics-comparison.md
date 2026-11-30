# 0319 — The aberration module computes a separated physics comparison

Claim `B-0319`: at collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`,
`oag_collisions::aberration` is a standalone experiment about the `SPEC.md`
phrase "the sun is travelling at light speed." It computes secular aberration
drift for circular galactic motion, checks the formula against independent
astronomical controls, and compares measured solar motion with the light-speed
hypothesis. It does not touch `CollisionIndex` or any production inference path.

## Order of behavior

1. Constants define `c`, parsec, Julian year, arcseconds/microarcseconds, AU,
   Earth's orbital speed, the IAU annual aberration constant, CMB temperature
   and dipole amplitude, galactic radius, and measured solar orbital speed.
2. `cmb_dipole_speed()` computes `c * (dipole_amplitude / temperature)` as an
   independent speed estimate from the CMB temperature dipole.
3. `drift(speed, radius)` computes centripetal acceleration `v²/r`, then a
   secular angular drift `a/c`, and reports it in radians/second,
   microarcseconds/year, and degrees/year.
4. `measured_drift()` applies that function to 230 km/s at 8.2 kpc.
   `lightspeed_drift()` applies it to `c` at the same radius.
5. `aberration_constant(speed)` computes `v/c` in arcseconds as a formula
   control; the tests assert Earth's orbital speed reproduces the IAU
   20.49552-arcsecond value.
6. Tests also assert the CMB dipole speed is far below `c`, that measured
   speeds are below `c/100`, that the measured galactic drift lands near 5
   microarcseconds/year, that drift scales as `v²`, and that the light-speed
   hypothesis would produce arcsecond-scale yearly drift.

## What is durable, rejected, and left behind

Durable: pure constants and functions in this module. Nothing is persisted,
indexed, or exposed as collision ranking. The module is compiled alongside the
library but is a separated experiment.

Rejected by the module's tests: the light-speed hypothesis, because the same
formula that reproduces published controls would imply a sky drift orders of
magnitude larger than observed. The tests' numeric ranges are source assertions
here; this documentation repository did not run them.

External citations in the comments (VLBI/Gaia measurements, Fixsen, Planck,
Gravity Collaboration, IAU constants) are Documented intent from the source
repository, not independently verified here. No test or physics calculation
was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0319a | Implemented physical constants and purpose | `crates/oag-collisions/src/aberration.rs:1-73` |
| B-0319b | Implemented drift and CMB calculations | `crates/oag-collisions/src/aberration.rs:75-123` |
| B-0319c | Implemented controls and hypothesis tests | `crates/oag-collisions/src/aberration.rs:125-265` |
| B-0319d | Confirmed separation from production index | `crates/oag-collisions/src/lib.rs:1-27`; finding 0195 |
| B-0319e | Unchanged since explained commit | `git diff dfc8ca95..b19fc44d -- crates/oag-collisions/src/lib.rs crates/oag-collisions/src/aberration.rs` (no output) |

All source locations are at collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`.
Verification: source inspection via `git show` and a scoped diff. No test was
run.

## Change since the previously explained commit

The aberration module is unchanged from
`dfc8ca95ce9641c29dec6bebe1586936b113c883` to
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`. Finding 0195 records its separation;
this finding records what the separated experiment computes and which controls
it asserts.

## Next investigation

Re-fetch and choose the next gap; likely an unexamined imagination module such
as `engine.rs`, `integration.rs`, or `source.rs` at its current head.
