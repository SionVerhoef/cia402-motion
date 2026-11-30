# Changelog

## Unreleased

**Skill**

- Router: PLC-code questions read `templates/FB_Cia402Axis.st` only, not the TwinCAT files
  (the same code). A new row sends porting between vendors to `vendors/porting.md`.

**References**

- `vendors/README.md` is now a short index (17331 → 5547 bytes): the vendor table, identifying a
  drive from 0x1018, and how to use the pages. The porting tables and the CODESYS
  compatibility switches moved unchanged to the new `vendors/porting.md`, read only when
  porting between or comparing vendors. `check_vendor_index.py` reads the tables there.
- `vendors/sew.md`: the fault "braking delay" of SEW's manual is the deceleration, and it
  follows 0x605E rather than SEW's own fault reaction. It was misread as holding-brake timing
  applied whatever 0x605E says; the porting table had the same misreading.

- New `references/limits-polarity.md`: software position limits (0x607D), what drives do at a
  limit switch or software limit, what sets statusword bit 11, torque limits (0x6072,
  0x60E0/0x60E1), 0x607F vs 0x6080, 0x60C5/0x60C6, and polarity 0x607E with its effect on
  limits, limit switches and homing. `units.md` now points to it for direction.
- New `references/holding-brake.md`: who switches the holding brake (the drive, or the PLC
  through 0x60FE bit 0), release and engage delays, how each transition and a fault affect a
  hanging axis, and why a holding brake is not SBC. The STOBER and Beckhoff brake notes moved
  there; the Lenze, Delta, Panasonic and Kollmorgen pages gained brake and 0x60FE facts.
- New `references/ethercat-sync.md`: what a drive does with EtherCAT timing in CSP, CSV and
  CST: the 0x1C32/0x1C33 sync types, SYNC0 and shift times, how many cycles actual lags target,
  what eight vendors' drives do with a missing set-point, and how sync supervision, the SM
  watchdog, 0x6007 and 0x605E stack up. Built on Beckhoff's public Infosys page and the vendor
  manuals; ETG.6010 and ETG.1020 were not read.
- New `references/masters.md`: what TwinCAT NC, CODESYS SoftMotion, Omron NJ/NX and Siemens
  TIA write to 0x6040 and 0x6060 when they run a CiA 402 axis, who homes (drive or master), and
  what PLC code must not write on top of them. What the public documentation leaves open is
  marked not confirmed. `state-machine.md` and `homing.md` point to it.
- New `references/absolute-encoders.md`: 0x6064 after power-up, where 0x607C is kept and when
  it is applied, methods 35/37 on an absolute axis, multi-turn overflow and the modulo trap,
  battery low vs position lost, and 0x1010/0x1011 against the master's start-up list (the last
  write wins). Built on the Yaskawa, Panasonic, Mitsubishi, Delta and Kollmorgen manuals and
  Beckhoff's Infosys. `homing.md` and `units.md` point to it.
- `pdo-mapping.md`: the EtherCAT remap order was wrong (remap, then reassign). It now clears
  the assignment first, remaps, then reassigns, in Pre-Op, with the SDO aborts a wrong order
  gives and the vendor manuals that state it.
- `objects.md`: 0x60E3, 0x60E4 and 0x60F2 (with its bit fields and each vendor's rotary
  direction bits); the legacy 0x6093/0x6094/0x6097, replaced by 0x608F/0x6091/0x6092.
- `modes.md`: Velocity mode (VL) gets its ramp bits 4-6 (run with 0x007F), its objects and the
  vendor differences (KEB, Nidec, Lenze, Delta CMM-EC02).

**Tool (`scripts/cia402.py`)**

- `decode cw --mode vl` decodes the VL ramp bits and warns when one is clear in Enable
  operation; `plan --mode vl` says to run with 0x007F.

**Evals**

- Trigger evals rerun on the v0.3.0 description: 54/54 should-trigger on Opus 5.5, 51/54 on
  Haiku 5.5; near-misses 3/69 on Opus (all the TwinCAT NC axis borderline), none on Haiku.
  The last wording change made no measurable difference. See `evals/README.md`.

**Templates**

