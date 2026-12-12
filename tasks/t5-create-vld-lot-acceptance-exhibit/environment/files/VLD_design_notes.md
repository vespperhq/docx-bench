# VLD design notes

Campos Inc engineering note EN-VLD-04
Author: Amy Hernandez, Program Manager
48122 Nicholas Lodge, Suite 743, East James, VT 77824
Date: 8 January 2026
Lot supported: KH-VLD-2026-04
Status: architecture, switch convention, and calculation methods

This note explains the machine the lot is built to, and the arithmetic the acceptance exhibit must use. It is not the acceptance specification. Limits, pass/fail rules, cost treatment, and what the January bench log does not prove are in the Jones-Lane statement-of-work excerpt. If this note and that excerpt disagree, the excerpt governs. Do not copy acceptance limits out of memory into this note; they were left out on purpose.

## 1. Reference architecture

The lot is a commercial build of a 6U VME LED driver (VLD) for a lead-tungstate calorimeter of the same channel count as the Jefferson Lab Hall C Neutral Particle Spectrometer. The public description is T. Horn et al., “Scintillating crystals for the Neutral Particle Spectrometer in Hall C at JLab,” arXiv:1911.11577: 1,080 PbWO4 crystals, with gain monitoring and a curing system. A separate Hall C paper, Journal of Physics: Conference Series 587, 012048 (2015), describes in-situ light monitoring at 10 to 20 Hz. That rate is published context. It is not a quantity the January bench log measured, and the exhibit must not report it as a lot result.

Published bleaching studies are also context, not an acceptance duration. Horn et al. describe blue-light curing and cite sample recovery on the order of minutes to a few hours (one cited result restored nearly 90 percent of amplitude within about 200 minutes). The program requirement recorded below is longer than those sample results. Neither the published recovery time nor the program duration was run on this lot.

The reference laboratory build, not this commercial invoice, used twelve production boards and one prototype and cost about $33,000 when its purchase requests were added up. That historical figure is background. It is not the Kirby-Hansen lot price, and it must not appear as the lot invoice.

## 2. Channel map

The detector has 1,080 crystals. They are served by 30 high-voltage LED boards, 36 LEDs on each board. Ten installed VLD boards cover those LEDs, 108 channels on each board, using the three front-panel connectors (36 channels each). Two further production boards are spares. Spares do not add crystals. Twelve production boards times 108 is not the detector channel count.

The printed-circuit board can also drive 72 channels on two onboard connectors, 180 channels in all, if those connectors are cabled out through the front-panel opening. This lot does not use the onboard connectors. Do not add 72 channels to the delivered count, and do not describe the lot as a 180-channel delivery.

Each VLD is a VME slave. It is built as a single-width 6U by 160 mm module for a VME64x payload slot and for a standard VME64 slot other than slot 1. Geographic addressing is a VME64x feature under ANSI/VITA 1.1-1997 (VME64 Extensions), not under the base ANSI/VITA 1-1994 VME64 standard. VITA’s public FAQ confirms that geographic addressing uses the 160-pin connector. It does not publish a GA polarity table. Do not invent one. Use only the project switch convention in section 7, and use the statement-of-work excerpt for which convention is the acceptance setting.

## 3. LED and the two operating modes

The lamp is a Nichia NSPB500AS, a discontinued 5 mm round blue LED. Nichia specification NSPB500AS-E(2156), still posted by Nichia, is the citation the exhibit must use. Do not substitute a distributor paraphrase.

- Typical forward voltage is 3.2 V at 20 mA and 25 °C. The forward-voltage rank spans 2.6 V to 3.5 V. 3.5 V is the top of that rank, not a typical value and not an absolute-maximum voltage rating.
- Absolute maximum continuous forward current is 35 mA at 25 °C ambient.
- Absolute maximum pulse forward current is 110 mA, and only if pulse width is at most 10 ms and duty cycle is at most 10 percent. Those conditions do not authorize continuous 110 mA operation.

