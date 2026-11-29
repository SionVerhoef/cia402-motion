# Limits and polarity

The drive clamps what the master asks for: position by software limits and limit switches,
torque, speed and acceleration by maximum values. A clamp that nobody expected looks like an
axis that is enabled but will not move, or stops short. Polarity reverses the coordinate system,
and every limit is expressed in that system. The profile defines the objects. What the drive
does at a limit, and when a limit counts, is mostly left to the vendor.

Vendor facts are from the vendor pages (read 2026-11-08). Page numbers in brackets were read
on 2026-11-29 in the same documents as the vendor page cites.

## Software position limits (0x607D)

0x607D:01 is the minimum and :02 the maximum, as INT32 in the same user units as 0x607A. Each
new target is checked against them. The drives read for this skill differ on four points.
Settle each one for the drive at hand:

- **Only once the position is known.** Yaskawa Σ-V (after homing or with an absolute encoder),
  Mitsubishi MR-J4-TM, Panasonic A6BN, Leadshine EL8 with an incremental encoder, STOBER and
  Festo CMMT (also only while enabled [p. 160]) ignore them until the axis is homed. Panasonic
  drops them again at Init → PreOP, and STOBER ignores them during homing. A freshly powered
  incremental axis has **no** software limit.
- **Switched off by equal values.** 0/0 or min = max disables them on STOBER, and min ≥ max
  disables them on Yaskawa and Mitsubishi. Panasonic needs min < max to enable them. Kollmorgen
  AKD ships them at 0 (off). Writing a real min < max switches them **on**.
- **Relative to which zero.** Yaskawa [p. 123]: the limits are relative to the machine home
  position, and the drive subtracts 0x607C before comparing. That reads as profile wording, but
  the profile text itself was not read for this page. Panasonic says instead: enter them in the
  coordinates of 0x6062, home offset included [p. 102]. Festo measures them from the axis zero
  point, which is reference point plus offset [p. 159]. On Elmo Gold they move with the home
  offset. On Leadshine EL8 it is a setting (0x5012:04 bits 2–3). Drives do not agree: with
  0x607C ≠ 0, move slowly towards each limit before trusting it.
- **Which modes.** Panasonic checks them in pp, ip and csp; Mitsubishi in csp, pp, pt and jog;
  Leadshine EL8 only for absolute moves in CSP and PP; KEB F6/S6 only at the start of a PP move.
  Assume a velocity or torque mode runs **without** software limits unless the manual says so.

Changing them can need more than a write: a save and restart (Kollmorgen AKD), a save and power
cycle (Leadshine EM3E), or Pre-Op (Leadshine EL8).

## At a limit

The profile defines how limit switches are reported: 0x60FD bit 0 negative, bit 1 positive,
bit 2 home switch. No manual read for this skill names a standard object for what the drive
then does. Each sets the reaction in its own parameters, and the defaults differ:

| Drive | Limit switch (default) | Software limit |
|---|---|---|
| Leadshine EL8 | blocks motion towards it (P05.04 = 0); 2 makes it fault Er260 | — |
| Delta ASDA-A3-EP | statusword looks like **Quick stop active**, short ramp from P5.003; the alarm must be cleared before backing off | — |
| Panasonic A6BN | set by 3504h/3505h; 1 stops on 0x6085 | only moves back inward are accepted |
| STOBER SC6/SI6 | event 53 (a fault), that direction locked | event 53, direction locked |
| Festo CMMT | error reaction as configured, direction blocked; reverse only after acknowledging [p. 160] | brakes before it, direction blocked; a target beyond it is refused with an error [pp. 159–160] |
| KEB F6/S6 | KEB reaction parameter; a quick-stop reaction does nothing unless co32 bit 9 | target outside is not moved to, no error or warning |
| Mitsubishi MR-J4-TM | stroke ends LSP/LSN set bit 11 [p. 44]; reaction not read | target clamped, alarm AL. 98 |

- **Many limit inputs are active-low** (STOBER, KEB, SEW): an unwired input reads as "at the
  limit". KEB faults when both switches are active, STOBER when both inputs read 0 ("both
  limit switches not connected"). SEW shows the switches in 0x60FD only once they are
  assigned to drive inputs.
- **Statusword bit 11 (internal limit active)** is the portable hint, but what sets it varies.
  Yaskawa: overtravel inputs, software limits, an oversized CSP step. Mitsubishi: the stroke
  ends. Panasonic: torque, speed and software limits and POT/NOT, and it stays 1 with a torque
  limit of 0 even with the servo off. Festo: speed, current and voltage limits, switches and
  stroke limits. Schneider Lexium 32M: **nothing** until DS402intLim (0x301B:1E) picks a source.
- **During homing** the limit switches are reversal points in methods 7–14 and 23–30
  (`homing.md`), not faults. STOBER documents this, and KEB's manual contradicts itself on it.

