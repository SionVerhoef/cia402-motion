# Templates

`FB_Cia402Axis` is a PLC function block for one CiA 402 drive. It brings the drive through its
state machine into Operation enabled in the mode you ask for, homes it, switches modes, takes
it down again, with a quick stop if you ask for one, and resets faults, keeping to the rules in
`../references/state-machine.md`.

> **Status: the FB of v0.3.0 compiles clean in TwinCAT 3.1.4024.55 and matches all
> `bench-test.md` scenarios against a simulated drive in TwinCAT; not yet run on a real
> drive. Added since, and not compiled yet:** the drive status outputs (`bWarning`,
> `bFollowingError`, `nDriveErrorCode`), `bHalt`, the torque limits in `stDrive` and the PP
> set-point handshake (`bNewSetPoint`). They are reviewed and run against the simulated drive
> of `tests/test_templates.py`, nothing more. twincat-st's
> `st_review.py` reports no high findings. Its mediums are CP23 (19 pins, where PLCopen suggests about 10) and X12 for each
> timer and edge trigger, which are not called while `bInputsValid` is FALSE: on purpose, so
> that their time runs on and a `bReset` or `bNewSetPoint` edge held through the gap is seen
> after it. And
> `tests/test_templates.py` runs the FB's own text against a simulated drive. It has not been
> compiled in CODESYS, and it has never driven a real drive. Test it with
> reduced torque and speed limits before anyone stands near the machine, following
> `bench-test.md`. It is not a safety
> function: STO, SS1 and safe stops belong in a safety controller
> (`../references/safety-boundary.md`).

## When to use it

The FB does for one axis what a motion runtime's drive layer does: the state machine (as
`MC_Power` does), fault reset (`MC_Reset`), the mode of operation and drive-based homing. It
generates no trajectory: `MC_MoveAbsolute` and the other motion blocks have no counterpart here.

- **Use it when the drive makes the motion**: profile position, velocity or torque (PP, PV, PT)
  and drive-based homing. A stepper doing point-to-point moves, a conveyor or spindle in velocity
  mode, an axis that only homes. Also on a PLC with no motion runtime.
- **Where TwinCAT NC or CODESYS SoftMotion can drive the axis, use that instead.** Link the
  drive to an NC or SoftMotion axis and move it with the MC_ blocks (the **twincat-motion** skill
  covers TwinCAT). That gives you the trajectory, gearing, cams and coordinated motion. In CSP
  this FB leaves the trajectory to you, which is only worth it without a motion runtime.
- **Never both on one drive.** An NC or SoftMotion axis and this FB would both write 0x6040.
  What each master writes, and what not to add on top: `../references/masters.md`.

## Files

| File | What |
|---|---|
| `FB_Cia402Axis.TcPOU` | The function block, TwinCAT 3 format (UTF-8 with BOM, CRLF) |
| `E_Cia402State.TcDUT` | The drive's state, decoded from the statusword |
| `E_Cia402Step.TcDUT` | The FB's own steps |
| `ST_Cia402Drive.TcDUT` | One axis' process data: what goes to and comes from the drive |
| `ST_Cia402Config.TcDUT` | Timeouts, reset retries, quick-stop handling |
| `FB_Cia402Axis.st` | All five as one plain Structured Text file, the same text. Read this one; the TwinCAT files are for importing |
| `bench-test.md` | The protocol for its first run on a real drive: compile, bench, scenarios, what to record |

The TwinCAT files were made with twincat-st's `tcpou.py` and pass its `check`. To add them to a
project, copy them and run `tcpou.py reguid` on the copies, so each object gets a fresh GUID
and the text stays byte for byte. Under other names, use `tcpou.py new` and `set` for each
part. The `.st` uses the CODESYS-family syntax TwinCAT shares (`{attribute
'qualified_only'}`, a typed enum `) INT;`); another IEC 61131-3 environment may need those two
changed.

## Interface

