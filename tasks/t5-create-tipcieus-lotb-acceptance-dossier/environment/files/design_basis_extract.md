# Design-basis extract — TIpcieUS

Quality file copy for purchase order PG-4418-B. Facts below are taken from the Jefferson Lab Fast Electronics technical note by J. William Gu (jgu@jlab.org), Nuclear Physics Division, titled “Description and Technical Information for the TIpcieUS (PCI Express Trigger Interface with Xilinx UltraScale+ FPGA).” First release 2 November 2020. Test-procedure update 31 March 2021. Last technical update 18 September 2024 (8-bit switch setting aligned with register 0x2C and the AD9510 output-clock divider). This extract is a fact sheet for the Lot B dossier. It is not a license to paste the note’s prose, and it is not itself the acceptance record.

Where `firmware_divider_note.md` contradicts a single number in this extract, the note controls. Where `standards_extract.pdf` gives a bandwidth rule, that rule controls the acceptance bandwidth, not the published sentence quoted in section 4.

## 1. What the board is

The Trigger Interface was built for the Jefferson Lab 12 GeV upgrade, principally Hall D and Hall B, with the other experimental halls in view. In a VXS front-end crate the TI sits in payload slot 18 and supplies a low-jitter system clock, sync, and fixed-latency trigger to the front-end readout boards. It also folds crate status into a BUSY that asks the Trigger Supervisor to pause.

TIpcie is that function on a PCI Express card instead of a VME64x board. The 2014 TIpcieV5 used a Xilinx Virtex-5 XC5VLX30T, the same FPGA family as the VXS TI, and only one QSFP. Two limits drove the UltraScale+ redesign: the Virtex-5 PCI Express core did not link directly to Intel Xeon root complexes, so the V5 card needed a bridge, and a single optic port was not enough.

TIpcieUS uses a Xilinx Kintex UltraScale+ XCKU3P, four generations newer, with PCI Express Generation 3 capability, two QSFP ports, and a low-profile half-length x8 card. The two QSFP ports correspond to VME TI fiber 1 and fiber 5.

A TD fans out trigger, clock, and sync to eight TIs. Figure 1 is the system drawing; read the TD count and the front-end crate total off that drawing when the dossier discusses placement. Do not invent a fanout the drawing does not print.

## 2. Modes

The card fits any PCI Express x8 (or wider) slot. Firmware senses the clock setup and supports three uses:

- Master or standalone. Clock is the on-board oscillator or the copper input. Triggers are internal (periodic or random) or come from the second-front-panel copper inputs. The card generates SYNC. The fiber-measurement pair is looped back in the FPGA, not at the transceiver. Trigger, clock, and sync go out both QSFP ports.
- Bridge (daisy chain). Fiber port 1 is the clock, trigger, and SYNC source. Those are fanned out to fiber port 5. Fiber 1 latency is measured. Fiber 5 measurement is set to FPGA loopback so downstream TIs can measure their own fiber.
- Slave. Clock, trigger, SYNC, and fiber measurement use fiber 1 or fiber 5, as the DAQ setup selects. Practice is fiber 1 for the global trigger (TS through a TD) and fiber 5 for a subsystem trigger (TI master).

Some registers exist only in TI-master, because they belong to the TS function.

Periodic internal triggers run from about 16 Hz to 7 MHz. Random internal triggers run at an average of about 15 Hz to 460 kHz. Lot B rate acceptance does not use those approximate ranges; it uses the prescaler rule in the acceptance procedure.

## 3. Clocks, fiber, and trigger word

Five candidate sources exist for the 250 MHz pipeline clock: on-board oscillator, QSFP A from a TD or TS, QSFP B from a TD or TI master, copper from the front panel or the on-board 40-pin connector, and a clock recovered from the trigger MGT. Only one 250 MHz clock runs on the card. The FPGA picks among the first four with a 4:1 multiplexer. The recovered clock is selected through the AD9510 SPI port.

The AD9510 also makes slower clocks at 31.25 MHz, 41.667 MHz, 62.5 MHz, and 125 MHz. The Gu note sometimes writes 41.67 MHz for the same 41.667 MHz clock. Use 41.667 MHz.

