# Phase 1.1-a spec pack v2.2

Status: approved 2026-09-17. Chapter A complete (`p11a-baseline-v1`); Chapter B in
progress. C and the far roadmap are unreleased. No learning runs.

Every chapter uses [hardware-profile-v0](../hardware-profile-v0.md). Starting commits:
robot-code `d5bda62`, sim-server `5dd6daa`; branch `dev-phase-1.1-a`.
Shorthand: R = robot-code, S = sim-server, D = docs.

One mechanism does not mean one actuator: the profile lists mechanism counts and
actuator counts separately. v2.2 also fixes the feeder timing (350-ms pulse + 100-ms
post-pulse delay, not 500 ms), motor zero-power behavior, live shooter tuning, intake
power .8 while shooting, the optional Limelight and the Pinpoint pod-axis mapping.
Planned declarations and the central reset-ownership fix are not existing code.

## Binding decisions

1. Keep `contract / hal / subsystem / logic / controller` and the shared Java core.
   R's `sim` stays a thin adapter, not a second robot implementation.
2. Mechanism and actuator counts of this robot: ONE shooter with TWO motors,
   ONE hood with TWO oppositely moving position servos, ONE turret with TWO CR servos,
   ONE intake motor, ONE feeder motor and FOUR mecanum motors. POLLEN-only intake.
   Each pair serves one mechanism/state/controller, not two independent subsystems.
3. RealHal uses the HardwareMap names of the robot configuration, including drive names,
   `shooterRight`, `shooterLeft`, `turret_servo`, `turret_servo2`, `hood_left`,
   `hood_right`, `intake_dist`. shooterLeft is an active shooter output whose encoder
   input measures the turret. No device renaming; keep pairing/directions, with
   physical checks before enable.
4. Gall's law: keep the previous useful engine; add one composed module, not a
   copied engine. Each release must support a complete useful operator workflow.
5. Commit/push working increments. Tags/manifests ONLY at the A05 baseline and engine
   checkpoints.
6. Acceptance is a few Java-on-Pymunk scenarios, not test counts. Focused unit tests
   support the demos. Software acceptance does not claim hardware validation.

## Detail near, sketch far

| Spec | Status / purpose |
|---|---|
| [00 Common](00-common.md) | Shared contracts for chapters A and B |
| [01 Baseline](01-baseline.md) | Chapter A detail; A05 baseline tag |
| [02 Devices/intake/feeder](02-intake-feeder.md) | Chapter B: B01–B04 detail and protocol migration |
| [03 Mechanisms/cplx1](03-mechanisms-cplx1.md) | Chapter B: B05–B09 detail and e2e gates |
| [04 Shooting](04-shooting-cplx2.md) | C outline; unreleased |
| [05 Vision](05-vision-cplx3.md) | C/far outline; unreleased, refine after B09 |
| [06 Range](06-range-cplx4.md), [07 Game](07-game.md) | Far roadmap only; unreleased |
| [08 Environment](08-environment.md), [09 Learning preparation](09-learning-preparation.md) | Far roadmap only; no training |
| [10 Research](10-research.md) | Reference; corrected topology, remaining issues deferred |

C and far-draft details remain unreleased and are NOT frozen contracts or work orders.
Read hardware profile + 00 + the relevant section, not 42 tasks.

## Composed engine ladder (future indices reserved, not implemented)

| Index/name | One addition | Useful behavior |
|---|---|---|
| 0 `direct` | Separate guarded diagnostic baseline | Mechanism exercise/recovery |
| 1 `cplx1` | Shared base coordinator | Drive, intake/reverse, fixed-preset aim/feed |
| 2 `cplx2` | ShotSolutionModule | Stationary distance solution, preset fallback |
| 3 `cplx3` / Vision-A | ImageAimModule | AprilTag/simple detector input; screen-offset/size PID aim/approach; no map |
| 4 `cplx4` / Vision-B | WorldModule | Spatial/3D interpretation, ball distance/tracking, sector scan |
| 5 `cplx5` / range | RangeAssistModule | Range-only reflex, then justified fusion |

Keep existing indices0/1 and `cplx_engine_1` alias. This supersedes v1's world/range
numbering; no released third engine exists to renumber. Vision-A works without B;
its bounded approach is operator-enabled and stops on stale detection. Vision-B
load beliefs wait for actual modeled target mechanics, not imaginary Hive truth.

## C — medium-depth outline

- C01: primary source is the existing distance/hood/RPM lookup table
  (distance/hood/minRPM/maxRPM; initial data, re-verify on this robot). The four
  hood=38 video fits are NOT a distance table. Do not use the placeholder LINEAR/POLY
  coefficients or their unsupported R² claim. B08 owns replacing real-mechanism use of the current
  `ShooterCalibration` 300+distance/zero-hood placeholders with a fixed preset.
- C02: proposed `logic/shot/ShotSolver.java`: group table rows by distance; choose
  the hood row closest to the cplx1 45° preset (lower hood breaks ties), then RPM =
  minRPM + .55*(maxRPM-minRPM). Interpolate resulting hood/RPM pairs; reject outside
  [43.3,90.7] in or unsupported height (an intentionally conservative subset: the
  actual table also contains longer distances). This is a documented simplification,
  not the placeholder LINEAR algorithm. Actuator topology stays unchanged;
  pollen/target/launch calibration still needs verification, not a fictitious
  single-motor conversion or an assumption that the initial table transfers unchanged.
- C03: upgrade B08 planar release to height-aware flight/contact including barrel
  world velocity from chassis/turret motion. No RK4 program. Target dimensions go
  into RobotConstants and the S parser, not pixel measurements of field artwork.
- C04/C05: solver field azimuth is radians CCW from +x; B07 maps it through bounded
  relative-angle API. ShotSolutionModule supplies shared TurretLogic/ShooterLogic.
  Gate: pickup-drive-stop-shoot at two ranges plus invalid-range preset fallback.

## Far roadmap only

Vision-A then Vision-B; range reflex before fusion; full game/tipping/clock/scorer;
deterministic controller environment; inert model/reward/data/inference preparation.
Nectar remains in the game, never our inventory. After B09, consider inexpensive
controller/inference/xRC feasibility spikes independently of full-game fidelity;
do not assume they must wait behind all F. No learning runs of any kind.