The exhibit must say that the design bleach current sits on that absolute maximum, not below it with margin, and that Nichia lists the part as discontinued (production ended). Discontinuation is a procurement risk. It is not, by itself, an electrical fail of a board in this lot.

Two modes:

- Calibration pulse. Any one of the 108 front-panel channels can be pulsed. The design can reach 110 mA peak. Pulse width in the design is adjustable from about 10 ns to about a microsecond, which is inside the 10 ms datasheet pulse-width condition. The January log does not record duty cycle, so the exhibit must not claim that the 10 percent duty condition, or the 110 mA pulse rating, was verified.
- Bleaching. Continuous current up to 35 mA per LED, to clear radiation-induced absorption. Channels are powered in groups of 36, one adjustable LDO per connector. The program requirement is 48 to 72 hours continuous. The January log is a current measurement, not a timed endurance run.

Exact currents the exhibit must calculate, and must not replace with the planning language:

- Detector bleach current equals the LED count times 35 mA. Report it in amperes to two decimal places.
- Front-panel bleach current of one VLD equals 108 times 35 mA. Report it in amperes to two decimal places.

The reference build called the system current “about 40 A” and the per-board current “about 4 A.” Those phrases are rounded planning language. Label them as such. They are not measured lot currents, and they are not a substitute for the exact product.

A published 0 to 100 mA sweep on 940/950 nm infrared prototype LEDs in the Horn paper is not a rating for this blue LED. Do not cite it as the NSPB500AS current limit.

## 4. Coupling and the bleach path

DC coupling was selected. AC coupling through 0.1 µF cannot carry a bleaching current. The calibration pulse is back-terminated with a 20 ohm series resistor. That 20 ohm resistor is not the bleach limiter.

Bleach current comes from an adjustable LDO fed by +5 V. Each connector has its own regulator. The regulator output feeds 36 channels, each through an isolation diode and a 30 ohm current-limiting resistor. The LED cathode is at common ground; the anode is driven. Cable return is chassis common. It is not a second conductor in the drive-drop calculation.

The FPGA sets the regulator with BLCH_D(2:0). The acceptance code and the first-article output voltage at that code are in the Kirby-Hansen workbook, cable sheet. Use that measured voltage. Do not reconstruct Vout from a resistor divider.

## 5. Power

From the VME P1 backplane, each board is fused at:

- +5 V at 6 A
- +12 V at 1 A
- −12 V at 1 A

On-board converters make +3.3 V, +2.5 V, +1.8 V, +1.2 V, and +1.0 V. Bleach LDOs are fed from +5 V. Forced-air cooling is the usual 6U crate practice. Parts are commercial temperature grade, 0 °C to 75 °C minimum.

The fuse ratings above are design ratings. They are not the acceptance ceilings. The statement-of-work excerpt tightens some of them and leaves others as idle-current windows. Apply the excerpt. In particular, do not treat “under the 6 A fuse” as a pass if the excerpt sets a lower ceiling on +5 V full-bleach current.

## 6. Logic, clock, and identity

The controller is a Xilinx Artix-7 XC7A200T in the FFG1156 package, the same device family used on the reference VETROC board. AMD/Xilinx DS180 lists 215,360 logic cells and 33,650 CLB slices for the XC7A200T. UG475 describes FFG1156 as a 35 mm by 35 mm BGA at 1.0 mm pitch. Two Micron N25Q256 flash devices are fitted; a switch selects which image loads. Remote recovery uses a discrete VME-to-JTAG engine with user address modifiers 0x19, 0x1A, 0x1D, and 0x1E. That engine is not part of the January acceptance log.

Board-type field, register 0x00000 bits 31–24, reads 0x1D on a VLD. The test log records that byte in `board_type_hex`.

Clock source is register 0x002C bit 0: 0 is the on-board oscillator, 1 is the external LEMO input. The log column `clock_source_readback` is that bit. Trigger-source register 0x0020 is not a logged acceptance column on this lot.