Published sentence, which the firmware note corrects: the Gu note says the SYNC link is synchronized to a slower clock (250/24 MHz) “which is aligned with the 32.25 MHz and 41.667 MHz clocks.” Do not carry 32.25 MHz into the dossier.

A dedicated LVPECL33 output on the 40-pin connector (pins 39/40), also brought to the second front panel, is a low-jitter clock taken directly from the AD9510. Its frequency is 250/n MHz, where n is an integer from 1 to 8 set by firmware. Lot B’s locked value of n is not in this extract.

Each QSFP is an AFBR-79EIDZ quad (4 Tx, 4 Rx), the optic replacement for the HFBR-7924 used on the VXS TI and TD. In standalone mode the optic transceivers are unused. Pair use:

- Pair 1 carries the 16-bit trigger word one way and status the other way.
- Pair 2 carries the 250 MHz clock in the direction from the master (or TD) toward the slave. The opposite direction is unused.
- Pair 3 carries SYNC in that same master-to-slave direction.
- Pair 4 measures fiber latency, except in master mode, where it is looped back in the FPGA.

The trigger link is a 1.25 Gbps serial line. A 16-bit trigger word is distributed every 16 ns, which is four cycles of the 250 MHz pipeline clock, so the link stays compatible with a 4 ns pipeline. The quadrant field says which 4 ns quadrant inside that 16 ns window the trigger occupied. Words, master toward slave:

| Bits 15:14 | Bits 13:12 | Word type | Payload |
| --- | --- | --- | --- |
| 01 | 00 | Time | Bits 11:0 are the lower 12 bits of TS time |
| 01 | 01 | Control | Bits 11:0 are a control or command |
| 01 | 10 | Trigger strobe | Quadrant, type, event type |
| 01 | 11 | Trigger content | Additional trigger data in bits 11:0. Not used so far |
| 10 | 01 | GTP trigger | Quadrant, type, event type |
| 10 | 10 | FP trigger | Quadrant, type, event type |
| 10 | 11 | TS partition | TS4(2:0), TS3(2:0), TS2(2:0), TS1(2:0) |

Type in bits 9:8, for the strobe and the GTP/FP trigger words: 01 trigger 1, 10 trigger 2, 11 sync trigger, 00 no trigger. On a TS-partition word, a field of 000 means that TS input has no trigger.

Time words fill every frame that is not needed for a strobe, content, or control word, so each TI can see promptly if bits 13:2 of its local time have lost the global time, instead of waiting for event building. The TS (or the TI master) sends the trigger-strobe word at a fixed latency from the accepted level-1 trigger.

Return path, slave toward TD or TI master. Status and acknowledgements outrank register data.

| Bits 15:14 | Bits 13:12 | Word type | Remainder |
| --- | --- | --- | --- |
| Parity 00 or 11 | 01 | Ack/Busy | Busy, trigger acknowledge, sync-reset request, block received, block acknowledge |
| Parity 00 or 11 | 10 | Register | See the three register forms below |

Register forms when bits 13:12 are 10:

- Bits 11:8 = 0010, bits 7:0 = crate ID.
- Bits 11:8 begin 010, with a board-ready flag and trigger source in bits 7:0.
- Bits 11:8 begin 011, with a one-bit flag and then the new block size (events per block) and the new buffer size (blocks to assert BUSY).

## 4. Fixed-latency SYNC and PCI Express

SYNC is a 250 Mbps synchronous serial line. A 4-bit command can be placed at a chosen 4 ns point. The line is sampled every 4 ns. Idle is more than four samples in a row read as 1. A command is a leading 0, then four bits LSB first, then a trailing 1 so the line returns to idle. The TD Manchester-encodes the line before the fiber transceiver so the run length stays inside what the optic will carry. Fiber latency, measured on pair 4, delays SYNC so every TI executes the command on the same 250 MHz edge, within the skew of the clock fanout.

