# RP2350 release history

Dated record of this repository's setup, releases and refreshes, newest
first, with the work still open at the top. How the branch is built and
how a release is cut are in README.md. What is known about the port itself
is in `libraries/AP_HAL_ChibiOS/rp2350/DEVELOPMENT.md` and in
`../ardupilot-pr-analysis/32995/README.md`.

## Open work

- alpha3 carries #32995 at `146bfa5c1e`, 107 commits on master `460f76262d`
  (2026-12-30, below), with the commits above it restacked. Master pins the
  merged ArduPilot/ChibiOS#113, so the PR has no pin commit; alpha3's pin
  is `646c2da627`, #115 on it. Neither this base nor the
  2026-12-29 one has flown. The one before those flew in log 63
  (2026-12-28, below), which ran DShot600 and the CRSF PIO UART in normal
  running only. The paths for a silent ESC and for a PIO
  UART restarted, closed or given new options, NeoPixel, the bootloader and
  ChibiOS #117 (STM32 only) have not been shown to run.
- `alpha3-auto-acro` is still on the alpha3 of 2026-12-29 and is to be
  restacked. It is `15eef63d93`: alpha3 `c6a548dce1` with the ten
  AutoAcro commits logs 29-32 flew, #35637 at its head `fa460314cd` and
  #35649, `FLIGHT_OPTIONS` bit 4, at its head `413c721a0e`. The 19 patches
  are those of `8ffdd328b5` but for #35637's autotest. It reports
  "V4.8.0-rp2350-alpha3". `8ffdd328b5` flew in log 59 on the R4
  (2026-12-22, evening, below) and `6a64860f96` in log 63 (2026-12-28,
  below). Flights 1-3 of `flight-test/FLIGHT_CARD_alpha3_autoacro.md` are
  still to fly: both logs went straight to the display, with
  `FS_EKF_THRESH` 1.1 and `FLIGHT_OPTIONS` bit 4 on.
- `FLIGHT_OPTIONS` bit 4 (#35649) also acts in Guided whenever a script
  flies rate targets, as AutoAcro's figures do, since that path integrates
  the attitude target the option rotates. The PR description names it
  since 2026-12-18; its commit message's list of modes still leaves Guided
  out. It ran in log 34 at small size and was on, unmeasured, through log
  35's display (2026-12-18, below) and log 52's (2026-12-22). Record:
  `../ardupilot-pr-analysis/35649/`.
- AutoAcro on the quad (2026-12-11, below). Its first figure, a float
  loop in log 30, measured the flying tick the bench was to estimate: 92
  Hz, against the Marmotts' 24.5, at 34% core 0 load. Logs 31 and 32
  flew the display's first eight and nine moves with `EK3_VEL_I_GATE`
  1000 and `FS_EKF_THRESH` 1.1, field test settings to return to 500 and
  0.8 (with a reboot, as the applet reads the threshold at load). Keep
  `AUTA_FEN_ENAB` 0, and start a display 40 m or more up: it loses 13-16
  m from its start to the Immelmann's entry. Log 35 (2026-12-18, below)
  flew the display to move 13 with the gate back at 500 and #35637 on,
  but `FS_EKF_THRESH` still 1.1, and aborted at LoopSpin's 18 m height gate
  after the Split-S's GPS glitch stepped the EKF height down; it had
  started at 31.6 m. Log 52, on the R4 (2026-12-22, afternoon, below),
  started at 32.9 m, flew seven moves and aborted at the PivotLoop's 20 m
  gate at 17.1 m, which GPS agreed with: start at 40 m. Log 59 (2026-12-22,
  evening, below) started at 40.4 m, flew to move 13 and aborted at
  LoopSpin's gate, 24.4 m against the 31.0 it asked: start at 50 m. Log 63
  (2026-12-28, below) flew two displays from 34.2 and 32.9 m and both
  aborted at the same gate, at 22.2 and 26.3 m.
- AutoAcro has no wind estimate on the quad, as `EK3_DRAG_MCOEF` is 0.
  Logs 29-32 fit 0.29-0.31 (2026-12-11, evening, below); the Marmotts
  flew 0.20-0.22 from 2026-09-28 with clean EKF-against-GPS. Setting 0.30
  is a change to the EKF; fly it first outside a display.
- The applet calls `ahrs:wind_estimate()`, which this branch keeps as a
  shim for `get_wind()` with a warning that repeats every 10 s; the
  SmallFastDrone fork has no `get_wind()`. Fix it in the applet. The
  warning is set as a scripting error, which the scripting pre-arm check
  reports ("PreArm: Scripting: ahrs:wind_estimate Use get_wind", logs 35
  and 52),
  so after a display the quad does not arm again until rebooted.
- With GPS height (`EK3_SRC1_POSZ` 3), a figure leaves the EKF's height
  wrong by metres for 15 s or more (log 30, 2026-12-11, below): the GPS
  lags a 6 g pull, EKF3 falls back to the baro with an offset that took
  in the baro's error from the pull, and switches back onto a GPS
  altitude still 11 m out. On baro height (`EK3_SRC1_POSZ` 1) the EKF
  would fuse the baro's +19 m in the pull instead. Shield the baro from
  the airflow, then choose. EKF3's side is upstream behaviour; candidate
  rules ARCH-30 and ARCH-31 are in the aap repository's
  `RULES_PROPOSED.md`. GPS altitude can also start out wrong: log 32's
  boot fixed 12 m high, the EKF's origin took it, and the EKF read about
  10 m low through the display (2026-12-11, evening, below). Before
  arming, watch the height on the ground for a minute and arm only once
  it holds. Log 35 repeated log 30's pattern after its Split-S: -3.5 m at
  the glitch, up to 9 m low for 9 s on the baro, +8.5 m at "Glitch
  cleared". On the ground in log 34 GPS altitude walked 4.2 and 4.6 m with
  its vertical speed near zero and the baro flat (2026-12-18, below). Log
  52 fell back at the Immelmann's end: -4.7 m, 1-3 m below GPS on the
  baro, +1.1 m at "Glitch cleared" (2026-12-22, afternoon, below).
- To read figures in the detail the AutoAcro notes assume, log `ANG` and
  `RATE` at the loop rate: `LOG_BITMASK` 442366 lacks bit 0, so they and
  `XKF1` log at 10 Hz on the quad. Not on this quad (Andy, 2026-12-18): its
  microSD's SPI path is too slow for fast attitude logging, so a test that
  needs it, such as #35649 in Guided's rate path, flies on a different
  quad. RPI_UAVFC's `defaults.parm` comment on `LOG_FILE_RATEMAX` says 100
  leaves headroom with `ATTITUDE_FAST` and PID logging, which this
  contradicts.
- chibios-upstream: #792-#796, and Eric's RTC alarm fixes #772 and #802,
  are merged and in ArduPilot/ChibiOS master's port (#802 answered the comment on
  repeating alarms more than 366 days apart; 2026-12-13, below). Seven
  more RP commits on trunk since `c018723beb` wait for a full refresh
  with bench tests: USB #744, #774 and #775 (endpoint zero, beside
  #32995's USB boot-stall fix), the system tick #746 and #765, RISC-V
  bootrom pointers #763 and EFL debug checks #766. From #113's fifth AI
  review, #817 (ADC DMA completion routed to the allocating core) and
  #818 (PAL callback and parameter sampled together) merged and are in
  the backport (2026-12-13, evening, below). Issue #816, the SIO TX-end,
  I2C, PWM and other SMP races, is assigned to Eric (2026-12-13, night,
  below); take each fix into ArduPilot/ChibiOS as it merges. None of them
  reaches ArduPilot as #32995 places the drivers. Taking trunk's #241
  into the fork would need `port_lock()` removed from ArduPilot's
  `c1_main()` in step.
- #794 found that an overrun on the RP SSP drops the frame, so the RX
  DMA stays one short and the transfer hangs rather than completing.
  ArduPilot's fork now counts it in `spi_lld_abort()` (2026-12-10), but
  the transfer still ends in an SPI timeout. From the documented
  behaviour, not seen on hardware.
- The refresh and the new boot sequence flew on 2026-12-11 (log 29,
  below): CRSF on a PIO UART, DShot, the battery voltage and arming. PWM
  and the analog OSD have still not run in flight. COM15 runs #32995's
  `0ed0a32d2b`, not alpha3 (2026-12-13, evening, below). Its
  Simulation-on-Hardware firmware and parameters are backed up, untracked,
  in
  `../ardupilot-pr-analysis/32995/data/com15-backup/2026-12-09-before-refresh/`
  on the bench PC; the note of 2026-12-11 that the directory was missing
  does not hold there.
- Issue #3 (alpha1, RPI_UAVFC): with a companion computer on SERIAL3, a
  PIO UART, at 115200-921600 baud, periodic MAVLink streams stop for
  good once a ground station downloads the parameters, while replies and
  heartbeats still pass; USB and SERIAL1 keep streaming. alpha3's buffer
  fix (below) explains the stall at 921600 and the failed MAVFTP, not
  the streams. Everything still seen bypasses the stream queue, which
  suggests it is stuck behind a message that never sends, but no
  streamed message is too big for 255 bytes. Reproduce it on the bench
  with J3 wired to the Debug Probe's UART (COM10).
- Issue #4 (alpha1, RPI_UAVFC R3): the receiver and GPS lose 5 V as soon
  as a battery is connected, though Betaflight powers them. The reporter
  suspects the R3 board's ideal diode and is to try a production board on
  2026-12-10. On the COM15 board over SWD, GPIO18 and GPIO19 are SIO
  outputs driven high with their pads reading high, and Betaflight drives
  both high too, so the firmware is not the cause, whichever is which.
  GPIO18 is the 9 V rail (`RELAY2`) and GPIO19 the 5 V rail (`RELAY3`),
  as #32995 has them since 2026-12-25; the names were swapped before.
- #35358 merged on 2026-12-30 as `sincosf_fast()` in AP_Math, and alpha3
  has it from master (2026-12-30, below). The older version, a helper in
  NotchFilter.cpp with the same arithmetic, flew on alpha2 and alpha3;
  `sincosf_fast()` has not flown on this branch.
- All four ESCs reported a burst of telemetry errors 0.8 s after arming
  in log 25 of 2026-12-08, with the motors still stopped in the arming
  delay: 3.8-6.8%, decaying to 0 before takeoff. Log 18 of 2026-12-05,
  same quad and same output settings, has none at arming. Log 25's
  logging restarted at the arming instant (below), which log 18's did
  not. Log 29 of 2026-12-11, logging since boot, had none from 25 s
  after boot to the end, arming included. One flight; see whether it
  stays away.
- The Pico 2 dropped off USB twice on 2026-12-05 (evening, below): the
  firmware got through setup, then the board left USB until replugged.
  On 2026-12-06 it was replugged and a probe wired, and 120 closed-port
  reboots brought no vanishing. That points at the USB connection or its
  power, but nothing was captured. If it vanishes again:
  `vanish_capture.py` with the probe
  (`../ardupilot-pr-analysis/32995/tools/pico2_bench/`).

  An optional test of the wiring: unwire the probe and soak again. Pico2
  ships in alpha2 all the same, and the drop-outs are not listed among
  the README's known limitations (decided 2026-12-07).
- The USB boot stall fix is #32995's `207159084d` (`98ca79e10c` before
  the fold of 2026-12-08, below).
  It is clean in 142 closed-port boots on the Pico 2, but has not flown,
  and RPI_UAVFC, which shares the code, has not been tried. USB is not
  used in flight, so the bench is its evidence.
- Parameter download over USB takes 81-83 s on the Pico 2, about 15
  parameters a second. Not investigated.
- RPI_UAVFC's servo outputs 5-10 and the buzzer's hand-over of its PWM
  slice have run only on the bench (2026-11-26 below). alpha2's release
  notes say the LED output moved from 5 to 8: a board that stored
  `SERVO5_FUNCTION` 120 keeps it, and GP1 then carries the LED signal
  until it is set to 0. The flight wing's powered bench found
  its ESC lead on the LED connector (2026-11-27, later), and the flight
  quad still stores `SERVO5_FUNCTION` 120 (2026-12-08 and 2026-12-11,
  below).
- OneShot and output 8 at function 0 flew on the wing on 2026-12-05
  (below), and Andy reports its buzzer sounded in those flights.
  #35410's rate-thread part has run only on the bench: it needs OneShot
  motors on Copter or QuadPlane.
- Upstream, not the port: Plane's fixed-wing input shaping (`7e7960e032`)
  is reset to error/tau whenever the Euler roll reads 90 deg or more. On
  2026-12-05 that sent the wing's shaped pitch target to -67 deg after a
  near-vertical TAKEOFF launch, and the wing dived in. ArduPilot/ardupilot
  #35564 resets it to the demand at rest, and #35565 rate-limits "Bad
  launch AUTO"; neither has flown.
- QuadPlane's rate thread stalls 3-4 ms within 0.15 s after disarm, before
  and after #35395's review (bench note 2026-11-26). Copter's stalls the
  same way at disarm: 4.7-5.1 ms on 2026-11-07, 2.5-4.3 ms on 2026-12-05.
  Disarmed, so harmless as it stands; not investigated.
- #32995 and #35395 both change the rate thread: #32995 its stack size
  and overrun test in Copter's copy, #35395 where it lives. Whichever
  merges second has to carry #32995's two changes into
  `libraries/AP_Vehicle/rate_thread.cpp`, as this branch does; #34436
  likewise for its notch update rate.
- Open the dropped-sample print fix as its own upstream PR.
- #35513's flash image has flown: the quad ran `autoacro.lua` from it
  in Loiter on 2026-12-08 (below), at 38-41% load against log 19's
  30-40% with no script, and again in log 29 of 2026-12-11, where its
  first run took 4.05 s. AutoAcro's figures flew from it in logs 30-32
  of 2026-12-11 (below): a float loop alone, then two displays to their
  ninth and tenth moves, at 92-93 Hz. #35552 ran on the quad at each of
  those boots: AutoAcro adds a table of 52 parameters, and its first run
  took 3.4 s on 2026-12-08 and 3.3-4.2 s on 2026-12-11, where the bench
  took 19.9 s to load a script adding 52 without #35552. #35553 has run
  only on the bench. #35552, #35553 and #35554 merged on 2026-12-15 at
  the heads #35513 carried, and #35513 was rebased onto master
  `b8362e4470` as `518c2c82c6`, its own 14 commits unchanged
  (`../ardupilot-pr-analysis/35513/`). alpha3 has carried the three from
  master and #35513 at that head since 2026-12-15, and log 52 loaded and
  flew AutoAcro on it on the R4 (2026-12-22, afternoon, below); with
  `SCR_DEBUG_OPTS` 8 the log does not say the script ran from the image.
- #35637, EKF3 GPS velocity deweighting at high g (`EK3_OPTIONS` bit 4,
  `GpsHighGDeweight`), came from logs 29-32 and is open at `d768eba227`
  (2026-12-12, below). It is not in alpha3 but is in `alpha3-auto-acro`,
  and flew with the option on in logs 34 and 35 (2026-12-18, below): in
  replay, without it log 35's Split-S would have read a velocity test
  ratio of 3.90 instead of 0.54. The like-for-like with log 30, its float
  loop alone at `EK3_VEL_I_GATE` 500 and `FS_EKF_THRESH` 0.8, is still to
  fly. Record: `../ardupilot-pr-analysis/35637/`. Since 2026-12-18 the PR
  widens the GPS velocity check by the receiver's reported speed accuracy
  instead (`GpsHighGVelCheck`, still bit 4), and is three commits at
  `3df4f0cd91`, AP-Review ACCEPT on 2026-12-20; that head first flew on
  SmallFastDrone's throw quad on 2026-12-22 (log 33, `EK3_GLITCH_RAD` 0,
  so only its ratios moved; `../ardupilot-pr-analysis/35637/`), and on
  this quad in log 59 the same day: peak ratio 0.50, 0.76 replayed with the
  option off, velocity identical (2026-12-22, evening, below).
  Log 52 flew the old `d768eba227` again, peak velocity ratio 0.46
  (2026-12-22, afternoon, below). Replayed through `8ffdd328b5`, logs
  30, 35 and 52 give the same velocity with the new option on and off, as
  `EK3_GLITCH_RAD` 0 fuses a failed sample anyway: on this quad it moves
  only the test ratios, log 30's float loop 0.77 to where it tripped (1.62
  flown) and log 35's Split-S end 0.86 (3.90 off), and log 52's height
  steps replay unchanged. At `EK3_GLITCH_RAD` 25, where a failed check is
  not fused, log 52 is unchanged either way, and log 35 rejects the GPS
  position as well after its Split-S's glitch, which this PR does not
  widen: its estimate parts from the flown one by up to 4.2 m/s, then
  comes back about 6 m in 0.5 s, a lurch Loiter would fly. A flight at 25
  was discussed, not decided.
- The quad's GPS is swamped by its ELRS receiver's telemetry, whose
  antenna is an inch from it (2026-12-09, below). That explains its
  reception varying from flight to flight, 6-12 satellites median in
  flight. It also explains the speed accuracy behind every "GPS Glitch",
  including two EKF velocity failsafes in hard Acro on 2026-12-05 (in
  Loiter or Auto, `FS_EKF_ACTION` 2 would have switched to Alt Hold), and
  the 30 m height drift of 2026-12-08. With the antenna moved onto an arm
  (log 28) most of it is gone. Whether the rest is the receiver or the
  session needs the transmitter switched off for a minute with the
  antenna in its new place. A lower telemetry ratio would cut what is
  left either way. The level, `UBX2` magI/magQ, reads 130-145 with the
  transmitter off. Log 29 of 2026-12-11, transmitter on throughout and
  the antenna on its arm, read 111-180 and flew on 15 satellites; its
  105 s to a fix on the ground was not the receiver (below).
- RXDELAY 3 has flown on RPI_UAVFC (2026-12-05, flights, below). On a
  Pico 2 it has run on the bench only (2026-12-05, evening): thirteen
  boots and a byte-for-byte read-back of the app. Laurel has not run it.
- The quad-page spare flash fix is local: carry it into whichever of
  #32995 and #35513 merges second.
- When #35550 merges, move the local SRAM registry entry for
  `EKF3_predict_covariance` into #32995; if #35513 merges, likewise the
  local hwdef commit that turns flash images on.
- Log 8 of 2026-11-07 dropped 0.3 s of logging on the ground after
  disarm, which no log on `1f8685e9` did. Logs 9, 18 and 19 were clean,
  but log 25 of 2026-12-08 dropped 141 messages, 0.15 s, on the ground
  while disarmed (below). Neither drop came in flight. The card's write
  latency and the 25 MHz microSD clock remain the candidates.
- The GPS failsafe and #32995's commit 48 remain unflown; the quad has no
  half-duplex port, so commit 48 needs another device or airframe.
- The quad's settings for Auto: `WP_ACC_Z` 10 with `WP_SPD_DN` 10 (25
  by 2026-12-08) make RTL's landing come in fast, and GPS height
  (`EK3_SRC1_POSZ` 3) wandered 3 m on the ground against the baro's
  0.3 m on 2026-11-07, and up to about 30 m in flight on 2026-12-08
  (below). Fly RTL's landing again with `LAND_SPD_HIGH_MS` set or the
  vertical defaults, and on baro height (`EK3_SRC1_POSZ` 1), though the
  baro spread 4-5 m above 7.5 m/s in log 29 of 2026-12-11 (below). Set
  `LOG_DISARMED` 1 rather than 2, so a USB session does not stop the log
  until arming (2026-12-08); logs 34-35 still had 2, and log 34 lost 12
  minutes on the ground to it. The PIO OSD on its fractional divider first
  flew in logs 34 and 35 (`OSD_TYPE` 6, 2026-12-18, below), the quad now
  on analog video. Log 35's DVR video broke up as weak analog RF, not from
  the OSD (2026-12-18, later, below).
- The PIO OSD can take 20-50 s after power-on to appear with the quad's
  camera (logs 35 and 37), then rolls in from the bottom: GPIO23, the sync
  comparator's output, carries no sync pulses for that long, while the
  camera's picture reaches the goggles, and the scan-out switches to NTSC
  within 3 s of the first (2026-12-18, night, the PIO OSD's start-up delay,
  below). The bench camera on COM15 locks at once. In the README's known
  limitations. Next: the quad's camera on COM15, to tell the camera from the
  quad's video input ahead of the comparator.
- An analog OSD on the H7: the PIO OSD's approach, with the H7's own
  comparator and DAC in place of U9 (2026-12-18, night, below). A
  clean-room design, not SP Racing's Pixel OSD. Not started.
