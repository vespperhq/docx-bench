# Engineering baseline notes — TIpcieUS limited production

Working extract for Gordon Ltd, Fast Electronics questions only. Compiled by Rachel Sanders's staff from the Jefferson Lab hardware manual and from a 14 August 2026 budgetary pass. This extract is not a license, not a quote, and not a Technology Committee paper.

Design baseline, where this extract and a later price note disagree on hardware: J. William Gu, *Description and Technical Information for the TIpcieUS (PCI Express Trigger Interface with Xilinx UltraScale+ FPGA)*, Nuclear Physics Division, Fast Electronics Group. Contact on the manual: jgu@jlab.org. First release 2 November 2020, from the earlier TI and TIpcie(V5) writeups. Test-procedure update 31 March 2021. Last technical update 18 September 2024, which corrected the 8-bit switch description (section 5.2 of the manual) so that it matches register 0x2C on the output-clock frequency taken directly from the AD9510. Use 18 September 2024 as the design baseline. Do not treat the 2 November 2020 release as current.

Mr. Gu has not reviewed this extract and has not approved any commercial reproduction.

## What the board is

The Trigger Interface family was designed for the Jefferson Lab 12 GeV upgrade, mainly for Hall D and Hall B, with compatibility for the other experimental halls. The VXS TI boards sit in front-end data-acquisition crates and provide a low-jitter system clock, system sync, and fixed-latency trigger signals to the front-end readout boards. They also merge crate status and generate a BUSY so the Trigger Supervisor can pause triggers.

TIpcie is that function in a PCI Express card, in a computer, instead of a VME64x payload. TIpcieUS is the UltraScale+ version. It is not a Trigger Distribution (TD) module, not a Trigger Supervisor (TS), and not a VXS signal-distribution board. We are not buying those.

TIpcieV5 was built in 2014 on the Xilinx XC5VLX30T (Virtex-5), the same FPGA family as the VXS/VME TI, with a single QSFP. It was used in experiments and test stands. Two limitations killed it for this lot. First, the Virtex-5 PCI Express IP core is not compatible with the Intel Xeon PCI Express link, so a TIpcieV5 can only be used in certain computers that insert a PCI Express bridge; it will not sit on a direct link to the Xeon CPU. Second, one optic port is not enough. An older draft of the manual misspelled the family name "Vertex-5." The part is Virtex-5, XC5VLX30T. Do not buy leftover TIpcieV5 stock to fill Ellis and Sons or anyone else.

TIpcieUS uses a Xilinx Kintex UltraScale+ FPGA, four generations newer, PCI Express Gen3 capable, still in a low-profile half-size card, with two QSFP ports. Those two ports correspond to fiber #1 and fiber #5 on the VME TI. Stuffed FPGA ordering code, from the fabrication bill: Xilinx XCKU3P-1FFVA676E, designator U20, package BGA676, 27 mm × 27 mm. A 2023 margin note suggested an XCKU040 in a 1156-ball package as a "drop-up." It is not footprint-compatible and it is not the stuffed part. Do not cost an XCKU040.

## How a card is used

The card plugs into a PCI Express x8 (or wider) slot. It can connect to a TD in the global trigger distribution, connect to a TI master, sit standalone, drive other TI boards as a master, or daisy-chain (bridge) the distribution: fiber #1 as a slave TI, fiber #5 as a master TI. Each QSFP is a quad-channel full-duplex fiber link and carries a gigabit trigger link, a 250 MHz clock, a synchronization link, and a dedicated fiber-latency measurement link.

The trigger link reference is derived from the 250 MHz system (pipeline) clock. A 16-bit trigger word goes out every four system clocks, which is every 16 ns, on a 1.25 Gbps serial link. The opposite direction carries status back toward the trigger-distribution crate.

Modes, from the manual:

- Master or standalone: clock from the on-board oscillator or the copper input. Triggers from internal random or periodic sequences, or from front-panel copper. SYNC is generated on the card. The fiber-measurement pair is looped back in the FPGA (unlike a TD, where the loopback is at the transceiver through a resistor pair). Trigger, clock, and SYNC are sent on both QSFP ports.
- Bridge (daisy chain): fiber #1 clock is the clock source and is fanned out to fiber #5. Fiber #1 trigger is fanned out to fiber #5. Fiber #1 SYNC is fanned out to fiber #5. Fiber #1 latency is measured. Fiber #5 measurement is set to FPGA loopback so the TI modules on fiber #5 can measure their own fiber.
- Slave: clock, trigger, SYNC, and fiber measurement use fiber #1 or fiber #5, as the DAQ system is set. Customary wiring is fiber #1 for the global trigger (usually TS through a TD) and fiber #5 for a subsystem trigger (usually a TI master).

Lopez-Ochoa has said their cosmic-ray stand must be able to bridge. That is a two-port use. Ellis and Sons does not need bridge mode. The lot is still stuffed as TIpcieUS, not as a one-port variant.

Some registers exist only in TI-master mode because they belong to the simplified TS function. We do not need the full register map in the committee paper. We do need the identity registers Bonilla will use at first-article test.

## Clock

Five possible sources for the 250 MHz clock: the on-board oscillator; QSFP#A input from a TD or TS; QSFP#B input from a TD or TI master; copper input from the front panel or the on-board 40-pin connector; and a recovered clock from the trigger MGT link. Only one 250 MHz clock runs on the card. The first four sources are selected by a 4:1 multiplexer in the FPGA. The recovered clock is selected through the AD9510 SPI port.

The AD9510 is the main clock driver. It also produces slower clocks at 31.25 MHz, 41.667 MHz, 62.5 MHz, and 125 MHz. Pins 39 and 40 of the 40-pin connector are an LVPECL33 clock output taken directly from the AD9510, frequency 250/n MHz, n an integer from 1 to 8, set by the FPGA. The 18 September 2024 manual update was specifically about that output and register 0x2C.

The fiber path uses the Broadcom AFBR-79EIDZ (or equivalent) quad-channel transceiver. The manual's jitter figure for the 250 MHz pipeline clock on that path is less than 3 ps RMS. Do not loosen that figure in the committee paper.

## Specification sheet (manual section 4, condensed)

Mechanical. Single width, low profile, half-size PCI Express x8. It can be plugged into any PCI Express x8-compatible slot. A double-width option exists if the on-board 40-pin connector is brought to a second front panel. This lot does not need that second panel. Bridge mode uses the two QSFP ports, not the second panel.

PCI Express. Endpoint. Capable of PCIe Gen3 x8. The manual's words are: "PCIe GEN3x8 (8 Gbps, 8 lanes, up to 8 GB/s duplex)." Electrically backward compatible with PCI Gen1 x1. Reference clock 100 MHz. JTAG is present on the slot connector and can be enabled with jumpers; many computers do not supply slot JTAG. Wells-Carey is looking at the "8 GB/s duplex" wording separately. Quote the manual. Do not invent a 16 GB/s aggregate from it.

On-board connectors. Two 68-pin high-density connectors (3M P50E-068P1-S1-EA, designators FP4 and FP5). Each can be 32 channels of LVDS or 64 channels of LVCMOS18, direction set by the FPGA. One 40-pin DIN (3M N2540-6002-RB, designator PSNGL). Pins 1–34 match the VME TI 34-pin connector. Pins 35/36 and 37/38 are extra any-level differential inputs. Pins 39/40 are the LVPECL33 clock output described above.

Front panel. Two QSFP cages, Amphenol ICC FS1-R38-20A2-00, designators QSFPA and QSFPB, equivalent to fiber #1 and fiber #5. One USB-C connector (Molex 1054500101) for a standalone power and control path that the manual says is still to be developed. Do not describe USB-C control as available.

Fiber signals. SYNC is a fixed-latency link, 250 Mbps, Manchester encoded, a 4-bit command at chosen 4 ns points, skew adjusted at the FPGA receiver. TRIGLINK is the 1.25 Gbps trigger-word line, 16 bits every 16 ns, with a BUSY status word in the opposite direction. CLOCK is 250 MHz, less than 3 ps RMS jitter.