| Pin | Type | |
|---|---|---|
| `bEnable` | BOOL in | TRUE: Operation enabled in `nMode`. FALSE: stop with T5 (0x605C decides how), then T10 |
| `nMode` | SINT in | The 0x6060 code. 6 means home: `bValid` then says homed. Change it at standstill |
| `bReset` | BOOL in | Rising edge: clear the error; from Fault, run the reset first. It does not enable: see *Errors* |
| `bQuickStop` | BOOL in | TRUE, one scan is enough: quick stop, 0x0002 held, over `bEnable`. See *Quick stop*. Not a safety function |
| `bInputsValid` | BOOL in, default TRUE | FALSE: the inputs are not the drive's. See *Inputs that are not the drive's* |
| `stConfig` | `ST_Cia402Config` in | The defaults are in the type. Not checked: a zero timeout times out at once |
| `bHalt` | BOOL in | TRUE: controlword bit 8, while `bValid`. See *Halt* |
| `bNewSetPoint` | BOOL in | PP, while `bValid`: rising edge, 0x607A as a new set-point. See *PP set-points* |
| `bChangeImmediately` | BOOL in | PP, while `bValid`: controlword bit 5, change set immediately |
| `bValid` | BOOL out | Enabled in `nMode`: the set-points in `stDrive` are yours |
| `bBusy` | BOOL out | On the way to what `bEnable` asks |
| `bError`, `nErrorID` | out | The error codes are below |
| `eDriveState` | `E_Cia402State` out | For an HMI or a diagnosis |
| `bWarning` | BOOL out | Statusword bit 7: the drive runs on, the cause is in its own objects |
| `bFollowingError` | BOOL out | Statusword bit 13 while 0x6061 shows PP or CSP. In other modes bit 13 means something else, and this stays FALSE |
| `nDriveErrorCode` | UINT out | `stDrive.nErrorCode` (0x603F) as read, if you map and copy it |
| `bSetPointAck` | BOOL out | PP: the drive took the set-point of the last `bNewSetPoint` edge |
| `stDrive` | `ST_Cia402Drive` in-out | Fill its inputs before the call, send its outputs after |

**Set-points.** From `bValid` on, 0x607A, 0x60FF, 0x6071 and `stDrive.nModeBits` (controlword
bits 4-6, 8 and 9) are yours. Start a trajectory from where the FB left them: on every rising
edge of `bValid`, which comes after enabling, after homing and after a mode switch. Before T4,
and whenever the drive is out of Operation enabled, the FB holds them where enabling cannot
move the motor: 0x607A at 0x6064, 0x60FF and 0x6071 at 0, `nModeBits` at 0. While the drive is
still enabled and they are not yours (on the way down, in an error, during a mode switch), the
FB leaves them as you left them, so it never steps a set-point the drive is following. A mode
switch makes the new mode's own set-point safe a scan before it writes 0x6060.

**What the drive reports.** `bWarning`, `bFollowingError` and `nDriveErrorCode` are read each
scan and held while `bInputsValid` is FALSE, as every other output; none of them changes a
step. A following error usually ends in a drive fault, which the FB reports as 16#8110: read
`nDriveErrorCode` then, before `bReset`, since some drives clear 0x603F on the reset
(`../references/errors.md`). Bit 13 is read in the mode 0x6061 shows, not the one asked for:
during a mode switch the statusword still speaks the old mode.

**Reduced torque limits.** `stDrive` carries 0x6072 (max torque) and 0x60E0/0x60E1 (positive
and negative torque limit), on most drives in thousandths of rated torque
(`../references/units.md`), for a first run at reduced limits set from the PLC. They are yours: the FB never writes them. Map the ones the drive has.
**Each starts at 1000, rated torque: set your own reduced value before `bEnable`.** The start
value is there so that a limit mapped and forgotten is not 0, which is no torque: an axis with
a load on it, a vertical one most of all, could not hold it. Limits set in the drive's start-up list, as `bench-test.md` asks, need no
mapping.

**Halt.** `bHalt` TRUE sets controlword bit 8 while `bValid`, from its first scan: the drive
stops as 0x605D says, stays in Operation enabled, and carries on when it falls. Halt belongs to
the profile modes (PP, PV, PT): in CSP, CSV and CST stop the axis through the set-points
(`../references/modes.md`). The FB does not send it during a homing run, where drives differ:
LinMot's does not support it there. Bit 8 of `nModeBits` does the same from the second scan of `bValid`.

