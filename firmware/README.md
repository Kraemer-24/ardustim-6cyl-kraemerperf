# Firmware

**Status: notes only.** The firmware itself is **not** developed or redistributed here — this project uses the official Ardu-Stim firmware as-is.

## Firmware used

- **Ardu-Stim** by David Andruczyk, maintained by the Speeduino project:
  https://github.com/speeduino/Ardu-Stim
- Runs on the **Arduino Nano** (USB-C version selected in the BOM). It can be flashed directly from the official Ardu-Stim PC interface (Windows / Mac / Linux).

## Settings for this project

- **Wheel pattern:** 60-2 (BMW M50 crank wheel)
- **Pin D8** → crank signal
- **Pin D9** → cam signal (one pulse per cycle) — mandatory: without a cam signal the ECU stays in semi-sequential mode
- **Pin D10** → free / reserved (second cam pattern)
- **RPM control:** potentiometer on A0, or fixed / sweep values from the PC interface

## Critical notes

- The Ardu-Stim crank/cam outputs are **5 V square waves**. The target ECU reads its crank sensor through a VR conditioner (MAX9926) that expects an AC differential signal: an adaptation stage is required between the Nano and the ECU input (see ../docs/SPEC.md §2.1). Validate waveform and levels on an oscilloscope before connecting the ECU.
- Keep the Nano's USB accessible in the enclosure: reflashing and the PC interface are part of normal bench use.
- Any firmware change made during the build (pattern tweaks, RPM limits) will be documented in this folder as plain notes — the firmware source itself stays in the upstream repository, under its own licence.
