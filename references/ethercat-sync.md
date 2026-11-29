# EtherCAT synchronisation in the cyclic modes

What a drive does with the bus timing in CSP, CSV and CST: when it takes the set-point, when it
samples the actual value, what it does when a set-point is missing, and which supervision stops
it. Why DC does not lock, why frames are lost, or what an AL status code means is network
diagnosis and belongs to **ethercat-diagnostics**.

The 0x1C32/0x1C33 structure follows Beckhoff's public Infosys page *Synchronization modes of an
EtherCAT slave* (read 2026-11-29); vendor facts name their source. The ETG documents behind it
(ETG.1020, ETG.6010) were not read. https://infosys.beckhoff.com/content/1033/ethercatsystem/2469122443.html

## 0x1C32 and 0x1C33: the sync manager parameters

0x1C32 belongs to SM2, the outputs: the RxPDO with controlword and target. 0x1C33 belongs to
SM3, the inputs: the TxPDO with statusword and actual values.

| Sync type (:01) | Meaning | The drive's cycle starts on |
|---|---|---|
| 0x00 | Free run | its own timer, unrelated to the bus |
| 0x01 | SM-synchronous | the SM2 event (a frame wrote the outputs); SM3 event for an input-only slave |
| 0x22 | SM-synchronous, in 0x1C33 only | the SM2 event, for the inputs as well |
| 0x02 | DC SYNC0 | the SYNC0 pulse of the slave's own distributed clock |
| 0x03 | DC SYNC1 | SYNC0, with outputs valid or input latch moved by the SYNC1 offset |

| Sub | Name | What it tells you |
|---|---|---|
| :02 | Cycle time (ns) | the cycle the drive expects; with DC, the SYNC0 cycle |
| :03 | Shift time (ns) | SYNC0 to outputs valid (0x1C32), SYNC0 to input latch (0x1C33) |
| :04 | Sync types supported | bit field: free run, SM, DC types, shift support |
| :05 | Minimum cycle time | the fastest cycle, on most drives (Yaskawa's is below its own stated range) |
| :06 | Calc and copy time | how long it takes to copy the outputs from SM2, or the inputs into SM3 |
| :0B–:0E | counters | cycle time too small, SM event missed, shift time too short, RxPDO toggle failed |
| :20 | Sync error | a flag; present only when the SM-event-missed or shift-too-short counter is |

- **The counters are optional, and their sub-indices vary.** Panasonic's A6BN supports none of
  :0B–:20 (SX-DSV03736 R2.1, pp. 71, 73). Nidec's SI-EtherCAT has *SM events missed* at :0B and
  *cycle time too small* at :0C, swapped against Beckhoff's page (0478-0152-05, p. 48). Both read
  2026-11-29. Go by the name in the drive's dictionary.
- **The DC activation in the ESC can win over :01.** Panasonic rewrites 0x1C32:01 at
  PreOP → SafeOP to match it (`vendors/panasonic.md`).
- **The cyclic modes need DC on most drives**: Nidec, Rexroth, Leadshine EM3E, and Mitsubishi up
  to software B3 (their vendor pages). Kollmorgen's AKD locks to the SM2 event without DC
  (`vendors/kollmorgen.md`). Which types a drive takes is in its :04 and its ESI: **ethercat-esi**.
- **SYNC1 is rare in drives.** Panasonic's A6BN refuses type 3 (SX-DSV03736 R2.1, p. 70) and
  Mitsubishi's MR-J4-TM has no SYNC1 (SH(NA)030208ENG rev. E, p. 157), both read 2026-11-29.

## Two moments per cycle: target taken, actual sampled

With DC, SYNC0 is the drive's clock. Two times hang off it:

- **Outputs valid = SYNC0 + 0x1C32:03.** From here the drive works with the new target. The
  frame must have arrived, and calc and copy (0x1C32:06) must be done, before that point.
- **Input latch = SYNC0 + 0x1C33:03.** The actual position, velocity and torque the TxPDO carries
  were sampled here, not when the frame passed.

What may be moved differs: Yaskawa's Σ-V fixes outputs valid at SYNC0 + 125 µs and moves the
input latch in 125 µs steps; Panasonic's A6BN has no output shift and an input shift of
0–3.875 ms; Mitsubishi computes both and refuses a write (their vendor pages). Where the frame
sits relative to SYNC0 is the master's shift setting: **ethercat-diagnostics**.

## Set-point to actual: how many cycles

The actual value always lags the target it answers. Follow one target through the chain:

1. The master computes it in task *k* and sends it in that cycle's frame.
2. The drive takes it at the next outputs valid, and its interpolator spreads the step over its
   own faster loop (STOBER, Rexroth, KEB and Lenze describe one), so the target is reached only
   at the end of a cycle. Then the loop has to follow.
3. The actual is latched at an input latch, travels in a later frame, and reaches the master in
   task *k* + 1 at the earliest.

The bus alone puts one or two cycles between a target and the first actual that could reflect
it: our reading of the timing chain, not a vendor figure. The interpolator and the loop add more.
SEW puts the CSV dead time at 3–4 cycles and has the master compensate about 3.5
(`vendors/sew.md`); KEB's interpolators add cycle × (points − 1), 3 ms for a 4-point spline at
1 ms (`vendors/keb.md`). For the PLC:

- **At constant speed, target − actual settles at about speed × N cycles.** That is the
  pipeline, not a tuning fault, and no reason to raise gains.
- **A following-error check in the master** must compare the actual with the target from N
  cycles earlier. Simpler: map the drive's own following error 0x60F4, or 0x6062, the position
  demand the drive is using now (`objects.md`).

## A missing set-point

**A sync error is an SM2 event that did not come**: at SYNC0 no new RxPDO since the last one,
because the frame was lost or came too late for calc and copy. What the drive does meanwhile,
and how many it tolerates, is the vendor's choice (sources: each vendor's page in `vendors/`):

