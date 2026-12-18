# RP2350 alpha3-auto-acro flight card: #35637, drag, FLIGHT_OPTIONS bit 4

Four flights on the RPI_UAVFC quad (iFlight 5", M10 GPS with the ELRS
antenna on its arm, CRSF on PIOUART0, MSP DisplayPort OSD), on
`alpha3-auto-acro` at `8346ad8e55`. That is alpha3 `4c6bce5909` with the
ten AutoAcro commits logs 29-32 flew, plus ten commits that have never
flown:

- #35637 at its PR head `d768eba227` (all four patch-ids match):
  `EK3_OPTIONS` bit 4 deweights GPS velocity at high g. Its only evidence
  so far is replay of logs 29-32 (`../ardupilot-pr-analysis/35637/`).
- #35649 at its PR head `413c721a0e` (`FLIGHT_OPTIONS` bit 4): Copter
  does not turn the vehicle for the part of an EKF3 yaw correction faster
  than 1 deg/s. Tested by the SITL autotest `AbsorbFastYawCorrections`
  and the PR's replay of 154 flight logs.

The flights answer:

1. Does #35637 keep log 30's float loop inside the applet's EKF/GPS watch,
   at the normal gate and threshold?
2. Is `EK3_DRAG_MCOEF` 0.30 safe on this quad outside a display, and does
   it give a believable wind?
3. Does bit 4 stop the quad turning for the yaw correction after take-off,
   and otherwise leave heading hold as it was?
4. With 1 and 2, does the display fly clean at the normal gate and
   threshold?

Fly them in order. Flights 2 and 4 each need flight 1 clean. Flight 3
compares against the take-offs of flights 1 and 2. Stop and look at the
data if a flight goes wrong.

## Build

```bash
git checkout alpha3-auto-acro             # 8346ad8e55, as pushed
git submodule update --init --recursive   # ChibiOS 6d91505ce6
git rev-parse --short=8 HEAD
mkdir -p ~/rp2350-flight/alpha3-autoacro

./waf configure --board RPI_UAVFC
./waf copter
cp build/RPI_UAVFC/bin/arducopter.apj ~/rp2350-flight/alpha3-autoacro/
cp build/RPI_UAVFC/bin/arducopter ~/rp2350-flight/alpha3-autoacro/arducopter.elf
```

`build/RPI_UAVFC/bin` already holds this build (2026-12-18, `GIT_VERSION`
`8346ad8e`, ChibiOS `6d91505c`), with both features in its ELF. Flash with
`Tools/scripts/uploader.py --port <port> arducopter.apj`.

Scripts: leave the SD card's scripts as they flew on 2026-12-11 (applet
`3099828`, menu `deb98f4` or later). This card changes no scripts.

## Known hazards

- New EKF behaviour from flight 1 on. With `EK3_OPTIONS` bit 4 set,
  replay of logs 29-32 moved the Loiter velocity by 0.12 m/s median and
  0.57 m/s at most, and the attitude by up to 3.3 deg in the figures.
- #35637 does not fix log 30's heights. In replay the "GPS Glitch" (6.2 s
  instead of 14.2 s) and both height steps remain: they come from the
  receiver's reported speed accuracy, not the velocity test. After any
  figure, treat the displayed height as wrong by 10 m or more, either
  way. Land by eye in Alt Hold or Stabilize.
- GPS altitude can fix wrong at boot (log 32: 12 m high). Watch the height
  on the ground for a minute and arm only once it holds.
- Keep `FLIGHT_OPTIONS` bit 4 clear on every flight but flight 3. It also
  acts in Guided while a script flies rate targets, as AutoAcro's figures
  do, because `input_rate_bf_roll_pitch_yaw_rads` integrates the very
  target it rotates. The PR description names it since 2026-12-18; the
  commit message does not, and no test covers it.
- `AUTA_FEN_ENAB` 0. This branch lacks the fence polygon bindings, so 1
  fails the middle switch with "AutoAcro error".
- Reboot before every flight, and do not fly on a boot older than 60
  minutes: arming across the 71.6 minute `micros()` wrap is still
  unproven. The applet reads `FS_EKF_THRESH` only when it loads, so the
  reboot is also what applies it.