- Drop the local load measurement commit, "AP_HAL_ChibiOS: keep load
  measurement running across threads.txt reads", when
  ArduPilot/ardupilot#33366 merges; it is not for #32995. It fixes an
  upstream bug: master's `sysStopLoadMeasure()` only requests a stop,
  taken at the next idle entry, so the `sysStartLoadMeasure()` straight
  after it in `Util::thread_info()` does nothing and every other
  `threads.txt` read freezes LOAD and PEAK, on STM32 as well. #33366's
  `ca78096f50` makes the same fix for one core; the local commit is its
  per-core form, which #32995's per-core measurement needs. It also
  changes STM32 output, so it could not go into #32995's STM32-neutral
  commits.
- Mission Planner loads an `.apj` only through the bootloaders rebuilt on
  2026-12-07 (below). A board on the October bootloader takes this
  firmware once by `uploader.py`, or the bootloader by BOOTSEL and the
  UF2; after that, Mission Planner's Bootloader Update installs the new
  bootloader from the firmware. alpha2's release notes say so.
  QGroundControl is untried.
- The rebuilt bootloaders carry the ChibiOS changes since 2026-10-28.
  RPI_UAVFC has run its new one through boot, erase, program and verify,
  and installed it from the firmware; Pico2's and Laurel's are built
  only, and the firmware can now write them.
- After Disconnect, Mission Planner's firmware load sometimes asks to
  unplug the board: its own threads take the heartbeats it is waiting
  for (below). Load firmware while connected.
- Laurel binaries, once Laurel has flown on the current code.
- A single UF2 holding the bootloader and the firmware, skipping the
  parameter area, would make a first install one copy. Needs trying on a
  board.
- Raspberry Pi's trademark rules want written consent for the logo outside
  product listings. The README carries it; no consent is recorded here.
- The `main` branch still holds the placeholder README from the
  repository's creation.
- `grant_push.py` grants only branches of this repository, so a push from
  `modules/ChibiOS`, as for `rp2350-releases`, has to be run by hand. The
  submodule has no pre-push hook.
- A Renode test in this repository's CI, to add when Renode support for
  the RP2350 is incorporated.
- R4 boards: measure the current input's disarmed zero at a cold boot and
  warm, repeat a calibration flight and refit the quad's compass. Then
  update the port's current-input text (`rp2350/DEVELOPMENT.md`, the
  RPI_UAVFC README and `defaults.parm`'s comment), which describes only
  the 82.5k R3 boards and now disagrees with the top-level README. The
  quad (`99F517D8`) read -4.0 A at a die temperature of 9.4 C and
  +0.1 A at 17.8 C on a cold boot on 2026-12-08, about 1.7 mV/C at
  `BATT_AMP_PERVLT` 295, below the README's 2-3 mV/C. Log 29 of
  2026-12-11 read -0.5 A at 15-18 C before arming and -4.3 A at 8-10 C
  after landing, the same slope, and its consumed total ended at
  -305 mAh. The R4 (`EDA96A12`, log 52) read one ADC count, 0.8 mV
  (-0.20 A at `BATT_AMP_OFFSET` 0.0015), disarmed at every die temperature
  from 14 to 20 C, before arming and after landing, so no drift it can
  resolve; its consumed total ended at +126 mAh (2026-12-22, afternoon,
  below).
- The quad's compass: its coupling to battery current fell by about a
  third between 2026-10-30 and 2026-10-31, so the refitted `COMPASS_MOT`
  now over-compensates. Find what changed on the airframe; once it is
  fixed, fly a calibration flight with `COMPASS_MOTCT` 0 and refit.
  Charger figures for the packs are still owed to anchor the current
  scale. On 2026-11-07 the coupling was back within 10% of the refit's,
  so which pack flies, or how it is strapped, is the likelier variable;
  the compass's static offset also moved about 100 mG between logs 8 and
  9, when the pack was changed.
- With `COMPASS_MOTCT` 2 on an R3 board, the current input's drifting
  zero is applied to the compass on the ground: on 2026-11-07 it turned
  the heading -8.5 degrees cold and +20 warm, and failed the mag-field
  arming check. Throttle-based compensation (`COMPASS_MOTCT` 1) fitted the
  in-flight interference as well and is zero on the ground; not flown.
- The OSD thread has 96 of 1504 bytes of stack free on 2026-12-05,
  2026-12-08 and 2026-12-11, 104 before (`STAK`), with MSP DisplayPort
  in use. Not investigated. With the PIO OSD (log 34, 2026-12-18) it had
  824 bytes free, and its core 1 thread `OSD_c1` 796 of 992.
- Upstream, not the port: Copter's pre-failsafe yaw reset is served from
  the GSF and fails the compass for the rest of the flight. On 2026-10-30
  it fired mid-flip as the GSF lost track and left the yaw 110 degrees
  wrong; on 2026-10-31 the GSF was 16-35 degrees wrong in Loiter while
  reporting 0.4-1.4 degrees of spread. Not raised upstream.
- Radio failsafes on the ground, all disarmed: log 7 of 2026-10-31,
  logs 17 and 19 of 2026-12-05 and log 25 of 2026-12-08. Log 25's was
  the receiver: its bytes fell and its link quality restarted from 0,
  with no byte dropped on the PIO UART, while the transmitter was being
  handled. The others were not investigated.
- SmartAudio on an RP2350 half-duplex port answers only with
  `VTX_OPTIONS` bit 4 (the leading zero byte), which Betaflight always
  sends there. Candidate: default the zero byte on for a port whose line
  rests low, or document it for RPI_UAVFC. Not started. On the quad
  (SERIAL4, `VTX_OPTIONS` 0, log 34 of 2026-12-18) it re-announced the
  VTX every 2.5 s and re-saved `VTX_BAND` and `VTX_CHANNEL` every second
  for the first 100 s the log kept, and was quiet by 445 s.
- COM15's IMU stopped initialising on 2026-12-14 after its flash was
  written back over SWD, and came back only with a reflash; the cause is
  not known (below).
- RPI_UAVFC R4's Puya PY25Q32HB boot flash ships with QE clear, so the
  bootrom's quad probe fails and the board executes in place on BBh dual
  I/O, at half the R3's flash bandwidth (2026-12-21, below). Fixed on
  alpha3: ChibiOS `RP_QMI_SET_QUAD_ENABLE` (chibios-upstream#897, on
  ArduPilot/ChibiOS#113, alpha pin `284542299c`) sets QE once at boot,
  turned on in RPI_UAVFC's hwdef; load went from 35% to 23% at default
  parameters. #32995 has it too (2026-12-22, below). The bootloader is not
  built with it, so a new board runs dual I/O for its first boot. AP-Review
  notes that the write runs before `start_core1()` holds core 1 in reset,
  so a core 1 left running by a bootloader jump could fetch from flash
  meanwhile; not checked whether ours can, and a fix goes upstream first.
  Puya's 20 ns minimum chip select
  deselect between reads is met with no margin (20 ns on the pins);
  `RP_QMI_MIN_DESELECT_NS` 20 gives 25 ns. The R4 flew with it in the quad
  in log 52 (2026-12-22, afternoon, below), at the R3's load on the same
  parameters.
- The R4 in the quad sees about 1.4 times the R3's vibration (log 52
  against log 35, 2026-12-22, afternoon, below), with a quiet-flight floor
  4-6 times higher, and clipped twice braking at low throttle in Loiter,
  where the R3 reached the same peaks without a clip. Check how the board
  is mounted before the next display. Log 59 (2026-12-22, evening, below)
  had no clips, and its hover read 10.7, 13.5 and 11.0 m/s2 against log
  52's 12.3, 19.8 and 13.3 and log 35's 7.8, 13.3 and 8.5. Whether the
  mounting was changed in between is not recorded. Log 63 (2026-12-28,
  below) had no clips either, but its hover Z read 16.7.

## 2026-12-30 - #32995 with #35358 and #35853 merged, alpha3 restacked on it

#32995 went from `07b21b6bc6` on master `c48f309951` to `146bfa5c1e` on
`460f76262d`, still 107 commits.

- #35853 merged, a define for DShot sends locking shared DMA. The PR sets
  it to 0 on RP2350 in place of its DMA handle null checks, which are
  dropped. alpha3 had the same conflict in `dshot_send()` and takes the
  PR's version.
- #35358 merged. The PR turns `sincosf_fast()` on for RP2350 and places it
  in SRAM, so alpha3's three commits for the notch's sine and cosine are
  dropped.
- The PR no longer has its two `--consistent-builds` commits, for the
  ChibiOS build and flash.c's line numbers. They are now #35965, still
  open, so alpha3 is without them until it merges.
- The other 153 commits above the PR are unchanged. alpha3 went from
  `ac3412e56b` to `cb338b876d`, before this record.
- Copter and Plane for RPI_UAVFC and Copter for Pico2 build with no
  warnings, and test_notchfilter and test_sincosf_fast pass. It has not
  run on a board or flown.
- The old head is the local `pre-rebase/alpha3-20261230`.

## 2026-12-29 - #32995 at 107 commits on a newer master, alpha3 restacked on it

#32995 went from `36ac47e780`, 111 commits on master `8463fe86f8`, to
`07b21b6bc6`, 107 on `c48f309951`, and was pushed the same day.

- Three commits merged on their own and arrive with master: #35852, the
  rate thread's signal after the unlock, #35854, the SPI clock guard, and
  #35855, `Scheduler::delay()`.
- "make UART thread start-up safe to race" is dropped: `_begin()` creates the
  thread unconditionally, so nothing reaches the check. Without it,
  RPI_UAVFC started its ports in all 20 bench boots, 5 of them simulated
  power-ons. Record: `../ardupilot-pr-analysis/32995/bench-2026-12-29.md`.
- Only #107, RCOutput's DMA handle checks, changes STM32 output, +16 B on
  MatekF405. #35853 proposes most of it on its own.
- alpha3 went from `c6876fb5e0` to `b87df44b36`, before this record, and
  `alpha3-auto-acro` from `f7f8f6926a` to `15eef63d93`. alpha3's tree is the
  old one merged with master, less the UART commit. Auto-acro takes
  #35637's test from its new head, as master now has one Replay test per
  case.
- Copter and Plane for RPI_UAVFC and Copter for Pico2 build on alpha3, and
  Copter for RPI_UAVFC on auto-acro, with no warnings. On auto-acro in
  SITL, Copter's ReplayGPSHighGVelCheck, ReplayGPS,
  AbsorbFastYawCorrections and ScriptingLuaImage (built with images on) and
  Plane's EK3GPSHighGLaunchYaw pass.
- The old heads are the local `pre-rebase/alpha3-20261229` and
  `pre-rebase/auto-acro-20261229`. Neither new head has flown.

## 2026-12-28, later - #32995 folded to 111 commits, alpha3 restacked on it

#32995 went from `929798d38f`, 143 commits, to `36ac47e780`, 111 on the
same master, `8463fe86f8`, with the same tree. It was pushed the same day.

- Folded: the commits log 63 ran, the documentation, tool and registry
  corrections, and the silent ESC and PIO UART changes. Log 63 did not run
  the new paths of those last two; Andy decided that DShot and RC on a PIO
  UART flying with nothing broken was enough. The refusal of hardware UART
  options, NeoPixel, the OSD's late release, the bootloader, the exception
  reset and Laurel's OSD default stay as their own commits.
- #1-106 leave STM32 output unchanged and #107-111 change it. 96 builds of
  the new commits passed with no warnings. Map, builds and script:
  `../ardupilot-pr-analysis/32995/tools/fold-20261228/`.
- alpha3 went from `2c0ac3f2c3` to `4a5114c15d`, before this record, and
  `alpha3-auto-acro` from `6a64860f96` to `f7f8f6926a`. Every commit keeps
  its tree, message, author and dates, so nothing was rebuilt. The old heads
  are the local `pre-rebase/alpha3-20261228` and
  `pre-rebase/auto-acro-20261228`.

## 2026-12-28 - log 63: #32995 at 929798d38f flown, two displays to move 13

Log 63 (`STAT_BOOTCNT` 70) is the first flight of `alpha3-auto-acro`
`6a64860f96`: alpha3 `79ccc6bd47`, #32995 at `929798d38f`, ChibiOS
`646c2da627`. It is the R4 quad on log 59's parameters but for the gyro
calibration, ground pressure and statistics, so `FS_EKF_THRESH` was still
1.1 and `FLIGHT_OPTIONS` bit 4 on, and the flight card's flights 1-3 were
not flown. 172 s airborne: Loiter, a display, Loiter, a second display,
Loiter, landed.

The port ran as before:

| In flight | Log 52 | Log 59 | Log 63 |
|---|---|---|---|
| Load, core0 / core1 median | 61% / 66% | 61% / 66% | 61% / 66% |
| `PM.Load` | 41% | 41% | 40% |
| XIP hit rate, median | 84.7% | 85.1% | 84.9% |
| Rate loop, worst step | 0.90 ms | 0.87 ms | 0.89 ms |
| Long loops, internal errors | 0 | 0 | 0 |
| Log drops after boot | 0 | 0 | 0 |
| ESC error rate, worst | 0% | 0.02% | 0.01% |
| IMU clips | 5 | 0 | 0 |

RC link quality held 100%, with no bytes dropped on the CRSF or GPS UARTs.
The RunCam UART dropped some, as in logs 52 and 59. `c1_main` has 536
bytes of stack free, unchanged. The rate loop's worst step while armed was
2.18 ms, 0.1 s after arming and before take-off.

What this covers of the PR's 2026-12-25 commits is DShot600 to four
answering ESCs and a CRSF PIO UART left open. Nothing in the log shows a
silent ESC, a PIO UART restarted, closed or given new options, or NeoPixel
running, and it does not say which bootloader was on the board.

Both displays completed 13 of 20 moves and aborted at LoopSpin's gate, 31.0
m above home, because they started low. GPS altitude agreed with the EKF's
height to about 2 m at both gates.

| | Log 59 | Log 63, first | Log 63, second |
|---|---|---|---|
| Start, above home | 40.4 m | 34.2 m | 32.9 m |
| At LoopSpin's gate | 24.4 m | 22.2 m | 26.3 m |
| At the PivotLoop's gate (20 m) | 29.5 m | 20.0 m | 21.3 m |
| `XKF4.SV`, peak | 0.44 | 0.45 | 0.46 |
| Lowest pack voltage | 18.98 V | 20.76 V | 20.32 V |

- EKF against GPS was -0.02 m/s mean, with no "GPS Glitch" and no height
  step over 1 m. The receiver's speed accuracy peaked at 2.79 m/s, above
  log 52's 2.58, which did glitch, so the peak alone does not decide it.
- Not replayed with `EK3_OPTIONS` 0, so what #35637 changed here is not
  known.
- GPS was slow and weak: first 3D fix 111 s after boot, then "High GPS
  HDOP" for about 3 minutes, 10 satellites at arming against 14 in logs 52
  and 59, and 8 at the lowest in the displays. The cause is not known.
- Hover vibration was 10.7, 16.6 and 16.7 m/s2 on X, Y and Z, against log
  59's 11.5, 13.8 and 12.0 by the same measure.
- "PreArm: Check mag field (xy diff:248>150)" showed once, 47 s before
  arming. The compass is still not calibrated on the R4.
- 308 mAh at the end by the current input.

## 2026-12-26 - alpha3 restacked on #32995's commits of 2026-12-25

#32995 went from `055b10d0f6` to `929798d38f`, 143 commits on the same
master, `8463fe86f8`.

- alpha3 went from `364a3b3d9c` to `958761d702`, before this record: 149 of
  its 150 commits patch-identical by `git range-diff`, the other, "don't
  hold the rate thread for oneshot pulses", in context lines only. The
  records of log 59 and the flight card's 50 m start, committed locally on
  2026-12-22 and missed by the restack of 2026-12-24, are on top.
  `alpha3-auto-acro` went from `47ec4e2dff` to `73fa094d61`, all 19
  identical. The old heads are the local `pre-rebase/...-20261225-origin`
  branches.
- The PR now reports a PIO UART's baud rate and keeps it on `begin(0)`,
  which was open here since 2026-12-08, and names RPI_UAVFC's 5 V and 9 V
  enables the right way round.
- Builds, no warnings: alpha3's Copter on RPI_UAVFC, Pico2 and Laurel, and
  Plane, Rover and the bootloader on RPI_UAVFC; `alpha3-auto-acro`'s Copter
  on RPI_UAVFC, Laurel and MatekH743. Only the heads were built.
- Autotests, all passed, on `alpha3-auto-acro`: Copter's
  RateThreadPrimaryGyroDt, DynamicRpmNotchesRateThread,
  ThrottleGainBoostRateThread, RateThreadPostFilterGyroLog, PIDNotches,
  DynamicNotches, DynamicRpmNotches, CompassMotFastRate, ThrowDropYawAlign,
  CRSFVTX, SmartAudioVTX, AbsorbFastYawCorrections and Replay; QuadPlane's
  FastRateThread and QHoverPilotDescentSpeed; Plane's FFTPrearms and
  EK3GPSHighGLaunchYaw. Unit tests and ScriptingLuaImage were not run.
- Not run on a board, and not flown.

## 2026-12-24 - ArduPilot/ChibiOS#113 merged, alpha3 restacked on #32995

#113 merged on 2026-12-23 as `db3bff87bd`, and ArduPilot master took it in
`8463fe86f8`. #32995 was rebased onto that as `055b10d0f6`: its two pin
commits dropped, the other 100 patch-identical.

- The alpha pin is `646c2da627`: #115's one commit, still open, on
  `db3bff87bd` (local ChibiOS branch `rp2350-alpha-pin-20261224`). Against
  the old pin `284542299c` it adds only ArduPilot/ChibiOS#117, bounded
  waits in the STM32 SDMMC driver. It does not descend from the old pin.
- alpha3 went from `b3862086cb` to `ae6774b8fb`: 147 of its 148 commits
  patch-identical by `git range-diff`, the other the pin commit, which was
  the only conflict. `alpha3-auto-acro` went from `8ffdd328b5` to
  `47ec4e2dff`, on top of it, all 19 identical. The old heads are the
  local `pre-restack/...-20261224` branches.
- #35358 stays at the version that flew; its head is now `7d4e8c1a5b`.
- Builds, no warnings: alpha3's Copter on RPI_UAVFC and Pico2 and Plane on
  RPI_UAVFC; `alpha3-auto-acro`'s Copter on RPI_UAVFC, Laurel and
  MatekH743. RPI_UAVFC has the same 1140 functions in SRAM as `8ffdd328b5`.
- Unit tests, on `alpha3-auto-acro`: `test_bitmask`, `test_math_double` and
  `test_rotations` fail, as on 2026-12-22; the other 81 pass.
- Autotests, all passed. alpha3: RateThreadPrimaryGyroDt,
  DynamicRpmNotchesRateThread, ThrottleGainBoostRateThread,
  RateThreadPostFilterGyroLog, CompassMotFastRate, PIDNotches,
  DynamicNotches, DynamicRpmNotches, SmartAudioVTX, CRSFVTX,
  CompassSlotPriorityMismatch, ScriptingLuaImage (SITL built with
  `--define AP_SCRIPTING_LUA_IMAGE_ENABLED=1`; without it the test fails),
  ThrowDropYawAlign, QuadPlane's FastRateThread and
  QHoverPilotDescentSpeed, Plane's FFTPrearms. `alpha3-auto-acro`:
  Copter's Replay and AbsorbFastYawCorrections, Plane's
  EK3GPSHighGLaunchYaw.
- Not run on a board, and not flown.

## 2026-12-22, evening - log 59: #35637's widened check, the display to move 13

Log 59 (`STAT_BOOTCNT` 66) is the first flight of `alpha3-auto-acro`
`8ffdd328b5`, and of #35637's head `3df4f0cd91` on this quad: the R4 board,
log 52's parameters but for the gyro calibration, ground pressure and
statistics. So `FS_EKF_THRESH` was still 1.1 and `FLIGHT_OPTIONS` bit 4 on,
where the flight card asks 0.8 and off, and it flew the display without the
card's flights 1-3. 107 s: Loiter, the display, Loiter, landed.

EKF against GPS was -0.06 m/s mean, with no clips, no "GPS Glitch" and no
height step over 0.7 m, where logs 35 and 52 had both a glitch and steps.
The receiver's reported speed accuracy peaked at 1.76 m/s, against 3.05 and
2.58, which is why; the option does not touch that.

The widened check held `XKF4.SV` to 0.27-0.44 in the figures and 0.50 at
most. Replay reproduces the flight to 0.0002 m/s, and with the option off
the peak is 0.76, in the JuicyFlick, with velocity and position identical,
at `EK3_GLITCH_RAD` 25 too. Nothing reached 0.8 either way, so this flight
did not need the option. Table in `../ardupilot-pr-analysis/35637/`.