The trigger word is written into a FIFO by the MGT and read out on a 62.5 MHz clock derived from, and in phase with, the 250 MHz system clock. At startup the FIFO is empty and readout is disabled. The TS starts sending time words, then, after a fixed number of 62.5 MHz cycles, sends a trigger-start command on SYNC. The TI then reads the FIFO continuously. The FIFO must never go empty. At minimum MGT latency, a prefill of 3 or 4 words is enough, because every clock is the same 250 MHz source or is derived from it. Figure 4 is that synchronization picture.

A CLKRESET command on SYNC resets the AD9510 in every TI on the same CLK250 edge, so the 125 MHz, 62.5 MHz, 41.667 MHz, and 31.25 MHz clocks share a phase. CLKRESET is sent before the TI sync command. The gap is set by MGT reset recovery, which is several milliseconds, because the MGT clock is disturbed when the AD9510 is reset.

Published PCI Express claim, quote it and then do not use it as the acceptance bandwidth: the Gu note says the card is “PCI express GEN3 x8 capable, that is 8 lanes with 8 Gbps full duplex,” and “up to 8 GB/s duplex.” Reference clock is 100 MHz. The card is electrically backward compatible with Generation 1 x1, and it fits an x8 or wider connector. JTAG from the slot can be enabled with jumpers; many hosts do not supply slot JTAG.

The assembly photograph is marked PCIe4Edge at the gold fingers. That is a connector-footprint mark. It is not the trained generation, and Generation 4 is not a Lot B acceptance class. Design capability remains Generation 3 x8. Per-board generation and width come from the controlled bench columns.

Two 32-bit base-address spaces. BA0 is 8 Kbytes, address bits 12:0:

| Addr(12) | Addr(11) | Addr(10) | Use |
| --- | --- | --- | --- |
| 1 | 0 | x | JTAG path A |
| 1 | 1 | x | JTAG path B |
| 0 | 1 | 1 | I2C for QSFP B |
| 0 | 1 | 0 | I2C for QSFP A |
| 0 | 0 | 1 | Reserved |
| 0 | 0 | 0 | 1 Kbyte of 32-bit registers |

BA1 is 64 Kbytes, used for DMA.

Two Micron MT25QU512ABB flash devices, strapped SPIx8, program the XCKU3P. The figure abbreviates them as 2xMT25QU512. Programming paths are JTAG indirect programming through the FPGA with a Xilinx cable and Vivado, or a PCI Express path that is still under development. A 50 MHz on-board oscillator sets the SPIx8 master programming clock. Remote firmware load through PCI Express is not a Lot B defect; it is an open design-basis limitation. USB-C control is in the same state: the connector can power the card, and the control protocol is not developed.

## 5. Connectors, power, LEDs, environment

Mechanical: single-width, low-profile, half-length PCI Express x8. Optional second front panel makes it double-width if the 40-pin connector is brought out.

On-board connectors: two 68-pin high-density connectors, each configurable as 32 LVDS channels or 64 LVCMOS18 channels, direction set by the FPGA. One 40-pin connector, pins 1–34 compatible with the VME TI 34-pin connector, pins 35/36 and 37/38 two extra any-level differential inputs, pins 39/40 the LVPECL33 clock.

Front panel: two QSFP (fiber 1 and fiber 5) and one USB-C.

Power, design basis, not to be tightened or loosened in the dossier: PCI Express edge, +3.3 V at up to 3 A and +12 V at up to 1 A; or USB-C, +5 V at up to 2 A. Regulators also make +0.85 V, +0.95 V, +1.2 V, +1.8 V, +2.5 V, +3.3 V, +5 V, and −5 V. The USB-C current limit applies only when the bench record says the card was powered from USB-C.

Fiber-channel signals: SYNC as above; trigger word at 1.25 Gbps, 16 bits every 16 ns, with BUSY returning the other way; 250 MHz clock with jitter less than 3 ps RMS.

Front-panel LEDs, all RGB: LED 1 green, farther from the motherboard, FPGA programmed and DCM locked; LED 2 green, PCI Express activity; LED 3 red, trigger 1 sent or received; LED 4 red, QSFP receiver error. On-board power-OK LEDs are off when the rail is good. The FPGA DONE LED is off when the device is programmed.