- No RTL or Auto on this card. Land by hand.
- With `COMPASS_MOTCT` 2 the heading drifts as the board warms. Before
  Loiter, check that the heading matches the nose; if not, fly Alt Hold.
- "Takeoff blocked: CPU overload" can be a start-up transient. Disarm and
  reboot.
- With `EK3_DRAG_MCOEF` set, the display's `ahrs:wind_estimate()` call
  warns every 10 s on this branch. Expected and harmless.

## Settings

| | Flight 1 | Flight 2 | Flight 3 | Flight 4 |
|---|---|---|---|---|
| Purpose | #35637, float loop | drag | yaw option | display |
| `EK3_OPTIONS` | found + 16 | found + 16 | found + 16 | found + 16 |
| `EK3_DRAG_MCOEF` | 0 | 0.30 | from flight 2 | from flight 2 |
| `FLIGHT_OPTIONS` | found, bit 4 clear | same | + 16 | bit 4 clear |
| `AUTA_MOVE` | 12 (FloatLoop) | - | - | 0 (display) |
| RC7 (Scripting1) | used | low | low | used |

"From flight 2" means 0.30 if flight 2 was clean, otherwise 0.

On every flight:
- `EK3_VEL_I_GATE` 500 and `FS_EKF_THRESH` 0.8, back from the 1000 and
  1.1 that logs 31-32 used for testing;
- `EK3_SRC1_POSZ` 3, as on 2026-12-11;
- `AUTA_FEN_ENAB` 0, `AUTA_SHOWS` 1, `AUTA_START_W` 0, and every other
  `AUTA_` parameter as log 30 flew it;
- `LOG_BITMASK` as the ground check decides, `LOG_FILE_RATEMAX` 100 (the
  board default) and `LOG_DISARMED` 1.

Reboot after changing any of these.

As found: `EK3_OPTIONS` `____` `FLIGHT_OPTIONS` `____`
`FS_EKF_ACTION` `____` `LOG_BITMASK` `____`

## Ground check, after the flash

- [ ] Messages report `V4.8.0-rp2350-alpha3 (8346ad8e)`, ChibiOS `6d91505c`
- [ ] AutoAcro loads without error (first run 3.3-4.2 s on 2026-12-11)
- [ ] RC7 low; RC, modes and the e-stop switch respond correctly
- [ ] With `LOG_BITMASK` 442366, arm props-off for 30 s, disarm, pull the log
- [ ] Set 442367 (bit 0, ATTITUDE_FAST, added), reboot, arm for 30 s, pull the log
- [ ] In the second log, `ANG` at about 200 Hz and `RATE` at about 500 Hz
- [ ] `DSF.Dp` 0 and `RTDT.dtMax` under 1 ms in both logs; `RPLD.C1` within 5 points of the first

Bit 0 is what gives `ANG` and `RATE` at the loop rate, as the AutoAcro
notes assume. The rate thread logs `RATE` and the PIDs from core1. If bit
0 drops log data or costs core1 more than 5 points, try 438271 (bit 0 with
PID logging, 4096, removed). If that also fails, keep 442366 and accept
`ANG`, `RATE` and `XKF1` at 10 Hz.

Bitmask flown: `______`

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

## Flight 1: #35637 on log 30's float loop

`EK3_OPTIONS` found + 16, `EK3_DRAG_MCOEF` 0, bit 4 clear, `AUTA_MOVE` 12.

- [ ] Settings checked, rebooted, height held on the ground for a minute
- [ ] Take-off as above
- [ ] Loiter, climb to 25-30 m above home (log 30 started at 24 m)
- [ ] Raise RC7: one float loop, entering at about 17 m/s as in log 30
- [ ] Back in Loiter: hover for 30 s, then land by eye in Alt Hold
- [ ] Log pulled

Predictions, from replaying log 30 with the option set:
- `XKF4.SV` peaks about 0.35 in the loop, against 1.62 in log 30. So no
  "AutoAcro: EKF/GPS degraded": the loop flies through to its recovery.
- The GPS still lags the pull by 0.3-0.5 s (`figure_ekf_gps.py`), since
  the option changes how the EKF weighs the GPS, not the GPS. GPS velocity
  several m/s off the EKF in the pull while `SV` stays low is the sign the
  deweighting ran.
