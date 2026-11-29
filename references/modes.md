# Modes of operation

The master asks for a mode in 0x6060 (INT8) and the drive reports the one it is actually in
on 0x6061. The mode decides what the set-point objects mean and what controlword bits 4–6 and
9 and statusword bits 10, 12 and 13 do.

## Codes

| Code | Mode | 0x6502 bit | Set-point | Who makes the trajectory |
|---|---|---|---|---|
| 1 | PP, profile position | 0 | 0x607A target position | drive |
| 2 | VL, velocity | 1 | 0x6042 vl target velocity | drive |
| 3 | PV, profile velocity | 2 | 0x60FF target velocity | drive |
| 4 | PT, profile torque | 3 | 0x6071 target torque | drive |
| 6 | HM, homing | 5 | method in 0x6098 | drive |
| 7 | IP, interpolated position | 6 | 0x60C1 interpolation data | master, drive interpolates |
| 8 | CSP, cyclic synchronous position | 7 | 0x607A, every cycle | master |
| 9 | CSV, cyclic synchronous velocity | 8 | 0x60FF, every cycle | master |
| 10 | CST, cyclic synchronous torque | 9 | 0x6071, every cycle | master |
| 11 | CSTCA, CST with commutation angle | 10 | 0x6071 and 0x60EA, every cycle | master |

0 means no mode. Negative codes are manufacturer-specific, and the same number means
different things on different drives. 0x6502 bits 16–31 are the vendor's own modes.