**Errors.** An error takes the drive down the way `bEnable` FALSE does, and the FB stays down
until `bReset`. **A reset does not start the axis**: the FB enables again only once `bEnable`
has been FALSE after the error was cleared, and a `bEnable` that fell and rose during the error
does not count. While it waits with `bEnable` TRUE, `bValid`, `bBusy` and `bError` are all FALSE.
Set `stConfig.bEnableAfterReset` to have it enable again with `bEnable` still TRUE, as PLCopen
`MC_Power` does after `MC_Reset`. `nErrorID` keeps the first error; `eDriveState` shows Fault if the drive faulted
since. In Error the FB keeps taking the drive down without a timeout of its own, and `bBusy` is
FALSE: watch `eDriveState`.

| `nErrorID` | Meaning |
|---|---|
| 16#8101–16#8104 | The drive did not take T1, T2, T3 or T4 in `tStateTimeout` |
| 16#8105 | 0x6061 never showed `nMode`: the drive may not have the mode (0x6502) |
| 16#8106 | A step of the way down did not end in `tStopTimeout` |
| 16#8107 | Homing did not end in `tHomingTimeout` |
| 16#8108 | `bQuickStop`: the drive did not take 0x0002 in `tStateTimeout`. The FB goes on with T5 |
| 16#8109 | A fault reset did not end in time, and this replaces 16#8110: the drive may still be in Fault, read 0x603F. It stayed in Fault reaction active longer than `tStopTimeout`, or its statusword kept changing state, which points at the bus or the copy of the inputs. Each attempt has `tResetPause` + 2 × `tStateTimeout` + `tStopTimeout` |
| 16#8110 | The drive is in Fault: read 0x603F |
| 16#8111 | Still in Fault after `nResetAttempts` resets: the cause is still there |
| 16#8112 | Quick stop active, not asked for with `bQuickStop` |
| 16#8113 | The drive moved where the FB did not ask: out of the state it was holding, during a mode switch, or out of a reset |
| 16#8114 | Homing error, statusword bit 13: after the drive showed this run in progress, or still set `tStateTimeout` after bit 4 went out (a method the drive refuses) |
| 16#8115 | The statusword matches no state and its fault bit is 0, or reads Not ready after the drive had left it (inputs that are not the drive's) |
| 16#8116 | `bInputsValid` FALSE for longer than `tInputsInvalid` |
| 16#8120 | `nMode` is 0 |

## Quick stop

**Asking for one.** `bQuickStop` TRUE sends 0x0002 on the same scan and holds it, over
`bEnable`, from any step; one scan of it is enough. Only a fault reset that has begun runs to
its end first, which can take up to `nResetAttempts` times the limit in 16#8109 with 0x0000
going out. In Operation enabled the word is T11, and 0x605A decides how the motor stops: the
FB does not write it, and what a drive offers differs by vendor
(`../references/state-machine.md`). From Ready to switch on or Switched on the drive goes
straight to Switch on disabled, and a T4 still on its way meets T11, never T9. `bValid` falls at
once. It is not an error: `bError` stays FALSE. In Error the word replaces T5, and the last word
kept for Fault, Fault reaction active and a statusword that decodes to nothing.

**A drive that does not take it.** If the drive has reached neither Quick stop active nor Switch
on disabled after `tStateTimeout`, that is 16#8108, and the FB takes it down with T5, so that
asking for a stop never leaves an axis harder to stop. Beckhoff's EL72x1 in DS402 has no quick
stop and reserves controlword bit 2 there, and LinMot's C125x-MI has no 0x605A
(`../references/vendors/`). What 0x0002 does on such a drive is not in those pages: try it before
relying on it.

