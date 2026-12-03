# Common rules v2.2 — preserve the system, keep process small

Status: approved 2026-09-17 (v2.2). Chapter A released; Chapter B approved, B01 in
progress; C and later chapters are not yet released. No learning/training runs in
this phase. Read [hardware-profile-v0](../hardware-profile-v0.md). These rules
supersede conflicting earlier draft statements on topology and engine numbering.

## Exact path shorthand

- R = `/home/shared/projects/boobuzz/robot-code` (robot code); S = sibling `sim-server`; D = sibling `docs`.
- J = R/`TeamCode/core/src/main/java/boobuzz/core`; JT = R/`TeamCode/core/src/test/java/boobuzz/core`.
- H = R/`TeamCode/src/main/java/org/firstinspires/ftc/teamcode/hal`.
- SJ = R/`sim/src/main/java/boobuzz/sim`; SJT = R/`sim/src/test/java/boobuzz/sim`.

Keep existing layers/versions. HAL binds devices; subsystems own feedback loops;
logic coordinates; controller emits intent. R/sim transports the SAME core. S owns
physical truth/plants, never a duplicate Java PID or shot coordinator.

Preserve mechanism AND actuator counts: shooter2 DC, hood2 position servos,
turret2 CR servos, intake1 DC, feeder1 DC, drive4 DC. One subsystem owns each pair;
do not duplicate controllers or infer the same inversion for every pair. Hood
commands are complementary, turret logical powers equal, shooter follower scale1.
shooterLeft motor output belongs to shooter; its encoder input belongs to turret.
Devices are bound once and configured centrally (including encoder resets) before
outputs are enabled; no subsystem constructor re-configures or resets a shared port
such as shooterLeft, because a late reset would silently move the other consumer's
baseline. Simulation must model these input/output roles separately. Compiled
configuration defaults stay in RobotConstants; B05 records runtime tuning snapshots
separately.

## Actual contracts

`J/RobotLoop.java`: `hal.read -> engine.sense -> controller.decide -> engine.act ->
hal.write`. Feedback is one tick delayed. Pedro updates inside PedroDrive, not a
second loop call. Later estimation lives inside sense, not an invented sixth stage.
B01 adds `J/contract/ActionValidator.java`, called INSIDE both HAL writes before any
device/network write; retain final clamping as defense in depth.

Time stays integer **milliseconds**, `t_ms`, `dt_ms`, `IHal.now()`. Java remains TCP
client/clock owner; Python advances only on step. Baseline20 ms lockstep. Existing
coordinates stay inches/radians, +forward/+left/CCW. RequestStream remains normalized
manual demand, not physical velocity. No microsecond migration.

Keep `RequestStatus.State {ACTIVE,DONE,FAILED,REJECTED}`. No CANCELLED/FAULTED enum.
Preserve actual cancellation encoding: `REJECTED`, note `cancelled` (engine-switch
note `engine switch`). Device/timeout failure is `FAILED` with reason. At most one
terminal result per accepted request. No new generic epoch framework in B; clear
pending requests/events on reset so no stale pulse resumes.

Drive end hold (spec correction 2026-09-25): when GOTO/PATH/TURN_TO reports `DONE`,
both engines keep holding the end pose instead of stopping the drive, so the robot
is not pushed or left drifting off its target between consecutive steps and the next
step starts from a held pose. The hold ends ONLY on: a new drive request, manual
drive, a cancel of that request's id, CANCEL_ALL, or RESET_POSE.

Proto1 currently zero-fills omitted servo commands. B01.0 OWNS its breaking change
to absent-position-servo-means-hold under proto2. Do not pretend that behavior exists
already. DC/CR omission still means zero. RobotConstants is configuration truth;
S/`sim/mechanism.py` parses Java, not YAML or a transmitted constants blob. A02 owns
mass parsing; B01 owns device names/declarations/parser cases, one declaration/line.

## Protocol/ADR route — explicitly owned before code

A02 and B01 use ONE `D/phases/phase-1.1-a/adr-device-seam-v2.md`, documenting old/new
semantics, names, units and paired fixtures. The A02 mass amendment is protocol
commit `26f915b`; B01's exact record signatures are pinned in `D/protokol.md` before
its code lands. B07 appends analog semantics there before its paired change. Any
future seam change requires an approved protocol amendment first.

Use exact ready.proto and per-type name lists, not an imaginary capabilities set.
The optional `reset.proto` defaults to `1`; `ready.proto` reports the peer version.
Unsupported proto/name mismatch fails before enabling outputs, and Java validates both
ready actuator lists against RobotConstants. `RobotAction` has exactly two maps:
`motors` (DC+CR power) and `servos` (positional hold); no third CR map. Proto1 keeps
full maps with zero-fill, while proto2 omits absent positional-servo keys and applies
the declared-initial-position/reset-cleared-hold rule. No silent proto1 fallback for
mechanism profiles. Future changes are explicitly reserved, NOT B scope:

| Later entry | Required owned seam before code |
|---|---|
| Vision-A/D | ADR + protokol/version update; state.vision[], RobotState typed frames; H/Hardware + RealHal Limelight3A; SJ/SimHal decode; constants/parser and paired fixture |
| Range/E | Same route for state.range[], typed range observations, distance HardwareMap binding/mount declarations/parser and paired fixture |

IHal.now/read/write stays unchanged. Async sensor data is batched inside RobotState
on read, not out-of-band callbacks into core. Capture metadata is ms. Later camera
fixtures use25 Hz on20 ms ticks and independent seeded sensor streams. No camera,
range or unused digital channels in B; analog is introduced only at B07.
Localization in B is odometry-only. The Limelight localization adapter belongs to
Vision-A and must tolerate a missing camera.

## Engines compose, never four copies

**cplxN = accepted cplx(N-1) configuration + ONE pluggable module.** Reuse
`J/logic/cplx1/{CplxEngine1,MotionLogic,ShooterLogic,TurretLogic}.java` and
`J/subsystem/Subsystems.java`. B08 retains one coordinator and adds only needed
small helpers such as `J/logic/shot/ShotPreset.java`.

At cplx2, add a narrow `J/logic/EngineModule.java` hook to configure that SAME
coordinator with ShotSolutionModule; later ImageAimModule, WorldModule, RangeAssistModule
are additions. Modules supply intents/solutions, not HAL writes or independent
Subsystems.update calls. No copied CplxEngine2/3/4 state machines or nested double
updates. Missing module retains predecessor behavior. Do not build empty future
module skeletons or a general plugin framework in A/B.

A05 owns `J/logic/EngineRegistry.java`: index0 direct, index1 cplx1, alias
cplx_engine_1. Reserve2 cplx2,3 Vision-A/cplx3,4 Vision-B/cplx4,5 range/cplx5;
unimplemented selections reject. RobotFactory and numeric SWITCH_ENGINE use the
same registry. JT/RobotFactoryTest.java and JT/RobotLoopSwitchTest.java pin order,
alias and replay semantics; adding an engine must not renumber old bindings.

## Safe behavior

STOP/fault > explicit cancel/manual recovery > shot > optional assist. One output
owner/device. DC/CR STOP zeroes power; proto2 position servo holds last explicit
setpoint. No previous setpoint = no guessed move. Stow is explicit, not STOP.
Switch tick's existing RobotAction.zero becomes power-zero/servo-hold in proto2.
Commanded hood angle is not measurement; pulse completion is not confirmed score.
Real inventory is unsensed in B. Missing required measurements cannot look healthy.

Ports: sim transport5555, tap5600, controller5601. Real profile already uses
REAL_DEBUG_TAP_PORT=0; preserve it. No development services/learning dependency in
normal robot deployment. Matching configuration names do not prove mechanical
equivalence.

## Lean acceptance and publication

R owns Java, S Python, D documentation and results. Commit each working increment.
Focused tests + affected chapter e2e; keep existing suites green, but test counts are
NOT the acceptance criterion. Changes that cross the R/S seam get a short review on
both sides: A02 constants/parser, A03 harness, B01 devices, B02 geometry/capture, B03
transfer, B05 feedback, B06 servo path, B07 sensors/aim, B08 integrated release.
Pure-Java map/cancel fixes do not need one.

Results per chapter (commands, R/S hashes, e2e outcome/trace links, seam-review notes,
limitations) are summarized in [phase-1.1 results](../../phase-1.1.md). No per-task
evidence folders, manifest, acceptance.json or review.md. Tags/manifests ONLY A05
baseline, B09 cplx1, then engine checkpoints: `p11a-baseline-v1`,
`p11a-engine-cplx1-v1`. The checkpoint manifest pins R/S hashes and the D tag
identifies its doc commit, avoiding self-hashes. No draft tag. Do not move published
tags.

Resolve installed JDK/venv; no assumed privileged paths or package upgrades. R:
`./gradlew :core:test :sim:test :sim:installDist`; HAL/profile changes also
`:TeamCode:assembleDebug`. S: `python -m unittest discover -s tests` in its venv.
A03 assigns a NEW e2e runner; later tasks extend it. Only a few fixed scenarios gate
an engine. Physical direction/encoder/mechanical/tuning checks remain separate.

Replan for concrete safety/contract/physics evidence, not preference churn; record
the smallest alternative in the chapter results. Material scope changes need a team
lead decision.
