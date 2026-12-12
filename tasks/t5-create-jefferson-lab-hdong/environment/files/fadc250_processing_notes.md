# Processing notes — FADC250 Version 2 ADC FPGA

Hai Dong, Physics Division, Fast Electronics Group, Jefferson Lab.
Annotation, 6 November 2026, Samantha Hartman, Matthews-Mason: paragraphs marked OBSOLETE are dead. Albert's email outranks this file where they disagree. This is a notebook, not the customer note.

## Scope

The ADC FPGA on the FADC250 Version 2 board takes 12-bit samples at 250 MHz from sixteen AD9230 converters. It runs the selected readout algorithm on each channel, forms an acceptance pulse (hit bit) per channel, and adds pedestal-subtracted samples into an all-channel energy sum while the trigger-path gate is open. Readout words go to the control FPGA for the VME host. The energy sum and the hit bits leave toward the crate trigger processor. Hit-bit coincidence logic lives in the separate hit-sum FPGA and is outside this note.

The module is a VXS payload. This notebook does not describe the switch-slot board, the VME slave address map, or Hall D physics. Sample period is 4.0 ns. Sample count equals time in nanoseconds divided by 4.0. Do not use a 5 ns or 8 ns sample.

OBSOLETE — the 2012 excerpt still says eight channels at 200 MSPS. Ignore it.

## Resets

- Hard reset clears everything except the time stamp and the ADC integrated circuit.
- Soft reset clears everything except the time stamp, the registers, and the ADC integrated circuit.
- Sync resets only the time stamp, unless Sync Disable is set.
- The ADC integrated circuit is reset by CONFIG4 bit 4, not by Sync.
- Sync Disable is CONFIG3 bit 15. When that bit is 1, Sync does not reset the FIFO that captures the ADC stream.

## Modes

All modes can emit block header (type 0), block trailer (type 1), event header (type 2), trigger time (type 3), optional scaler (type 12), data-not-valid (type 14), and filler (type 15). The worked example does not need those extra types.

- Mode 0. Raw samples inside the trigger window are read back. No threshold cut.
- Mode 1. For each pulse that crosses the per-channel TET, the readout ships samples around the crossing and a pulse time. Readout NSB maximum is 512. Readout NSA maximum is 512. Readout NSB minimum is 2. Readout NSA minimum is 3 in Mode 0 and Mode 1.
- Mode 2. Integral of the samples from NSB through NSA, plus time, when the sample exceeds TET. Readout NSA minimum is 6.
- Mode 3. TDC. Reports the time VMID occurred, plus Vmin and Vpeak, when samples exceed TET. Fine time is below.
- Mode 6. Run Mode 2, then Mode 3. If the TDC condition is met, report the TDC time; otherwise report the Mode 2 time. Not the spare-crate baseline.
- Mode 7. For each trigger, run Mode 0 and then Mode 3. CONFIG1 bits 2-0 = 111. The applicable readout NSA minimum is the Mode 0 minimum of 3, not the Mode 2 minimum of 6. Mode 3 uses that same minimum of 3 on this release.

Historically the group recommended modes 1, 2, 3, and 7. Which of those is the spare-crate baseline is Albert's call, not this notebook.

Pulse-mode sample set, for Mode 1 only: sample numbers from MAX(TC - NSB, 1) through MIN(TC + NSA - 1, NW). TC is the crossing sample. NW is the window length in samples. Do not apply that extraction to the Mode 7 window-raw width.

The pulse-mode odd/even NSA expansion (report one extra sample when NSA is odd, and two extra when NSA is even) applies only to pulse-mode sample lists. It does not change the Mode 7 raw window.

## Trigger path

Each channel delays the incoming sample by the trigger-path NSB. SampleSN is that delayed sample minus the channel pedestal. The compare that opens the gate uses the undelayed sample against the common trigger-path threshold (CONFIG3 bits 11-0), not against the per-channel TET. While the gate is open, SampleSN is presented to the all-channel sum. The counter runs to trigger-path NSB + trigger-path NSA, and the sum input is then forced to zero. A second crossing while the counter is running restarts the counter. One extra sample is inserted by the pipeline, so the trigger-path output length is trigger-path NSB + trigger-path NSA + 1.

The sum of trigger-path NSB and trigger-path NSA must be less than 63. State the sum and whether the accepted pair passes. Do not adopt a pair that only ties 63.