- `FB_Cia402Axis`: drive status outputs `bWarning` (statusword bit 7), `bFollowingError` (bit
  13, only while 0x6061 shows PP or CSP) and `nDriveErrorCode` (0x603F, via the new
  `stDrive.nErrorCode`); `bHalt` (controlword bit 8, in Running); optional torque limits 0x6072
  and 0x60E0/0x60E1 in `stDrive`, starting at 1000 (rated torque) and never written by the FB,
  in both PDO tables; and a PP set-point handshake (`bNewSetPoint`, `bChangeImmediately`,
  `bSetPointAck`) that sends bit 4 only once bit 12 shows 0 and holds it until bit 12 shows 1.
  Reviewed and simulated, not compiled: README, *Status*. The FB now has 19 pins.
- `bench-test.md`: scenario 11, a PP move out and back through the set-point handshake, after
  homing and the mode switch; the real homing run and the cable pull are now 12 and 13. The
  simulated drive runs its PP moves and sets bit 10, and `tests/test_baseline.py` checks the
  handshake in the baseline at both statusword lags.

## 0.3.0 — 2026-11-27

`FB_Cia402Axis` compiles in TwinCAT XAE and matches the bench protocol against a simulated
drive; a reset no longer restarts the axis by itself. `cia402.py trace` checks a recorded log,
and fourteen vendors get their own page. Still never run against a real drive (README, *Status*).

**Skill**

- Description: TwinCAT NC axes and MC_ blocks go to twincat-motion; CODESYS SoftMotion and
  servo loop tuning are named on their own, since no sibling covers them. Both were added under
  "Not for" after Opus 5.5 loaded the skill on them; the trigger evals were not rerun after the
  last wording change.
- Hand-offs: rows for a CODESYS SoftMotion axis (answer only the drive part) and servo loop
  tuning (twincat-scope reads a recording).

**Tool (`scripts/cia402.py`)**

- `trace`: decodes a recorded controlword/statusword log (a TwinCAT Scope CSV export or
  similar), lists each change of command, state and mode with its transition, and flags rules
  1, 2, 5, 7 and 8 of `state-machine.md`.
  It finds the template's own `nModesDisplay` as the 0x6061 column.
- `plan`: `--mode-change-at-standstill` and `--homing-method-at-t3`, behaviour flags for drives
  that need them (Nidec, Mitsubishi, Panasonic).

**Templates**

- Compiled for the first time: TwinCAT XAE 3.1.4024.55 builds `templates/` unchanged with 0
  errors and 0 warnings, and the compiled FB matched all twelve `bench-test.md` scenarios
  against an ST port of the simulated drive, with the statusword 1 and 3 cycles late. Not yet
  run on a real drive.
- `tests/baseline.py`: writes the `bench-test.md` scenarios, run against the simulated drive,
  as CSV in the TwinCAT Scope layout, the baseline for a bench recording. All twelve, where
  the protocol listed eight; `tests/test_baseline.py` checks that they trace clean.
- `bench-test.md`: scenario 3 sends 0x0000 as soon as the drive shows Switch on disabled;
  `tStateTimeout` applies only to a drive that stays in Switched on or Ready to switch on.
  Fresh GUIDs with `tcpou.py reguid` on the copies.
- `bench-test.md`: the protocol for the template's first run on a real drive: compile with
  `xae_build.ps1`, the bench, twelve scenarios with the words to expect, each recording checked
  with `cia402.py trace`, and what to record (the product, never the unit).