- A "GPS Glitch" and a height step can still follow the loop.
- EKF against GPS over the flight within 0.15 m/s mean
  (`ekf_gps_check.py`), as in logs 29-32.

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
  innovations (`XKFD.IDX`, `IDY`) centre on zero.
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
deg/s, mostly in the seconds after the in-flight alignment. Since its new
compass module (2026-11-23) this quad's coupling is 5.9 mG/A, and its EKF
yaw stayed within about 6 deg through Acro that day, so the correction may
be too small to engage it. If so, the flight carried bit 4 without running
it: record it that way, not as a pass. Optional: one Alt Hold flight with
`COMPASS_MOTCT` 0 would give it a real correction to work on.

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
- [ ] Loiter, climb to 40 m or more above home, nose down the display line
- [ ] Raise RC7. Cancel if it comes low, far or out of sight: drop RC7, or switch to Alt Hold, Stabilize or Acro
- [ ] Land by eye, log pulled

The display loses 13-16 m from its start to the Immelmann's entry. Moves
11-20 have not flown on this quad: logs 31 and 32 were cancelled at moves
9 and 10.

Predictions:
- No "EKF/GPS degraded" in the figures. Replayed with the option, logs
  31-32's figures peak at 0.06-0.15 at gate 1000, so about 0.12-0.30 at
  500. Without the option they would read 0.6-1.1 at 500.
- With `EK3_DRAG_MCOEF` set, the start prints a "Wind:" value instead of
  "no estimate".
- The script ticks at 92-93 Hz (`GUIA`), with no long loops and no log
  drops.

Log `____` BOOTCNT `____` Pack `____` Start/end V `____ / ____`
Moves flown: `____`

## What to compare

| Measure | Log field or tool | Reference | Concern if |
|---|---|---|---|
| EKF against GPS | `ekf_gps_check.py` | -0.05 to -0.13 m/s mean, 0 clips (logs 30-32) | worse, or any clip |
| Velocity ratio in a figure | `XKF4.SV` | 1.62 log 30; 0.07-0.49 replayed with the option | above 0.8 |
| GPS lag in a pull | `figure_ekf_gps.py` | 0.4 s best fit, 4.2 m/s rms (log 30) | - |
| Height after a figure | `POS.RelHomeAlt` against `BARO.Alt` | steps of -5.0 and -12.7 m (log 30) | larger |
| Wind | `XKF2.VWN`, `VWE` | about 1.3 m/s from 300 (fits, logs 30-32) | over 5 m/s, or turns with heading |
| Drag | `drag_mcoef_fit.py --interp` | 0.288-0.303 | outside 0.25-0.35 |
| Turn after take-off | `ANG.Yaw`, `ANG.DesYaw`, `IMU.GyrZ` | flights 1 and 2 | bit 4 turns over 10 deg |
| Script tick | `GUIA` intervals | 92-93 Hz | under 50 Hz |
| Core load | `RPLD.C0`, `C1`, `PM.NLon` | core0 34% over log 30's loop, no long loops | long loops, core1 near saturation |
| XIP cache | `RPLD.XHit` | 88-90% (bench) | falls against log 30 |
| Rate loop | `RTDT.dtMax` | 0.9 ms | over 1 ms |
| Logging | `DSF.Dp` | 0 | any drop |

- Analyse as the AutoAcro notes say (`../ap_lua/autoacro/CLAUDE.md`,
  "Reading the logs"): run `ekf_gps_check.py` first, take attitude from
  `ANG` and rates from `RATE`, and gate heights from `POS.RelHomeAlt`.
- #35637's new EKF code runs from flash every IMU frame, so compare core0
  load and the XIP hit rate with log 30.
- Identify logs by number and `STAT_BOOTCNT`.

## Afterwards

- Keep the logs and the `.elf` together with this card's notes.
- Record the flights in HISTORY.md on the alpha3 release branch, in the
  AutoAcro journal and plan, and in the pr-analysis README of #35637 and
  of whichever carried PRs ran.
- Leave the quad on `EK3_VEL_I_GATE` 500 and `FS_EKF_THRESH` 0.8. Put
  `EK3_OPTIONS`, `EK3_DRAG_MCOEF` and `FLIGHT_OPTIONS` where the flights
  showed they belong, and note it.