Mode 11 is in few drives. Beckhoff documents it for the EL72x1 in DS402 and for the AX8000:
target torque 0x6071 plus the commutation angle 0x60EA (`vendors/beckhoff.md`). TI's Industrial Communications SDK
lists it among the modes drives are recommended to support ("EtherCAT SubDevice: CiA402
Example", section Operation modes, read 2026-10-26,
https://software-dl.ti.com/processor-industrial-sw/esd/ind_comms_sdk/am243x/2026_00_00_06/docs/am243x/ethercat_subdevice/example2.html).
python-canopen stops at 10.

Mode 15 is not in the table above. The Beckhoff AX8000 documents it as CSPAF, a cyclic position
mode of its own, beside its negative vendor modes (`vendors/beckhoff.md`). Do not send 15 to
another drive on the strength of that.

`cia402.py decode modes <0x6502>` lists what a drive claims; `decode mode <n>` names one code.
What a *particular* drive supports is a device fact. Read its 0x6502, or ask the
**ethercat-esi** skill (or the drive's ESI/EDS file) rather than assuming a mode exists.

## Switching modes

1. Make the set-point of the **new** mode safe: in CSP target = actual, in velocity and torque
   modes a zero set-point, in PP bit 4 low.
2. Write 0x6060.
3. **Wait until 0x6061 reads the new code**, with a timeout. Until it does, the mode-specific
   bits and set-points still mean what they meant in the old mode.
4. Only then use the new mode's bits and set-points.

Map 0x6061 into the TxPDO, or poll it. A fixed delay instead of the 0x6061 check works on the
bench and fails intermittently on the machine. The profile allows a switch while enabled.
Whether the drive follows the new set-point the instant 0x6061 changes, or needs to be
disabled to switch, is vendor-specific. Plan for the first. After drive-based homing, homing
has just moved the position reference, so the new mode starts from 0x6064, never from a
position computed earlier. `cia402.py plan --mode <mode>` adds steps 1–3 on the way into
Operation enabled.

## Mode-specific bits

| Mode | CW 4 | CW 5 | CW 6 | CW 9 | SW 10 | SW 12 | SW 13 |
|---|---|---|---|---|---|---|---|
| PP | new set-point (edge) | change set immediately | relative (0 = absolute) | change on set-point | target reached | set-point acknowledge | following error |
| VL | enable ramp | unlock ramp | use reference | — | differs by drive (below) | — | — |
| PV | — | — | — | — | target reached | speed is zero | max slippage error |
| PT | — | — | — | — | target reached | — | — |
| HM | homing start (edge; 1 → 0 interrupts) | — | — | — | target reached | homing attained | homing error |
| IP | enable interpolation | — | — | — | target reached | interpolation active | — |
| CSP | — | — | — | — | — | follows the command value | following error |
| CSV / CST | — | — | — | — | — | follows the command value | — |

"—" is reserved in that mode: write 0, ignore on read. Halt (CW bit 8) belongs to the profile
modes. Whether it also works in homing differs: LinMot's does not (`vendors/linmot.md`). In the
cyclic modes the master stops the axis through its set-points. CSTCA's
bits are not in the table: no source read for this skill gives them. With `--mode`,
`cia402.py decode sw|cw` applies this table, VL included.

In homing, bits 13, 12 and 10 together give the phase: `homing.md`.

## Profile position (PP): the set-point handshake

Holding 0x001F every cycle moves the axis once. After that, new targets are ignored, because
bit 4 acts on its rising edge.

1. Write the target 0x607A (and bit 6 for relative).
2. Raise bit 4.
3. Wait for statusword bit 12 (set-point acknowledge) = 1.
4. Clear bit 4.
5. Wait for bit 12 = 0: the drive can take the next set-point.

Bit 5 = 1 replaces the running move at once, bit 5 = 0 queues the new one after it. Bit 10
(target reached) goes high when the axis is inside the position window 0x6067 for 0x6068.
Profile velocity 0x6081 and acceleration/deceleration 0x6083/0x6084 must be non-zero; generic
masters often do not send them unless they are mapped or written at start-up, and some drives
then refuse to move while others use a default that may be far too fast. Clamp with 0x607F max
profile velocity (`limits-polarity.md`).

## Profile velocity and torque (PV, PT)

PV follows 0x60FF with the ramps 0x6083/0x6084. Bit 12 says the speed is zero, and bit 10
says it is within the velocity window 0x606D for 0x606E. PT follows 0x6071 with the slope
0x6087. Torque is in thousandths of rated torque (`units.md`).

## Cyclic synchronous modes (CSP, CSV, CST)

The master generates the trajectory and sends a new set-point every cycle. The drive closes its
loops on it. Three rules matter more than any tuning.

- **Target = actual before Operation enabled.** While the drive is not enabled, copy 0x6064
  into 0x607A every cycle, enable, then start the trajectory from the actual position. With
  target ≠ actual the drive goes for the target at once: the axis jumps, or trips on following
  error. The same holds after homing and after a mode switch. A master that sends 0 because
  "nothing is commanded yet" sends the axis to 0.
- **A synchronised bus.** The set-point must arrive on a fixed period that the drive's loop is
  locked to. On EtherCAT that is distributed clocks with SYNC0; on CANopen, SYNC with synchronous
  PDOs (`canopen-transport.md`). The interpolation time period 0x60C2 (sub 1 value, sub 2 a
  power of ten in seconds, e.g. 2 and −3 for 2 ms) should equal the cycle. Sync errors
  themselves are a network problem: hand them to **ethercat-diagnostics**. What the drive does
  with that timing (when it takes the target and samples the actual, why actual lags target by a
  few cycles, what it does with a missing set-point, and how the watchdog, 0x6007 and 0x605E
  stack up) is in `ethercat-sync.md`.
- **Bit 12 = 0 in Operation enabled means the drive is not following the set-point.** Look for
  why (a limit, a vendor condition: `limits-polarity.md`) before blaming the trajectory.

Feed-forward goes in 0x60B1 (velocity offset) and 0x60B2 (torque offset); 0x60B0 offsets the
position. In CSP, following error (bit 13) is raised when the deviation exceeds 0x6065 for
longer than 0x6066; 0x60F4 is the deviation itself.

## Interpolated position (IP)

IP predates CSP and is rare on EtherCAT drives. The master sends interpolation points in 0x60C1
with bit 4 enabling interpolation, and the drive interpolates between them at 0x60C2.

## Velocity mode (VL)

VL is the frequency-inverter mode, and inverters are a large share of CiA 402 drives. The drive
runs its set-point 0x6042 through a ramp function generator, in its own 16-bit objects, usually
in rpm. Controlword bits 4–6 gate that generator:

| Bit | Name | 0 | 1 |
|---|---|---|---|
| 4 | enable ramp | ramp output held at 0 | generator runs |
| 5 | unlock ramp | ramp output frozen at the present speed | output follows the ramp |
| 6 | use reference ("reference ramp") | ramp input 0: the drive ramps down | ramp input is 0x6042 |

**The controlword that turns the motor is 0x007F, not 0x000F.** A drive that implements the bits
reaches Operation enabled on 0x000F and then holds the motor at 0, with no fault. A drive that
ignores them runs either way, so 0x007F is the safe choice. Halt (bit 8) sets the ramp input to 0
in KEB's description.

| Object | Type | What |
|---|---|---|
| 0x6042 vl target velocity | INT16 | the set-point, signed |
| 0x6043 vl velocity demand | INT16 | the ramp generator's output |
| 0x6044 vl velocity actual value | INT16 | measured or estimated speed |
| 0x6046 vl velocity min max amount | UINT32 ×2 | :01 minimum, :02 maximum, for both directions; 0x6042 is clamped to them |
| 0x6048 / 0x6049 vl velocity acceleration / deceleration | UINT32 + UINT16 | :01 delta speed, :02 delta time in s: the slope is their ratio |
| 0x604A vl velocity quick stop | UINT32 + UINT16 | the quick-stop ramp, the same way |
| 0x604B / 0x604C vl set-point / dimension factor | INT16 ×2 / INT32 ×2 | scaling; 1 / 1 leaves rpm |

**Do not rely on statusword bits 10, 12 and 13 in VL.** Compare 0x6043 or 0x6044 with 0x6042
instead. As read 2026-11-29 (Delta's ASDA-A3-EP, SEW and Schneider pages 2026-11-08):

- **KEB F6/S6** obeys bits 4–6 and 8 only from software 2.2 and only with co32 bit 8 set. Its
  ramps are KEB's co48–co51, not 0x6048/0x6049, and bit 10 is managed only in PP and HM
  (`vendors/keb.md`).
- **Nidec SI-EtherCAT** gives bits 4–6 no meaning in vl and sets bit 10 as target reached. Ramps are
  0x6048/0x6049 as delta speed over delta time; 0x3008 makes vl take 0x60FF instead of 0x6042
  (`vendors/nidec.md`).
- **Delta CMM-EC02** (MS300/MH300 inverters) runs on 0x007F, holds the speed on 0x005F, and ramps
  by time: 0x604F/0x6050/0x6051 in ms, with no 0x6046–0x604C. Its manual says both yes and no
  to bit 10 (`vendors/delta.md`).
- **Lenze i700/i750/i950** have 0x6042–0x6044, 0x6046, 0x6048 and 0x6049 but do not say what
  bits 4–6 do in vl (`vendors/lenze.md`). Test it.
- **No VL** on SEW MOVI-C, Schneider Lexium 32M or the Delta ASDA-A3-EP servo (vendor pages).

`cia402.py decode cw <value> --mode vl` names the ramp bits and says when one of them is 0 in an
Enable operation word; `plan --mode vl` adds the 0x007F note.