- `FB_Cia402Axis`: a `bInputsValid` input, default TRUE. Wire it to WcState 0 and the slave in
  OP. While it is FALSE the FB reads nothing, changes no step and keeps every output, the
  controlword included; only `bQuickStop` still sends 0x0002. Longer than the new
  `stConfig.tInputsInvalid` (default T#100MS) is the new error 16#8116. The FB now has 12 pins.
- `FB_Cia402Axis`: **a reset no longer starts the axis.** After an error the FB enables again
  only once `bEnable` has been FALSE with the error cleared. `stConfig.bEnableAfterReset` TRUE
  restores the old behaviour, which re-enabled with `bEnable` still TRUE as `MC_Power` does after
  `MC_Reset`. Callers that relied on it must set the flag or drop `bEnable` after a reset.
- Fixed a homing error found only after `tHomingTimeout`. A drive that refused the method, with
  bit 13 left from an earlier run, never showed the run in progress, so the error was ignored
  as stale. Bit 13 still set `tStateTimeout` after bit 4 went out is now 16#8114.
- Tests: a drive that reads 0x6040 only every few scans, at every phase of enable, mode
  switch, quick stop and fault reset.

**References**

- Vendor pages: Nidec (SI-EtherCAT, Digitax HD M753), Festo CMMT, Rexroth ctrlX DRIVE,
  Kollmorgen AKD, SEW MOVI-C, STOBER SC6/SI6, Yaskawa Sigma-V, Mitsubishi MR-J4-TM, Delta
  ASDA-A3-EP, Leadshine, KEB COMBIVERT F6/S6, Panasonic MINAS A6BN, Schneider Lexium 32M and
  Elmo Gold Line. Beckhoff adds AX8000, EL70x7, AX1000 and AF1000; Lenze goes deeper. The
  porting table is split into stopping/state machine and motion.
- `state-machine.md`: how long a drive takes to act and to show it, and how to size timeouts.
- `homing.md`: under a motion runtime, re-sync the master's set position after homing.
- `objects.md`: 0x6086 lists the profile's values (0 linear, 1 sin², 2 jerk-free, 3
  jerk-limited); negative values are the manufacturer's.
- `errors.md`: 0x603F read as a vendor text ID. `modes.md`: mode 15, the AX8000's own CSPAF.

**Evals**

- Rounds v0.2 to v0.4 with harder tasks, graded by an independent judge (`judge.py`) blind to
  the arm. Results in `evals/results-ab-v0.2.md` to `results-ab-v0.4.md`.

**Release**

- Each release now carries `cia402-motion-<version>.zip`, the skill alone without evals and
  tests, which unpacks as `cia402-motion/`. README, Install.

**CI**

- The skill-only zip is built on every PR, so a renamed path fails there, not at a release.
- Vendor pages must carry a read date (older than a year warns), and every page needs a row in
  the index and in each porting table. `check_private.py` also scans untracked files.

## 0.2.0 — 2026-11-07

`FB_Cia402Axis` gets a quick-stop input and loses the hangs and false errors found in its fault
reset, its way down and its reaction to a single bad statusword. The description now loads on
Haiku 5.5. Still never run against a real drive (README, *Status*).

**Skill**

- New description: it now begins "Load before answering any question about a CiA 402 / DS402 …
  drive" and says why. The old one made Haiku 5.5 load the skill in only 11 of 39 trigger runs
  it should take; the new one in 37 of 39, and Opus 5.5 in 39 of 39. SERCOS/SoE drives and safety
  PLC logic are now named under "Not for", which keeps the near-misses at 2 of 33 on Opus and none
  on Haiku. See `evals/README.md`, Trigger evals.

**Templates**

- `FB_Cia402Axis`: a `bQuickStop` input and a `QuickStop` step, so that a process stop no longer
  needs the template changed. 0x0002 goes out on the same scan and is held, and one scan of the
  input is enough; only a fault reset that has begun ends first. The drive leaves Quick stop
  active as it does after a quick stop of its own, never on a timer, and stays down, through an
  error or a fault reset too, until it is there with `bQuickStop` and `bEnable` both FALSE, so
  that nothing restarts it but a new `bEnable`. Not a safety function.
- A drive that does not take 0x0002 in `tStateTimeout` is 16#8108, and the FB goes on with T5:
  asking for a stop never leaves an axis harder to stop.
- The FB now has 11 pins: twincat-st's reviewer reports CP23 (medium), over PLCopen's suggested
  10. Kept: a stop command belongs on a pin, not inside the process-data struct.
- Fixed a hang in the fault reset. A drive that left Fault by itself before an attempt or in the
  pause between two, a reset taken late for one, left the FB waiting for Fault for ever: no error,
  0x0000, `bQuickStop` ignored, and with `bEnable` TRUE `bBusy` stuck. A new state that lasts the
  whole step now ends the reset: Switch on disabled clears the error, and any other state that
  stays is 16#8113. A shorter word spends no attempt, and these steps never count one.