Front-panel LEMO functions: clock input, trigger input, bleach active output, trigger output. The clock and trigger receivers are a TI SN65LVDS348 with a switchable threshold (section 7).

NIM levels are DOE/ER-0457T, Standard NIM Instrumentation System, May 1990, section 5.9.3. Logic 1 output is −14 to −18 mA into 50 ohms. Logic 0 output is −1 to +1 mA into 50 ohms. A receiver must recognize logic 1 from −1.8 V to −0.6 V and logic 0 from −0.2 V to +1.0 V. The familiar −0.8 V / −16 mA figure is the midpoint of the logic-1 current window, not a second specification. The standard does not prescribe −0.4 V as a universal switching threshold. The board’s NIM switch position sets Vref near −0.4 V, which sits between those guaranteed regions. The exhibit may say that. It must not say that DOE/ER-0457T requires a −0.4 V threshold.

## 7. Switches

Pull-ups are to +3.3 V. OFF is high (1). ON is low (0).

SGA, bits 1 to 5. On a crate without geographic address, these bits are the inverted geographic address. Project example, slot 5 only: slot 5 is binary 00101, inverted 11010, so bits 1 to 5 are OFF, OFF, ON, OFF, ON. On a VME64x crate the geographic address comes from the backplane, and these five bits are set high (OFF, pattern 11111). The January lot was run for a VME64x shipment. Which of those two settings is the acceptance setting is stated in the excerpt, not by this example.

S2, bits 1 to 5, are the A24 address match A[23:19] on a non-64x crate. Slot 5 example: ON, ON, OFF, ON, OFF, which is 00101. On a VME64x crate those bits do not select the address. S2 bit 8 selects the clock source at power-up (0 oscillator, 1 external) and can be overwritten by register 0x002C. The logged readback governs; the switch photograph was not kept.

SWIN sets receiver Vref. Middle, about −0.4 V, NIM. Left, about +1.5 V, TTL. Right, about −1.2 V, ECL. The log does not record SWIN. Do not invent a SWIN result.

The test-log field `sga_bits_1to5` is five characters, bit 1 on the left through bit 5 on the right, 1 = high = OFF.

## 8. Registers read on this lot

Only the following identity and control facts are needed in the exhibit, and only as the configuration the bench actually used. Do not paste the full programming manual.

| Offset | What the bench used |
| --- | --- |
| 0x00000 bits 31–24 | Board type. A VLD reads 0x1D. |
| 0x002C bit 0 | Clock source readback. 1 means external LEMO clock. |
| 0x0040, 0x0048, 0x0050 | Front-panel connectors 1, 2, and 3. Bleach enable and BLCH_D live in these registers. The log records the resulting connector current, not the raw word. |
| 0x0068 | Bleach timer. Bit 31–28 = 0xB enables the timer. Bits 27–0 count in steps of 20 ns × 1024 × 1024, about 21 ms. The log does not contain a timer reading. |

Pulse shape is loaded at 0x006C. The acceptance waveform plotted in the exhibit is the capture file, not a re-measurement of rise time or width.

## 9. Cable-headroom method

Use this method exactly. The excerpt states whether the resulting headroom passes.

headroom = Vout − (I × R_limiter) − (I × R_per_m × L) − Vf

- Vout is the first-article LDO output on the workbook cable sheet, at the acceptance BLCH_D code on that sheet.
- I is 0.035 A, the continuous bleach current per LED in section 3.
- R_limiter is 30 ohm, the bleach resistor in section 4. Do not use the 20 ohm pulse back-termination.
- R_per_m and L are the measured drive-conductor resistance and the as-built length on the workbook cable sheet. Do not use the 50 m planning maximum stated in the reference build (ribbon runs “about 50 (max) meters”).
- Vf is 3.2 V, the Nichia typical forward voltage at 20 mA and 25 °C. Do not use 3.5 V. Do not scale Vf from 20 mA to 35 mA. The datasheet does not give a 35 mA forward voltage, and this note does not authorize an extrapolation.
- Do not double the cable term. The return is chassis common and is not in the drive conductor.
- Report headroom in volts to three decimal places, half up.