| Drive | With the axis while set-points are missing | Gives up after |
|---|---|---|
| Nidec SI-EtherCAT | holds the last target, or extrapolates from the last two with its own use of 0x6086 = −1 | first late PDO by default (0x3005) |
| Rexroth ctrlX DRIVE | extrapolates from the last two targets | not stated |
| STOBER SC6/SI6 | extrapolates from the last increment | the time in I423, then fault (event 78) |
| Lenze i750/i950 | extrapolates one missed cycle, not two in a row | 0x10F1:02 counter, error 0x8700 |
| Panasonic A6BN | estimates the target, corrects afterwards | 3742h SYNC0 misses, Err80.7 |
| Yaskawa Σ-V | not stated | 0x10F1:02 counter (default 9), A.A12, SafeOp |
| Kollmorgen AKD | not stated | 7 missed frames, F125 |
| Delta ASDA-A3-EP | not stated | 4 missed cycles by default, AL3E3 |

- **0x10F1:02 counts up faster than it counts down** on Yaskawa and Lenze: +3 per missed frame,
  −1 per good one. With Yaskawa's default of 9, three misses in a row are enough. Mitsubishi
  uses the same object as a time, 7 ms by default (`vendors/mitsubishi.md`).
- **A limit of 0 switches the check off**, and on Mitsubishi the motor is then not stopped on a
  communication loss. Never ship that to hide sync errors: **ethercat-diagnostics** finds why.
- **A drive that holds the last target stops the axis hard.** At speed, one held cycle is a
  step in velocity. Rexroth checks the step between targets (F4037) and suspends that check
  until two good targets have arrived again (`vendors/rexroth.md`; R911425360 ed. 02, p. 148).

## SM watchdog, 0x6007, 0x605E: which trips first

Not three alternatives but three steps: one notices, one decides, one stops the motor.

| | What it is | Measured in | Set by |
|---|---|---|---|
| Drive's sync supervision | missed SM2 events at SYNC0 | cycles | the drive: 0x10F1:02 or a vendor object |
| SM watchdog | the ESC sees no write to SM2 for the watchdog time; the slave leaves OP | time | the master, in ESC registers 0x0400/0x0420 |
| 0x6007 | what the drive does on a lost connection: 0 nothing, 1 fault, 2 Disable voltage, 3 Quick stop | — | the master, by SDO |
| 0x605E | how the drive stops once in Fault reaction active | — | the master, by SDO |

- **The drive's own supervision usually trips first.** It counts in cycles, one to seven by the
  defaults above, and with DC the ESC makes SYNC0 from its own clock, so a missing frame shows at
  the next pulse. The SM watchdog is a time, at least two cycles on Panasonic and usually set far
  longer: the backstop in free run or with supervision off. Panasonic checks only the SM2
  watchdog, so it trips only in OP (`vendors/panasonic.md`).
- **0x6007 decides, it does not detect**, and what counts as a lost connection is the vendor's
  to define. maxon, LinMot and Nidec honour it (Nidec adds −1 to −3: act, then trip); Rexroth
  allows only 0 and 1.
  Kollmorgen, SEW and STOBER do not have it. **On Panasonic's A6BN, 0x6007 reacts to
  main-power loss**; a lost connection goes to the PDO watchdog and 0x605E (vendor pages).
- **0x605E applies once a fault is raised**: by 0x6007 = 1, or by the drive's sync alarm.
  Panasonic stops its EtherCAT alarms by 0x605E; Nidec stops a PDO loss by it, but ignores it
  when the drive itself trips (`vendors/panasonic.md`, `vendors/nidec.md`). 0x6007 = 3 stops by
  0x605A. 0x6007 = 2 is Disable voltage, which on most drives cuts the power stage at once (T9,
  `state-machine.md`): on a moving axis, choose 1 or 3.
- **Leaving OP is not a stop command.** Yaskawa and Lenze drop to SafeOp on their sync alarm;
  the motor does what the drive's reaction to that alarm says. Set 0x6007 and 0x605E on purpose,
  and test with the axis moving at reduced limits: pull the cable and see where it stops.