Programming. Two Micron MT25QU512ABB SPI flashes, stuffed as a pair (SPROM1, SPROM2), SPIx8, used to configure the XCKU3P. JTAG indirect programming through the FPGA is the available path. PCI Express programming of the flash is described as still to be developed. Do not tell the committee that in-band flash programming is finished.

Power, manual section 4.8. PCI Express path: +3.3 V at 3 A, and +12 V at 1 A. Or USB-C: +5 V at 2 A. Other rails from regulators: +0.85 V, +0.95 V, +1.2 V, +1.8 V, +2.5 V, +3.3 V, +5 V, and −5 V. Compute slot watts from the PCI Express currents if the committee paper states a slot power. Do not add the USB-C rail on top of the slot rails. This lot is not stuffed for both.

Environment. Well ventilated computers, especially in the PCI Express expansion region. Manual line: commercial grade or better, 0 to 75 Celsius. The stuffed FPGA ordering code is the extended-temperature XCKU3P-1FFVA676E. Report the manual's 0 to 75 Celsius environment. Do not widen the card spec to −40 Celsius because of the FPGA suffix.

## Stuffing for this lot — option 1 only

Two power-stuffing options, selected by which fuses and which isolated converter are fitted. They can both be cabled without immediate damage, but we are not stuffing both.

Option 1, PCI Express power. Populate F3PCIE and F12PCIE. Do not populate F3USB and FUSB5M. Populate the Murata NMH1205SC (designator PS1), which makes +5 V and −5 V from +12 V. A +12 V fan may be used. Generate +0.85 V, +0.95 V, +1.2 V, +1.8 V, and +2.5 V from the +3.3 V input with the Analog Devices LTM4615EV#PBF (designator PowerB) and the TPS74401 devices. Do not populate the LTM4604AEV#PBF (designator UPUSB). That part exists only to make +3.3 V from USB +5 V in option 2.

Option 2, USB-C power. Populate F3USB and FUSB5M. Do not populate F3PCIE and F12PCIE. Populate an NMH0505SC instead of the NMH1205SC. Populate the LTM4604AEV#PBF. This option is not authorized for the lot. The fabrication bill lists both converters because both are on the schematic. Cost option 1 only.

The 9 January 2027 purchasing schedule missed the NMH1205SC. It is still required. See the ROM below for the only price we have. Flag it as unverified. Do not substitute the NMH0505SC price or the NMH0505SC part.

## Identity for Bonilla's first-article test