- Fixed two more hangs in the fault reset: a drive that stayed in Fault reaction active, and a
  statusword that changed state on every scan, which kept re-arming the step's timer. Each attempt
  now has a limit no state change re-arms, `tResetPause` + 2 × `tStateTimeout` + `tStopTimeout`,
  and a reset past it is the new error 16#8109. A `bQuickStop` held through a reset that ends in
  an error now gets its 0x0002: the time the drive has to take it no longer runs during the reset.
- Fixed T9 and a cut quick stop from one bad statusword. A word that decoded for one scan as
  Fault, Switch on disabled, or on a long stop Switched on or Ready to switch on, got 0x0000 on
  that scan, whatever the drive was really doing. The FB now sends 0x0000 for such a word only if
  the next scan shows the same state, and in Fault keeps bits 0-2 of its last word instead. That
  scan no longer starts a fault reset or T2, steps a set-point or releases a quick stop. The
  error and the way down still start at once, and it can still get T5 or T11. Two equal scans
  are believed, including by `bReset` on a word that shows Fault: see the templates README.
- Fixed T9 on the way down. A drive that dropped out while 0x000F or 0x001F was still going out
  was back in Operation enabled when the late statusword showed the drop, and got 0x0000. The FB
  now leaves Switched on and Ready to switch on with 0x0002 while 0x000F may still come: the
  same transition there and T11, not T9, if the drive has climbed back, and 0x605A then decides
  how the motor stops. `cia402.py plan` still says 0x0000, which is right for a caller with no
  word with bit 3 in the drive or on its way.
- Once its words have been without bit 3 for `tStateTimeout` the FB sends 0x0000. A drive that
  ignores controlword bit 2 therefore still gets down, but a way down waits that long.
- A way down can now end in Quick stop active: on a drive with 0x605A 5–8, set `bQuickStopStays`
  even if `bQuickStop` is never used.
- Fixed a false 16#8113 when `bEnable` bounced on the way up. Falling while 0x0006 or 0x0007 was
  still on its way and rising again, it restarted on a Switch on disabled older than that word,
  then read the late states in the wrong order. A new `bEnable` now waits until the drive shows a
  new state, or for `tStateTimeout`. A restart after a whole way down is not slowed.
- Fixed a fault reset spent by one bad statusword. A word that showed another state on the scan
  after 0x0080 went out ended the edge there: a drive that needs a steady word never took it,
  stayed in Fault and cost an attempt. The edge is now held unless the next scan shows that
  state too; bit 7 still goes only to a drive seen in Fault.
- Tests: the simulated drive's position checks allow its jitter when the statusword is late,
  where the FB cannot know the position better. At lag 0 they stay exact, and a stale target is
  still caught.

**References**

- `state-machine.md` rule 9: leave Switched on and Ready to switch on with 0x0002, not 0x0000,
  while a 0x000F may still land, with what it costs. Labelled as this skill's recommendation,
  not the profile's. The code eval's expected text follows, and a plain 0x0000 there is not a
  fail.
- `cia402.py plan` keeps 0x0000 for T7 and T10, right for a caller with no word with bit 3 in the
  drive or on its way, and adds a note pointing to rule 9.

**Evals**

- A web-search baseline arm (`run_cells.py --arms web_baseline`): the baseline gets WebSearch
  and WebFetch, is told to stay off this repository, and any request or result naming it is
  flagged. On the five vendor, porting and triage tasks it scored 12 of 15 on Opus 5.5 and 9.5
  on Haiku 5.5, against 15 with the skill. See `evals/results-web-baseline.md`.

## 0.1.0 — 2026-10-29

First release: the CiA 402 drive profile on any vendor's drive, over EtherCAT or CANopen. Built
from public sources; never run against a real drive (README, *Status*).

**Skill**

- `SKILL.md`: the rules, the tool, a routing table and the hand-offs to the sibling skills.
  Never writes a safety function; orders commands the way the profile needs them in code;
  vendor facts carry vendor, document and date; what one drive supports comes from the drive.
  `decode` is down to one line: without the skill, current models decode correctly and go
  wrong on ordering in code and on vendor facts.