**Held down.** `bQuickStop` falling does not end the stop, and the FB never sends T16. The drive
ends in Switch on disabled and stays there, through an error or a fault reset too, until a scan
finds it there with `bQuickStop` and `bEnable` both FALSE; a new `bEnable` then enables it.
`bReset` does not release it. While it holds with `bEnable` TRUE, `bValid`, `bBusy` and `bError`
are all FALSE, which is how to tell it from a drive on its way. For a line stop, `bEnable :=
bRun` and `bQuickStop := NOT bLineOk`: the line coming back restarts nothing, `bRun` has to fall
and rise.

Not a safety function: `../references/safety-boundary.md`. To pause an axis and carry on, use
`bHalt`. A quick stop ends with the drive switched off.

**On the way down.** While 0x000F may still be on its way, the FB leaves Switched on and Ready to
switch on with 0x0002 where `cia402.py plan` says 0x0000. From those two states both words go to
Switch on disabled, on the same scan.
They differ on a drive that dropped out by itself while 0x000F was still going out: it is back in
Operation enabled by the time a late statusword shows the drop, and there 0x0000 is T9 and 0x0002
is T11. The motor then stops as 0x605A says, not 0x605C. With 0x605A 5–8 the stop ends as below,
so `bQuickStopStays` matters even if you never use `bQuickStop`: without it the FB holds 0x0002 for
ever, and if `bEnable` fell first it does so with `bBusy` TRUE and no error. The plan's 0x0000 is
right for a caller with no word with bit 3 in the drive or on its way.

Once its own words have been without bit 3 for `tStateTimeout`, no 0x000F can still come, and the
FB sends 0x0000, for a drive with no quick stop. If such a drive ignores bit 2, 0x0002 reads as
Shutdown: a way down then waits in Ready to switch on until that time is up, before T7, and a
drive that climbed back takes T8 (0x605B). Whether a real one ignores the bit
is not in the vendor pages: try it.

