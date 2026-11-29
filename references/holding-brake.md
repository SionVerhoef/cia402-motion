# Holding brake

A motor holding brake usually closes when its coil loses power (Lenze also drives the reverse
kind, with the signal inverted). It holds a stopped axis while the power stage is off. It is made to hold, not to stop: Delta warns that
an emergency stop during motion can damage the brake (`vendors/delta.md`). **It is not a safety
brake** (last section).

The profile says little about it. Its state table has the brake, if there is one, applied in
every state except Operation enabled, Quick stop active and Fault reaction active (SEW's manual
restates that table). 0x60FE bit 0 is the only brake bit in the standard objects, and none of
them sets a brake time. Release and engage times are manufacturer parameters on every drive
read, and so is how the state machine waits for them. Vendor facts below link to the vendor
page, which gives the document, its edition, the pages and the read date.

## Who switches the brake

**The drive, in the usual setup.** The brake is wired to the drive's brake output and switched
on and off as the state machine moves. It is set up in the drive, not over the profile: STOBER
in the motor data and DriveControlSuite, Lenze and KEB with a brake-mode parameter set to
follow the state machine, Delta on a digital output (vendor pages).

**The PLC, through 0x60FE.** 0x60FE:01 bit 0 is *set brake*: 1 applies the brake, 0 releases
it. 0x60FE:02 is a bit mask: a mask bit of 1 lets the matching output bit act. Panasonic's
MINAS A6BN and Kollmorgen's AKD document bit 0 as set brake. Delta's ASDA-A3-EP, Mitsubishi's
MR-J4-TM and Yaskawa's SGDV mark bits 0 to 15 or 16 as reserved and use only the
manufacturer bits from 16 up, for general outputs. So check that the drive has bit 0 before
relying on it.

**A vendor route**, not portable: Kollmorgen's brake-control object, or a manufacturer
controlword bit that releases the brake by hand (Lenze and SEW bit 14, KEB bit 15). See the
vendor pages.

A PLC that switches the brake takes on everything this page says about timing, and the case of
a lost bus as well. Panasonic says to map 0x60FE to an RxPDO and turn on the PDO watchdog. An
SDO write cannot detect a lost connection, and the brake may then not apply. On a lost
connection the A6BN applies the brake. Kollmorgen's drive takes the brake back from the master
when the bus is lost. Lenze puts the responsibility for its bit 14 on whoever drives it. **Our
recommendation: let the drive switch the brake unless there is a reason not to.**

## Release and engage delays

A brake takes time to open after its coil is powered, and time to close after it is switched
off. A drive that switches the brake has a time for each: Lenze's opening and closing time,
Delta's two brake delays, Beckhoff AX8000's drive-on and drive-off delay, Leadshine EM3E's
release and close delays. STOBER takes the times from the motor data. The object numbers and
defaults are on the vendor pages.

- **While the brake opens, the power stage is already on and the motor holds the axis.** The
  set-point does not act yet. Beckhoff's AX8000 ignores set-points until its drive-on delay has
  run out. Rexroth's ctrlX DRIVE waits for magnetisation and brake release inside Operation
  enabled. KEB has a *Start operation active* state (flux build-up, rotor position detection,
  brake opening) before Operation enabled.
- **While the brake closes, the motor keeps its torque at standstill**, and the power stage
  goes off only after the closing time. Lenze waits the closing time before it removes torque.
  The AX8000 keeps torque for its drive-off delay. Rexroth brakes, waits and then applies the
  brake. Nidec waits for the brake only with 0x605B = 1, KEB only when its brake mode says so.
- **Not every drive waits.** Leadshine's EM3E manual does not say whether its state machine
  waits for its delays. Delta's ASDA-A3-EP closes the brake when its delay runs out or when
  the speed drops below its zero-speed level, whichever comes first.

## The transitions, one by one