## Torque limits (0x6072, 0x60E0, 0x60E1)

0x6072 max torque caps the torque in both directions. 0x60E0 caps positive and 0x60E1 negative
torque. All three are in thousandths of rated torque 0x6076 (`units.md`), the same as 0.1 %.

- **0 means no torque, not "no limit".** Lenze i750/i950 and Mitsubishi MR-J4-TM put
  0x60E0/0x60E1 in the default RxPDO: a master that sends 0 there gets an enabled axis that
  does not move.
- **Not every drive honours all three.** Kollmorgen AKD makes 0x60E0/0x60E1 read-only (use
  0x6072, which acts only in Operation enabled). Panasonic A6BN uses them only with
  3521h = 5. Rexroth ctrlX limits torque in its own parameters, and STOBER has no
  0x60E0/0x60E1. KEB's default 0x60E0/0x60E1 are motoring limits
  per speed direction, not the profile's limits per torque sign.
- **Defaults vary widely**: 0x6072 is the motor's maximum on Yaskawa, 250 % on Lenze, 500 % on
  SEW MOVI-C. Festo CMMT refers torque to the gear output shaft by default.
- **Quick stop may ignore them.** On Lenze i700, 0x60E0/0x60E1 do not act during quick stop;
  0x6072 does only from firmware V01.07.00, before that only the current limit 0x6073
  [i700 p. 271].

## Speed and acceleration limits (0x607F, 0x6080, 0x60C5, 0x60C6)

- **0x607F max profile velocity** caps the speed of a profiled move, in either direction
  (Yaskawa [p. 123]), in velocity user units. Panasonic applies it in pp, hm, ip and pv, and in
  tq and cst only with 3697h bit 8 [p. 100]. Rexroth also checks each CSP step against it
  (F4037).
- **0x6080 max motor speed** protects the motor in every mode. It is often **in rpm** whatever
  the user units: Panasonic, Delta (whole rpm), Leadshine, Mitsubishi and Nidec; KEB in rpm/2^n.
  On Panasonic it caps 0x607F too [p. 100]. On KEB, CST above it switches to speed control.
- **0x60C5 / 0x60C6 max acceleration / deceleration** cap the profile ramps. Panasonic applies
  them in pp, hm, pv and ip, and treats 0 as 1 [p. 101]. Some drives use 0x60C6 as a stop ramp:
  Leadshine for quick-stop options 3 and 7 and halt option 3, Panasonic for halt option 3. Delta
  gives them, like its other ramps, as times in ms to 3000 rpm: a larger value is gentler.

## Polarity (0x607E)

Bit 7 reverses position and bit 6 velocity. The drive negates set-points and actual values at
the boundary between master and drive: target, actual and demand values, and offsets on
Panasonic [p. 249]. **Bit 5 reverses torque** on Leadshine EL8, Panasonic A6BN and Mitsubishi
MR-J4-TM (from software B0) [Mitsubishi p. 122]. Whether bit 5 belongs to the profile varies
with the edition a manual follows; do not rely on it elsewhere.

- **Drives restrict the values.** Panasonic accepts only 0 or 224 (all three) and Mitsubishi
  only 00h or C0h (E0h from B0). STOBER honours only bit 7. Festo maps 0x607E onto its one
  "reversing direction of motion" parameter, Px.1170 [p. 160]. On Leadshine EL8 the parameter
  P00.06 overrides it, and the EM3E needs 0x225C bit 1 first. Set bits 7 and 6 together
  unless the manual says otherwise.
- **It may take effect late**: at Init → PreOP or power-on (Panasonic), after Mitsubishi's
  parameter-enable step. A write in OP can look ignored.
- **Limit switches**: Panasonic and Mitsubishi swap them with the polarity, so the positive
  switch is always the one in the positive command direction [Panasonic p. 249, Mitsubishi
  p. 123]. On a drive that does not swap them, the switch it watches for the direction of
  travel sits at the other end, and the one the axis actually reaches may be ignored (our
  inference). Swap the inputs in the drive or in the wiring.
- **Software limits** are in the reversed units, so the physical stroke they guard flips to
  the other side. Re-enter 0x607D after changing 0x607E: no manual read says this, but it
  follows from the limits being in the units of 0x607A.
- **Homing**: method directions are in the drive's coordinates, so a reversed axis searches
  the other physical way. Festo says to home again after reversing [p. 42], and Delta that its
  own direction bit P1.001.Z moves the absolute origin.
- **Torque limits**: on Mitsubishi, with polarity on and Pr. PC29 set to apply it in torque
  mode, 0x60E0 and 0x60E1 trade places [p. 123].

Set direction in one place only, drive or master. Reversing it in both cancels out, and the next
person to change one makes the axis run away from where it should go.