Hit bits are formed after pedestal subtraction. That has been true since 0x090F.

OBSOLETE SENTENCE, do not apply: Test On is bit 6 of the configuration register.

Playback/test enable is CONFIG1 bit 7. Bit 6 is reserved and is written 0. The programmable pulse-generator memory is written at the test-waveform register. AUX_IO(1) is the playback strobe. That path stays off for the checkout.

## Buffer formulas

Secondary buffer depth is 2016 addresses. In both formulas, PTW is the programmed sample count, not nanoseconds and not the even reported width. Overhead is 8.

PTW MAX BUF = INT(2016 / (PTW + 8))

PTW DAT BUF LAST ADR = PTW MAX BUF * (PTW + 8) - 1

INT truncates toward zero. Show both results for the accepted window, and show the programmed count and the reported count separately.

OBSOLETE PARAGRAPH, do not apply: PTW MAX BUF = INT(2016 / (PTW + 8) * 250000000) with PTW in nanoseconds, and last address = PTW MAX BUF * (PTW + 6) - 1. That is the 2012 excerpt. It is wrong.

The 8 microsecond figure in the old timing sketch is the processing-overhead specification for the successive-trigger case. It is not the latency programmed into PL. The path must accept 100 consecutive triggers with no loss of the time lines. If overflow means a trigger cannot be processed, the VME FPGA is told there is no data for that trigger.

## Health conversions

Use these. The 2012 excerpt divides the raw 16-bit word by 65536 and skips the shift. That is wrong.

Temperature in degrees Celsius = ((DieTemp shifted right by 6) * 503.975 / 1024) - 273.15

VCCINT in volts = ((Vint shifted right by 6) / 1024) * 3

Raw words are on the Health_Readback sheet. Report Celsius to two decimal places and volts to three decimal places, half-up, as Albert specified.

## Host word layout (32-bit)

Do not use the old 36-bit nibble cartoons. The host word is 32 bits. The event trailer constant is on the Worked_Example sheet. Do not invent an integral word for a Mode 7 example.

Event header, type 2. Bit 31 = 1. Bits 30-27 = 2. Bits 26-0 = trigger number.

Trigger-time word 1, type 3. Bit 31 = 1. Bits 30-27 = 3. Bits 26-24 = 0. Bits 23-0 = timestamp bits 47-24.

Trigger-time word 2. Bit 31 = 0. Bits 30-24 = 0. Bits 23-0 = timestamp bits 23-0.

Window-raw header, type 4. Bit 31 = 1. Bits 30-27 = 4. Bits 26-23 = channel. Bits 22-12 = 0. Bits 11-0 = reported window width in samples (the even count, not the odd programmed register value).

Pulse time, type 8. Bit 31 = 1. Bits 30-27 = 8. Bits 26-23 = channel. Bits 22-21 = pulse number. Bits 20-19 = quality factor. Bits 18-16 = 0. Bits 15-6 = coarse time. Bits 5-0 = fine time.

Vmin/Vpeak, type 10. Bit 31 = 1. Bits 30-27 = 10. Bits 26-23 = channel. Bits 22-21 = pulse number. Bits 20-12 = Vmin. Bits 11-0 = Vpeak.

Fine time: TF = 64 * (VMID - V(N1)) / (V(N1+1) - V(N1)), with V(N1) less than or equal to VMID, and VMID less than V(N1+1). The divider truncates toward zero. TF is the low 6 bits of that integer. Do not round a fractional result up.

Inputs for the one worked event, including the channel-5 raw sample used to show pedestal subtraction, are on the Worked_Example sheet. Pedestal and TET for that channel are on Pedestal_TET. Subtract the pedestal. Compare the result with that channel's TET only to say whether the readout path would have accepted the sample. The trigger-path gate does not use TET.

## Principal blocks

Keep the names. Do not redraw the old ASCII figures.

- ADC_PROC_TOP
- PlayBack_WV_Ver2
- Data_Buffer_AllCh_Ver2_TOP
- Processing_All_Ver2_Top
- Hit_Bit_All_ver2_Top

The VME FPGA interface is a separate block on the same board. It is the host side of the control bus, not one of the five blocks above.

## What the customer note still has to compute

I have not packed CONFIG1, CONFIG2, CONFIG3, PTW, PL, NSB, or NSA. I have not run the buffer formulas, the health conversions, the fine-time divider, or the utilization percentages. The build log has used and available counts only. Slack is not in the log.