**How it ends.** The same for a quick stop you asked for and one the drive went into itself,
from its own input or another source (that one is 16#8112). The FB holds 0x0002 and waits for
the stop to end. With 0x605A 0–4 the drive leaves by itself (T12). With 0x605A 5–8 it stays in
Quick stop active at standstill: set `stConfig.bQuickStopStays`, and `nStandstillWindow` to the
position jitter at standstill, and the FB sends T12 once 0x6064 has stayed inside the band for
`tStandstill`. Without the flag the FB waits for ever: safe, but stuck. The flag needs 0x6064
copied in, and a `tStandstill` longer than the drive's position update period.

## Inputs that are not the drive's

Wire `bInputsValid` to what says this cycle's inputs came from the drive: on EtherCAT the
slave's WcState 0 and its state OP, on CANopen the PDO received this cycle. While it is FALSE
the FB reads nothing from `stDrive` and changes no step, and every output stays as the last
scan left it: the same controlword, 0x6060 and set-points, and `bValid` as it was, so that one
lost frame does not restart the caller's trajectory. Only `bQuickStop` still acts: 0x0002 goes
out at once and is held.

The timers run on. A step judged on the first valid scan has had the time that passed, and the
new statusword is read before the timeout. Longer than `stConfig.tInputsInvalid` (default
T#100MS) is 16#8116, and the way down starts on the first valid scan. Until then the FB still
sends the last word: what stops a drive the FB cannot see is the drive's own reaction to a lost
bus, 0x6007 or the vendor's (`../references/canopen-transport.md`). Left at TRUE, the FB
behaves as before this input existed.

## Wiring it, in TwinCAT

```
VAR
    fbAxis1       : FB_Cia402Axis;
    stAxis1       : ST_Cia402Drive;
    stConfig1     : ST_Cia402Config;
    fbValidRise1  : R_TRIG;
    bAxis1On      : BOOL;    // from the application
    bAcknowledge  : BOOL;    // from the HMI
    bLineStop     : BOOL;    // from the application; not a safety input
    nTrajectory1  : DINT;    // your CSP set-point generator's output
    bWcState1  AT %I* : BOOL;   // link: the slave's WcState
    nEcState1  AT %I* : UINT;   // link: the slave's InfoData.State, 8 = OP
    nStatus1   AT %I* : UINT;   // link: 0x6041
    nDisplay1  AT %I* : SINT;   // 0x6061
    nActual1   AT %I* : DINT;   // 0x6064
    nControl1  AT %Q* : UINT;   // 0x6040
    nModeOut1  AT %Q* : SINT;   // 0x6060
    nTarget1   AT %Q* : DINT;   // 0x607A
END_VAR

stAxis1.nStatusword     := UINT_TO_WORD(nStatus1);
stAxis1.nModesDisplay   := nDisplay1;
stAxis1.nPositionActual := nActual1;
fbAxis1(bEnable := bAxis1On, nMode := 8, bReset := bAcknowledge, bQuickStop := bLineStop,
        bInputsValid := NOT bWcState1 AND (nEcState1 = 8),
        stConfig := stConfig1, stDrive := stAxis1);
fbValidRise1(CLK := fbAxis1.bValid);
IF fbValidRise1.Q THEN
    nTrajectory1 := stAxis1.nTargetPosition;   // start where the FB left it
END_IF
IF fbAxis1.bValid THEN
    // ... your trajectory moves nTrajectory1 on from here ...
    stAxis1.nTargetPosition := nTrajectory1;
END_IF
nControl1 := WORD_TO_UINT(stAxis1.nControlword);
nModeOut1 := stAxis1.nModesOfOperation;
nTarget1  := stAxis1.nTargetPosition;
```

Call it in the task that exchanges the drive's process data, once per cycle. 0x6041, 0x6061 and
0x6064 are needed in every mode; copy the outputs your mapping has. ESI files usually give the
controlword and statusword as UINT; the struct holds them as WORD, because the IEC bit
operators are defined on bit strings, hence the conversions. For homing, write 0x6098 and the
speeds 0x6099 by SDO before asking for mode 6.

## PDO mapping

Two mappings for the FB. Each is checked by `cia402.py pdo` in `tests/test_templates.py`. Whether
a drive lets you map these, and in which PDOs, is a device fact: ask **ethercat-esi**, or see the
vendor page. Beckhoff's EL72x1 in DS402, for one, has fixed PDOs of one object each, carries
0x6060/0x6061 only in the optional 0x1608 and 0x1A0E, and has no homing mode
(`../references/vendors/beckhoff.md`).

### CSP, with drive-based homing

`python3 scripts/cia402.py pdo --mode csp,hm --rx 6040 6060 607A 6072 60E0 60E1 --tx 6041 6061 6064 603F`

| PDO | Object | Name | Type | In `stDrive` |
|---|---|---|---|---|
| RxPDO | 0x6040 | Controlword | UINT | `nControlword` |
| RxPDO | 0x6060 | Modes of operation | SINT | `nModesOfOperation` |
| RxPDO | 0x607A | Target position | DINT | `nTargetPosition` |
| RxPDO | 0x6072 | Max torque | UINT | `nMaxTorque`, optional: see *Reduced torque limits* |
| RxPDO | 0x60E0 | Positive torque limit value | UINT | `nPositiveTorqueLimit`, optional |
| RxPDO | 0x60E1 | Negative torque limit value | UINT | `nNegativeTorqueLimit`, optional |
| TxPDO | 0x6041 | Statusword | UINT | `nStatusword` |
| TxPDO | 0x6061 | Modes of operation display | SINT | `nModesDisplay` |
| TxPDO | 0x6064 | Position actual value | DINT | `nPositionActual` |
| TxPDO | 0x603F | Error code | UINT | `nErrorCode`, optional: out as `nDriveErrorCode`; read it on 16#8110 |

### PP, with drive-based homing

`python3 scripts/cia402.py pdo --mode pp,hm --rx 6040 6060 607A 6081 6072 60E0 60E1 --tx 6041 6061 6064 603F`

| PDO | Object | Name | Type | In `stDrive` |
|---|---|---|---|---|
| RxPDO | 0x6040 | Controlword | UINT | `nControlword`, with `nModeBits` while `bValid` |
| RxPDO | 0x6060 | Modes of operation | SINT | `nModesOfOperation` |
| RxPDO | 0x607A | Target position | DINT | `nTargetPosition` |
| RxPDO | 0x6081 | Profile velocity | UDINT | not in `stDrive`: yours to write |
| RxPDO | 0x6072 | Max torque | UINT | `nMaxTorque`, optional: see *Reduced torque limits* |
| RxPDO | 0x60E0 | Positive torque limit value | UINT | `nPositiveTorqueLimit`, optional |
| RxPDO | 0x60E1 | Negative torque limit value | UINT | `nNegativeTorqueLimit`, optional |
| TxPDO | 0x6041 | Statusword | UINT | `nStatusword`, bit 12 for the set-point handshake |
| TxPDO | 0x6061 | Modes of operation display | SINT | `nModesDisplay` |
| TxPDO | 0x6064 | Position actual value | DINT | `nPositionActual` |
| TxPDO | 0x603F | Error code | UINT | `nErrorCode`, optional: out as `nDriveErrorCode`; read it on 16#8110 |

**PP set-points.** Each move is the handshake in `../references/modes.md`, and the FB runs it:
write 0x607A, then give `bNewSetPoint` a rising edge, with `bChangeImmediately` TRUE to replace
the move under way rather than queue the new one behind it. The FB sends bit 4 once statusword
bit 12 shows 0, holds it until bit 12 shows 1, then drops it and sets `bSetPointAck`. A bit 12
still at 1 from the last set-point (a late statusword, or a drive whose buffer is full) would
make the drive ignore the edge, so the FB waits for the 0. An edge that comes before the
acknowledge is kept and sent next, and `bSetPointAck` waits for that one. The drive takes
0x607A with the edge of bit 4: change it once `bSetPointAck` is TRUE, not before. There is no
timeout: on a drive that never sets bit 12, `bSetPointAck` stays FALSE. Leaving `bValid` drops
the handshake. Use it or bit 4 of `nModeBits`, not both.

Without 0x6060 and 0x6061 in the mapping,
write 0x6060 by SDO for every mode switch and copy 0x6061, read by SDO, into
`stDrive.nModesDisplay`; otherwise the FB waits for a mode it cannot see and stops with 16#8105.

## What it cannot see

- **Whether the inputs are the drive's**, unless `bInputsValid` says so. Left at TRUE, inputs
  that freeze when the bus stops are read as true. Inputs that drop to 0 are caught either way:
  Not ready after another state is 16#8115. Hand bus faults to **ethercat-diagnostics**.
- **Whether one statusword is true.** A word that shows Fault, Switch on disabled or another
  new state raises its error and starts the way down at once, but 0x0000, a fault reset, T2 from
  rest and a change of set-point wait for the next scan to show the same state. So one bad scan
  stops the axis, but gets neither T9 nor T12 in a quick stop ramp. It can get T5, and T11:
  a word that shows Quick stop active always gets 0x0002, and so does Switched on or Ready to
  switch on while 0x000F may still land. With 0x605A = 0, T11 coasts as T9 would.
  In Fault and Fault reaction active the FB adds no 0x0000: it keeps bits 0-2 of its last word,
  which the profile's Fault ignores. That limit is scans, not bus frames: two scans in a row of
  the same state are believed, so if the task runs faster than the statusword updates, one bad
  frame counts as two. Then a word that shows Switch on disabled, Switched on or Ready to switch
  on gets 0x0000, T9 or T12 included, if the drive is still stopping. A word that shows Fault
  for two scans is believed by `bReset`: the reset's 0x0000 is T9 to a drive really enabled, so
  an application that resets on `bError` by itself should wait, or check the drive first.
- **A state the drive has just entered by itself.** Until the statusword shows it, the FB keeps
  sending the word for the state it last saw: bit 7 for a cycle or two after a fault reset
  succeeded, 0x000F for a cycle or two after the drive went into Quick stop active on its own.
  A drive that drops to Switched on takes that word as T4 and climbs back to Operation enabled,
  with whatever else the word holds: bit 4 in homing, the caller's bits and set-points once
  `bValid`. The FB stops it when the statusword shows the drop, but cannot prevent the climb.
- **What a particular drive does.** The vendor list in the FB's header comment is what to check
  on yours.

## How it was tested

`tests/st_subset.py` runs the Structured Text subset these files are written in, and refuses
anything else. `tests/test_templates.py` runs `FB_Cia402Axis.st` with it, against a simulated
drive built on the model drive in `tests/test_cia402.py`, with the statusword reaching the FB
up to three cycles late, a following error in CSP and the PP set-point handshake. On every scan the simulation records a
violation when the FB:

- sends T9, T16, or bit 7 to a drive it has not seen in Fault, or bit 7 with the enable bits;
- raises bit 4 in PP while statusword bit 12 still shows the last set-point;
- cuts a quick stop short;
- sends Enable operation after `bEnable` fell or while a quick stop holds it down (the
  simulation keeps its own account of that), or bit 4 outside homing before `bValid`;
- enables (T4) or switches mode with an unsafe set-point, or writes 0x6060 before the new
  mode's set-point was safe;
- steps a set-point the enabled drive is following.

The position checks allow the drive's position jitter when the statusword is late: the FB
cannot know the position better than the one it last read. At lag 0 they are exact.

The scenarios cover enabling from every state and the way down from every state, both
compared with `cia402.py plan`, 0x0002 for T7 and T10 being the one difference. They also cover:

- `bEnable` dropped at every scan of the way up, and raised again at every scan of the way down;
  `bEnable` bouncing on the way up, on drives that need a steady word for up to three scans;
- a drive that drops out while 0x000F or 0x001F is going out, running, homing or in a mode
  switch, and a drive that ignores controlword bit 2;
- one scan of a statusword that shows Fault, Fault reaction active or Switch on disabled, while
  running and as 0x000F goes out; those and Switched on and Ready to switch on, in a stop or a
  quick stop longer than `tStateTimeout`; `bEnable` or `bReset` rising on that scan; a pulsed
  `bQuickStop` held through it; one on the scan after the reset edge; and a Fault word that
  lasts;
- mode switches with position jitter, at every lag;
- quick stops that end by themselves, ones that stay, and one without 0x6064;
- quick stops asked for: a ramp longer than `tStopTimeout`, a drive that refuses T11, a fault
  or a bad statusword during the stop and while held down, and `bQuickStop`, held and as a
  pulse, at every scan of the way up, of the way down and of a fault reset;
- fault resets that work, ones that fail three times, a level `bReset`, an acknowledge given in
  Fault reaction active, and a drive that leaves Fault by itself before or between the attempts;
- a reset with `bEnable` held TRUE, which does not start the axis, also when `bEnable` fell and
  rose during the error, and `stConfig.bEnableAfterReset`, which does;
- fault resets that cannot end: a drive that stays in Fault reaction active, and a statusword that
  changes state on every scan, with and without a quick stop, and the longest attempt that is
  not one of these;
- mode switches, including during T4 and in the middle of homing;
- homing, including a result and an error left over from an earlier run, and a method the
  drive refuses at once, with the earlier error still showing;
- `bInputsValid` FALSE for one scan while running, for longer than `tInputsInvalid`, and with a
  quick stop asked meanwhile;
- the warning, bit 13 in each mode and across a mode switch, 0x603F through a fault and a gap
  in the inputs, torque limits left as the caller wrote them, and halt only while `bValid`;
- the PP handshake at every lag, also on drives that need a steady word or read it slowly: one
  set-point per edge, the next edge while the drive still shows bit 12, an edge before the
  acknowledge, bit 5, and the handshake outside PP and through a way down;
- the error paths.

Each rule in the list `BROKEN_RULES` is broken on purpose in a copy of the text, and the scenario
named next to it must then fail.

The tests also check that each TwinCAT file holds the same text as the `.st`, with a BOM, CRLF
and a GUID of its own. CI runs `st_review.py --fail-on high` and `tcpou.py check` from a pinned
twincat-st release.

The simulation is the profile's state machine, not a drive: none of it shows what a
particular drive does. `tests/baseline.py` writes the scenarios of `bench-test.md` as CSV, the
baseline a bench recording is compared with.