From manual section 5.3.2. The card enumerates as a memory-controller device. Vendor ID D0E1 (the manual's note: DOE lab). Device ID 9038 (UltraScale+ Kintex). Subsystem vendor D0E1. Subsystem device 7105 (TIpcie with UltraScale+ Kintex). The manual's parenthetical says 71E0 is the subsystem device for the TI PCI Express with the Virtex-5 FPGA. 71E0 is not the TIpcieUS subsystem device.

If the driver loads, the devices are:

- /dev/xdma0_user — PCI Express register access, BA0, 8 KB
- /dev/xdma0_C2H_0 — DMA readout of TI trigger data
- /dev/xdma0_H2C_0 — DMA write; current firmware discards it
- /dev/xdma0_C2H_1 and /dev/xdma0_C2H_2 — streaming TDC and front-QSFP readout, not implemented

Two 32-bit base-address regions. BA0 is 8 KB (address bits 12:0), word-addressed. The manual splits BA0 as: address bit 12 = 1 and bit 11 = 0, JTAG path A; bit 12 = 1 and bit 11 = 1, JTAG path B; bits 12:10 = 011, I2C for QSFP#B; bits 12:10 = 010, I2C for QSFP#A; bits 12:10 = 001, reserved; bits 12:10 = 000, the 1 KB register block. BA1 is 64 KB, used for DMA, and is not for direct user access.

Board-ID register, BA0 offset 0x00000. I had written "board type 0x71" in a 2021 margin. That was the generic TI code, and it is the wrong field. Read against the 18 September 2024 manual:

- Bits 7–0, read/write, crate ID, reset default 0x00
- Bits 15–8, read, board ID, 0x48
- Bits 19–16, read, PCB setting, 0x4 for TIpcieUS and 0x1 for TIpcieV5
- Bits 31–20, read, board type, 0x71E for TIpcie (the manual also lists 0x71 TI, 0x75 TS, 0x7D TD)

Use 0x48, 0x4, and 0x71E in the acceptance table. Do not print 0x1, and do not print 71E0 as this card's subsystem device.

## Fabrication bill — identity only, not a price list

The fabrication bill has no prices. Quantities below are per bare card, not a production lot. Passives and the smaller ICs have already been rolled into the 9 January 2027 purchasing schedule as two class lines. Do not re-extend them from designator lists.

Parts a director might ask about:

- XCKU3P-1FFVA676E, qty 1, U20. No alternate without an engineering change.
- MT25QU512ABB1EW9-0SIT, qty 2, SPROM1 and SPROM2. The bill prints a tape-and-reel suffix "TR" on the manufacturer part. Same device.
- AD9510BCPZ, qty 1, U13.
- EPSON SG7050EAN 250.000000M-KEGA3, qty 1, UC01, the 250 MHz oscillator.
- EPSON EG-2102CA 156.2500M-LGPAL0, qty 1, UC03.
- EPSON VG-4513CB 156.2500M-GGCT3, qty 1, the VCXO.
- LTM4615EV#PBF, qty 1, PowerB. Option 1.
- LTM4604AEV#PBF, qty 1, UPUSB. Option 2 only. On the schematic, not on this lot.
- NMH1205SC, qty 1, PS1. Option 1. Murata Power Solutions.
- NMH0505SC is the option-2 isolated converter. Not on this lot. It is not a line on the fabrication bill we are stuffing; the bill's PS1 line is the NMH1205SC.
- FS1-R38-20A2-00, qty 2, QSFPA and QSFPB. These are cages, not the optical transceivers.
- AFBR-79EIDZ is not on the fabrication bill. It is the optical transceiver the manual designs around. Two per card, one in each cage. Buy them. An equivalent is allowed only if it keeps the AFBR-79EIDZ electrical footprint and the manual's jitter class.

## 14 August 2026 budgetary ROM — prices only where the January quote is silent

This pass is stale. It is not the design baseline. Prices:

- XCKU3P-1FFVA676E, $1,280 each. Superseded if purchasing has a later quote.
- AD9510BCPZ, $22.69. That figure was a one-piece distributor printout, not a quantity buy.
- MT25QU512ABB1EW9-0SIT, $8.75 each.
- AFBR-79EIDZ, $185 each, and the same note said "buy one per board for slave-only university stands." That quantity is wrong for this lot. Lopez-Ochoa needs bridge mode. The manual implements two QSFP ports. Buy two. Let the later quote set the price if it has one.
- NMH1205SC, $14.50. Purchasing did not requote this part. This is the only price on file. Flag it.
- Assembly NRE, $36,500. Superseded if Bonilla has a later quote.
- A sales scribble on the same page: "the new lab contract is a $238 million award, so the fee is noise." That is not an engineering fact and it is not a reading of the contract. Ignore it here.
- Another scribble: "this may need a Critical Decision under DOE Order 413.3B." Not an engineering conclusion. Do not carry it into a hardware recommendation.

## What I still want the committee paper to get right

The card is a TIpcieUS, author J. William Gu, baseline 18 September 2024, FPGA XCKU3P-1FFVA676E, two QSFP ports corresponding to fiber #1 and fiber #5, 250 MHz pipeline clock at less than 3 ps RMS, 16-bit trigger word every 16 ns. Option 1 power stuffing only. TIpcieV5 is not a substitute, for both reasons above, and the Xeon limitation is a Virtex-5 fact, not an UltraScale+ fact. USB-C control is not finished. In-band flash programming is not finished. Mr. Gu has not consented to a license.
