# RP2350 alpha3-auto-acro flight card: #35637's widened check, drag, FLIGHT_OPTIONS bit 4

Four flights on the RPI_UAVFC quad (iFlight 5", M10 GPS with the ELRS
antenna on its arm, CRSF on PIOUART0, analog video with the PIO OSD,
`OSD_TYPE` 6), now on Raspberry Pi's R4 board (`EDA96A12`), on
`alpha3-auto-acro` at `47ec4e2dff`. That is `8ffdd328b5`, on which the
replays below were run, restacked on master of 2026-12-24 with the same
patches (`../HISTORY.md`, 2026-12-24): alpha3 `ae6774b8fb` with the ten
AutoAcro commits logs 29-32 flew, plus nine commits:

- #35637 at its PR head `3df4f0cd91` (all three patch-ids match), which
  has flown once, on SmallFastDrone's throw quad (2026-12-22, log 33, at
  `EK3_GLITCH_RAD` 0), and once on this quad (log 59, the same day, the
  display to move 13 at a peak ratio of 0.50). `EK3_OPTIONS` bit 4 (`GpsHighGVelCheck`) widens the GPS
  velocity innovation check by the receiver's reported speed accuracy for
  1.2 s after the IMU shows a manoeuvre, capped at the lag error. It
  replaces the deweighting (`d768eba227`) that logs 34, 35 and 52 flew,
  and the same bit turns it on.
- #35649 at its PR head `413c721a0e` (`FLIGHT_OPTIONS` bit 4), as logs 34,
  35 and 52 flew it (five commits patch-identical, the sixth in context
  lines only): Copter does not turn the vehicle for the part of an EKF3 yaw
  correction faster than 1 deg/s.

On this quad, with `EK3_GLITCH_RAD` 0 and one EKF core (`EK3_IMU_MASK` 1),
a GPS velocity sample that fails the check is fused anyway, so #35637
changes the velocity test ratio and nothing the EKF estimates. Replayed
through `8ffdd328b5`, logs 30, 35 and 52 give the same velocity with the
option on and off, to 0.00 m/s; the deweighting had moved log 35's by up
to 0.78 m/s. What the option moves is what the applet's EKF/GPS watch, the
EKF failsafe and the vibration failsafe read. In SITL on `8ffdd328b5`,
`test.Copter.Replay` (with its GPSHighGVelCheck case),
`test.Copter.AbsorbFastYawCorrections` and `test.Plane.EK3GPSHighGLaunchYaw`
pass. Record: `../ardupilot-pr-analysis/35637/`.

The flights answer:

1. Does the widened check keep log 30's float loop inside the applet's
   EKF/GPS watch, at the normal gate and threshold?
2. Is `EK3_DRAG_MCOEF` 0.30 safe on this quad outside a display, and does
   it give a believable wind?
3. Does bit 4 stop the quad turning for the yaw correction after take-off,
   and otherwise leave heading hold as it was?
4. With 1 and 2, does the display fly clean at the normal gate and
   threshold, from 50 m?

None has flown in this form. Logs 34, 35 and 52 (2026-12-18 and
2026-12-22) flew Loiter and two displays, on the old deweighting, with
`FS_EKF_THRESH` 1.1 and bit 4 on, and the displays started at 31.6 and
32.9 m. Log 59 flew the display on this build, with those two settings
unchanged, before flights 1-3.

Fly them in order. Flights 2 and 4 each need flight 1 clean. Flight 3
compares against the take-offs of flights 1 and 2. Stop and look at the
data if a flight goes wrong.

## Build

```bash
git checkout alpha3-auto-acro             # 47ec4e2dff
git submodule update --init --recursive   # ChibiOS 646c2da627
git rev-parse --short=8 HEAD
mkdir -p ~/rp2350-flight/alpha3-autoacro-35637v2

./waf configure --board RPI_UAVFC
./waf copter
cp build/RPI_UAVFC/bin/arducopter.apj ~/rp2350-flight/alpha3-autoacro-35637v2/
cp build/RPI_UAVFC/bin/arducopter ~/rp2350-flight/alpha3-autoacro-35637v2/arducopter.elf
```

Flash with
`Tools/scripts/uploader.py --port <port> arducopter.apj`.

