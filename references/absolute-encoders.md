# Absolute encoders and saved parameters

What a drive with an absolute (multi-turn) encoder reports after power-up, where its zero is
kept, what happens when the turn count overflows or the backup battery runs down, and how values
are saved in the drive (0x1010, 0x1011) versus written by the master at every start. The homing
methods themselves are in `homing.md`, the factor group and the 32-bit budget in `units.md`.
Zero offsets kept in the master instead (TwinCAT NC's encoder offset and so on) belong to
**twincat-motion**; what each master writes at start-up is in `masters.md`.

The profile says little here. It has no object for the raw multi-turn count, for "position
valid" or for the battery, and 0x1010/0x1011 come from CiA 301, not CiA 402. Almost everything
below is vendor behaviour, labelled with the vendor. Page numbers are PDF pages of the manual
named on the vendor page (`vendors/`), read 2026-11-29 unless the table at the end says
otherwise.

## What 0x6064 shows at power-up

0x6063 is the position in encoder increments; 0x6064 is the same position in user units, after
the factor group and polarity, plus the home offset. Every drive read here builds it that way,
but **when** the home offset is added, and from what, differs:

- **Yaskawa Σ-V**: with an absolute encoder, 0x607C is added to the encoder position at
  power-up, or when 0x2700 re-applies the parameters [p. 54].
- **Panasonic A6BN** (absolute feedback scale): 0x6064 is the scaled scale position plus 0x607C,
  set at power-on, at Init → PreOP, when homing completes and when the multi-turn data is
  cleared [pp. 243, 251, 253]. No homing is needed in that mode.
- **Mitsubishi MR-J4-TM**: the home position found by homing is kept in EEPROM and restored at
  power-up; 0x607C only displays it and cannot be written [pp. 67, 205].
- **STOBER SC6/SI6**: reference retention for a multi-turn encoder is a drive setting (I46).
  With *Direct absolute* the drive reports the raw encoder position from power-on and leaves the
  reference to the master [p. 78].
- **Schneider Lexium 32M**: a multi-turn encoder has a valid zero at power-up [p. 293].

**Check that the drive treats the encoder as absolute.** An absolute motor can run as
incremental: Delta ASDA-A3-EP does so until P2.069.X = 1 [p. 274], and Mitsubishi selects the
absolute system with Pr. PA03; its encoder status 0x2D35:01 bit 0 shows which is active
[pp. 46, 186]. A drive left in incremental mode comes up at an arbitrary position and needs homing
like any other.

**Don't trust the value until the drive says it is valid.** The drives read signal it in
manufacturer bits, not in the profile:

- Delta P0.050: absolute position lost, battery undervoltage, turn-count overflow, PUU
  overflow, origin not yet established [p. 234].
- Mitsubishi: Status DO 1 bit 14 (S_ABSV, absolute position undetermined) and bit 15 (S_BWNG,
  battery warning) [p. 45].
- **Statusword bit 12 in homing mode is no guide.** Panasonic sets it permanently in absolute
  mode [p. 146]; Mitsubishi keeps it set through a power cycle on an absolute system and clears
  it only when homing starts or the home position is erased [p. 68]; KEB clears its homing-done
  flag at every power-on even though the position is retained [p. 159].

**Single-turn absolute encoders** know the angle within one turn only. KEB keeps its home offset
in hm09, so a single-turn absolute axis keeps its position over a power cycle *if it did not
move* [p. 153]. Delta's single-turn absolute function requires that the motor turn less than a
quarter turn while the power is off [p. 275].

**An encoder rollover the drive tracks only while it runs is lost at power-off.** Nidec's
SI-EtherCAT keeps 0x6064 continuous over a rollover only while the module tracks it; a power
cycle, a reset or leaving OP loses the count (`vendors/nidec.md`).

## The home offset 0x607C: kept, and applied when?

| Drive | 0x607C kept over a power cycle | Applied |
|---|---|---|
| Yaskawa Σ-V | yes, once saved with 0x1010 (EEPROM field yes) | at power-up or 0x2700, with an absolute encoder [p. 54] |
| Panasonic A6BN | yes, once saved with 0x1010 | at power-on, Init → PreOP, end of homing, multi-turn clear; a change during homing counts from the next run [pp. 148, 253] |
| Mitsubishi MR-J4-TM | the home position is kept in EEPROM; 0x607C is read-only | restored at power-up [pp. 67, 205] |
| KEB F6/S6 | yes, in hm09 | writing hm09 references the axis without homing [p. 153] |
| Kollmorgen AKD | method −5 stores the home in NVRAM (`vendors/kollmorgen.md`); the drive saves by itself after homing a multi-turn absolute encoder [p. 98] | not stated |
| Schneider Lexium 32M | 0x607C not used | method 35 sets the position to HMp_setP (0x301B:16) [p. 303] |

**A start-up list that writes 0x607C may not do what it seems.** Panasonic applies it only at
the moments listed; a master writes its start-up SDOs after Init → PreOP, so the new offset
shows only at the next re-initialisation or power cycle (our reading of the timing). Yaskawa
needs a power cycle or 0x2700. Write it, then re-initialise and read 0x6064 back.

## Methods 35 and 37 on an absolute axis

On an absolute axis, homing is normally done once, at commissioning: move the axis to the
machine reference, set "current position is home" (35 or 37, `homing.md` for which the drive
accepts), and save. What that does to an absolute encoder differs:

- **Delta**: homing establishes the absolute origin and clears AL06A or AL060 [pp. 346, 349].
  P2.071 = 1 (after P2.008 = 271) does the same without homing mode and resets the encoder's
  absolute position [p. 276].
- **Panasonic** presets 0x6064 = 0x607C at the start of 35/37, without Operation enabled
  [p. 165]. **In absolute feedback scale mode any homing start is a homing error** [p. 151]:
  there the zero is moved with 0x607C alone.
- **Mitsubishi** accepts 35 and 37 with the servo off (`vendors/mitsubishi.md`).
- **Yaskawa**: 35 needs no Operation enabled, and **0x6098 defaults to 35 and is not stored**
  (`vendors/yaskawa.md`). Whether a 35 on an absolute encoder survives a power cycle is not
  stated in the manual read: not confirmed. Yaskawa's adjusting command 0x2710 has an absolute
  encoder reset (request 1008H) and a multi-turn limit setting (1013H) [p. 112].

Two rules follow (ours):

- **Never home an absolute axis on every start.** A master or function block that starts homing
  at boot, with a drive whose method defaults to 35, silently moves the zero to wherever the
  axis stood. `FB_Cia402Axis` homes only when asked (`nMode` = 6).
- **After setting the zero, save, power-cycle and read 0x6064 back** before trusting it. Where
  the new zero lives (in the encoder, in the drive's NV memory, or in RAM until a 0x1010 save)
  is the vendor's choice.

## Multi-turn range, overflow and modulo axes

A multi-turn encoder counts a fixed number of turns: −32,768 to +32,767 on Delta's [p. 346], a
limit of up to 65,535 set by Pn205 on Yaskawa's [p. 169]. Where the drive passes the raw value
on, the 32-bit position often carries only 12 bits of turns: Beckhoff AX8000 by default, STOBER
in its incremental application (vendor pages). That is a second limit next to the INT32
budget of 0x6064 (`units.md`), and either can be hit first.

- **Delta raises AL062 (encoder) or AL066 (drive) when the turn count overflows, and AL289 when
  the position in user units does**; clearing them needs a new origin. P2.070 bit 2 suppresses
  them for axes that only ever turn one way [pp. 346–347].
- **Panasonic raises Err29.1** when the scaled scale position no longer fits 32 bits [p. 251].
- **Yaskawa raises A.CC0** when the drive and the encoder hold different multi-turn limits
  [p. 141].
- **STOBER** leaves counting past 12 bits of turns to the master [p. 78].

**An endless rotary axis has a trap at power-up** (our reading, with Delta's option as
evidence). The drive computes the load position from the encoder's turn count. Once that count
has wrapped, the result after a power cycle is right only if the encoder's turn range is a
whole number of load cycles. With a 3:1 gear and 65,536 turns it is not, and the axis comes up
offset. Yaskawa's adjustable multi-turn limit and Delta's P2.069.Z (keep the rotary-axis
position across an overflow, meant for Delta's own controllers) exist for this [p. 275].
Panasonic wraps 0x6064 at the 0x607B position range limit in the absolute system too [p. 252].
For a modulo axis, check what the drive and the master each do across the wrap, and power-cycle
the axis after more turns than the encoder counts before trusting it.

## Battery-buffered multi-turn

A battery keeps the encoder's turn counter alive while the drive is off. Encoders that count
turns without a battery exist; this section is about the battery kind. Delta limits the speed
while the encoder runs on its battery (200 rpm) and at power-on (250 rpm) [p. 339].

There are two different events, and only the first is harmless:

| | Battery low: position still valid | Position lost: the battery failed while the drive was off |
|---|---|---|
| Delta ASDA-A3-EP | AL061, replace below 3.1 V [p. 343] | AL060 at power-up, then AL06A until the origin is set again [pp. 343, 346] |
| Yaskawa Σ-V | A.930 warning, or A.830 alarm, chosen with Pn008 [pp. 140, 147, 162] | A.810 encoder backup error [p. 140] |
| Mitsubishi MR-J4-TM | AL. 9F battery warning, AL. 92 battery cable disconnected [p. 45] | AL. 25 absolute position erased; also AL. E3 absolute position counter warning [p. 46] |
| Panasonic A6BN | a battery-warning bit in its warning word [p. 258] | not read |

- **A fault reset does not bring the position back.** After a position-lost alarm the axis must
  be referenced again (Delta, Mitsubishi), and the master must treat it as not homed.
- **Change the battery with the drive's control power on**, so the encoder is fed while the
  battery is out (Delta [p. 343]; our advice for any drive whose manual does not say otherwise).
- **0x603F**: Delta reports these alarms as 0x7305, in the profile's sensor class 0x73xx
  [p. 453]. Other drives use their own numbers; read 0x603F and the vendor alarm together
  (`errors.md`).
- **Map the battery warning to the HMI** (our recommendation). It is the only notice before the
  position is lost at the next long power-off.

## Saving parameters: 0x1010 and 0x1011

Most drives keep an SDO write in RAM only. CiA 301 defines the store and restore objects, as the
Yaskawa, Kollmorgen and Panasonic manuals restate them:

- **0x1010 store**: sub 1 all parameters, 2 communication, 3 application, 4 manufacturer. Write
  the signature "save", 0x65766173 (the ASCII letters in little-endian order). Reading a
  sub-index tells what the drive can do: bit 0 saves on command, bit 1 saves by itself.
- **0x1011 restore defaults**: the same sub-indices, signature "load", 0x64616F6C.
- A wrong signature is refused with an SDO abort.

| Drive | Sub-indices | Conditions and time | Restore |
|---|---|---|---|
| Yaskawa Σ-V | 1–4 | subs 1 and 4 only in Switch on disabled, then a power cycle or 0x2700 before Operation enabled; reads 0 while busy [p. 97] | defaults valid after reset or power cycle [p. 98] |
| Mitsubishi MR-J4-TM | 1 only | up to about 25 s; wait before switching off [pp. 140, 148] | after a power cycle, and the home position is erased [p. 149] |
| Panasonic A6BN | 1 only | about 10 s, no other SDOs meanwhile; only objects marked EEPROM; **reads 1 when done, pass or fail** [p. 81] | not read |
| Kollmorgen AKD | 1 only | saves by itself only after multi-turn homing [p. 98] | restores into RAM [p. 99]; a save afterwards makes it permanent (our reading) |
| Delta ASDA-A3-EP | no 0x1010 in the manual read | an SDO write to a Delta parameter object stores it in EEPROM at once (`vendors/delta.md`) | |
| STOBER SC6/SI6 | vendor action A00 *Save values* | [p. 18] | |

- **Don't confirm a save by reading 0x1010 back**: Panasonic returns 1 even after a failed save.
  Power-cycle and read the value instead.
- **Never save from cyclic code.** EEPROM writes are limited in number (Panasonic [p. 81];
  Beckhoff gives about 100,000 for its devices, Infosys page below).
- **Some values act only after a power cycle or re-initialisation**, saved or not: Yaskawa's
  units at 0x2700, Mitsubishi's `**` parameters, Festo CMMT's re-initialisation, Rexroth's
  scaling in CM only (vendor pages).

## The master's start-up list versus the stored value

Every EtherCAT master has a start-up list (TwinCAT's *Startup* tab, CODESYS's start-up
parameters): SDO writes it sends to the slave at the state transitions of every start. Beckhoff
recommends the PreOP → SafeOP transition for them (Infosys page below). On CANopen the master's
configuration does the same at boot-up.

**Which one wins: the last write.** At power-up the drive loads its stored values; then the
master's start-up list overwrites every object it names, in RAM, every start. So for an object
in the list, the list wins. The stored value wins only for objects the list leaves out. And
Yaskawa notes that an SDO write to an object that is also PDO-mapped is overwritten by the PDO
[p. 52].

The traps this sets:

- **A value saved in the drive is silently overwritten at the next start.** A setting changed in
  the vendor's tool and saved with 0x1010 stays until the restart, then the master's list writes
  the old value back. The drive tool shows the new value, the axis behaves the old way. Check the
  start-up list before tuning in the drive.
- **The reverse: a value stored only in the drive is lost when the drive is replaced**, or when
  someone runs 0x1011. Beckhoff recommends putting every non-default value in the start-up list
  for that reason; many Beckhoff devices save online CoE changes by themselves, other vendors may
  not (Infosys page below).
- **A save stores what the master wrote too.** A 0x1010 save while the master's start-up values
  are in RAM makes them the drive's own defaults.
- **A start-up write to an object that acts only at re-initialisation** takes effect at the
  next restart, not now (0x607C on Panasonic and Yaskawa above, units on Yaskawa). Order matters
  too: Nidec converts some objects using others, which must come first (`vendors/nidec.md`).

**Our recommendation**: one source per value. Put everything the axis needs to run in the
master's start-up list, so that a replacement drive comes up the same, and keep in the drive
only what the master cannot write (motor data, commutation, the absolute zero where it lives in
the encoder). After commissioning, power-cycle both and compare the drive's values with the list.

## Sources

| Source | Document | Read |
|---|---|---|
| Yaskawa | SGDV-OCA01A manual SIEP C720829 04B (`vendors/yaskawa.md`) | 2026-11-29 |
| Panasonic | MINAS A6BN SX-DSV03736 R2.1 (`vendors/panasonic.md`) | 2026-11-29 |
| Mitsubishi | MR-J4-TM instruction manual (EtherCAT) rev. E (`vendors/mitsubishi.md`) | 2026-11-29 |
| Delta | ASDA-A3-EP user manual V1.0 (`vendors/delta.md`) | 2026-11-29 |
| Kollmorgen | AKD EtherCAT Communication, edition P (`vendors/kollmorgen.md`) | 2026-11-29 |
| KEB, STOBER, Schneider, Nidec, Beckhoff AX8000 | the manual named on each vendor page | 2026-11-08 |
| Beckhoff | Infosys, *CoE interface – parameter management in the EtherCAT system* (no version on the page), https://infosys.beckhoff.com/content/1033/ethercatsystem/2469073803.html | 2026-11-29 |