The display started at 40.4 m above home and completed 13 of
20 moves at 92 Hz: "LoopSpin: needs 31.0 m above home, have 24.4 m".
It read 28.3 m at the Immelmann, 29.5 at the PivotLoop, 33.0 at the Split-S
and 24.4 at LoopSpin. The same losses from 47 m would just make that gate;
the gates after it have not been reached. ThrustCal read idle 0.06 g, 7.4
g/thr, hover 0.125.

- The pack started part used, 24.42 V at arming, and sagged to 18.98 V at
  53 A in the Immelmann's pull, below `BATT_CRT_VOLT` 19.8, whose action is
  Land; `BATT_LOW_TIMER` 10 s kept it from acting. Logs 35 and 52 stayed
  above 20.8 V. Start a display on a full pack.
- The port ran as in log 52: core0/core1 65/66%, worst rate step 0.87 ms in
  flight, no long loops, no log drops after boot.
- 198 mAh at the end by the current input; the charger's figure is owed.
- The compass offsets are the R3's still: it has not been calibrated on the
  R4. In Loiter its test ratio was 0.06 median and 0.18 p95, as in log 35.
- `drag_mcoef_fit.py --interp` read 0.275, wind 2.9 m/s from 290, but half
  its samples were under 1 m/s of ground speed.

## 2026-12-22, afternoon - log 52: the R4's first flight, on the new base

Log 52 (`STAT_BOOTCNT` 54) is the first flight of Raspberry Pi's R4
(board `EDA96A12`), in the quad in place of its modified R3 (`99F517D8`),
with the R3's parameters but for the calibrations: accelerometer offsets
only (scales 1.0, `AHRS_TRIM` 0). The firmware is `alpha3-auto-acro`
`a86e4919d7`: alpha3 `5e0083bde2`, #32995 on master of 2026-12-22 with the
alpha pin `284542299c` and its Quad Enable fix, and the 20 commits logs 34
and 35 flew. By patch-id it carries the heads of #32995 (102 of 102),
#35513, #35550 and #34436, #35649's five and the sixth in context only,
the old #35637 `d768eba227`, #35358's `bd5a581d84` and #35395's moved
rate thread as the README says. One flight of 96 s: Loiter, AutoAcro's
display, Loiter, landed. `LOG_DISARMED` 1 and `SERVO5_FUNCTION` 0 now;
`EK3_OPTIONS` 16, `FLIGHT_OPTIONS` 16, `EK3_VEL_I_GATE` 500 and
`FS_EKF_THRESH` still 1.1.

So the R4, the Quad Enable fix and the rebase have flown, and the port ran
as it did on the R3 and the old base:

| Check | Log 35 (R3, `8346ad8e`) | Log 52 (R4, `a86e4919`) |
|---|---|---|
| EKF against GPS (`ekf_gps_check.py`) | -0.10 m/s mean, 0 clips | -0.08 m/s mean, 5 clips |
| Load in flight, core0 / core1 / `PM.Load` | 66% / 67% / 39-41% | 63% / 66% / 41% |
| Load disarmed, `PM.Load` | 35.7% | 35.7% |
| XIP hit rate in flight | 86.6% | 85.6% |
| Rate loop, worst step in flight | 0.91 ms | 0.90 ms |
| Long loops, ESC errors | none, 0.02% | none, 0.02% |
| Log drops | 0 | 2928, all before 5 s at boot |
| Free memory | 39.8 KB | 39.2 KB, flat |
| Script tick (`GUIA`), RC link quality | 92 Hz, 100% | 92 Hz, 100% |

The load matching the R3's at the same parameters says the R4 ran quad
reads: on dual I/O the same board read 35.5% against 23.5% at default
parameters (2026-12-21, below). Stacks matched log 35's to 24 bytes
(OSD 824 free, `OSD_c1` 796), the main thread's 108 bytes better. On the
ground the rate thread's worst step reached 1.6-4.6 ms about every 30 s,
as in log 35 (4.3 ms), and never while armed.

The display started at 32.9 m above home, against the 40 m the notes ask,
and flew 7 of its 20 moves at 92 Hz; ThrustCal read idle 0.10 g, 7.3
g/thr, hover 0.122. The Immelmann printed "drag 0.43g wants 8.7g, have
6.3g" as before, and ended with "GPS Glitch or Compass error": its first
at the Immelmann, the receiver's speed accuracy 2.58 m/s, GPS lagging the
pull by 0.2-0.3 s at best fit. The fall back to the baro stepped the EKF
height from 25.2 to 20.4 m in 0.1 s; replaying EKF3's baro offset filter
(`baro_offset_replay.py`) gives 21.6 m, its offset having learned the
baro's +8 to +25 m in the pull. On the baro the EKF read 1-3 m below GPS
until "Glitch cleared" at 460.95 s stepped it +1.1 m.

Unlike log 35 the step did not decide the abort. "PivotLoop: needs 20.0 m
above home, have 17.1 m" came 2 s after the clear, with the EKF back on
GPS and both about 18 m above the take-off point: the quad was too low.
The JuicyFlick recovered sinking at 6.2 m/s, as log 35's at 6.0, and the
line after it bottomed out at 15.1 m. By GPS the quad lost about 8 m from
the Immelmann's end to the gate, where log 35 lost 0.6 m over the same
moves, whose flick followed a 3.5 s braked run-up this one did not fly.
#35637's old deweighting was on: no figure passed a velocity ratio of
0.46 (the flick; 0.38 in the Immelmann), while GPS velocity was 7-9 m/s
off the EKF's as the Immelmann rolled upright. Not replayed with the
option off.

- Vibration was higher than log 35's throughout: median 12.7, 20.0 and
  13.9 m/s2 on X, Y and Z against 9.5, 14.9 and 9.1, the 5th percentile
  4-6 times log 35's. Two clips came in Loiter after the display, braking
  at 8-12 m/s at 0.07-0.09 throttle, where Y read 100-111 m/s2; log 35
  had the same peaks there without a clip. Three came at touchdown.
- The baro read 2.7 m above the EKF in a hover and 10 m above it over
  12 m/s, against 0.9 and 7.7 m in log 35.
- The current input read one ADC count disarmed from 14 to 20 C (open
  work).
- After landing the scripting pre-arm check failed on
  `ahrs:wind_estimate()` again.
- The log cannot show when the PIO OSD appeared.

## 2026-12-22, later - #32995 and alpha3 rebased onto master

Master `1f8b59ae9a` is 81 commits past `b8362e4470`; none of the open PRs
in the stack had merged, and its ChibiOS pin had not moved. #32995 went
from 102 commits to 102: one conflict, in Copter's `rate_thread.cpp` (the
separate-core overrun test against master's `fbac2839ba`), its two pin
commits combined, and one new commit, `0ee2ec8022`. Master's `67c021a871`
split `get_rate_loop_gyro_instance()` out of a function that was in SRAM,
and it landed in flash, on the rate thread's and the IMU thread's path; no
build error says so, as the registry only checks what it names.

alpha3 went from 144 commits above it to 142: #35395's ten commits are now
its rebased head's, with the port's stack size, separate-core test and
#34436's notch rate put back in the moved rate thread, using the gyro that
feeds it. The two Quad Enable commits come from #32995, and #34477's pin
commit pins `284542299c` directly. Against its master, alpha3 differs from
the old stack only by master's gyro rate fix.