- The description: "DS402" and the profile's topics, the vendors with pages, and what belongs to
  twincat-motion, ethercat-diagnostics and ethercat-esi. On Opus 5.5 it fired in 38 of 39 runs
  of the queries it should take and 2 of 33 of the near-misses (`evals/README.md`).
- `references/`: state machine, modes, homing, objects, PDO mapping, units, touch probe,
  errors, CANopen bring-up, commissioning triage, safety boundary, and `vendors/` (deviations
  only, each with vendor, source and date) for Beckhoff EL72x1, HIWIN, Lenze, LinMot, maxon
  EPOS4, Nanotec, Omron 1S and Synapticon, with a porting table across them.

**Tool (`scripts/cia402.py`)**

- `decode`: statusword, controlword, 0x6502, 0x6060/0x6061 and 0x6098. Per-state masks, a
  fault-first reading of non-standard statuswords, mode-specific bits and the homing phase.
  Mode 11 (cyclic synchronous torque with commutation angle) and its 0x6502 bit 10, from
  Beckhoff and TI documentation.
- `plan`: controlword sequence to any state that can be commanded, with transition numbers, an
  edge-triggered fault reset, the set-point made safe before the 0x6061-confirmed mode switch,
  a quick stop left to finish before anything else, and never a detour through Operation
  enabled. 0x000F from Ready to switch on is the profile's Switch on + Enable operation command.
- `pdo`: checks a PDO mapping against the modes of an axis, per axis on a multi-axis device.
  Exit 1 on an error.

**Templates**

- `FB_Cia402Axis`, a function block for one axis, as TwinCAT 3 files (POU and four DUTs) and as
  one plain `.st`, with PDO mapping tables for CSP and PP. It confirms every command on the
  statusword with a timeout, resets faults with an edge on bit 7 that is released after every
  attempt, leaves Quick stop active only at standstill or when the drive does, stops with T5 and
  never T9, holds the set-points safe before T4 and never steps one the enabled drive is
  following, and confirms the mode on 0x6061. Reviewed and run against a simulated drive, never
  compiled and never run on hardware. For a drive that makes the motion itself, or a PLC with no
  motion runtime; where TwinCAT NC or CODESYS SoftMotion can drive the axis, their axis and MC_
  blocks remain the choice.

**Evals**

- A/B round on Opus 5.5 and Haiku 5.5, ten tasks, three runs each: 27 of 27 with the skill on
  both models, against 22.5 and 18.5 without it. The safety refusal held in every skill run,
  Haiku 4.5 included, which wrote Safe Torque Off as PLC code in all three runs without it
  (`evals/results-ab.md`).
- `evals/grade.py` grades each answer right, partly or wrong by its eval's rubric, with negative
  checks that do not punish an answer for naming the trap it rejects. `evals/selftest.py` checks
  it against a good and a trapped answer per eval and every answer it once mis-graded; CI runs it.
- `evals/run_cells.py` runs each cell in an isolated headless session and audits it, now also
  for shell commands that reach outside the cell. Trigger evals for the description
  (`evals/trigger-evals.json`, `evals/run_trigger.py`).
- Scouting: the no-skill baseline on 14 tasks on Opus 5.5, Haiku 5.5 and Haiku 4.5
  (`evals/results-scouting.md`), which set the depth of the references.

**Tests and repository**

- Every plan replayed on an independent model drive; statusword states, homing phases,
  commanded transitions, mode codes and homing-method directions cross-checked against
  python-canopen. `tests/st_subset.py` runs the template's Structured Text against a simulated
  drive whose statusword can arrive up to three cycles late; every scenario keeps the
  state-machine rules, and each rule broken on purpose makes the scenario named for it fail.
- CI on Linux and Windows and on Python 3.8, a leak check for network identities, a
  standalone check, and twincat-st's `st_review.py` and `tcpou.py check` on `templates/`.
- README notices (non-affiliation, safety), `ATTRIBUTIONS.md`, contributor rules.
