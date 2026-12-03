# Hardware profile v0 — mechanism and actuator counts

Status: approved 2026-09-17. No code/hardware changes are authorized by this profile
before the B gate. ONE mechanism does NOT mean one motor/servo; both counts below are
binding. Every spec uses this page. RobotConstants.java is the source of PLANNED compiled
profile defaults; Python sim/mechanism.py reads that same file. Runtime shooter
tuning is a separate, recorded controller override, not Python plant configuration.
No mechanism.yaml. Names are the HardwareMap names of the robot configuration.

| Function | HardwareMap name / type | Setting |
|---|---|---|
| Four wheels | leftFront, rightFront, leftBack, rightBack / DcMotorEx | left reversed/right forward |
| ONE shooter, TWO motors | shooterRight, shooterLeft / DcMotorEx | right REVERSE, left FORWARD; both FLOAT; RIGHT speed source; followerScale 1 |
| ONE intake | intake / DcMotorEx | REVERSE, BRAKE; default 1, shooting .8; holdPower .2 declared but not used by the intake path |
| ONE feeder | feeder / DcMotorEx | FORWARD, BRAKE, feed power 1; pulse 350 ms then 100 ms post-pulse delay |
| ONE turret, TWO CR servos | turret_servo, turret_servo2 / CRServo | both FORWARD, same logical power |
| Turret incremental input | shooterLeft / encoder of the SAME active shooter motor port | software sign reversed; FLOAT; not another motor |
| Turret startup analog | turret_analog / AnalogInput | 0–3.3 V, shaft offset 125° |
| ONE hood, TWO position servos | hood_left, hood_right / Servo | complementary commands, LEFT inverted |
| Odometry | pinpoint / GoBildaPinpointDriver | forwardPodY=161 mm, strafePodX=0 mm; forward FORWARD/strafe REVERSED; goBILDA_4_BAR_POD |
| Intake sensor declaration | intake_dist | declared; not sensed by the intake path in B |
| Vision | limelight / Limelight3A | optional device: the robot runs without it (graceful absence); port deferred to Vision-A |

Totals: 8 DC outputs (4 drive + 2 shooter + intake + feeder), 2 position servos, 2 CR servos.
Bind each HardwareMap name ONCE. Shooter owns BOTH motor powers; turret only reads
the shooterLeft encoder, never writes its motor power/direction. Central
initialization owns reset/configuration before enable: each required encoder
(including the shared shooterLeft port and the feeder encoder) is reset once, then
consumers rebase. No subsystem constructor issues its own STOP_AND_RESET_ENCODER,
because a later reset on a shared port would corrupt the other owner's reference.
In sim, that port's encoder follows turret angle, NOT shooter motor shaft rotation.
Do not invent a second shooter speed sensor. STOP zeroes both shooter motors and both
turret CR servos; both hood servos hold. Names/counts do not replace a bench check.
Intake and feeder motors are BRAKE; shooter motors are FLOAT; drive motors are FLOAT
(spec 02 correction 2026-09-25).

## Initial constants (starting calibration; retune/verify physically, not measurements)

- Shooter: 28 ticks/motor rev, motor-to-wheel factor 1.6, wheel 4 in. Fixture uses
  28/1.6; physical RPM verification remains required. Boot PIDF defaults: kS=.18766200,
  kV=.00013514, kP=.00030984, kI=.00189683, kD=.0000126816; integral zone 250 RPM,
  clamp 3000 RPM·s; ready ±100 RPM for 150 ms; slew disabled. TWO motor outputs, one
  shooter controller; followerScale 1.0. Runtime gains/tolerance/dwell are
  dashboard-tunable, NOT frozen constants. Preserve runtime tuning through an SDK-free
  snapshot boundary; record active values.
- Feeder match sequence: pulse 350 ms PLUS post-pulse delay 100 ms (not 500 ms).
  Intake power is .8 while shooting and 1 by default. A hold power of .2 is declared
  but not used; do not invent automatic idle holding. Capacity 3; inventory unsensed.
- Hood: 25–50° -> travel 0–215° out of 300°; rightInverse=false:
  right=((clamp(angle,25,50)-25)/25)*215/300; left=1-right. Stow 25°, default 44°,
  recovery 45° (the recovery hood angle, separate from the hood default). At
  25/44/45/50°, (left,right)=(1,0)/(.4553333333,.5446666667)/
  (.4266666667,.5733333333)/(.2833333333,.7166666667). ONE hood angle, no angle sensor.
- Turret: ±90°, 8192 ticks/rev; degrees/tick=360/(.715*8192), before sign.
  PID=.0171/.0401/.002, kS 0; analog LPF .1, Kalman Q .1/R 50, startup .75+1.25 s.
  maxPower=1; aimAssistLimitMarginDeg 10, aimAssistTurnGain .3, aimAssistTurnMax .8.
  These declared aim-assist settings do not authorize a new chassis assist in B.
- Pinpoint axis meaning: the FORWARD pod's lateral Y offset is 161 mm and the STRAFE
  pod's forward X offset is 0 mm. RobotConstants PINPOINT stores these as
  xPodOffsetMm=161 / yPodOffsetMm=0: x/y name the measured pod axes, NOT the spatial
  offset axes. `Hardware` passes them to SDK setOffsets(161,0,MM); do NOT swap them to
  "fix" the naming. The FTC SDK sample SensorGoBildaPinpoint.java:80–87 documents the
  same distinction. -84/-168 offsets are NOT the robot geometry. B01 pins
  mapping/directions/pod type in adapter tests.
- Baseline chassis 18×18 in/12 kg stays unchanged; no other mass is substituted
  incidentally. Braking 36.17/85.98 in/s², source speeds
  73.63/54.09 in/s retained. Only wheel-role motors generate chassis forces.
- Early objects: pollen diameter 2.8 in, nectar 3.6 in, pinned BIOBUZZ manual §9.8
  (source in retained chapter F). B02 mouth geometry is a labeled fixture, not a
  measured robot. Collect pollen ONLY; nectar remains external game geometry.

B01 PLANS these one-line RobotConstants name declarations; they DO NOT exist today.
At robot-code d5bda62, drive names are fl/fr/bl/br (RobotConstants.java:67–70), SERVOS={} (:73).
Planned four drive names (leftFront, rightFront, leftBack, rightBack) plus:
SHOOTER_RIGHT_MOTOR_NAME, SHOOTER_LEFT_MOTOR_NAME, SHOOTER_FEEDBACK_ENCODER_NAME,
INTAKE_MOTOR_NAME, FEEDER_MOTOR_NAME, TURRET_PRIMARY_SERVO_NAME,
TURRET_SECONDARY_SERVO_NAME, TURRET_ENCODER_NAME, TURRET_ANALOG_NAME,
HOOD_LEFT_SERVO_NAME, HOOD_RIGHT_SERVO_NAME, INTAKE_DISTANCE_NAME, LIMELIGHT_NAME.
Feedback name literals are shooterRight / shooterLeft respectively: two input roles,
not duplicate device bindings. B01 must ADD parser support; no arbitrary Java parsing.
No unused digital channels or nectar mechanism. B07 introduces analog when consumed.