- Builds, no warnings: Copter on RPI_UAVFC, Pico2 and Laurel (Laurel on
  #32995 only), Plane on RPI_UAVFC. MatekH743 Copter at #24, past the
  resolved conflict, is byte-identical to master's.
- Unit tests: `test_bitmask`, `test_math_double` and `test_rotations` fail,
  as on master; the rest pass.
- Autotests, all passed. #32995: RateThreadPrimaryGyroDt,
  DynamicRpmNotchesRateThread, ThrottleGainBoostRateThread. alpha3: those,
  RateThreadPostFilterGyroLog, CompassMotFastRate, PIDNotches,
  DynamicNotches, DynamicRpmNotches, SmartAudioVTX, CRSFVTX,
  CompassSlotPriorityMismatch, ScriptingLuaImage, ThrowDropYawAlign,
  QuadPlane's FastRateThread and QHoverPilotDescentSpeed, Plane's
  FFTPrearms.
- COM15, from `8346ad8e` to `8d8a2de7`: load 19.2% on both, memory and
  stacks the same, the rate thread at 3221 Hz, 5 of 5 reboots, the app read
  back identical, only the parameters written at each boot changed. No
  motors ran. Not flown.

## 2026-12-22 - chibios-upstream #897 merged, folded into #113's backport

Upstream trunk took #897 unchanged as `a755bc44e2`, so #113's commit on top
moved into its backport, by the rule in README.md. Only #897's change went
in (same patch-id as its HAL half): trunk's versions of those files also
carry #765 and #849, which wait for a full refresh. #113 is `d1343f666a`,
10 commits, force-pushed over `397e3522ea` with an identical tree (local
`rp2350-113-v17`), so nothing was rebuilt or run again. #32995 was
fast-forwarded to `778595b58d`, which moves its pin there. Both
descriptions say #897 has merged. The alpha pin `284542299c` stays: it has
the same content as the new #113 plus #115.

## 2026-12-21 - RPI_UAVFC R4 on the bench: Puya flash, XIP on dual I/O until QE is set

Raspberry Pi's R4 has no SWD header, and a Puya PY25Q32HB boot flash in
place of the R3's Winbond W25Q32JV. Over USB only, at default parameters,
alpha3 `f48ad390` did everything asked of it: four readbacks of the
bootloader and app identical to the images, 2,400 parameter saves through
storage sector switches with the last value kept across a reboot, 20 of 20
soft reboots, and sensors and stacks normal. The datasheet allows the
100 MHz flash clock with the default dummy cycles (104 MHz), and the
deselect time is met exactly.

What differs is the read format. A scratch build printing the QMI's
registers showed `M0_RCMD` 0x0000A0BB: BBh, the dual I/O read, with
continuous read on. The flash's QE bit is clear, as Puya ships it, so the
bootrom fell back from EBh to BBh, and a cache miss takes 48 flash clocks
where quad takes 28. Core0 load was 33-36% at a 200 Hz main loop, with no
R3 figure at the same parameters to set it against.

So ChibiOS now sets QE: `RP_QMI_SET_QUAD_ENABLE`, when the bootrom's format
has no quad data, reads status register 2 with 35h and writes it back with
bit 1 set using 31h, once, and the bootrom finds EBh from the next reset.
On the R4 that gave `M0_RCMD` 0x0000A0EB, and on the same board and
parameters load went from 35.5% to 23.5% and `read_AHRS` from 911 to
593 us. Readbacks, 1,200 parameter saves and 10 reboots passed on quad, and
plain alpha3 then ran quad too, as QE stays set.

A cold review of the change found no bug that reaches the R4, and four
points it takes: a byte that times out is drained before the chip select
edge, status register 2 is read twice and written only if the reads agree,
the direct mode clock is at most 25 MHz (divider 8 at 200 MHz, not the
EFL driver's 6), and the option's note says what 35h does on Macronix and
ISSI parts. The final code ran on the R4 with its quad test removed: it
read the register as 0x02 twice, wrote nothing, and XIP came back on EBh.
It went upstream as chibios-upstream#897 (HAL and XHAL), onto #113 as
`397e3522ea`, and into the alpha pin `284542299c`, a fast-forward from
`6d91505ce6`, with the same content as the new #113 plus #115. alpha3
`d454a549b3` moves the pin and `d91d00cb73` turns the option on for
RPI_UAVFC; on the R4 that build ran at 23.0% load, read back identical
and passed 5 reboots. Details, the datasheet table, the patches and the
tools: `../ardupilot-pr-analysis/32995/bench-2026-12-21-r4.md`.

## 2026-12-18, night - an analog OSD on the H7

Could the PIO OSD's approach, the flight controller's own MCU drawing over
the camera's video with no MAX7456, work on an STM32H7? Nothing has been
built or measured; this records the idea.

- The H7 has analog parts that RPI_UAVFC adds outside the RP2350:
  comparators, a DAC that can set a comparator's threshold internally,
  and ADCs, beside timers and DMA. Its comparator and DAC could replace
  U9, and the threshold could then follow a camera whose sync level
  moves. Whether a fixed threshold is what kept the quad's GPIO23 quiet
  for 15 s after boot (open work) is a guess, untested.
- It is a board feature, not a firmware one: on a MAX7456 board the video
  runs through the MAX and never reaches the MCU. The video switch, the
  output buffer, D7's clamp and the sync filter stay outside the H7,
  whose op-amps are not made to drive a 75 ohm line.
- The design goal is our own: no CPU work per line. The PIO locks each
  line to the camera's sync by itself, core 1 renders 9-line blocks at
  thread level, and the DMA sees an unbroken stream of words. The
  question for the H7 is whether its timers and DMA can lock each line in
  hardware, leaving work per block or per field. If not, it needs
  interrupts at top priority every line, 15,734 a second on NTSC, on one
  core beside the IMU's SPI DMA, which is where ArduPilot integration
  gets hard.
- `AP_OSD_pico`'s character frame, double buffering and MCM font reading
  could be shared with an H7 backend; the scan-out would be new.

Prior art exists: SP Racing's Pixel OSD (Apache-2.0) runs on H7s, and
ArduPilot's SPRacingH7RF hwdef, whose board carries it, says that OSD is
not supported. Andy's decision: not Pixel OSD, but a clean-room
implementation of something similar. Whoever designs or writes it does
not read that project's code or schematics, or Betaflight's integration
of it, and works from ST's reference manual and datasheet and from our
own PIO OSD (`rp2350/DEVELOPMENT.md`, "The PIO analog OSD",
`AP_OSD_pico` and the RPI_UAVFC front end). The session that raised the
idea had read only that repository's top-level README, not its code or
schematics.

Against the AT7456E, the MAX7456 clone, at LCSC's prices on 2026-12-18:
the AT7456E is $1.98-2.11 at 500-1000 and $3.54-3.98 for one, with a
27 MHz crystal and its passives. RPI_UAVFC's front end is three small
chips, the SN74LVC1G3157 switch ($0.02-0.04), the TLV3541 ($0.73 in
volume, $1.10 for one) and U9, whose part is not recorded here, with D7
and about a dozen passives; on an H7, U9 goes. So about as many parts
for less money and board area, with the TLV3541 the part to shop around
for. In exchange the MCU holds the font (13.8 KB of the OSD's 19 KB of
heap on the RP2350), draws every pixel and gives up the peripherals the
OSD takes. The MAX7456 is obsolete, and the AT7456E is its practical
source.

## 2026-12-18, night - the PIO OSD's start-up delay

In log 35 ArduPilot's OSD rolled into view from the bottom of the picture
at log 51.75 s, the camera's own overlay there from power-on (2026-12-18,
later, below). It is a delay in the sync the scan-out receives, not in the
software. The detail, tables and tools are in
`../ardupilot-pr-analysis/32995/README.md` (2026-12-18, night) and
`../ardupilot-pr-analysis/32995/tools/osd-sync-2026-12-18/`.

The scan-out starts on PAL, measures the standard by counting fields for
400 ms, and while disarmed re-measures every second, switching after two
windows of at least 55 fields a second read the other way. A scratch build
(`alpha3-auto-acro` with `AP_RP2350_DEBUG_REPORT_ENABLED` 1 and a report of
the standard, the init count, the last window and the switches;
`osd-standard-report.patch`) gave:

| Where | Start | Result |
|---|---|---|
| COM15, bench NTSC camera | soft reboot, and cold start from the battery | `init=23`, NTSC from boot, locked at once |
| COM15 | camera plugged in after boot | PAL until its fields, NTSC 3 s after them; the OSD rolled in from the bottom at the switch, as on the quad |
| The quad (log 37, boot 117) | cold start from the battery | no fields at all for 22 s after boot, then NTSC 3 s after the first; Andy saw the OSD after about 20 s |
| The quad, GPIO23 over SWD | cold start from the battery | from the OSD's start at 3.5 s to 19 s the pin sat high with no edges; the sync pulses then faded in over 3 s (97% to 92.5% high), and the scan-out locked at 22 s |

Log 35 was not armed before its OSD appeared, so the standard switch was
running throughout. The roll-in is that switch; what is late is the first
sync pulse from the board's comparator, which for 15 s or more passes none
of this camera's, while the video itself reaches the VTX. The pulses fading
in over seconds fits sync tips coming to cross the comparator's threshold as
the video's DC level settles or the camera's sync amplitude grows. No
software can place the overlay without sync, so a fix is on the analog
side. The README's known limitations now say to wait for the OSD before
arming, as the standard is corrected only while disarmed. Next: the quad's
camera on COM15, which tells the camera from the quad's input.

## 2026-12-18, night - #32995 folded, alpha3 restacked on it

Logs 34 and 35 ran what #32995 held for a flight: the two ChibiOS pin bumps
(alpha3's pin is #115 on the second) and #49, "end the RP2350 PIO UART echo
window in the interrupt", whose half-duplex path log 34's SmartAudio ran on
SERIAL4 (PIOUART1) through its flight. So the PR was folded from 102
commits to 99 with the same tree: the bumps into #1, which now pins
`6809535eb3` and names the RTC, ADC and PAL fixes, and #49 into #45, "keep
RP2350 PIO UART interrupts safe across cores", which had the echo check in
the form #49 rewrites. Each commit differs from its original only by the
pin and, at #45-#48, by exactly #49's patch. The six STM32 targets on
master's tree are byte-identical at master's ChibiOS and the new pin,
MatekH743 at #1, #9, #13 and #24 matches master, and 108 RP2350 builds
(RPI_UAVFC Copter at 60 commits from #30, its bootloader at 26, Plane,
Pico2 and Laurel) were clean with no warnings
(`../ardupilot-pr-analysis/32995/tools/fold-20261218/`).

It was force-pushed to `davidbuzz` as `6cb59e9979`, and then again as
`1c1201a44e`: the first push's script took each message from `git log
--format=%B`, which adds a newline that `commit-tree` keeps, so 98 of its
99 messages ended in a blank line that no original had. `1c1201a44e` has
the same tree at every commit and each message byte for byte as before,
but for #1 and #45; the scripts now read the raw message and check it. The
description's "is 100 after review" reads 99.

alpha3 was restacked onto `1c1201a44e` with
`../ardupilot-pr-analysis/32995/tools/restack_same_tree.py`: its 129
commits above `434ef2238d` replayed onto the same tree, each with its own
tree, message, author and dates, 231 commits to 228, the tip's tree
unchanged. The old head is local branch
`pre-restack/ArduPilot-4.8-rp2350-alpha3-20261218`. `alpha3-auto-acro`
still sits on `4c6bce5909` above the old head.

## 2026-12-18, later - log 35's video: analog breakup, and no OSD for 52 s

The goggles' DVR recording of log 35 (215 s at 59.94 fps, 12,898 frames,
no gap in its timestamps) runs 4.9 s ahead of the log, measured on the
OSD's mode changing from LOIT to GUID between video 147.1 and 147.2 s
against the log's 142.27 s. The tools are in
`../ardupilot-pr-analysis/32995/tools/video-2026-12-18/`.

- The picture never went: no blank, frozen or missing frames. It broke up
  as weak analog RF does, in snow, frames gone black and white, and
  colour bands, and ArduPilot's OSD characters broke up with it, so the
  damage was on the radio link after the overlay. The worst stretch, log
  132-144 s, was in Loiter, level, 21 m from home and climbing from 20 to
  32 m, side-on to the pilot, at 2-3 A with the pack at 24.6 V; the
  display's figures at 50-73 m out broke up less, and no current spike
  (up to 59 A, the pack at 20.8 V) lines up with breakup. That fits the
  VTX antenna's pattern, worst close in and high, at a steep angle above
  the pilot. The goggles were on F7 (5860 MHz) where ArduPilot's
  parameters say A1 (5865 MHz); with SmartAudio not answering in log 34
  and off in log 35, ArduPilot does not know the VTX's real channel or
  power. Check the VTX's own settings and its antenna.
- ArduPilot's OSD was missing for the first 56.65 s of video, log 51.75 s,
  then appeared complete between two frames, while the camera's overlay
  (its start-up screen reads NTSC, then a timer) was there throughout. At
  log 51.75 s there is no RC switch change, message, event, mode change or
  parameter write, and no OSD screen switching is configured. Cause not
  known; see the open work.

Correction, the same evening: "appeared complete between two frames" above
is wrong. Frame by frame at 60 fps the OSD's top line flashed at the very
bottom of the picture at video 56.05 s, the whole OSD showed in place for
one frame, the top line flashed at the bottom again, and from video 56.4 s
it stayed but sat about 60% down the picture and climbed about 2 lines a
field, still short of its place 0.5 s later, while the camera's own
overlay stayed put. Andy saw it "smear on from the bottom". So the overlay
was drawn but not locked vertically to the camera, most likely out of
sight for the 52 s. Both OSD threads ran from log 2.0 s (`STAK`), and no
script calls `osd:`, so it is the scan-out's sync. To test: the field rate
the scan-out sees before and after (about 600 per 10 s locked to this NTSC
camera, about 500 at PAL timing), with `AP_RP2350_DEBUG_REPORT_ENABLED` 1,
and a message for the standard switch, which nothing reports now.

## 2026-12-18 - logs 34 and 35: #35637 flown, the display to move 13, the PIO OSD

Logs 34 and 35 (`STAT_BOOTCNT` 113 and 114) are the quad's first flights
on `alpha3-auto-acro` `8346ad8e55`, ChibiOS `6d91505c`, with
`EK3_OPTIONS` 16, `FLIGHT_OPTIONS` 16, `EK3_VEL_I_GATE` 500,
`FS_EKF_THRESH` 1.1, `EK3_DRAG_MCOEF` 0, `LOG_BITMASK` 442366,
`LOG_REPLAY` 1 and `LOG_DISARMED` 2. The quad now carries analog video:
the PIO OSD (`OSD_TYPE` 6), SmartAudio on SERIAL4 (`VTX_ENABLE` 1 in log
34, 0 in log 35) and RunCam on SERIAL1. Log 34 is three Loiter flights,
the first 97 s to 14 m/s and 19 m, then two short hovers; log 35 is
AutoAcro's display from Loiter.

| Check | Log 34 | Log 35 |
|---|---|---|
| EKF against GPS (`ekf_gps_check.py`) | -0.06 m/s mean, 0 clips | -0.10 m/s mean, 0 clips |
| Load, armed | core0 61%, core1 66.5%, `PM.Load` 42% | core0 61% in Loiter and 70-81% in the display, core1 66-68% |
| XIP hit rate | 84.6% | 84.5-90% |
| Rate loop, worst step in flight | 0.9 ms | 0.8 ms |
| Long loops, log drops, ESC errors | none | none |
| Free memory | 33.7 KB, flat | 36-40 KB |
| RC link quality | 100% | 100% |

#35637 ran in flight (`../ardupilot-pr-analysis/35637/`). Log 35's Replay
reproduces the flight to 0.0002 m/s; with the option off its figures'
velocity test ratios would have peaked at 3.90 instead of 0.54 in the
Split-S, 0.73 instead of 0.24 in the pivot loop and 0.76 instead of 0.49
in the float Immelmann, so the applet's watch would have tripped in the
Split-S at either threshold. The option moved velocity by 0.09 m/s median
and 0.78 at most, attitude by 1.3 deg at most. In log 34's fast Loiter
flight the peak was 0.61 against 0.36 and velocity moved 0.12 m/s median
and 0.50 at most, as log 29's replay had predicted (0.12, 0.57); log 34's
Replay diverges after its unlogged stretches, so those figures are
indicative.

The display (log 35; `../ap_lua/autoacro/JOURNAL.md`) started at 31.6 m
above home and flew 13 of its 20 moves at 92 Hz, the float Immelmann and
the Split-S for the first time on the quad. The Split-S dropped 11 m
against its planned 8, and "GPS Glitch or Compass error" followed with
3.05 m/s reported speed accuracy. The fall back to the baro stepped the
EKF height from 18.7 to 15.2 m above home in 0.1 s, LoopSpin's gate read
15.2 m against the 18 it needs, and the display aborted to Loiter. GPS
altitude, read 0.4 s late as log 30's pull measured, puts the quad near
16 m, so the refusal was probably right, but the step decided it. On the
baro the EKF then read up to 9 m low for 9 s, and stepped +8.5 m at
"Glitch cleared". It landed within 1.9 m. After landing the scripting
pre-arm check failed on the applet's `ahrs:wind_estimate()` warning.

`FLIGHT_OPTIONS` bit 4 (log 34): with the yaw stick centred for 3 s or
more, the EKF corrected its yaw faster than 1 deg/s in 24 of its 10 Hz
steps, -3.4 deg in all; the attitude target moved -2.1 deg with them
(-2.0 predicted) and the gyros turned +0.3 deg. After each of the three
in-flight yaw alignments the EKF corrected -0.6 to +4.2 deg over 10 s,
with the yaw stick in use, so this quad does not show the take-off yaw
the option is for. In log 35 it was on through the display, where 10 Hz
attitude cannot show what it did; arc lag and the pivot's settle matched
logs 31-32.

GPS altitude walked on the ground in log 34: +4.2 m between 451 and 881 s
(the log stopped in between) and +4.6 m in the 15 s after the last
landing, with GPS vertical speed near zero, the baro flat and 0.65-0.9 m
of reported vertical accuracy. The EKF, on GPS height, followed it.

These are the PIO OSD's first flights. Core1 rested at 52% disarmed
against 45% with MSP DisplayPort on 2026-11-23. The video was lost for a
while in log 35. The log does not mark it: link quality 100%, no loop or
logging gap, at most 73 m out, `VTX_ENABLE` 0, the pack at 20.8 V at its
58.6 A peak, and the PIO OSD logs no counters. Andy has the video.

## 2026-12-15 - restacked on #32995 rebased onto master

#35552, #35553 and #35554 merged overnight, and #32995 was rebased onto
master `b8362e4470` as `434ef2238d` (102 commits, identical patches;
`../ardupilot-pr-analysis/32995/`). alpha3 was restacked onto it: its 123
commits above #32995 replayed onto `434ef2238d` as 116, with none
conflicting.

- The seven commits of #35552-#35554 dropped, as master has them.
- #35513 taken at `518c2c82c6` in place of the version of 2026-12-08: four
  of its 14 commits differ (the SITL flash emulation, the Lua state, the
  image autotest and the collection change), the rest identical.
- The pin commit rebuilt for a new alpha pin, `6d91505ce6`: #115's one
  commit (`14e24abb12`'s) cherry-picked onto `6809535eb3`, local ChibiOS
  branch `rp2350-alpha-pin-20261215`. It does not descend from the old pin
  `14e24abb12`, so that is tagged `rp2350-alpha3-pin-20261210` on
  `fossuav/ChibiOS` and `rp2350-releases` was moved to `6d91505ce6`
  before alpha3 was force-pushed as `c2f0e9d2ed` (from `ba345ce4bb`).
- The other 111 commits identical by `git range-diff`.

COM15 on the restack (`ec8e06d2`, RPI_UAVFC Copter 1,435,464 bytes, no
warnings), against alpha3 `ffcb473c` with the same parameters:

| | alpha3 `ffcb473c` | restack `ec8e06d2` |
|---|---|---|
| Parameters | 1239 | 1239, none changed but boot calibration |
| Load | 16.7-17.4% | 17.2-17.9% |
| Free memory | 89,336 B | 89,328 B |
| Lua | - | image of 8/8 files, 371 KB, reused on the next boot |

AutoAcro loaded on both boots, the IMU came up after a soft reboot, and the
pre-arm messages were the same set as on `ffcb473c`.

## 2026-12-14 - SmartAudio with #35191 and #35670 on COM15

alpha3 plus #35191, master's `32ffe97233` and #35670 (`5561ddb638`, branch
`tmp/alpha3-vtx-35191-35670`, not pushed) on COM15 with its analog
SmartAudio v2 VTX on SERIAL4. Details in
`../ardupilot-pr-analysis/32995/bench-2026-12-14.md`.

- No build answered at first, alpha1 to alpha3 and the 2026-10-27
  release included: `VTX_OPTIONS` was 0, and on the half-duplex PIO UART
  the line rests low, so without the leading zero byte the VTX never sees
  the first start bit. Betaflight on the same pins read the VTX at once;
  it always sends the zero byte. The 2026-10-28 runs had used
  `VTX_OPTIONS` 17.
- With `VTX_OPTIONS` 17 the test build read the VTX at boot and every
  step of the 2026-10-28 sequence (channel, pit mode off and on, 25, 200
  and 25 mW) was confirmed in 0.3-1.4 s, with the same byte counts as on
  2026-10-28. #35191 did not save the VTX's report over unset
  `VTX_BAND`/`VTX_POWER`.
- The flash was dumped and written back over SWD around the Betaflight
  run. The IMU then failed to initialise on every boot from the next
  reboot, through a power cycle and on alpha3 too, until Andy reflashed
  alpha3, which wiped the settings; they were restored over MAVLink.
  Andy's rule since: settings only over MAVLink, never from a flash dump
  (BENCH.md). COM15 is on alpha3 `ffcb473c` with the 2026-12-13
  parameters, SmartAudio off.

## 2026-12-13, night - #113's sixth AI review

AP-Review re-read #113 at `6809535eb3` (COMMENT): #817 and #818 closed
their items, and it raised two new should-fix items, neither of which
reaches ArduPilot.

- RT's SMP startup lock: the older ARMv8-M-ML-ALT port #113 carries
  takes no kernel spinlock in `port_init()` or `__port_smp_init()`, so
  core 1 can join the shared registry unlocked and its `chSysUnlock()`
  can free a lock core 0 holds. Trunk fixed it in #241 (`c837b6c522`,
  2026-08-18), which #113 leaves out because it also changes the ARMv7-M
  port, `chinstances.c` and `chsys.c`, so STM32 output. ArduPilot's
  `rp2350/c1_main.c` waits for core 0 to leave `chSysInit()` and holds
  `port_lock()` across `chInstanceObjectInit(&ch1, ...)`. If #113 ever
  takes #241, that `port_lock()` must go in the same change, or core 1
  deadlocks on the spinlock #241 takes for it.
- PWMv1's shared wrap vector, enabled in each starting core's NVIC, can
  run a slice's wrap callback twice. ArduPilot's generated RP2350
  `PWMConfig`s have no callbacks and nothing enables a notification, so
  the interrupt never fires.

Its new minor items: the circular ADC stop race and the PAL stale edge
were already on chibios-upstream #816. The clock sequence counter
(`RP_CLOCK_DYNAMIC`, which ArduPilot leaves off) and the I2C deadline
overrun (a timeout up to 10-100 us late) were added to #816 in a comment,
with the PWM vector. #816 was assigned to Eric the same day, with the
maintainers' direction for each item: assertions and documentation for
SIO, XHAL's locked service for I2C, the ADC races fixed as bugs, and PRs
one driver at a time. The reply on #113 gives both reasons.

## 2026-12-13, evening - #817 and #818 into #113, #32995 bumped

Eric merged chibios-upstream #817 and #818, so trunk `10f6810f2f` carries
both. #113's backport now takes that commit's ADCv1, DMAv1 and GPIOv1
drivers. From "RP2350: keep scheduler and DMA metadata XIP-safe" on,
`rp_dma.c` and `rp_dma.h` are a three-way merge that keeps ArduPilot's
guard against a channel of another controller inside #817's new
`dmaChannelEnableInterruptOnCoreX()`. Against trunk, the merged files
differ by ArduPilot's change alone, and `range-diff` shows only the
backport changed, plus the XIP commit by context. #113 is `6809535eb3`,
force-pushed over `10d0d9291f` (local `rp2350-113-v15`), and its
description names the drivers.

#32995 was fast-forwarded to `0ed0a32d2b`, "modules: update ChibiOS for
the RP2350 ADC and PAL SMP fixes" (local `bump/32995-chibios817`). With
`--consistent-builds` at both pins, the six STM32 targets of #113's rules
and the RPI_UAVFC, Laurel and Pico2 bootloaders are byte-identical. RP2350
Copter grows by 28 bytes on RPI_UAVFC and Laurel and by 32 on Pico2, as
its ADC and PAL callbacks are on.

COM15 ran it on the bench, loaded by `uploader.py`. It reports
`0ed0a32d` with ChibiOS `6809535e`. The MCU temperature, which reaches
AnalogIn through the ADC driver #817 changed, updated throughout at
26.9-27.1 C, against 25.3-25.6 C on alpha3 `f45d099a` before. The load
read 17.0-18.3%, against 16.9-17.8%, and no internal error was raised.
That compares against alpha3, not the previous pin, so it shows the
refresh runs, not what it changes. No PAL line event runs in COM15's
configuration. `autoacro.lua` fails to load for lack of memory, because
#32995 has no flash images (#35513), so its `AUTA_*` parameters are
absent. Free memory read 77.6-78.8 KB, against 88.1-89.3 KB on
alpha3. COM15 was left on `0ed0a32d`. Its parameters before the load
are kept, untracked, as
`../ardupilot-pr-analysis/32995/data/com15-backup/params-2026-12-13-before-0ed0a32d.txt`.

## 2026-12-13, later - #113's fifth AI review, chibios-upstream #816-#818

AP-Review re-read #113 at `10d0d9291f` (COMMENT): the RTC item closed, and
five SMP races and seven minor items in the backported RP drivers, all in
code identical to trunk's master. #32995 runs RT SMP, but uses each driver
from one core, checked in its source: the UART threads and AnalogIn on
core 0 (the ESC telemetry UART, begun from the rate thread on core 1, only
receives), I2C0 and I2C1 pinned to core 0 by the core table, PAL events
attached on the affinity core, GPT off. So none reaches it.

Fixes went upstream first, as #113's rules ask. Drafts for all five, each
given Codex cold reads, narrowed to two PRs: #817 enables the ADC's DMA
interrupts for the allocating core (HAL and XHAL, with a new `rp_dma.h`
helper) and #818 samples a PAL line's callback and parameter together
(HAL and XHAL). The SIO TX-end race, where porting XHAL's owning-core model
from #778 trades the race for a hang on a short write from core 1, the I2C
handler races and the I2C start failure, whose fixes each opened another
problem in review, are in issue #816 for Eric with the rest. Local
branches and the dropped drafts are in `../chibios-upstream-smp`. The reply
on #113 says where each item went.

## 2026-12-13 - chibios-upstream #802 into #113, #32995 bumped

Eric Molitor's chibios-upstream #802 merged, re-arming an RTCv2 repeating
alarm whose next match is over a year away, such as 29 February, where the
driver left it disarmed. It answers Andy's comment on #772 and was
AP-Review's only open item on #113, whose verdict had been COMMENT since
2026-12-10. #113's backport now takes trunk's RTCv1 and RTCv2 drivers of
`0931003ebb` (#772 and #802), byte-for-byte, swapped into all ten commits
with `commit-tree`; the backport's message and the PR description name
them, and nothing else changed. #113 is `10d0d9291f`, force-pushed over
`950c2395b` (local `rp2350-113-v14`).

#32995 was fast-forwarded to `df393370a4` with "modules: update ChibiOS for
the RP2350 RTC alarm fixes" (local `bump/32995-chibios802`). ArduPilot
builds with `HAL_USE_RTC` off, so the PR's head at both pins gave
byte-identical RPI_UAVFC, Laurel and Pico2 Copter and bootloaders,
MatekH743, MatekF405, MatekF765-Wing, MatekG474-Periph, MatekL431-Periph
and the CubeOrange bootloader (`--consistent-builds`). alpha3 and the
alpha pin are unchanged. Detail: `../ardupilot-pr-analysis/32995/`.

## 2026-12-12 - #35637 reviewed and renamed, #35513 restacked

#35637 (`../ardupilot-pr-analysis/35637/`): AP-Review's first round
(COMMENT, five findings) was answered at `30dad5fa97`. The term now
applies only when every axis the velocity check tests holds the GPS's
velocity; it sits behind `EK3_FEATURE_GPS_HIGH_G_DEWEIGHT`, off on 1 MB
boards; the clip time expires on every IMU frame; `test.Copter.Replay`
gains a case with an IMU 2 clip that fails three ways when broken. Then it
was renamed to `GpsHighGDeweight` ("Deweight GPS at high g"), its members
grouped in a `gpsHighG` struct, as `d768eba227`. Replaying logs 29-32
through the old and new heads gives identical EKF output, so the
2026-12-11 replay figures stand.

#35513 (`../ardupilot-pr-analysis/35513/`) was restacked as `9661e576e5` on
master `5e0714da7e`, its first seven commits the current heads of #35553,
#35554 and #35552. With images off its own 14 commits change no firmware,
checked commit by commit; the SITL flash emulation needed guarding for
that, and its file handling was tightened after cold reads.

## 2026-12-11, night - #32995 folded after the flights

Logs 29-32 ran the ChibiOS refresh, chibios-upstream #793's boot sequence,
the per-core SRAM idle loops and the PIO UART buffer floors, so the commits
held on top of #32995 for them went into the commits they amend, with the
docs commits and the Plane fold due since the wing flew on 2026-12-05. The
PR goes from 117 commits to 100, `220b33ead4` to `9425ed47f6`, with the
same tree:

- The ChibiOS bump went into #1, so every commit pins #113 `950c2395b`.
  The settings it needs went where the old names were: `RP_VREG_MV` with
  `RP_ALLOW_OVERCLOCK`, `RP_QMI_MIN_DESELECT_NS`,
  `RP_QMI_USE_CONTINUOUS_READ` and `RP_EFL_XIP_SAFETY` in each board's
  hwdef until the shared settings move to `rp2350_mcuconf.h`, and
  `CH_CFG_RP2350_SRAM_IDLE_LOOPS` in the common makefile. Comments and
  `DEVELOPMENT.md` describe the new boot sequence wherever they described
  the old one, and the private 200 MHz verification from the 200 MHz
  commits on.
- The PIO UART buffer floors and the IOPORT2 guard went into the PIO
  drivers commit, and the SPI start change into the SPI driver commit.
- The Copter loop-rate define went into the RPI_UAVFC and Laurel commits,
  with the AP_Scheduler commit moved ahead of the boards, and the placement
  marker into the generator, waf and Tools commits.

The link speed commit, which has not flown, stays on top, as do the USB
and PIO CTRL fixes kept on 2026-12-08. Thirteen messages say what their
commits now carry. The rebuild script, its hand-written replacements and
the results are in `../ardupilot-pr-analysis/32995/tools/fold-20261211/`.

| Check | Builds | Result |
|---|---|---|
| Six STM32 targets on master's tree, master's ChibiOS against #113's (the new #1) | 12 | byte-identical |
| MatekH743 Copter, `--consistent-builds`, at #1, #9, #13 and #24 | 4 | `.bin` identical to master |
| RPI_UAVFC Copter, every commit from #30 that is not docs only | 61 | all built, no warnings |
| RPI_UAVFC Plane, Pico2 and Laurel Copter, from each board's first commit to the head | 28 | all built, no warnings |
| RPI_UAVFC bootloader where its inputs change; Pico2's and Laurel's at their first commit and the head | 30 | all built, no warnings |
| #82 built with `NO_ROMFS_HWDEF`, as its message claims | 14 | Copter, Plane and the bootloaders identical across it |
| `check_branch_conventions.py` | | passed |

alpha3 was replayed onto it, its 114 commits applying cleanly with the
tree unchanged. The old heads are local branches `pre-fold/32995-20261211`
and `pre-rebase/ArduPilot-4.8-rp2350-alpha3-20261211`.

## 2026-12-11, evening - two displays, and the quad's drag

Logs 31 and 32, same firmware, with `EK3_VEL_I_GATE` 1000 (from 500) and
`FS_EKF_THRESH` 1.1 (from 0.8) for the field: the wider gate halves
every velocity ratio, and 1.1 is the Marmotts' threshold. Each started
the full display; log 31 was cancelled on the switch in move 9's line,
log 32 as move 10, the float Immelmann, began its climb. Both flew the
float loop, Immelmann, flick and pivot loop with no health trip, no "GPS
Glitch" and no EKF height step. EKF against GPS reads -0.13 and -0.05
m/s, with no IMU clips.

| Figure | Peak velocity ratio, log 31 / 32 | Peak g |
|---|---|---|
| Float loop (8 m, 13.5 m/s) | 0.53 / 0.31 | 5.0-5.3 |
| Immelmann | 0.41 / 0.44 | 5.4-5.5 |
| Flick | 0.37 / 0.36 | 2.1-2.2 |
| Pivot loop | 0.34 / 0.28 | 3.7-3.8 |

The display's float loop is gentler than log 30's (10 m at 17 m/s, 6.1
g), so these flights do not say how much the gate did and how much the
threshold. The script ticked at 92-93 Hz. Both cancels handed back
Loiter, which braked at up to 47 deg of pitch with no loss of height,
log 32's from the float Immelmann's 16 m/s.

Log 32's EKF height read about 10 m low throughout. That boot fixed fast,
with GPS altitude 12 m high (116.7 m at 15 s against the 104.3 m log 31
settled on) and 1-2 m reported vertical accuracy; the origin took it at
17 s, the height walked to -3.9 m on the ground before arming at 46 s,
and baro less EKF height was 14-17 m from the climb-out to the landing.
The displayed minimum of 11.9 m above home was about 21 m. Log 31
settled before arming and ended within 1.3 m.

The applet's leg ledger flew 31 and 52 m past its plan on leg 2 (flick
and pivot loop), with "Wind: no estimate (EK3_DRAG_MCOEF 0)". The
Immelmann printed "drag 0.42g wants 8.7g, have 6.2g" (0.40 and 8.5 in
log 32): the measured drag at its entry and the bottom pull it implies,
6 + 2 pi times the drag in g. With only 6.2 g it flies the arc short of
speed, as the applet allows, at mean lags of 8.8 and 8.0 deg.

EKF3's momentum drag fitted to the IMU's sideways specific force outside
the figures (`../ap_lua/autoacro/analysis/drag_mcoef_fit.py`):

| Log | `EK3_DRAG_MCOEF` | Wind | Body bias, m/s2 |
|---|---|---|---|
| 29 | 0.287 | 2.9 m/s from 82 | +0.44, +0.77 |
| 30 | 0.295 | 1.7 m/s from 307 | +0.19, -0.02 |
| 31 | 0.293 | 1.4 m/s from 306 | +0.08, -0.02 |
| 32 | 0.311 | 1.1 m/s from 297 | -0.04, -0.07 |

Residuals are 0.19-0.29 m/s2. With attitude and velocity interpolated to
each IMU sample instead of held from their 10 Hz logs, the four read
0.288-0.303; on samples above 2 m/s of ground speed, up to 17-18 m/s in
logs 31 and 32, 0.285-0.309 (log 30 has too little speed range above 2
m/s to fit). Against the Marmotts' 0.20-0.22, the quad carries about a
third more momentum drag. At 0.30 the model gives 0.49 g at 16 m/s,
near the applet's 0.40-0.42 g reading, which scattered 0.47-0.65 g at one
speed on the Marmott. Log 29's wind, and its bias unlike the others', are
the hover degeneracy, where wind and a body bias cannot be told apart.

Correction, the same day: `drag_mcoef_fit.py` ended a figure only at its
"complete", which a cancel never sends, so it dropped every sample after
log 32's cancel. Fixed in ap_lua `89a132f`, log 32 reads 0.294 (12,178
samples), not the 0.311 (8,676) in the table; the interpolated 0.303
already counted them, and logs 29-31 are unchanged. 0.30 stands. The
tools behind this entry and the two before it are in
`../ap_lua/autoacro/analysis/`: `figure_ekf_gps.py`,
`baro_offset_replay.py`, `display_summary.py`, and `drag_mcoef_fit.py`
with `--interp` and `--min-speed`.

## 2026-12-11, later - AutoAcro's first figure, and the height it left behind

Log 30, same firmware as log 29 (`763b0cbc`): one float loop, `AUTA_MOVE`
12, from Loiter at about 24 m above home. It entered at 17.0 m/s (17.2
asked) and pulled 6.06 g at its peak, with no IMU clips; the applet's
`ekf_gps_check.py` reads the EKF against GPS at -0.10 m/s mean over the
flight. What looked like an EKF failsafe was the applet's own EKF/GPS
health watch, which trips after 400 ms with a velocity, position or
height test ratio at `FS_EKF_THRESH` (0.8 here). The firmware never
failsafed.

- The GPS lagged the pull. Going vertical at 156.75 s the EKF read 11.3
  m/s up and 0.3 m/s across; the GPS read 0.8 up and 15.3 across, and
  showed the climb about 0.5 s later. Best fit 0.4 s, still 4.2 m/s rms,
  against the 0.12 s EKF3 assumes for an M10. Speed accuracy rose from
  0.26 to 2.4 m/s with 15-18 satellites. The 6 g pull is beyond the
  receiver's airborne 4 g model; that it is the cause is a hypothesis.
- The velocity ratio passed 0.8 and peaked at 1.62; the watch tripped at
  157.09 s, over the top. It rolled the quad upright in about 0.3 s, held
  a level line with no loss of height, and handed back Loiter at 160.3 s.
  At the Marmotts' 1.1 it would have tripped 0.4 s later.
- Height step 1, 157.55 s, 5.0 m down: a second of failing ratios latched
  EKF3's GPS accuracy bad ("GPS Glitch"), height fell back to the baro,
  and the reset used an offset `calcFiltBaroOffset` had kept learning
  while the baro read 6-7 m high in the 17 m/s run-up and up to 19 m high
  in the pull. Replaying the filter on the logged baro predicts a reset to
  20.77 m; the EKF went to 20.67.
- Height step 2, 172.05 s, 12.7 m down: from 158.0 to 171.7 s GPS altitude
  fell 25.0 m while its own Doppler gave 14.0 and the baro 13.2. "Glitch
  cleared" judges velocity and horizontal position only, so EKF3 switched
  back to GPS height and reset onto an altitude 11 m low. The quad, about
  20 m up, read below its take-off height; it landed reading -7.4 m
  against -1.5 m before take-off, while the baro returned to within
  0.15 m. On 2026-12-08 GPS altitude went the other way, by about 30 m.

The script ticked at 92 Hz (`GUIA`: median 10.9 ms, p90 19 ms), meeting
its 10 ms ask where the Marmotts manage 24.5 Hz, so the quad flies
AutoAcro at RealFlight's timing (97 Hz), and every angle gate fires where
it does there. Core 0 ran at 34% over the display with no long loops,
the rate thread's worst step was 0.9 ms, and no log data was dropped.
`ThrustCal` read idle 0.07 g, 7.2 g per unit throttle, hover 0.128.

## 2026-12-11 - alpha3's first flight, and what AutoAcro still needs

Log 29 is the quad's first flight on alpha3: `763b0cbc`,
`alpha3-auto-acro`, which is alpha3 at `fc02224b89` with ten AutoAcro
commits (Guided's rate control with a closed-loop climb rate, and angle
boost made optional in two scripting calls), on ChibiOS `14e24abb1`. One
flight of 121 s, all in Loiter, to 15 m, 14.6 m/s and 60 deg of pitch,
with logging running from boot. AutoAcro's switch (RC7, Scripting1)
never moved, so the ten commits did not run.

| Check | Result |
|---|---|
| CRSF on PIOUART0 (SERIAL3) | link quality 98-100% armed; one 64-byte drop at 0.96 s, before the link was up, none after |
| DShot600 with telemetry | no errors from 25 s after boot to the end, arming included |
| Logging | no message dropped; the buffer never below 18 KB free |
| Load | 40-41% in flight, 35% disarmed, as log 25; rate thread at 1600 Hz, worst step 0.9 ms |
| EKF | no faults, test ratios 0.61 at most; GPS height within 0.4 m of its take-off value after landing |
| Stacks | as log 25: OSD 96 bytes free, `c1_main` 536 |
| Battery voltage | 25.3 V, 22.5 V under load |

`018a24cb5b` has flown: the PIO UART carried the receiver's CRSF with
its new buffer floors. `53f8dcbe51` has not, as only MAVLink's FTP and
parameter code read `bw_in_bytes_per_second()`. Log 25's ESC error burst
at arming did not recur with logging running since boot.

GPS: with the transmitter on throughout and the ELRS antenna on its arm,
the receiver's level (`UBX2` magI/magQ) read 111-180, against 183-255
before the antenna moved. In flight 15 satellites, HDOP 0.88, speed
accuracy 0.44 m/s median. On the ground it took 105 s to a 3D fix and
175 s to the EKF origin, with 4-7 satellites, and the High GPS HDOP
pre-arm held until at least 362 s. The level was normal throughout, so
not the receiver; not investigated.

The current input read -0.5 A disarmed at a die temperature of 15-18 C
before arming and -4.3 A at 8-10 C after landing, so the consumed total
ended at -305 mAh: the 1.7 mV/C of 2026-12-08 again.

The baro agrees with the EKF's GPS height to 1.0 m (standard deviation)
below 2.5 m/s, but spreads 4-5 m above 7.5 m/s, with two samples 11 m
high at 12.5-15 m/s while GPS and the EKF agreed. It is not a clean
speed-squared error.

AutoAcro, from the script the log carries and the applet's journal
(`../ap_lua/autoacro/JOURNAL.md`):

- The card holds `autoacro.lua` at ap_lua `3099828`, the last commit of
  2026-10-05, and a menu with `AUTA_SHOWS` (`deb98f4` or later). That
  applet has flown nowhere. The Marmotts' last session, on 2026-10-05,
  flew an earlier commit, and the fixes that session prompted (the
  reposition chasing a climb, and drone 2 left 19 s in Guided after a
  lost position) ran only in SITL.
- Every parameter the applet, its modules, `vehicle_control` (the
  ardupilot-dist copy; the card's is not in the log) and `crsf_helper`
  read exists in this firmware but `PSC_JERK_NE`, renamed `PSC_NE_JERK`;
  the card's maneuvers module must carry the rename, since it loaded.
  Every binding they call exists but `fence:polygon_begin`,
  `polygon_add_point` and `polygon_commit`, which only the show-box fence
  uses: with `AUTA_FEN_ENAB` 1, the middle switch fails with "AutoAcro
  error" while idle. Leave it at its default, 0.
- The applet runs under `pcall`: an error resets it and hands back the
  pilot's mode, rather than leaving Guided on its last rate target.
  Dropping RC7 from high cancels a display, as does any mode change. The
  display starts from Loiter, so cancel to Stabilize, Alt Hold or Acro,
  which need no position.
- Scripting runs on core 0 with the main loop, the EKF and logging, and
  the rate loop on core 1, so a slow script cannot disturb attitude
  control. But every figure and abort runs on the script's own tick,
  which has not been measured flying on an RP2350. The journal's bench
  estimate (2026-12-04) is 6-13 ms of core 0 for a 10000-instruction
  tick, where the Marmotts ticked every 30 ms; this quad has
  `SCR_VM_I_COUNT` 20000.
- `FS_EKF_THRESH` is 0.8 here against the Marmotts' 1.1, at which their
  split-S and Immelmanns tripped EKF failsafes (journal, 2026-10-05).
  `FS_EKF_ACTION` 2 would switch to Alt Hold mid-figure.

alpha3's version strings still read alpha2, as log 29's did. Seven
commits, one for each vehicle and AP_Periph as alpha2 had, now set them
to "V4.8.0-rp2350-alpha3".

## 2026-12-10, evening - #795 and #796 merged, #113 refreshed again

The review's last point, the MPU context offset in the March
ARMv8-M-ML-ALT port, was real: with lazy FPU switching, a thread
switched out without an FP frame had its switched MPU regions stored at
offset 52 and loaded from 116. `b201f5841` steps over the float area
when switched regions are on. Trunk's port stores a regions table
pointer instead (#33) but needs RT 8. ArduPilot uses no switched regions
and assembles to the same code.

Eric merged #795 and #796 (trunk `c018723beb`). #113 takes them into its
backport and is `950c2395b`, ten commits; #32995 is `220b33ead4`, 117
commits; the alpha pin is `14e24abb1`. ArduPilot calls neither the PIO
dispatch nor the frequency helpers: RPI_UAVFC Copter is byte-identical
across the refresh, for #32995 and for alpha3, so the bench results
above stand. Six STM32 targets are byte-identical too.

## 2026-12-10, later - #113's third AI review, alpha3 rebuilt again

The third AI review of #113 found that this tree's `hal_spi_v1.inc`
already supports `SPI_LLD_ENHANCED_API`, which no port declared. The RP
SPI driver now declares it, and `spi_lld_start()` returns
`HAL_RET_NO_RESOURCE` when it cannot allocate its DMA channels, so
`spiStart()` fails and leaves the driver in `SPI_STOP`. ArduPilot's
`start_peripheral()` no longer sets that state itself; its channel test
and failure count stay, so its behaviour is unchanged. The review's
`MPU_REGION_8`-`15` (all 7) and `mpuDisable()` were fixed in trunk by
#325, and `mpu_v8m.h` is now trunk's, whose `mpuEnable()` also enables
MemManage faults; on RP2350 those go to `fault_capture()` like HardFault.
Six STM32 targets stay byte-identical.

#113 is `9170a556c`, #32995 `e907e5e61a` (117 commits), and the alpha
pin `620370d9c`. alpha3 was replayed onto the PR again; it differs from
the earlier rebuild by the PR's change and the pin. On COM15 it boots at
200 MHz and 1.15 V with the IMU on SPI, a log written while disarmed grew
from 688 KB to 1.18 MB in 15 s, a parameter save went 2 -> 3 -> 2, and a
60 s USB soak lost nothing. The earlier pin `d5316e9da` was never
released, so it is not tagged.

## 2026-12-10 - the boot sequence on hardware and in trunk, alpha3 rebuilt

Correction to 2026-12-08: Raspberry Pi's verification of the RP2350 at
200 MHz and 1.15 V, with the flash at 100 MHz, was communicated to Andy
privately. It is not published, and the published rating is still
150 MHz; the published 200 MHz verification Eric Molitor found is the
RP2040's. #32995's READMEs, `DEVELOPMENT.md`, `rp2350_mcuconf.h` and
description now say so.

Eric's reviews of chibios-upstream #792-#794 were answered. #793 was
reworked so that only CLKDIV changes while the core runs from flash,
RXDELAY is written from RAM with the QMI idle, and the regulator gets
1 ms or more to settle. ArduPilot moved to its settings (`RP_VREG_MV 1150`,
`RP_ALLOW_OVERCLOCK`), and #113 carried its HAL side. On COM15, #32995
with that ChibiOS:

| Check | Result |
|---|---|
| Power-on boots, USB replugged | 6 of 6 |
| Watchdog resets after setting VREG back to 1.10 V over SWD | 7 of 7 came up at 1.15 V |
| Reboots through the bootloader | 16 of 16, about 15.8 s each |
| After boot, over SWD | 1.15 V, CLKDIV 2 RXDELAY 3, 200.0 MHz against TIMER0 |
| App read back at 200 MHz, both cores halted | byte-identical at 2/3 and 3/2 (twice each), 2/2, 2/4, 3/1, 3/3 |
| Flash erase at 200 MHz | 900 parameter saves switched the storage sector, the next boot erased the old one, parameters intact |

One watchdog reset left the board in the bootloader past its 3 s
timeout with Mission Planner open, so a host had synced with it; the
bootloader's GET_SYNC and BOOT bytes through the bridge started the app.
The results are on #793, which Eric merged with #792 and #794 the same
day (trunk `5e2676ccb2`). The tools are in
`../ardupilot-pr-analysis/32995/tools/boot793/`.

#113's second AI review was answered:
- trunk's `hal_safety.h`, for the RTCv1 link;
- LOCKOUT refused, as this tree's ports lack its services;
- `spi_lld_stop()` after a failed start;
- the abort reading until BSY clears and counting overruns;
- the DMA guard;
- the idle loops opt-in (`CH_CFG_RP2350_SRAM_IDLE_LOOPS`, set by
  ArduPilot's makefile), with `rules_data.ld` bounding `.ramtext`.

The enhanced SPI API was declined, as it would change the HAL the STM32
boards build. Six STM32 targets are byte-identical. Of the review's
trunk bugs, #795 and #796 are open, and the RTCv2 alarm window is a
comment on #772.

#113 was then refreshed to trunk `5e2676ccb2`. Its backport carries
#792-#794, the commits that carried them went, and it is `3262e0127`,
nine commits. RPI_UAVFC Copter is byte-identical across that refresh.
#32995 is `4e0dc410c2`, 116 commits: two commits under its pin commit
set the new names and select the idle loops, three over it drop
`RP_VREG_VSEL` and correct the wording.

alpha3 was rebuilt on `4e0dc410c2` by replaying its 97 commits. Only the
microSD pin commit conflicted; it now pins `d5316e9da`, #113's `3262e0127`
plus #115. alpha3 differs from its previous head by #32995's change and
the pin alone. RPI_UAVFC Copter and Plane, Pico2, Laurel and the
RPI_UAVFC bootloader build with no warnings. On COM15 it boots at
200 MHz and 1.15 V with the Lua image and AutoAcro loaded. A log written
while disarmed grew from 688 KB to 1.18 MB in 15 s with logging healthy,
a parameter save went 2 -> 3 -> 2, and a 60 s USB soak lost nothing. The
previous pin `b53c84c28` was never released, so it is not tagged.

## 2026-12-09, ChibiOS - the backport refreshed to trunk, alpha3 rebuilt on it

The AI review of ArduPilot/ChibiOS#113 asked for changes:

- an RP2040 build break: `TIMER` became `TIMER0`;
- a wrong USB OUT endpoint status;
- I2C without repeated START or NACK reporting;
- a cross-core DMA race;
- two native-build link gaps;
- minor PIO and MPU points.

#113's first commit is a backport of chibios-upstream trunk, so fixes
trunk has belong in it, in trunk's form. Andy's ChibiOS/ChibiOS PRs
#78-#84 sit unmerged on that repository, a read-only SVN mirror, but Eric
Molitor ported most of them into trunk, some reworked.

The backport now takes trunk at `9b5f6ff3c` (2026-12-07) for the RP HAL,
device headers, boards and startup files, with ArduPilot's RT 7.0.6
adaptations merged three-way from each file's own trunk ancestor. That
covers the review's USB, I2C and DMA points.

The ARMv8-M-ML-ALT port stays on its March base (`61d8fe62e3`) with
trunk's single-core gating (`ceba3d7f3`): trunk's later port needs RT 8,
which has no `PORT_SETUP_CONTEXT`. Trunk's #781 (FPCA) and #782 (BASEPRI
order) fix cases ArduPilot does not reach and stay out.

Ten of #113's commits went for trunk's versions:
- DMA release and vector priority;
- the SPI dummy TX word;
- QFN-80 ADC mapping and UART FIFO init (already in the old snapshot);
- ADC pad isolation and PAL output drive;
- the PWM divider;
- single-core builds;
- the boot flash continuous read (trunk's #581, with renamed settings).

The USB single-buffer workaround went too (below).

Nine stay ArduPilot-only:
- VREG and QMI before the PLL, with RXDELAY, rebuilt on #581's names;
- the per-core idle loops;
- the XIP-safe metadata;
- the early ramtext copy;
- the RT state re-read;
- the refusing XIP hook, which now also returns `FLASH_ERROR_HW_FAILURE`
  from the unique-ID read;
- SPI DMA recovery, which now replaces a halt trunk added;
- the SPI abort and overrun detection.

#113 is local branch `rp2350-refresh` (`2a90d448f4`, 10 commits) in
`../chibios-rp2350-refresh`. The alpha pin, plus #115, is
`rp2350-refresh-alpha` (`b53c84c28`). Each fold left the tree
byte-identical. No ChibiOS file outside the RP port changes.

#32995 gains three commits on `53f8dcbe51`, locally on
`pr32995-chibios-refresh`:
- a Pico 2 `IOPORT2` guard;
- trunk's flash setting names, with `RP_EFL_XIP_SAFETY_NONE`;
- the pin.

Each builds, and MatekH743 Copter with `--consistent-builds` is
byte-identical before and after. alpha3 was rebuilt by cherry-pick on
them as `alpha3-refresh`, with its microSD pin commit moved to `b53c84c28`.
It differs from alpha3 only by those three commits and the pin.
RPI_UAVFC Copter and Plane, Pico2 and Laurel build with no warnings.

On COM15 (alpha3 with the refresh):

| Check | Result |
|---|---|
| Boot | IMU fast sampling, load 18% |
| Baro on I2C | present and healthy |
| microSD | 148 logs listed |
| Parameter save to flash | 2 -> 3 -> 2, acknowledged |
| USB, trunk's double-buffered IN | 4.7 MB log twice: 52,453 packets at 148 KB/s, no CRC error, same SHA-256 |
| QMI over SWD | CLKDIV 2, RXDELAY 3, MIN_DESELECT 3, continuous read (`0xEB` / `0xA0`) |
| Cores | both running, each in its own SRAM idle loop |

Published the same day: #113's branch force-pushed to `2a90d448f4` (10
commits) with its description rewritten; the old pin tagged `rp2350-alpha2`
on fossuav/ChibiOS and `rp2350-releases` moved to `b53c84c28`; #32995
fast-forwarded to `9772b94b01` (111 commits), its description updated;
alpha3 force-pushed as `b53bed7b43`.

## 2026-12-09 - the quad's GPS swamped by its ELRS receiver

The quad's ELRS receiver antenna sits about an inch from its u-blox M10.
The link runs at 333 Hz with telemetry at 170-200 Hz, so the receiver
transmits on about half its slots. `UBX2`'s magI/magQ, the receiver's
own measure of its input, is mid-scale on noise alone, since GNSS
signals arrive below it.

- Log 18 of 2026-12-05 booted with the transmitter off. The level read
  126-132 and the GPS fixed at 15 s. Then the link came up at 30.5 s,
  and from 35 s to the end of the log it read at or near 255, the
  maximum.
- Logs 16, 17, 19 and 25 had the link up before the GPS started and
  read 249-255 from the start. Log 16 never fixed in 487 s, log 17 took
  437 s and had 5 satellites, and log 25 took 689 s.
- Log 7 of 2026-10-31 had the same link and telemetry rates, read 142,
  used 15 satellites and fixed at 14 s. Its compass was the QMC5883L,
  replaced by an IST8310 before 2026-11-23, so the GPS module and
  perhaps its position changed between the two.

Two logs on the ground on 2026-12-09 confirm it. Log 26 had the
transmitter off throughout and read 127-146 to the end. In log 27 the
transmitter was on until a radio failsafe at 87.8 s, then off:

| | Transmitter on, 20-85 s | Transmitter off, 95-135 s |
|---|---|---|
| magI/magQ | 183-255 | 136-151 |
| SAcc | 1.1-1.7 m/s | 0.19-0.31 m/s |
| HAcc | 2.4 m, flat for a minute | 1.4 m, falling to 0.74 m |
| VAcc | 3.2 m | 1.8 m, falling to 0.97 m |
| Satellites | 7 | 7, then 9-10 |

The level fell in the first sample after the failsafe, and the accuracy,
flat for a minute before it, improved straight after it. Log 27's
transmitter-off half settled to log 26's figures (HAcc 1.05 m, SAcc 0.3
m/s). Both logs had few satellites, so compare their halves, not flight
figures. The scripts are in
`../ardupilot-pr-analysis/32995/tools/gps_elrs/`; `timeline.py` gives
the table, run with pymavlink on the `PYTHONPATH`.

Log 28 had the transmitter on throughout, at the same rates, with the
antenna moved onto an arm. The level read 134-169 and never neared
saturation, and the GPS fixed at 15 s with 9-11 satellites. Medians,
all four at HDOP 2.0-2.1:

| | magI/magQ | SAcc | HAcc | Satellites |
|---|---|---|---|---|
| Log 26, transmitter off | 132 | 0.33 m/s | 1.13 m | 6 |
| Log 27, transmitter off | 142 | 0.24 m/s | 0.97 m | 7 |
| Log 27, transmitter on, antenna near | 231 | 1.29 m/s | 2.41 m | 7 |
| Log 28, transmitter on, antenna on arm | 151 | 0.39 m/s | 1.49 m | 10 |

Moving the antenna took speed accuracy from 1.29 to 0.39 m/s, close to
the transmitter-off figures. The level stayed 10-20 above them, though,
and HAcc held at about 1.5 m where log 27 settled below 1 m, which may
be interference still getting through or only another session.

## 2026-12-08, night - alpha3 started, with PIO UART buffers

`ArduPilot-4.8-rp2350-alpha3`, for the next release, is alpha2's 90
commits above #32995 cherry-picked onto `53f8dcbe51`. That is #32995's
head `0e6811c699`, with the two docs commits alpha2 lacked, plus two
commits from looking at issue #3, not yet on the PR. Every commit
applied cleanly, and alpha3's tree is alpha2's plus exactly those four
commits. alpha2 is unchanged.

- `018a24cb5b` gives a PIO UART the buffer floors UARTDriver gives a
  hardware UART. A PIO UART used the 128 and 256 bytes MAVLink asks
  for, so no 266-byte MAVFTP reply ever fitted, and at 921600 baud the
  receive ring held 1.4 ms of data. At RPI_UAVFC's memory class the
  floors are 1 KB each way, receive more above 204800 baud, which costs
  2-3 KB of heap for each PIO UART in use: SERIAL3 with CRSF by default
  on RPI_UAVFC, and SERIAL4's MAVLink on Laurel. MatekH743 Copter built
  with `--consistent-builds` is byte-identical before and after.
- `53f8dcbe51` reports baud/10 from `bw_in_bytes_per_second()` in place
  of the base class's 5760, which paced MAVFTP bursts 16 times slower
  than a 921600 link needed.

RPI_UAVFC Copter builds with no warnings at each. Neither has run on a
board, and neither accounts for issue #3's streams stopping (open work).

Both were then pushed to #32995 as a fast-forward, `0e6811c699..53f8dcbe51`,
so the PR is 108 commits. Its description gives the count and lists them.

## 2026-12-08, night - 200 MHz verified by Raspberry Pi

Andy reports that Raspberry Pi has verified the RP2350 at 200 MHz and
1.15 V, with the flash at 100 MHz, across process, voltage and
temperature, so the README no longer lists it among the known
limitations.

#32995 gained two commits, pushed as a fast-forward to `0e6811c699` (106
commits), that drop the caveat from the RPI_UAVFC, Laurel and Pico2
READMEs and `rp2350/DEVELOPMENT.md`. The latter's open-work entry now
also says RXDELAY 3 has flown on RPI_UAVFC and run on a Pico 2. The PR
description ticks its silicon-spread item. Both commits are docs only.

## 2026-12-08, night - alpha2 released again at fdcd9634b7

`rp2350-alpha2` was deleted and published again at 17:54 UTC from
`fdcd9634b7`, with the same title and asset names. Its notes were then
cut from 975 words to 422, alpha1's length, and say the morning's build
has the same code. Its firmware reports `fdcd9634`. Each `.bin` differs
from the morning's in 18 bytes, all of them the commit hash in the version
string and its numeric copy; the bootloaders and `uploader.py` are
byte-identical. All 20 downloaded assets match `SHA256SUMS`.

- The morning's commit is kept by tag `rp2350-alpha2-7239862e`, and its
  staged files, `.elf` included, in
  `build/rp2350-release/rp2350-alpha2-7239862e/`.
- `ArduPilot-4.8-rp2350` was force-pushed from `7239862e92` to
  `fdcd9634b7`, past the repository's no-force-push rule, which Andy's
  account may bypass.
- `disable_upstream_ci.sh` turned off "weekly signing security". GitHub
  refuses to disable Dependabot Updates, which runs from upstream's
  `.github/dependabot.yml`, so the script now skips `dynamic/` workflows.
  It opened PR #2 on 2026-11-08 and may open more.

## 2026-12-08, night - checks before releasing alpha2 again

The branch at `c9d60cbc39` differs from the release's `7239862e92` only
in `README.md` and this file, so the firmware it builds has the
release's code. Against the PRs' heads on GitHub:

- #32995's `741d943b00` is an ancestor of the branch.
- Every commit of the other 20 PRs has an identical patch on the branch
  (`git patch-id --stable`), except where the README says why: #34477's
  ChibiOS pin, #35395's rate thread, #34474's first version, #34478 and
  #35513's two image commits, which differ in context only.
- The ChibiOS pin is #113's head `ed1d9582b3` plus #115, patch for patch.
  It is `rp2350-releases`' head on fossuav/ChibiOS, `7e50cd016f` is tagged
  `rp2350-alpha1` there, and a fetch by SHA from ArduPilot/ChibiOS gets
  it.
- #34497 merged on 2026-11-11 and comes from master; the README now says
  so.

Releases keep `RPLD` and the PC sampler commits, which the flight card
had said to drop: `RPLD` in a log sent with a report shows how busy each
core was, and the sampler is off unless a build adds
`flight-profile.hwdef`.

## 2026-12-08, evening - #32995 and #35410 folded, alpha2 rebuilt on them

After alpha2 was released (below), the late commits on two of its PRs
went into the commits they amend. Log 25 flew this branch: `abf668fd` is
`origin/alpha2-auto-acro`, alpha2 at `7239862e92` with ten AutoAcro
commits, so its CRSF on PIOUART0 is the check the 2026-12-07 review-fix
entry asked for.

#32995 goes from 108 commits to 104, pushed as `741d943b00` over
`15126265c8` with the same tree; #1-#8 keep their hashes. Folded:

- `967349abf3`, refusing PIO pins above GPIO31, into #9 and #14;
- `5a5045c03c`, the faster GET_CRC, into #24;
- `f328fe4ca2`'s rebuilt bootloaders into #30;
- `5d2526e4b3`, the DShot150 correction, into #68, whose message said
  ESC firmware answers only at 300 and 600.

Two stay separate. `98ca79e10c` (now `207159084d`) moves 12
`WITH_SEMAPHORE()` line numbers on STM32, and #12, the UART driver
commit it fixes, says it changes no STM32 output. `3f5751ccc7` (now
`f2585748c9`) moves its helpers into `rp2350_pio.h`, which first appears
at #34; #32995's other PIO UART fixes stand alone too. The PR
description now gives 104 commits and corrects its DShot150, Lua and
bootloader rows.

Every changed commit was built with `commit_sweep.py`:

| | Builds | Result |
|---|---|---|
| MatekH743 Copter, `--consistent-builds`, at #9, #13, #14, #24, #30, #68 and #76 | 7 | `.bin` identical to master `caa5f0d272` |
| MatekF405 Copter and the CubeRedPrimary bootloader at #24 and #76 | 4 | identical to master |
| RPI_UAVFC Copter, #29-#101 | 61 | all built, no warnings |
| RPI_UAVFC bootloader, where its inputs change | 27 | all built |
| Pico2 and Laurel, Copter and bootloader, at their first commit and #101; RPI_UAVFC Plane at #101 | 9 | all built |

#102-#104 have the trees of the old #106-#108.

#35410's `b149fda726`, which keeps the oneshot trigger timer out of IOMCU
firmware, went into `a8e43601f2`: three commits, pushed as `87264e02ab`
with the same tree.

alpha2 was rebuilt on both, from 126 commits above #32995 to 80, with the
tree unchanged but for this entry and the README's `RPLD` line:

- #35410's fold as on the PR, and #35553's `1e99891943` beside its other
  two commits rather than at the end;
- the load measurement commit with its rename folded in;
- `RPLD` and the three PC sampler commits as one, kept for flight
  testing, and the version commits, after the other local commits;
- this repository's 56 own commits as four: the tooling and history with
  `flight-test/`, the CI workflow, and the README.

The old head is local branch
`pre-rebase/ArduPilot-4.8-rp2350-alpha2-20261208`, and the PRs' old heads
`pre-fold/32995-20261208` and `pre-fold/35410-20261208`.

## 2026-12-08, flight - `abf668fd` on the Copter quad, and its GPS height

One flight of 251 s in Loiter, log 25, on Andy's quad. The firmware is
"V4.8.0-rp2350-alpha2 (abf668fd)": alpha2 with the pieces AutoAcro
needs, on ChibiOS `91406f49`. `abf668fd` is in no local clone. It
carries #35513's `672da4aa98`, whose collection pattern the log shows;
the rest of what it carries is not confirmed.

The port was clean:

- the rate loop held 1600 Hz, worst 0.85 ms in flight and 4.70 ms at the
  arming instant;
- no long loops, load 38-41%, and 57,760 B free beside a 100 KB
  scripting heap;
- nothing dropped on any UART, or on the log in flight;
- CRSF on PIOUART0 at 420 kbaud took 4.4 KB/s at link quality 97-100.

It is the first flight of a script from #35513's image. With
`SCR_DEBUG_OPTS` 8 the image message is not logged, but `autoacro.lua`'s
heap grows 28 B a run, with one collection a second, and the per-run
collection is skipped only when running from the image. The script ran
at 0.41 ms median. AutoAcro's display did not run.

GPS height (`EK3_SRC1_POSZ` 3) drifted up to about 30 m from the truth.
GPS Doppler climb, integrated, tracks the baro, while GPS altitude went
the other way, with the receiver reporting 2-4 m `VAcc`. As a result:

- Loiter held the wrong height;
- the min-alt fence (`FENCE_ALT_MIN` -10, `FENCE_ACTION` 0) reported
  four breaches with the quad 4-20 m up;
- EKF3's in-flight yaw reset, which waits for 2.5 m of EKF height, came
  137 s after takeoff.

The quad should fly on baro height.

Also:

- All four ESCs reported telemetry errors 0.8 s after arming, with the
  motors still stopped in the arming delay: 3.8-6.8%, gone by takeoff.
  Log 18 of 2026-12-05 has none at arming. Not investigated.
- The logger dropped 141 messages, 0.15 s, on the ground at 241 s.
- No log from 449 to 680 s. `LOG_DISARMED` 2 stops disarmed logging once
  USB is connected, and ChibiOS latches that until reboot, so the
  arming record and the GPS fix are in the hole.
- A radio failsafe at 45 s, disarmed, was the receiver: its bytes fell
  and its link quality restarted from 0, with no byte dropped on the
  port.
- The quad still stores `SERVO5_FUNCTION` 120, so GP1 carries the LED
  signal.
- #35358's notch took the motor bands down 26-42 dB above 150 Hz, as on
  2026-12-05: a second flight of `bd5a581d84`.

Measurements in `../ardupilot-pr-analysis/32995/bench-2026-12-08.md`.

## 2026-12-08, morning - alpha2 released

`rp2350-alpha2` was published at 10:18 UTC from `7239862e92`, the commit
below, and `ArduPilot-4.8-rp2350` moved to it. It has Copter for
RPI_UAVFC and Pico2 and Plane for RPI_UAVFC, with the bootloaders,
`uploader.py` and `SHA256SUMS`; the firmware reports `7239862e`. Its
notes give the changes since alpha1, and tell users to install the new
bootloader first and to set `SERVO5_FUNCTION` 0 if it still reads 120.

## 2026-12-08 - alpha2 on #32995 at 15126265c8, Lua in SRAM and fewer collections

alpha2 was rebuilt on #32995's head `15126265c8` with each follow-up PR at
its current head. Against the previous alpha2 (`f21a6d3de0`) its tree
changes by three commits:

- #32995's `15126265c8` runs the Lua interpreter, the collector's mark and
  sweep and object allocation from SRAM, 10.2 KB taken from the heap.
- #35513's `672da4aa98` stops the full collection after every script run
  when scripts run from the image, except after a run that gave an object
  a finalizer or ended a script; otherwise one comes within a second.
- #35410's `b149fda726` keeps the OneShot trigger timer out of IOMCU
  firmware; nothing changes on RP2350.

The cherry-picks of #32995's `967349abf3` and `3f5751ccc7` are dropped, as
the PR head has them. #34474's head `d90898ca0e` adds a wait for room on the
link that master already has (`4a2081a7c8`); on this base it comes to the
first version the branch carries, which stays. `672da4aa98` needed its
constant placed without #35513's Lua coverage code, which the branch does not
carry.

In Simulation-on-Hardware on the COM15 RPI_UAVFC, flying a 20-move aerobatic
display with thread statistics off and core 0 profiled over SWD:

| | script runs a second | Lua's share of core 0 | collection's share |
|---|---|---|---|
| `f21a6d3de0` | 38.3 | 10.7% | 3.4% |
| with the interpreter in SRAM | 41.5 | 9.0% | 3.1% |
| and no per-run collection | 51.1 | 6.6-7.4% | 0.1% |

The Lua heap ran 43-81 KB against 42-49 KB, with no growth. These changes
have not flown on a real vehicle yet.

## 2026-12-07, night - review fixes: the NeoPixel pin and PIO UART enables

The review bot's round 50 on #32995 had two should-fix items, both real:

- `PAL_PAD()` wraps a pin number modulo 32, so a NeoPixel strip on
  RPI_UAVFC's output 10 (GPIO41, `BRD_ALT_CONFIG` 1) was bound to GPIO9,
  motor 1's pin. #32995's `967349abf3` refuses a PIO output above GPIO31.
- PIOUART changed PIO0's CTRL by read-modify-write, though its two ports
  share it. `3f5751ccc7` writes through the set and clear aliases.

On the COM15 bench board, with `BRD_ALT_CONFIG` 1, NeoPixel on outputs
8-10 and a GPS on SERIAL4, so that both PIO UARTs keep restarting their
ports while they search:

| build | GPIO2 (8) | GPIO5 (9) | GPIO9 (motor 1) | GPIO41 (10) | PIO1 SMs | PIO0 SMs |
|---|---|---|---|---|---|---|
| `9fd5211b`, before | PIO1 | PIO1 | PIO1 | PWM | 3 | 4 |
| `ce303c14`, after | PIO1 | PIO1 | PWM | PWM | 2 | 4 in 80 of 80 samples |

The bench board has no receiver, so the PIO UART change has only been
checked for running; CRSF on the quad is to be checked before alpha2 is
pushed. alpha2 also takes #35553's `1e99891943`, which keeps errno
across `apfs_fclose()`. #35410's `b149fda726` (the trigger timer out of
IOMCU firmware) is left for the next refresh: it changes no RP2350 code.

## 2026-12-07, night - alpha2 on #32995 at 5d2526e4b3

#32995 gained `729b318c92` (bootloader updates from the firmware) and
`5d2526e4b3` (the developer notes' DShot150 correction), 105 commits,
both as fast-forwards. alpha2 was replayed onto it:

- 116 of its commits are identical by `git range-diff`;
- the Lua image hwdef commit differs only in its context, the comment
  `729b318c92` rewrote;
- the cherry-picks of the two new PR commits were dropped;
- the README's removal of the Plane and Pico 2 items was folded into
  the commit that releases Plane, with its message corrected.

The tree is the old head's, and the ChibiOS pin is unchanged. The old
head is local branch `pre-rebase/ArduPilot-4.8-rp2350-alpha2-20261207c`.

## 2026-12-07, evening - ESC passthrough and DShot150 and 300 on the bench

Andy retested ESC passthrough on RPI_UAVFC, and bench tested DShot150
and DShot300, plain and bidirectional, on alpha2 with the bootloader
update: all worked. BLHeli_32 ESCs answered bidirectional DShot at both
rates. The developer notes had said, from AM32 ESCs that did not answer
at 150 on 2026-11-20, that ESC firmware answers only at 300 and 600;
that is the AM32 ESCs' limit, and #32995's `5d2526e4b3` corrects it.
None of it has flown: DShot600 remains the only rate flown.

## 2026-12-07, evening - bootloader updates from the firmware

Mission Planner's Bootloader Update was answered UNSUPPORTED on the
flight quad: the RP2350 boards were built without bootloader flashing
(`AP_BOOTLOADER_FLASHING_ENABLED 0`), so a board kept its bootloader
until someone used BOOTSEL. #32995 gained `729b318c92`, which builds it
in as on STM32 boards: the board's `Tools/bootloaders` binary goes into
ROMFS (+14.4 KB of flash on RPI_UAVFC) and the firmware writes it
through the flash driver parameter storage uses. alpha2 carried it as a
cherry-pick until the replay above.

On the COM15 bench board, given the October bootloader over SWD:

| step | result |
|---|---|
| Bootloader Update, October bootloader | Erasing, Flashing, Flash OK; ACK in 0.5 s, no heartbeat gap |
| Bootloader Update again | up to date |
| GET_CRC in the bootloader | 0.70 s (4.61 s on the October one) |
| parameter write after | stored |

The first attempt hung the main loop. The board had been reset by
OpenOCD with the probe attached, which left core1 in the boot ROM (the
case `DEVELOPMENT.md` describes), so every flash operation waited on a
park handshake core1 could not answer. Flash was untouched. After a
clean chip reset core1 ran and the update went through.

The flight quad's "unplug the board and plug back in" prompt is Mission
Planner's own race. After Disconnect, its firmware load reopens the port
on the main connection and waits 2.2 s for a heartbeat. The board sent
one within 26 ms of the reopen, but Mission Planner also re-requested
streams and camera information, whose commands hand the port back to its
main reader thread, and that thread took the heartbeats. The 09:46 load
on COM15 got its heartbeat first. On the bench board the first heartbeat
after a reopen came within 0.1 s in four tries (5, 31 and 60 s closed,
with and without streams). Loading firmware while connected avoids the
reopen.

## 2026-12-07, later - alpha2 on #32995 at f328fe4ca2: Mission Planner loads firmware

Mission Planner could not load an `.apj` onto an RP2350 board. Before it
erases, it asks the bootloader for the CRC of what is in flash (GET_CRC).
On RP2350 that took 4.61 s: two bit-by-bit passes over the 4 MB
application area, one of them a padding sum a session that programmed
nothing throws away. Mission Planner waits about 1.5 s, then reports
"lost connection with the board". It had erased nothing; the flight quad
was booted back onto its firmware.

#32995 gained two commits, a fast-forward from `98ca79e10c` (103
commits):

- `5a5045c03c` uses the table-driven `crc_crc32()`, which gives the same
  values, and skips the padding sum when nothing was programmed. It is
  RP2350-only: MatekF405's bootloader code is byte-identical with and
  without it.
- `f328fe4ca2` rebuilds the RPI_UAVFC, Pico2 and Laurel bootloaders at
  it, against the PR's ChibiOS pin.

On the bench RPI_UAVFC, its new bootloader written over SWD:

| | GET_CRC |
|---|---|
| before programming | 0.70 s (three of three; 4.61 s on the old bootloader) |
| after programming | 0.90 s, verify matched |

Mission Planner then loaded alpha2's `.apj`: erase 2.2 s, program 41 s,
verify 0.92 s.

A board keeps its bootloader until one is installed by BOOTSEL and the
UF2, since the firmware cannot rewrite it.

alpha2's 114 commits above the PR replayed onto it unchanged (all
identical by `git range-diff`). The tree differs from the old head by
exactly the two commits, and the ChibiOS pin is unchanged. The old head is
local branch `pre-rebase/ArduPilot-4.8-rp2350-alpha2-20261207b`.

## 2026-12-07 - alpha2 on #32995 at 98ca79e10c: the USB boot stall fix

#32995 gained one commit, `98ca79e10c` "AP_HAL_ChibiOS: stop RP2350 USB
writes waiting on a port nobody reads", pushed as a fast-forward from
`8d92a7ba72` (101 commits). It folds:

- the first version, `ca60a620ea`;
- the third version's `amend!`;
- a `fixup!` adding round three's state check, so the drain tests
  `sdu->state` before touching `sdu->config`.

The fold left the tree as it was. The branch's content is the patch that
built with no warnings for Pico2, RPI_UAVFC and Laurel, and that ran 10
more closed-port boots on the Pico 2 with no 0x8000.

alpha2's 111 commits above the PR replayed onto it unchanged (all
identical by `git range-diff`). The tree differs from the old head by
exactly the new commit, and the ChibiOS pin is unchanged. The old head
is local branch `pre-rebase/ArduPilot-4.8-rp2350-alpha2-20261207`. The
firmware is now the one flown on 2026-12-05 plus this USB commit.

## 2026-12-06 - the Pico 2 with a probe: two clean soaks

A picoprobe was wired to the Pico 2's SWD pads. OpenOCD attached without
halting it and was released before any reboot. The old bootloader's 32
KB were read over SWD, identical to the MAVFTP read of 2026-12-05, and
backed up.

Then two 60-cycle soaks (`soak.py`). Each cycle reboots and keeps the
USB port closed for 15 s through the boot:

- **On the old bootloader:** boots 60-119.
- **On the committed `Pico2_bl.bin`,** written over SWD, read back
  identical, and handing over to the app: boots 120-179.

All 120 boots came back with no 0x8000, so the USB fix holds. The
vanishing of 2026-12-05 did not recur. OpenOCD reports the Pico 2's
flash as a Winbond W25Q32JV.

Round three of the fix's review closes round two's findings, bar a stale
mark across an unseen reconnect, which clears itself. It found one new
hazard: the drain reads `sdu->config` after a sleep without checking the
driver is still running, so an `_end()` on the port meanwhile would
fault. The loop already does this in #32995; the fix is to check the
state first.

Details in `../ardupilot-pr-analysis/32995/bench-2026-12-05-pico2.md`,
section 6.

## 2026-12-05, evening - the Pico 2 on alpha2, and a USB boot stall

The Pico2 build of alpha2 `ee17c32c` ran on the bench Pico 2, which had
never run RXDELAY 3. Its firmware is identical to the `8d7e3988` flown
that day. Results:

- it uploaded and verified, and came back on USB in thirteen of thirteen
  boots;
- 24% load, and 257 KB free, 15 KB more than the November firmware it
  replaced;
- it read its whole app back byte for byte through `@SYS/flash.bin`.

The Pico 2's bootloader is an older build than the committed
`Pico2_bl.bin`, and the app cannot replace it.

Every boot made before any program held the USB port open latched
internal error 0x8000 (`main_loop_stk`) and refused to arm:

- after both uploads;
- reboots with the port first opened 15 or 60 s later;
- never with the port opened within a second, nor for a port closed 65 s
  while running.

The November firmware had it too. A debug build counted the cause. With
`HAL_USB_CDC_DIRECT_IO`, each USB write that queued bytes waited out
`usb_tx_poll_drain()`'s 10 ms for a transfer Windows does not collect
until a program opens the port: 112 waits and 1.3 s in the first 6 s,
one main loop pass taking 0.91 s.

The fix (local, see Open work) stops waiting once a drain has spent its
whole 10 ms without the output queue's read pointer moving, until it
moves. With it:

- the main thread's drains took 3 ms;
- no boot in 12 latched the error;
- parameter download (81-83 s) and a 1.3 MB MAVFTP read (38-77 s
  before, 38-67 s after) did not change.

Two Codex rounds of a quick `/pr-review` shaped it: the first two
versions latched on whether the endpoint looked idle, which a working
host streaming back-to-back transfers could fake.

Twice the Pico 2 then dropped off USB entirely after a boot, needing a
replug:

- once on a debug build that scanned the main thread's stack, which was
  blamed at first;
- once on the fix's third version, after a reboot with the port closed.

That boot counted itself (`STAT_BOOTCNT` 57) and no further boot until
the replug. The watchdog is on (`BRD_OPTIONS` 1), and Pico2 builds no
crash dump. Two in 31 boots across nine builds; the release build went 0
in 13, which does not clear it. The board is left on the fix's third
version, boot 58.

The README's known limitations now give ESC passthrough (AM32 on
RPI_UAVFC only), DShot150 and DShot300 (bench only), and the 200 MHz
clock as flown on RPI_UAVFC.

Measurements, the debug patches and the bench scripts are in
`../ardupilot-pr-analysis/32995/bench-2026-12-05-pico2.md`.

## 2026-12-05, squash - alpha2 on the squashed #32995 at 8d92a7ba72

#32995 was squashed from 119 commits to 100 with a byte-identical tree.
Review fixes, notes and three ChibiOS pin bumps went into the commits they
amend, and it was force-pushed as `8d92a7ba72`. The fold map and the
every-commit builds are in `../ardupilot-pr-analysis/32995/README.md`.
STM32 output is byte-identical to master at #1, #13 and #76.

alpha2's 106 commits above the PR replayed onto it unchanged (all
identical by `git range-diff`), and the tree is the same. The head is
`2bfc1814b3`; the old head is local branch
`pre-rebase/ArduPilot-4.8-rp2350-alpha2-20261205c`. The firmware is the
one flown today.

## 2026-12-05, flights - alpha2 `8d7e3988` on the Copter quad

Two flights in Acro and Loiter on Andy's quad, the first of this branch.
They are the first flights of:

- #35395's rate thread on Copter;
- #35358's notch;
- #35550;
- RXDELAY 3.

The port was as clean as on 2026-11-07:

- the rate loop held 1600 Hz, worst 0.88 ms in flight, and reported
  "Rate CPU normal" at arming;
- no long loops;
- load 30-40% in flight;
- nothing dropped on the log or any UART.

Free heap is 15.7 KB above 2026-11-07's, in line with #35550's 15.4 KB
on the bench. The notch takes the motor bands down 29-32 dB at the
fundamental and 22-45 dB above it, leaving under 0.17 deg/s above 80 Hz.

Every "GPS Glitch or Compass error" was the receiver's speed accuracy, as
before. In flight it had 9 satellites and 1.0 m/s against 12 and 0.36
m/s on 2026-11-07, on unchanged hardware. Two EKF failsafes, at 148.6 s
and 170.3 s of log 19, came from the velocity test in hard Acro turns,
with the compass test ratio at 0.15 or below. Acro took no action.

Single-precision Replay built with and without #35550 reproduces both
failsafes at the same times as the flight. The two builds differ by 3 mm
at most and by 0.01 in any test ratio.

Log 19 had `SCR_ENABLE` 1, costing 45.7 KB of heap and no measurable
load, but no script ran. The quad that ran a script from a flash image
on the bench is another board. In log 18, the mode switch passed through
Auto for 0.3 s (`FLTMODE2` 3) and started the mission's takeoff.

Measurements in `../ardupilot-pr-analysis/32995/bench-2026-12-05.md`.

## 2026-12-05, flights - Plane on alpha2 `8d7e3988` on the flight wing

Five logs from the flight wing, before the quad's flights: the first
Plane flights on the port (`STAT_FLTCNT` 0 at the first). It runs
`SCHED_LOOP_RATE` 200 (50 in November) and a Lua CRSF menu script. These
were the first flights of:

- OneShot on RP2350, on its elevons;
- output 8 at function 0;
- Plane's SRAM placement.

The port was clean throughout: 200 Hz with no long loops, load 22-26%,
nothing dropped. The motor's bidirectional DShot600 telemetry came back
at 74-94 Hz with errors averaging under 0.1%. Both elevons followed their
OneShot commands.

The last launch crashed, and the port did not cause it. The pitch
controller drove the wing into the ground:

- **The setup:** the wing was held about 86 deg nose-up in TAKEOFF, with
  the takeoff attitude check off (`FLIGHT_OPTIONS` 4).
- **The reset:** near vertical, DCM's Euler roll passed 90 deg. Plane's
  fixed-wing pitch controller took that for inverted flight and reset its
  input shaping (upstream `7e7960e032`) to error/tau, -170 deg/s.
- **The overshoot:** when shaping resumed, the shaped pitch target
  overshot to -67 deg against a demand of 20 deg.
- **The impact:** the elevator stayed full nose-down until the wing was
  through level, too low to pull out, and it hit the ground at 20 m/s,
  3.5 s after launch.

The attitude estimates agree with each other, and nothing rebooted. Two
launches before it were refused at 80 deg by that check, and one of them
was thrown with the motor at idle and fell. Upstream master has the same
code.

Measurements in `../ardupilot-pr-analysis/32995/bench-2026-12-05-wing.md`.

## 2026-12-05, later - alpha2 on #32995 at dddd252319: RXDELAY 3

The alpha2 branch moves from #32995 at `beb7d760b8` to `dddd252319`,
three commits on. The RP2350 reads its 100 MHz flash with RXDELAY 3
rather than 2, for margin, after James Adams' hardware testing; the
ChibiOS side (ArduPilot/ChibiOS#113's head `ed1d9582b3`) writes an
RXDELAY above CLKDIV only once PLL_SYS clocks the core. On the RPI_UAVFC
bench, two reads of the whole app through the uncached XIP alias matched
the `.bin`, and a cold reset and three reboots each came up with RXDELAY
3; Laurel and Pico2 have not run it. This branch (`24d9ea79`) booted on
the Copter test quad as the previous refresh did: rate thread 1611 Hz,
EKF3 active, 163,576 B free, and `LED_roll.lua` run from its flash image
with `SCR_ENABLE` 1.

The ChibiOS pin moves from `f92aa3d2bd` to `91406f4906`: #113's RXDELAY
commit cherry-picked onto the old pin, so the pin is #113's head with
#115 in it and descends from the old one. fossuav/ChibiOS's
`rp2350-alpha2` branch was fast-forwarded to it, so every alpha2 pushed
before still clones.

A local commit makes #35513's spare flash leave out all eight pages of a
quad-page parameter store, which it counted as two. Nothing changes on
these boards, whose storage is below the firmware.

The other 102 commits above the PR replayed unchanged (`git range-diff`:
all identical); only the ChibiOS pin commit was redone. The old head is
local branch `pre-rebase/ArduPilot-4.8-rp2350-alpha2-20261205b`.

## 2026-12-05 - alpha2 on #32995 at beb7d760b8, with #35550, #35552-#35554 and #35513

The alpha2 branch moves from #32995 at `90fb974382` to `beb7d760b8`: the
same 100 commits rebased onto master of 2026-11-27 (`caa5f0d272`), with
one line of context changed in `AP_Bootloader: add RP2350 support`. It
takes five more pull requests after #35410:

- #35550 computes EKF3's covariance prediction from the structure of the
  state transition matrix, in loops, instead of SymPy's expanded
  equations. On RP2350 the function and its helper take 3.6 KB of SRAM
  where it took 19.1 KB, so the heap gains 15.4 KB, and a prediction
  costs 14 us more (23,378 against 20,560 cycles, about 0.14% of core0
  at 100 Hz). A local commit keeps `EKF3_predict_covariance` in SRAM
  through the RAMFUNC2 registry.
- #35513, a draft, runs Lua scripts from an image of their compiled code
  in the flash after the firmware, so their code no longer takes the
  scripting heap. A local hwdef commit turns it on for RPI_UAVFC, Pico2
  and Laurel. Their parameter storage is in the reserved flash below the
  firmware, apart from the image's pages.
- #35552, #35553 and #35554 were split out of #35513: AP_Param keeps its
  parameter count as a script adds parameters (a script adding 52 took
  19.9 s to load on RPI_UAVFC, 0.9 s with it), AP_Filesystem reports a
  failed read as an error rather than the end of the file, and an
  STM32L4+ erase fix that changes nothing here. The branch takes them as
  their own PRs and leaves out #35513's copies, which are the same
  patches.

Bench only (`../ardupilot-pr-analysis/35550/` and
`../ardupilot-pr-analysis/35513/`). #35550 was timed on the RPI_UAVFC
quad on alpha2 with the PR's review fixes. #35513's back-to-back bench
ran at its head `564cb23d39`; the head carried here, `43c606c58d`, has
since changed how the image's check value is computed. The branch itself
booted on the Copter test quad (`136d8dc2`): rate thread 1611 Hz, EKF3
active, 163,576 B free. With `SCR_ENABLE` 1 it built a 5 KB image of
`LED_roll.lua` at scripting start and ran the script from it, leaving
117,232 B free beside the 50 KB scripting heap.

The 77 commits above the PR replayed onto the new head unchanged (all
identical by `git range-diff`); the 23 new ones go after #35410's, and
the two local ones after the other local commits. One conflict, in
`AP_Scripting_config.h`, came from master's Lua coverage hook
(`dd67fde972`), which is newer than #32995's base; it was resolved to
#35513's image block alone. Copter builds for RPI_UAVFC, Pico2 and
Laurel, Plane for RPI_UAVFC, and the three bootloaders. These boards
reserve no `SPARE_FLASH_KB`, so #35513's bootloader change does not apply
to them and the committed bootloaders stay. The old head is local branch
`pre-rebase/ArduPilot-4.8-rp2350-alpha2-20261205`.

## 2026-11-27, later - alpha2 on #32995 at 90fb974382: the buzzer pads

The flight wing, flashed with alpha2 `6d5570e1d2` and powered on the
bench, showed four faults, none of them in the firmware. The ESC's signal
lead was on the LED connector, so bidirectional DShot on output 1 never
had a reply: the PIO state machine restarted about 510 times a second and
sent a frame every second update. The GPS, one elevon servo and the
battery reading were put right on the bench as well. The buzzer was
silent, with no ", buzzer off": it is a module with its own on/off
switch, and the switch was off.

Before that turned up, the Copter test quad showed GPIO3 toggling at
4 kHz with 50% duty during a tune and idle otherwise, so the firmware
drives it. The schematic showed that the board has no buzzer of its own:
GPIO3 switches a MOSFET on the low side of the BZ pad, and a buzzer goes
across the BZ and 3V3 pads, + to 3V3. The hwdef said a transducer was
fitted, taken from another design that fits one; #32995's `90fb974382`
corrects the hwdef, the board README and the hardware notes, and the
README here lists it. The entry below said the wing's buzzer plays; that
was its PWM in the registers only, and it is corrected there.

The 76 commits above the PR replayed onto the new head without
conflicts. The old head is `6d5570e1d2`.

## 2026-11-27 - alpha2 on #32995 at 81a63460db: OneShot, with #35410

The alpha2 branch moves from #32995 at `6ce2608538` to `81a63460db`, four
commits on, and takes #35410 after #35358:

- OneShot and OneShot125 run on RP2350. Its PWM has no one-pulse mode, so
  a oneshot group's counter runs to TOP 0xFFFF and each trigger writes TOP
  into it, wrapping it on the next count. Before, OneShot was refused and
  those outputs fell back to plain PWM: Plane's `ONESHOT_MASK` servos ran
  at 50 Hz.
- On RPI_UAVFC, output 8 with function 0 is left out of its group, so the
  buzzer keeps the PWM slice they share. Before, function 0 took it and
  the RCOut banner said ", buzzer off".
- #35410 stops the fast rate loop waiting for each OneShot pulse. With
  `FSTRATE_ENABLE` and OneShot motors a 1591 Hz rate thread ran at about
  940 Hz; that is upstream behaviour, which RP2350 met once OneShot ran.

Bench only (`../ardupilot-pr-analysis/32995/bench-2026-11-27-oneshot-buzzer.md`
and `../ardupilot-pr-analysis/35410/`). The flight wing's `ONESHOT_MASK`
elevons got 1500 us pulses at the loop rate, and with output 8 at
function 0 its buzzer's PWM ran at 4 kHz, seen in the registers only
(2026-11-27, later). On the Copter test quad the rate thread held
1591 Hz with OneShot motors, a dt median of 674 us against 1062 us, and
the motors got 896 pulses a second against 921 before. The flight wing
runs a OneShot build from before this refresh, local `a600ccc8d7`, with
`SCHED_LOOP_RATE` 50.

The 72 commits above the PR replayed onto the new head without conflicts,
#35410's three after #35358's, and the tree differs from the old alpha2
only in the five files the new commits change. The old head is local
branch `pre-rebase/ArduPilot-4.8-rp2350-alpha2-20261127`.

## 2026-11-26 - alpha2 on #32995 at 6ce2608538: RPI_UAVFC outputs 5-10

The alpha2 branch moves from #32995 at `b9db33af08` to its head
`6ce2608538`, 18 commits on. Six are the PR's own: Rover's hot code
placed in SRAM, the placement registry scripts, and waf's
`--rp2350-relocate`. Twelve add RPI_UAVFC's servo outputs, local to this
branch until today:

- The Spare IO pads GP1-GP3 are servo outputs 5-7, and the LED connector
  moves from output 5 to output 8, with `SERVO8_FUNCTION` 120 its default.
- RP2350 supports alternative configs, with PWM outputs, and
  `BRD_ALT_CONFIG` 1 makes the ESC connector's TEL pin and the DVTX
  connector's SBUS pin outputs 9 and 10.
- Output 8 shares its PWM slice with the buzzer. Given any function but an
  LED strip, the output has the slice, the buzzer is off, and the RCOut
  banner ends ", buzzer off".
- The settings every RP2350 board shares moved out of the three hwdefs
  into `rp2350_halconf.h`, `rp2350_mcuconf.h` and `PICO2.py`, leaving
  Copter, Plane and the bootloaders byte-identical.

All of it was bench-tested on an RPI_UAVFC on 2026-11-26
(`../ardupilot-pr-analysis/32995/bench-2026-11-26-buzzer-outputs.md`):
each output's pulse read back over SWD, and the buzzer's tone measured
with the LED connector as a strip, as a servo output and as a script's
strip. The script's strip left the buzzer at 2.66 kHz instead of 4 kHz;
the buzzer commit now restarts the slice on the tone alarm's clock. None
of it has flown.

The 63 commits above the PR replayed onto the new head with two
conflicts, both where the PR's hwdef cleanup meets the local QuadPlane
loop rate: the RPI_UAVFC and Laurel hwdefs, and the developer notes'
loop-rate table. Apart from the six PR commits the tree is the one this
work had on the old alpha2. RPI_UAVFC, Laurel and Pico2 build Copter,
Plane and the bootloader.

## 2026-11-26 - the notch's sine and cosine without libm, #35358

ArduPilot/ardupilot#35358 joins alpha2 after #35395, at its PR head
`bd5a581d84`. The harmonic notch now computes the sine and cosine of each
notch it re-centres together, from Cephes' polynomials, instead of
calling libm's `sinf()` and `cosf()`, which run from flash on the RP2350.
A local registry commit places its helper, `calculate_sinf_cosf()`, in
SRAM beside its caller. On the bench on 2026-11-23, Copter with RPM
notches, it took core1 from 67.3% to 59.8% busy
(`../ardupilot-pr-analysis/32995/bench-2026-11-23.md`, sections 14 and
16). Its unit test holds every coefficient within 6e-7 of the exact
design, and Copter and Plane build with it for every board. Its
attenuation has not been checked in flight.

## 2026-11-26 - alpha2 with QuadPlane's rate thread from #35395

The alpha2 branch, on #32995 at `b9db33af08` since 2026-11-25, now
carries ArduPilot/ardupilot#35395 after the other follow-up PRs. #35395
moves Copter's rate thread into AP_Vehicle and lets QuadPlane run its
VTOL rate controller in it, through `Q_FSTRATE_ENABLE` and
`Q_FSTRATE_DIV`. The branch carries its head, `a6159c5891`, except that
the moved code keeps what this branch had already changed in Copter's:
#32995's board-set stack size (`AP_RATE_THREAD_STACK_SIZE`, 3072 on these
boards against master's 1536) and separate-core overrun test, and
#34436's notch update rate. The RP2350 SRAM registry commits sit between
#35395's where a commit needs them to build, and four local commits
follow: QuadPlane's 200 Hz main loop and rate thread defaults on RPI_UAVFC
and Laurel, their documentation, and removing the dropped-sample print
that stalled DShot. Every new commit builds Copter and Plane for
RPI_UAVFC. The branch was built as `rp2350-quadplane-rate-thread`; the
alpha2 branch before it is `dcf0858c76`.

Copter now runs its rate thread from AP_Vehicle. The code is Copter's,
moved, and #35395's SITL autotests cover it, but it has not run on Copter
hardware.

QuadPlane on the wing's bench, ArduPlane `dfba74c2`
(`../ardupilot-pr-analysis/32995/bench-2026-11-26-quadplane.md`):
#35395's review moved `calc_pwm()` from the thread to the main loop, so
the thread only sends finished outputs. Disarmed in FBWA with the stick
at 1800, the forward throttle stayed at its minimum in all 694 samples.
The thread at 1.6 kHz with a 200 Hz main loop saves 10 points of core0
against QuadPlane at 300 Hz without it, as before the review, and core1
is 10 points less busy than with the earlier version (`488cd840ff`,
benched on 2026-11-25 and kept as
`pre-refresh/rp2350-quadplane-rate-thread-20261126-0846`). No long loops
armed. The ESC calibration change has run only in SITL. QuadPlane has not
flown on the port.

## 2026-11-07 - an Auto mission on the alpha2 branch

Log 9, an hour after log 8, on a fresh pack and with `EK3_SRC1_POSZ`
changed from baro to GPS: takeoff to 25 m, ten spline waypoints and RTL,
the first Auto flight on the port. The port was as clean as in log 8,
with a worst rate-loop gap of 0.93 ms in flight and nothing dropped, and
the 13 mission items stored and read back. Every waypoint was reached,
within 0.8-4.8 m.

The quad's waypoint settings (`WP_SPD` 40, `WP_ACC` 60, `WP_ACC_CNR` 80,
`WP_JERK` 120) ask for more than its 30 degree lean limit gives, so it
flew at the limit for 94% of the mission and fell up to 17 m behind its
target on tight turns. RTL came home and began to land, but never slowed
to `LAND_SPD_MS`: `WP_ACC_Z` 10 with `WP_SPD_DN` 10 starts the slowdown too
late (in SITL it touches down at 0.8 m/s with both, 0.5 with either alone
or with `LAND_SPD_HIGH_MS` 2), and GPS height had wandered 3 m on the
ground, so home was set low. The pilot took over at about 0.7 m. Both are
configuration, not the port.

Measurements in `../ardupilot-pr-analysis/32995/bench-2026-11-07.md`,
"Log 9".

## 2026-11-07 - first flights of the alpha2 branch

Two flights in one log from Andy's quad on `4d4220d940`, this branch, with
the parameters of the last flight on `1f8685e9` but for the gyro
calibration. #32995's head has since moved to `1fcec947c5`, whose tree is
identical to `f0f78b48ec`, so the flown code is the PR's. These are the
first flights of the 200 MHz clocks, the continuous-read flash, the new
SRAM placement and bidirectional DShot's fractional PIO divider. The PIO
OSD did not run, as the quad uses MSP DisplayPort.

The port was clean in flight: rate loop 1600 Hz with a worst gap of 0.91
ms, 2.23 ms at the arming instant against 4.3-6.5 ms on `1f8685e9`, no long
loops at any time, nothing dropped on any UART, and DShot telemetry from
all four ESCs with no errors. Scheduler load fell from 54-69% in flight to
29-41%, and from 57% to 32% disarmed, about twice the fall the bench
measured. Free heap is about 6 KB less. 281 log messages, 0.3 s of every
stream, were dropped on the ground 1.4 s after the last disarm while both
loops ran normally; the card's write latency and the new 25 MHz microSD
clock are the candidates. Nothing on `1f8685e9` dropped.

RTL flew for the first time, by switch: home from 34 m at 20 m, a 3.4 m
overshoot, held within 1 m, and its descent begun before the pilot took
over at about 11 m. Its landing, Auto, the GPS failsafe and #32995's
commit 48 remain unflown.

The GPS took 13 minutes to reach an EKF origin, as on the first power-up
of 2026-10-29 and 2026-10-31. Meanwhile the board warmed to 25 degC and
the current input read up to 7 A with the motors stopped, which
`COMPASS_MOT` turned into up to 176 mG on the compass: the mag-field
arming check failed on it, and would have read half as much without.
The compass's coupling to battery current was back near 2026-10-30's.

Measurements in `../ardupilot-pr-analysis/32995/bench-2026-11-07.md`.

## 2026-11-07 - alpha2 branch on #32995 at f0f78b48ec, 200 MHz

`ArduPilot-4.8-rp2350-alpha2`, for the next release, was rebuilt on
#32995's head `f0f78b48ec`: 71 commits on master `2f3644c90e`, of which
the first 55 are the `e45dae01b1` the branch already carried. Master,
the follow-up PRs, the local commits and this repository's commits are
unchanged: 29 of the 30 replayed commits have the same patch, and
#34477's ChibiOS update differs only in its pin. Apart from the pin, the
tree changed exactly as #32995 did. The branch as it was is kept locally
as `pre-rebase/ArduPilot-4.8-rp2350-alpha2-20261107`.

The 16 new commits run all three boards at 200 MHz from a 1200 MHz VCO,
with the flash at 100 MHz in continuous read and 3 clocks between reads,
in place of 225 MHz with a 75 MHz flash clock. Bidirectional DShot and the
OSD take fractional PIO dividers to suit. More of both cores' hot paths
move to SRAM, external AHRS is compiled out (40 KB of flash, 544 bytes
more heap), `Scheduler::delay()` drops a 64-bit divide, and SPI runs at
the fastest clock not above the request, which puts the microSD at 25
MHz. On the RPI_UAVFC bench, armed with DShot, logging and the OSD,
#32995 measures the scheduler load at 36% at 225 MHz, 31% at 200 MHz,
and 25% with the core0 placement and external AHRS out. RPI_UAVFC's
flash read window was swept; Laurel and a Pico 2 read their whole flash
back correctly at 200 MHz. All of it is bench only: nothing
has flown. The bootloaders are not rebuilt, as #32995 changes no
`hwdef-bl.dat`.

They need #113's new head, `39ed91cb62`, which adds the continuous read
and deselect time, off unless a board defines them. #115 was reapplied
on it unchanged (same patch-id) as `f92aa3d2bd`, now the pin, held
locally on branch `rp2350-alpha2` in `modules/ChibiOS`.

RPI_UAVFC, Pico2 and Laurel build Copter and the bootloader with no
warnings, as CI does; RPI_UAVFC's Copter uses 1423236 bytes of flash.
Not yet run on a board.

## 2026-11-02 - rp2350-alpha1

ArduCopter 4.8.0-dev for RPI_UAVFC and Pico2, tagged at `5548cfd4c3` and
published 2026-11-02 10:35 UTC as "ArduCopter 4.8.0-dev for RP2350 alpha1
(2026-11-02)", with the same 16 files as `rp2350-20261027`. "alpha1" is
the release's name only: the firmware reports `ArduCopter V4.8.0-dev
(324af528)`, the commit's ID when it was built, before the branch's
history was rewritten on 2026-11-04. It is not marked pre-release, so
`releases/latest` serves it. As before, it was created as a draft with
`gh` and published from the GitHub page.

`5548cfd4c3` differs from `1f8685e9`, the build flown on 2026-10-29, 30
and 31 (eleven flights in Stabilize, Alt Hold, Loiter and Acro), only in
files the firmware is not built from, so the release is the flown code.
RTL, Auto, the GPS failsafe and #32995's commit 48 remain unflown.

Since `rp2350-20261027` the firmware has changed only by #32995 moving
from `1b8b7e68cf` to `e45dae01b1` (2026-10-28 below): the rebuilt
bootloaders with the fast erase and `GET_CRC` fixes, the half-duplex PIO
UART echo window, `@SYS/flash.bin` on the XIP window, and Pico2's
defaults. Master, the follow-up PRs and the local commits are unchanged,
and `uploader.py` is byte-identical to the last release's. The notes tell
users to install the new bootloader when upgrading, and give the current
input and compass compensation limitations from the README. They also say
the flights had no long loops in any log, which holds only in flight: log
7 of 2026-10-31 had one at the arming instant, on the ground.

The ChibiOS pin is still `7e50cd016f`, the head of fossuav/ChibiOS
`rp2350-releases` and tagged `rp2350-20261027` there, so nothing was
pushed to it. The fresh-clone check of 2026-10-27, that a `git clone
--recurse-submodules` builds byte-identical firmware, was not repeated;
`build_release.sh` reused the existing build directories.

## 2026-10-31 - release-testing flights on 1f8685e9

Two logs, three flights, from Andy's quad on `1f8685e9`, with no parameter
changed since the last flight of 2026-10-30. The port was clean again:
rate loop 1600 Hz with a worst gap in flight of 1.05 ms, the IMU reaching
the EKF every 5.00 ms, nothing dropped, no EKF failsafe or emergency yaw
reset. Log 7's one long loop, and rate-loop gaps of 5-6 ms on two of the
flights, come at the arming instant, on the ground at spin-arm: the
parameter save that arming
makes, which `AP_STORAGE_NO_WRITE_WHILE_ARMED` keeps out of flight.
2026-10-30's flights show the same at arming (4.3-6.5 ms), which its
"worst armed gap" missed by counting the flights only. Every
`SERIALn_OPTIONS` is still 0, so commit 48 is still unflown.

The compass was no longer compensated: in Acro it read 40 degrees and
more off the EKF's heading at high throttle, against 6-10 the day before.
Its coupling to battery current fell by about a third overnight while the
current input's scale stayed the same, so 40-48% of what the refitted
`COMPASS_MOT` applies is now excess. What changed on the airframe is not
known. The EKF yaw stayed within about 6 degrees of true throughout,
checked against GPS acceleration.

Measurements in `../ardupilot-pr-analysis/32995/bench-2026-10-31.md`.

## 2026-10-30 - release-testing flights on 1f8685e9

Four logs from Andy's quad on `1f8685e9`, the tree this branch still has.
The port was clean on every flight: rate loop 1600 Hz with a worst gap in
flight of 1.07 ms, no long loops, the IMU reaching the EKF every 5.00 ms,
nothing dropped. No port runs half duplex, so #32995's commit 48 is still
unflown.

Flight 2 had three EKF failsafes in Acro and a lean. The compass caused
them. Motor current left up to 480 mG of interference against a 150 mG
horizontal field, because the current input read 5.8 times low and the old
`COMPASS_MOT` was too small and misdirected besides. A pre-failsafe yaw
reset then took the GSF's yaw mid-flip and locked the compass out.

On this quad (a modified R3 and an iFlight BLITZ E55) the current input
tracks load at 3.2-3.7 mV/A against the eRPM current model, on a zero
that drifts 1.9-2.9 mV/degC with board temperature. The model read about
30% low against the charger on 2026-10-29, so the true gain may be nearer
2.4 mV/A; charger figures for these packs would settle it. With `BATT_AMP_PERVLT` 295, `BATT_AMP_OFFSET` 0.035 and
the compass refitted from a calibration flight, Acro flew clean: no
failsafe or yaw reset, and the compass within 7-9 degrees of the EKF's
heading at every throttle, against 48-68 before. The top-level README's
Known Limitations now give the current input's gain and drift, and their
effect on compass motor compensation.

Measurements in `../ardupilot-pr-analysis/32995/bench-2026-10-30.md`.

## 2026-10-29 - first flights on e45dae01b1, this repository's commits squashed

`1f8685e9a7` flew twice on Andy's quad (RPI_UAVFC, a modified R3), the
first flights of #32995 at `e45dae01b1`: rate loop 1600 Hz, worst gap 0.97
ms, no log drops. They do not clear #32995's two commits on top: no port
on the quad runs half duplex, so 48's echo window never ran, and 49's
receive FIFO bound cannot be reached by a working state machine. The
GPS's failure to fix in those flights was the receiver recovering, not
the firmware. Measurements are in
`../ardupilot-pr-analysis/32995/bench-2026-10-29.md`.

The planned fold of the two local load measurement commits into #32995
was dropped, as Open work explains.

This repository's own 18 commits, the top-level README and its photo,
this directory and the build workflow, were squashed into three, with the
tree unchanged.

## 2026-10-28 - #32995 at e45dae01b1, with the PIO UART echo fix

Last, #32995 moved to `e45dae01b1`, 55 commits on master `2f3644c90e`, and
this branch was rebuilt on it. The bootloader's fast erase now skips a 64
KB block only when its first and last 4 KB pages both read erased, which
catches the RP2350-E10 UF2 workaround page at the top of flash (on a Pico
2 it survived and failed `uploader.py --verify-firmware-is`);
`uploader.py --force-erase` erases every block, and `GET_CRC` in a session
that uploaded nothing returns the readback. Laurel's bad-firmware beep is
gone, as its buzzer is not self-oscillating. All three bootloader binaries
are rebuilt. Two new commits make `@SYS/flash.bin` read the RP2350's XIP
window rather than STM32's `0x08000000`. The PIO UART commits are now
`2f880ec7b4` and `854679d856`. The rebuild changed exactly what #32995
changed, the bootloader binaries included; RPI_UAVFC, Pico2 and Laurel
build with no warnings, and so does the RPI_UAVFC bootloader.

Before that, #32995 moved to `d5cb7ecb59`, still 53 commits on
master `2f3644c90e`, and this branch was rebuilt on it. The two PIO UART
commits moved unchanged to 48 and 49, as `426f25a3bb` and `afd80cc619`,
ahead of the four STM32-changing commits. The other changes are to the
boards: the `Perf:` debug report is off on Pico2 and Laurel, and Pico2
defaults to no log backend (it has no microSD, so MAVLink logging failed
pre-arm until a GCS streamed it; `LOG_BACKEND_TYPE` 2 turns it back on)
and sets accelerometer offsets so that only RC fails its pre-arm checks.
The rebuild changed exactly what #32995 changed, the same five files and
lines; RPI_UAVFC, Pico2 and Laurel build with no warnings.

Earlier, the branch was rebuilt on #32995's head `6cffb8ed11` with two new
commits on top, `7873a96aa0` and `9a9765e128`, and the branch's own
commits replayed after them. The two commits were then pushed to #32995
as `9a9765e128`. #32995 had taken the three doc
corrections, so the rebase dropped `342690e663`, `00f9f2579d` and
`323fb63aee` as already applied; otherwise it brought only a blank line
in `bin2uf2.py`. Master, the follow-up PRs and the ChibiOS pin are
unchanged. No release was cut.

The two commits answer the review finding on half-duplex PIO UARTs: the
receive interrupt dropped everything as our own echo until the caller
next called flush() or available(), so a reply that arrived first was
lost. The window now closes in the interrupt, on a flag the PIO transmit
program raises as it releases the line, and every receive FIFO loop
reads at most 16 entries, so no FIFO state can hang the interrupt or a
section with interrupts masked. A quick /pr-review found two cross-core
races in the first version; both were fixed before the commits were
final.

Bench, RPI_UAVFC R4 with an analog SmartAudio v2 VTX on SERIAL4 (the VID
connector): with AP_SmartAudio changed for the test to skip its flush and
read 150 ms after each request, the 35 s after boot went from 276 bytes
sent and none received to one request and its 11 byte reply. Unchanged
SmartAudio read the VTX at boot and set channel, power (25 and 200 mW)
and pit mode in every run, before and after; about one run in four
needed one retried SET, about 6 s, on either build. SERIAL4's framing
error count rises with each exchange, which fits the line resting low on
the pull-down between turnarounds; not investigated.

## 2026-10-27 - rp2350-20261027, the first release

ArduCopter 4.8.0-dev for RPI_UAVFC and Pico2, built at `955a29be43` and
published 2026-10-27 15:32 UTC: for each board the `.apj`, `.uf2`, `.bin`,
`_with_bl.hex`, ELF and bootloader `.uf2` and `.bin`, plus `uploader.py` and
`SHA256SUMS`, 16 files. It is not marked pre-release, so `releases/latest`
serves it. A fresh `git clone --recurse-submodules` of the branch built
both boards with `.bin` and `.apj` byte-identical to the release.

The auto-mode safety check refused `gh release create` for a public
release, so it was created as a draft and published from the GitHub page.

Changes since 2026-10-25, all documentation:

- Top-level README: the Raspberry Pi logo at the end of the title, loaded
  from raspberrypi.com and linked to it as their trademark rules ask, with
  the trademark acknowledgement; BOOTSEL with the BOOT button on every
  board; SBUS and the garbled log names dropped from Known Limitations; PR
  references as links, which markdownlint (MD034) wants.
- The port's docs, local until folded into #32995: the RPI_UAVFC and
  Laurel READMEs and DEVELOPMENT.md now give the BOOT button, SBUS as run
  with a receiver (by David Buzz), and the garbled log names as no longer
  seen. Which SPI change cured those was not isolated. ChibiOS `773973509`
  (2026-09-07) fits the symptom, but the 2026-09-08 measurements found its
  paths not taken; ArduPilot/ChibiOS#115 changed how directory sectors are
  written.

GitHub Actions turned out to be on, running upstream's workflows: the
release tag ran test WebAssembly Plane and test Renode, and the push of
`8ed4370cdc`, a change under `Tools/`, started 22. test Renode failed on
the branch and the tag because `git rev-parse` in its container rejected
the checkout as "dubious ownership", which is the workflow on a fork, not
the code: it passes upstream. The 21 runs still going were cancelled, and
`Tools/RP2350/disable_upstream_ci.sh` turned off all 34 upstream workflows
as a repository setting, leaving the tree's `.github` as upstream's.
`.github/workflows/rp2350_build.yml` replaces them: Copter and the
bootloader for RPI_UAVFC, Pico2 and Laurel on branch pushes and pull
requests, skipping changes to `.md` and `.jpg` files only, with one ccache
entry per board written only by the release branch.

After the release, the ChibiOS pin `7e50cd016f` (#113 plus #115) was found
to be on no ArduPilot/ChibiOS branch, held only by the head of
andyp1per/ChibiOS `rp2350-flight-test`. ArduPilot/ChibiOS was forked to
fossuav/ChibiOS (default branch only) and the pin pushed there as branch
`rp2350-releases` and tag `rp2350-20261027`. `8ed4370cdc` makes
`build_release.sh` refuse a pin that is neither. This does nothing for the
`check-merge-commits` failure on #32995, which needs #113 merged.

## 2026-10-25 - the repository set up

fossuav/ardupilot-rp2350 was created on 2026-10-25 with `main` (a
placeholder README), `master` (upstream) and `ArduPilot-4.8-rp2350`, then
equal to `rp2350-flight-test` at `cfc250c56a`:

- ArduPilot master at `2f3644c90e`;
- the 51 commits of #32995 at `1b8b7e68cf`;
- the follow-up PRs #33055, #33056, #33057, #33058, #34436, #34473, #34474
  (first version), #34476, #34477, #34478, #34497, #34530 and #34603;
- the two local load measurement commits.

Branch commits were matched to the PR heads by patch-id, and by content
where a commit had been reworded or, for #34477, its ChibiOS bump differed.

Added the top-level README, modelled on smallfastdrone's, and this
directory's README and `build_release.sh`. On 2026-10-26 the default branch
moved from `main` to `ArduPilot-4.8-rp2350`. Issues are enabled.

Decisions:

- Binaries go on GitHub releases rather than into the tree, under names
  with no version, so `releases/latest/download/<file>` links stay valid.
- Copter only, the only vehicle flown on RP2350, for RPI_UAVFC (the board
  that flies) and Pico2 (Simulation on Hardware on a stock Pico 2). Laurel
  is build-from-source.
- `uploader.py` ships with each release: it carries the RP2350 erase and
  CRC timeouts and needs only pyserial.
- smallfastdrone's filter keeping CI off tag pushes was not carried,
  because no workflow runs had been listed and Actions was taken to be
  off. That was wrong: Actions is on and runs upstream's workflows. The
  first push of `master` ran the suite; branch pushes run what the path
  filters let through, about 22 workflows for a change under `Tools/`; and
  the release tag ran test WebAssembly Plane and test Renode.

Found while building: a clone made without submodules fails
`./waf configure` on `modules/lwip` until `git submodule update --init
--recursive` is run, so the README leads with `--recurse-submodules`.