A negative headroom, or a headroom under the excerpt’s floor, is a lot-level result. It is independent of how many boards pass the electrical table.

## 10. How to read the bench files

`production_test_log.csv` columns:

- `serial`, `lot_class` (`production` or `prototype`), `test_date` (ISO-8601)
- `slot` — crate slot during the test. Not an acceptance encoding unless the excerpt says so.
- `sga_bits_1to5` — see section 7
- `clock_source_readback` — register 0x002C bit 0
- `board_type_hex` — register 0x00000 bits 31–24, hexadecimal, no prefix
- `plus5_full_bleach_A` — +5 V rail current with the three front-panel connectors in bleach
- `plus12_idle_A`, `minus12_idle_A` — idle currents. The −12 V column is signed
- `rise_10_90_ns`, `pulse_width_50_ns` — measured on the acceptance pulse. Do not re-derive these from the capture file
- `conn1_bleach_A`, `conn2_bleach_A`, `conn3_bleach_A` — front-panel connector currents
- `dead_channels` — channels that did not light
- `operator` — A. Hernandez

If a serial appears on more than one row, the statement-of-work excerpt says which row to keep. Do not average a retest with an earlier row.

`pulse_capture.csv` is `time_ns` and `voltage_V` for the waveform figure only. It is one reference capture, not a per-board record.

The prototype serial is in the log so the bench record is complete. Whether it enters the lot mean, the pass count, the charts, or the cost denominator is decided by the excerpt. The class column is the discriminator. Do not infer class from the serial prefix alone if the class column is present; the class column is authoritative, and on this file it matches the VH-P prefix.

## 11. Workmanship and what was not measured

The buyer’s procurement class is in the excerpt. IPC-A-610 is an assembly acceptability standard; IPC-6012 is the rigid-board performance specification. They are not interchangeable. IPC J-STD-001 states that the user defines the product class. Class 2 is dedicated-service commercial product: extended life is required, uninterrupted service is desired but not critical. Class 3 is high-performance or harsh-environment product, where downtime cannot be tolerated. “Commercial” does not by itself select Class 3.

The January log has no workmanship defects table. Inspection labor on the invoice is time, not an acceptability certificate. The exhibit must not report a Class 2 or Class 3 inspection pass.

Also not in the log, and therefore not demonstrated: a 48 to 72 hour bleach, duty cycle of the calibration pulse, SWIN position, and the 10 to 20 Hz published monitoring rate.

## 12. Citations the exhibit has to carry

Carry these, and do not upgrade them past the sentences above.

1. Horn et al., arXiv:1911.11577 — 1,080 PbWO4 crystals; blue-light curing is published context, not a lot measurement.
2. Nichia NSPB500AS-E(2156) — 3.2 V typical at 20 mA; absolute maximum continuous current 35 mA; pulse 110 mA only within the stated width and duty limits; part discontinued.
3. ANSI/VITA 1-1994 (VME64) and ANSI/VITA 1.1-1997 (VME64x). Geographic addressing is a VME64x feature. No public VITA polarity table is cited here.
4. DOE/ER-0457T section 5.9.3 — NIM windows as stated in section 6. The −0.4 V figure is the board Vref, not a DOE-prescribed threshold.
5. AMD/Xilinx DS180 — XC7A200T, 215,360 logic cells. Package FFG1156 per UG475.
6. IPC class — the buyer’s excerpt names the class. Do not report an inspection result the log does not contain.

## 13. What this note does not decide

It does not state the pass/fail ceilings, the retest rule, the prototype’s exclusion, the cable-check floor, the cost rules, or the lot disposition. Those are in the Jones-Lane excerpt and, for money and as-built cable inputs, the Kirby-Hansen workbook. Compute the exhibit from those files plus this note. Do not back-solve a number that is not written down.