Scripts: leave the SD card's scripts as they flew from 2026-12-11 to
2026-12-22 (applet `3099828`, which log 52 carries, and a menu at
`deb98f4` or later). This card changes no scripts.

## Known hazards

- New EKF behaviour from flight 1 on, though less than the deweighting
  was: the widened check moves no velocity on this quad (above), only the
  ratios. Replayed through `8ffdd328b5` with bit 4, log 30's loop reads
  0.77 up to where the flight tripped (1.62 flown). Log 35's figures read
  0.37-0.56 until the Split-S, whose end reads 0.86, over 0.8 for 0.3 s
  (3.90 with the option off, 0.54 on the deweighting), and log 52's
  0.24-0.59 (up to 0.96 off). The Split-S is where the card's 0.8 is
  closest.
- #35637 does not fix the heights. "GPS Glitch" comes from the receiver's
  reported speed accuracy, which the option does not touch, and log 52's
  height steps replay the same with it (-4.5 and +1.2 m). After any figure,
  treat the displayed height as wrong by 10 m or more, either way. Land by
  eye in Alt Hold or Stabilize.
- An IMU that reads acceleration the vehicle does not have opens the check
  as a manoeuvre does, so vibration or an IMU fault can delay the EKF
  failsafe and Copter's vibration failsafe (`FS_VIBE_ENABLE` 1), which read
  the widened ratio. The R4 vibrates about 1.4 times what the R3 did in
  this quad, and clipped twice in log 52 braking at low throttle in Loiter.
  Check how the board is mounted before flight 1, and land if the
  vibration reads worse than log 52's.
- GPS altitude can fix wrong at boot (log 32: 12 m high). Watch the height
  on the ground for a minute and arm only once it holds.
- Keep `FLIGHT_OPTIONS` bit 4 clear on every flight but flight 3. It also
  acts in Guided while a script flies rate targets, as AutoAcro's figures
  do, because `input_rate_bf_roll_pitch_yaw_rads` integrates the very
  target it rotates. Logs 35 and 52 flew the display with it on; no test
  covers it there.
- `AUTA_FEN_ENAB` 0. This branch lacks the fence polygon bindings, so 1
  fails the middle switch with "AutoAcro error".
- Reboot before every flight, and do not fly on a boot older than 60
  minutes: arming across the 71.6 minute `micros()` wrap is still
  unproven. The applet reads `FS_EKF_THRESH` only when it loads, so the
  reboot is also what applies it, and after a display the scripting
  pre-arm check fails on the applet's `ahrs:wind_estimate()` warning until
  a reboot (logs 35 and 52).
- No RTL or Auto on this card. Land by hand.
- With `COMPASS_MOTCT` 2 the heading follows the current input. The R4's
  read one ADC count disarmed from 14 to 20 C in log 52, but `COMPASS_MOT`
  was fitted on the R3. Before Loiter, check that the heading matches the
  nose; if not, fly Alt Hold.
- The R4 flew log 52 on an accelerometer calibration of offsets only
  (scales 1.0, `AHRS_TRIM` 0). If Loiter leans or drifts, do the full
  calibration before going on.
- The PIO OSD can take 20-50 s after power-on to appear with this camera.
  Wait for it before arming: the video standard is corrected only while
  disarmed.
- "Takeoff blocked: CPU overload" can be a start-up transient. Disarm and
  reboot.
- With `EK3_DRAG_MCOEF` set, the display's `ahrs:wind_estimate()` call
  warns every 10 s on this branch. Expected and harmless in flight.

## Settings

| | Flight 1 | Flight 2 | Flight 3 | Flight 4 |
|---|---|---|---|---|
| Purpose | #35637, float loop | drag | yaw option | display |
| `EK3_OPTIONS` | found + 16 | found + 16 | found + 16 | found + 16 |
| `EK3_DRAG_MCOEF` | 0 | 0.30 | from flight 2 | from flight 2 |
| `FLIGHT_OPTIONS` | found, bit 4 clear | same | + 16 | bit 4 clear |
| `AUTA_MOVE` | 12 (FloatLoop) | - | - | 0 (display) |
| RC7 (Scripting1) | used | low | low | used |

"From flight 2" means 0.30 if flight 2 was clean, otherwise 0. Log 52 had
`EK3_OPTIONS` 16 and `FLIGHT_OPTIONS` 16: clear bit 4 of `FLIGHT_OPTIONS`
for flights 1, 2 and 4.