Environment: ventilated host, especially around the PCI Express slot. Commercial-grade parts, 0 °C to 75 °C. Bench-room temperature is not an acceptance limit.

Clock jitter limit used for Lot B is the design-basis limit: less than 3 ps RMS. A measurement equal to 3.0 ps does not meet “less than 3 ps.”

## 6. Readout synchronization and data words

Besides event-number and timestamp checks, a SyncEvent can force readout alignment. Three sources:

- Periodic. The last event of every N blocks is a SyncEvent. Block level (events per block) is at most 255. N is 1 to 65535, set and enabled at register offset 0xD4. The original event type is kept.
- Forced. A VME command to the TS, or a PCI Express write to the TIpcieUS when it is master or standalone. Any event in the block may be used. It is an added event with event type 00000000. Set register offset 0x100, bit 20.
- Front-panel TS code, by lookup of certain input combinations.

After a SyncEvent the TS asserts a short BUSY of 3 microseconds and stops triggers. The TI asserts BUSY, sets the SyncEvent marker in the ROC polling register at offset 0x34, and returns BUSY toward the TD. That return should overlap the 3 microsecond TS BUSY, so the fiber path needs to be inside that window. The last readout acknowledge in the pipeline clears TI BUSY. Users may change DAQ settings during the pause. If they do not reset, event number and trigger time continue.

TI data are blocked. Each trigger 1 is one event. A block is: block header, N event records, block trailer, filler to a 64-bit boundary. Empty-buffer reads (DataNotValid) use bits 31:27 = 11110, bits 26:22 = board ID, bits 21:0 = 0x00BAD0. Block header indicator is bits 31:27 = 10000. Block trailer indicator is bits 31:27 = 10001. Event-header trigger-type byte: 0x00 filler, 0x01–0x40 physics (0x01–0x20 one GTP bit, 0x21–0x40 one TS front-panel bit, when the trigger came from the TS), 0xFC multiple inputs, 0xFD VME trigger, 0xFE random trigger.

## 7. Glossary to carry into the dossier

Use these spellings. Do not revive typos from older copies of the Gu note.

- TI: Trigger Interface. In a front-end crate it occupies payload slot 18 and is the trigger and DAQ interface. One stuffing of the TID.
- TD: Trigger Distribution. Fans trigger, clock, and sync out to eight TIs. One stuffing of the TID.
- TS: Trigger Supervisor. Payload slot 18 of the global trigger crate. Interface between DAQ and the trigger system.
- TM: TI Master. Subsystem test or commissioning source of trigger, clock, and sync.
- TID: the board that can be stuffed as TI, TD, TS, or TM.
- TIpcieUS: PCI Express TI using the Kintex UltraScale+ , first manufactured in 2020. TIpcieV5 is the 2014 Virtex-5 card.
- ROC: readout controller.
- SD: signal distribution, fanout inside a front-end crate from slot 18 to slots 1–16, with clock-jitter cleanup.
- GTP: global trigger processor. CTP: crate trigger processor.
- MGT: multi-gigabit transceiver in the FPGA.
- BUSY: request that the TS pause triggers.
- SYNC: fixed-latency command link described above.

## 8. Figures to embed

Embed these four files. Use the captions below, in Caption style. Write separate alternative text; do not leave the caption as the only description, and do not call a figure “image” or “chart.”

| File | Caption |
| --- | --- |
| figures/fig1_trigger_distribution.png | Figure 1. Trigger, clock, and sync distribution |
| figures/fig2_board_assembly.jpg | Figure 2. TIpcieUS printed-circuit assembly |
| figures/fig3_block_diagram.png | Figure 3. TIpcieUS block diagram |
| figures/fig4_sync_timing.png | Figure 4. Fixed-latency trigger synchronization |

Figure 2 is illustrative. Do not read link generation, current, or jitter off the photograph. Figure 3 agrees with the parts list: XCKU3P, AD9510, two AFBR-79EIDZ, two MT25QU flash devices, 100 MHz reference, PCIe Generation 3 x8 endpoint.