| T | What the brake does | What to watch |
|---|---|---|
| 3 | Power stage on, brake stays closed (the profile's state table; STOBER and SEW say the same) | — |
| 4 | Drive energises the motor, opens the brake and waits the opening time | **The statusword can show Operation enabled before the brake is open** (Rexroth). STOBER opens it in CSP, CSV, CST, PV and PT only at the first motion command, and in PP, IP and homing on the mode's own controlword bit |
| 5, 8 | Ramp to standstill (if 0x605C / 0x605B say so), apply the brake, hold torque for the closing time, power stage off | Option code 0 means no ramp. Delta's 0x605B values are both stops without a ramp. Schneider's T5 always halts, closes the brake, then switches off |
| 11 → 12 | Quick-stop ramp, then the same as T5 | **For a gravity-loaded axis STOBER says to stop by quick stop**, so that the load is held until the brake has fully closed |
| 9 | Power stage off at once. The brake is switched to close at the same moment | **Nothing holds the load while the brake closes.** A moving axis also has to be stopped by the brake |
| 13 | As 0x605E or the drive's own fault classes say | **Many drives apply the brake at a fault without waiting** (below) |

The same power-off happens without a 0x0000 from Operation enabled: when the drive's hardware
enable drops (STOBER), when 0x0000 lands in the middle of a quick stop (`state-machine.md`,
rule 4), and when STO opens.

**At a fault or STO the load drops onto the brake.** Lenze applies the brake at once, without
the closing time, on an error or STO, and goes straight to Switch on disabled. Delta treats a
negative engage delay as 0 at an alarm or emergency stop. Schneider's class 3 and 4 faults
switch off at once, and STOBER applies the brake as each fault's reaction says. So a hanging
axis falls by however far it travels while the brake closes. Brake sizing, counterweights and
the risk assessment have to allow for that. The state machine cannot prevent it.

## Vertical and hanging axes

- **Wait for the brake to open before the first motion command.** Wait for a signal where the
  drive gives one: Lenze's statusword bit 14 (brake released), KEB's bit 15 (brake state), or
  bit 12 on Beckhoff's AX8000 (the bit is Beckhoff's, using it to wait is our reading). Where
  there is no signal, wait the drive's opening time after Operation enabled is confirmed, with a
  margin. In CSP this matters twice. A master that starts its trajectory while the drive still
  ignores set-points moves the target away from the actual position, and the drive then sees a
  step when it starts to follow. That is our reading of the AX8000 behaviour, not Beckhoff's
  statement.
- **Build torque before the brake opens, or the load sags.** The motor must already carry the
  load when the brake lets go. A drive in position control does this by holding the actual
  position from T4, which is one more reason for target = actual before T4 (`modes.md`). Lenze
  offers a torque feed-forward for this: the torque saved when the brake last closed, or a set
  value, checked to reach 90 % within one second. In CST, or with the brake switched by the
  PLC, the master has to ramp the torque up to the holding value before it releases the brake
  (our reading).
- **Stop with T5, T8 or a quick stop, never with T9** (`state-machine.md`, rule 5). To pause,
  use halt (bit 8): the drive stays in Operation enabled and keeps the brake open and the
  torque on. Some drives ignore halt in the cyclic modes: see the vendor pages.

## A holding brake is not a safety brake

The holding brake is switched by the drive's standard firmware or by the standard PLC. That is
one channel, with nothing rated for safety on the way. A fault in the software, the bus or the
mapping can leave the brake open. **Safe brake control (SBC), and a brake test where the risk
assessment needs one, belong in the safety controller or in the drive's safety option.** SEW
lists a brake test by its safety card as a mode of its own. Do not write SBC or a brake test in
standard PLC code. Explain the functional brake handling on this page, and label it as not
safety: `safety-boundary.md`.

## Sources

| Vendor | Document (full citation on the vendor page) | Read |
|---|---|---|
| STOBER | CiA 402 SC6/SI6 operating manual 443080 (`vendors/stober.md`) | 2026-11-08 |
| Beckhoff | AX8000 object dictionary (`vendors/beckhoff.md`) | 2026-11-08 |
| Lenze | i750 commissioning manual, i700 reference manual (`vendors/lenze.md`) | 2026-11-08; brake mode and feed-forward 2026-11-29 |
| Rexroth, KEB, SEW, Schneider, Nidec, Leadshine | the manual named on each vendor page | 2026-11-08 |
| Kollmorgen | AKD EtherCAT Communication, edition P (`vendors/kollmorgen.md`) | 2026-11-08; 0x60FE 2026-11-29 |
| Panasonic | MINAS A6BN SX-DSV03736 R2.1 (`vendors/panasonic.md`) | 0x60FE 2026-11-29 |
| Delta | ASDA-A3-EP user manual V1.0 (`vendors/delta.md`) | 2026-11-08; brake and 0x60FE 2026-11-29 |
| Mitsubishi | MR-J4-TM instruction manual (EtherCAT) rev. E, 0x60FE, PDF p. 217 | 2026-11-29 |
| Yaskawa | SGDV-OCA01A manual SIEP C720829 04B, 0x60FE, PDF p. 137 | 2026-11-29 |