On every flight:
- `EK3_VEL_I_GATE` 500 and `FS_EKF_THRESH` 0.8; logs 35 and 52 still had
  1.1, which logs 31-32 used for testing;
- `EK3_SRC1_POSZ` 3, `EK3_GLITCH_RAD` 0 and `EK3_IMU_MASK` 1, as found:
  the predictions above assume them and do not hold at `EK3_GLITCH_RAD`
  25, where log 35's replay rejects the GPS position after the Split-S's
  glitch and then pulls the position about 6 m back in 0.5 s;
- `AUTA_FEN_ENAB` 0, `AUTA_SHOWS` 1, `AUTA_START_W` 0, and every other
  `AUTA_` parameter as log 30 flew it;
- `LOG_BITMASK` 442366, `LOG_FILE_RATEMAX` 100 (the board default),
  `LOG_DISARMED` 1 (set since log 52) and `LOG_REPLAY` 1.

Reboot after changing any of these.

As found: `EK3_OPTIONS` `____` `FLIGHT_OPTIONS` `____`
`FS_EKF_THRESH` `____` `FS_EKF_ACTION` `____` `LOG_BITMASK` `____`

## Ground check, after the flash

- [ ] Messages report `V4.8.0-rp2350-alpha3 (47ec4e2d)`, ChibiOS `646c2da6`
- [ ] AutoAcro loads without error ("AutoAcro display loaded")
- [ ] RC7 low; RC, modes and the e-stop switch respond correctly
- [ ] The OSD has appeared on the goggles
- [ ] Arm props-off for 30 s, disarm, pull the log: `DSF.Dp` not rising after boot, `RTDT.dtMax` under 1 ms armed

No `LOG_BITMASK` bit 0 on this quad (2026-12-18): its microSD's SPI path
is too slow for fast attitude logging, so `ANG`, `RATE` and `XKF1` log at
10 Hz, and a test that needs them faster, such as bit 4 in Guided's rate
path, flies on a different quad.

## Take-off, every flight

Use the same take-off on every flight. Flights 1 and 2 then measure how
far the quad turns with bit 4 clear, and flight 3 measures it with bit 4
set.

1. Arm in Alt Hold, nose on a landmark.
2. Climb briskly, at least half throttle, from the ground through 4 m,
   without touching yaw. The EKF takes its in-flight yaw alignment 2.5 m
   up, at climb current ("EKF3 IMU0 MAG0 in-flight yaw alignment
   complete").
3. Hold at about 5 m for 15 s with the yaw stick centred. Note how far the
   nose moves off the landmark.

## Flight 1: the widened check on log 30's float loop

`EK3_OPTIONS` found + 16, `EK3_DRAG_MCOEF` 0, bit 4 clear, `AUTA_MOVE` 12.

- [ ] Settings checked, rebooted, height held on the ground for a minute
- [ ] Take-off as above
- [ ] Loiter, climb to 25-30 m above home (log 30 started at 24 m)
- [ ] Raise RC7: one float loop, entering at about 17 m/s as in log 30
- [ ] Back in Loiter: hover for 30 s, then land by eye in Alt Hold
- [ ] Log pulled

Predictions, from replaying log 30 through `8ffdd328b5` with bit 4 set:
- `XKF4.SV` peaks about 0.77 in the loop up to the point where log 30
  tripped, against 0.98 there and 1.62 just after it as flown. So no
  "AutoAcro: EKF/GPS degraded", with little margin under 0.8. Log 30
  tripped before the top, so no log holds the rest of a full loop on this
  quad.
- The EKF's velocity is what it would be with the option off. The GPS
  still lags the pull by 0.2-0.5 s (`figure_ekf_gps.py`), so GPS velocity
  several m/s off the EKF's (`XKF3` velocity innovations) while `SV` stays
  low is the sign the check widened.
- A "GPS Glitch" and a height step can still follow the loop.
- EKF against GPS over the flight within 0.15 m/s mean
  (`ekf_gps_check.py`), as in logs 29-35 and 52.

Land now, and fly nothing more on this build, if the quad oscillates
after the pull or the EKF reports a fault.

Log `____` BOOTCNT `____` Pack `____` Start/end V `____ / ____`
Nose moved after take-off: `____` deg

## Flight 2: EK3_DRAG_MCOEF 0.30, outside a display

Set `EK3_DRAG_MCOEF` 0.30. Leave `EK3_DRAG_BCOEF_X` and `_Y` at 0, and RC7
low.

- [ ] Settings checked, rebooted
- [ ] Take-off as above
- [ ] Loiter hover, 60 s
- [ ] Lines at 10-15 m/s, upwind, downwind and across, about 30 s each, with turns
- [ ] Loiter hover for 60 s, then land
- [ ] Log pulled

Predictions:
- The wind estimate (`XKF2.VWN`, `VWE`) settles at a few m/s, stays
  steady across hovers and lines, and is near what you feel on the ground.
  Logs 30-32 fitted about 1.3 m/s from 300 deg.
- `drag_mcoef_fit.py --interp` on this log reads 0.28-0.31, and the drag
  innovations (`XKFD.IDX`, `IDY`) centre on zero. The fit was made on the
  R3; the airframe is the same.
- EKF against GPS as in flight 1.

If Loiter wanders, or the wind estimate goes above 5 m/s on a calm day or
turns as the heading turns, set `EK3_DRAG_MCOEF` 0 again for flights 3
and 4.

Log `____` BOOTCNT `____` Pack `____` Start/end V `____ / ____`
Nose moved after take-off: `____` deg

## Flight 3: FLIGHT_OPTIONS bit 4

Set `FLIGHT_OPTIONS` to the value found plus 16. No AutoAcro: keep RC7
low.

- [ ] Settings checked, rebooted
- [ ] Take-off as above, including the 15 s hold with yaw untouched
- [ ] Alt Hold, then Loiter, 60 s each with yaw untouched: the nose should stay on its landmark
- [ ] 90 deg yaw turns each way, each ending in a stop: the stop should be crisp and hold
- [ ] Stabilize and Acro for 2 minutes: punch-outs, fast forward flight, turns
- [ ] Land, log pulled

The new code acts only while the EKF corrects its yaw faster than 1
deg/s, mostly in the seconds after the in-flight alignment. In log 34 it
absorbed -2.1 of a -3.4 deg fast correction in Loiter, so the correction
may again be too small to show the fix. If so, the flight carried bit 4
without testing it: record it that way, not as a pass. Optional: one Alt
Hold flight with `COMPASS_MOTCT` 0 would give it a real correction to work
on.

To read it, take the 10 s after the alignment message, yaw stick centred:
- The EKF's correction is the change in `ANG.Yaw` less the quad's own
  turn, which near level is the integral of `IMU.GyrZ` (logged at the loop
  rate by bit 18).
- Bit 4 ran if `ANG.DesYaw` moves with the yaw stick centred, apart from
  the step at the alignment itself. In Alt Hold and Loiter nothing else
  moves it.

Predictions, from the SITL autotest:
- With bit 4 the quad turns by at most 1 deg/s of the correction, 10 deg
  over the 10 s, where in flights 1 and 2 it turned by all of it.
- A minute's hover drifts in heading no more than with bit 4 clear.

Land and clear bit 4 if the nose wanders in a hover with yaw untouched, a
yaw stop overshoots or creeps, or Acro feels different from flights 1-2.

Log `____` BOOTCNT `____` Pack `____` Start/end V `____ / ____`
Nose moved after take-off: `____` deg  Correction: `____` deg

## Flight 4: the display at the normal gate and threshold

Only if flight 1 flew its loop clean. `EK3_DRAG_MCOEF` from flight 2,
bit 4 clear, `AUTA_MOVE` 0.

- [ ] Settings checked, rebooted, height held on the ground for a minute
- [ ] Take-off as above
- [ ] Full pack: log 59 started at 24.4 V and sagged to 19.0 V at 53 A
- [ ] Loiter, climb to 50 m or more above home, nose down the display line
- [ ] Raise RC7. Cancel if it comes low, far or out of sight: drop RC7, or switch to Alt Hold, Stabilize or Acro
- [ ] Land by eye, log pulled

The display loses 13-16 m from its start to the Immelmann's entry, and
log 52 had lost 16 m by the PivotLoop, whose gate needs 20 m: logs 35 and
52 started at 31.6 and 32.9 m and stopped at the height gates of moves
14 and 8. Log 59 started at 40.4 m, on this build but at `FS_EKF_THRESH`
1.1, and stopped at move 14's gate, 24.4 m against 31.0. Moves 14-20 have
not flown on this quad.

Predictions:
- No "EKF/GPS degraded" in the figures. Replayed with the widened check,
  logs 35 and 52 read 0.24-0.59 up to the Split-S, and log 35's Split-S
  ends at 0.86, over 0.8 for 0.3 s against the watch's 400 ms (3.90 with
  the option off). A trip at the Split-S's end at 0.8 is within what the
  replay allows; record it as that margin, not as a fault.
- From 50 m the display passes LoopSpin's gate by about 3 m, on log 59's
  losses. The gates after it are unknown.
- With `EK3_DRAG_MCOEF` set, the start prints a "Wind:" value instead of
  "no estimate".
- The script ticks at 92-93 Hz (`GUIA`), with no long loops and no log
  drops.

Log `____` BOOTCNT `____` Pack `____` Start/end V `____ / ____`
Moves flown: `____`

## What to compare

| Measure | Log field or tool | Reference | Concern if |
|---|---|---|---|
| EKF against GPS | `ekf_gps_check.py` | -0.05 to -0.13 m/s mean (logs 30-35, 52) | worse |
| IMU clips | `VIBE.Clip` | 0 (R3, logs 30-35), 5 (R4, log 52: two braking, three at touchdown) | more, or any in a figure |
| Vibration | `VIBE.VibeX/Y/Z` | median 12.7/20.0/13.9 m/s2 (R4, log 52) | higher |
| Velocity ratio in a figure | `XKF4.SV` | 1.62 log 30 flown; with the widened check, replayed: 0.77 (log 30's loop), 0.24-0.59 (logs 35 and 52 to the Split-S), 0.86 (log 35's Split-S end) | above 0.8 for 0.4 s |
| GPS lag in a pull | `figure_ekf_gps.py` | 0.4 s best fit (log 30), 0.2-0.3 s (log 52) | - |
| Height after a figure | `POS.RelHomeAlt` against `BARO.Alt` | steps of -5.0 and -12.7 m (log 30), -3.5 and +8.5 (log 35), -4.5 and +1.1 (log 52) | larger |
| Wind | `XKF2.VWN`, `VWE` | about 1.3 m/s from 300 (fits, logs 30-32) | over 5 m/s, or turns with heading |
| Drag | `drag_mcoef_fit.py --interp` | 0.288-0.303 | outside 0.25-0.35 |
| Turn after take-off | `ANG.Yaw`, `ANG.DesYaw`, `IMU.GyrZ` | flights 1 and 2 | bit 4 turns over 10 deg |
| Script tick | `GUIA` intervals | 92-93 Hz | under 50 Hz |
| Core load | `RPLD.C0`, `C1`, `PM.NLon` | core0 63% mean, 77% p95 in log 52's flight, no long loops | long loops, core1 near saturation |
| XIP cache | `RPLD.XHit` | 85-90% (logs 35, 52) | falls |
| Rate loop | `RTDT.dtMax` | 0.9 ms armed | over 1 ms armed |
| Logging | `DSF.Dp` | no drops after boot | any drop after boot |

- Analyse as the AutoAcro notes say (`../ap_lua/autoacro/CLAUDE.md`,
  "Reading the logs"): run `ekf_gps_check.py` first, take attitude from
  `ANG` and rates from `RATE`, and gate heights from `POS.RelHomeAlt`.
- With `LOG_REPLAY` 1, replay each log through `8ffdd328b5` with
  `EK3_OPTIONS` 0 to see what the check did: on this quad the velocity
  should come out identical and only `XKF4.SV` differ.
- Identify logs by number and `STAT_BOOTCNT`.

## Afterwards

- Keep the logs and the `.elf` together with this card's notes.
- Record the flights in HISTORY.md on the alpha3 release branch, in the
  AutoAcro journal and plan, and in the pr-analysis README of #35637 and
  of whichever carried PRs ran.
- Leave the quad on `EK3_VEL_I_GATE` 500 and `FS_EKF_THRESH` 0.8. Put
  `EK3_OPTIONS`, `EK3_DRAG_MCOEF` and `FLIGHT_OPTIONS` where the flights
  showed they belong, and note it.
