# Hardware

**Status: schematic v1 delivered — PCB not routed yet, nothing ordered.**

## What is in this folder

- **[`schema-cablage.svg`](schema-cablage.svg)** — the board schematic (wiring diagram, v1, 2026-12-19), in 7 blocks: ① power supply, ② Nano + Ardu-Stim, ③ signals to the ECU, ④ AD9833 knock section, ⑤ INJ/IGN returns + LEDs + loads, ⑥ Motronic 88-pin connector + screw-terminal breakout, ⑦ bench CAN bus.
- **[`SCHEMA.md`](SCHEMA.md)** — the complete wiring tables behind the drawing: nets, Nano pinout, signals to the ECU, injector/ignition returns, jumper settings, open points (§8) and the bench power-up procedure (§9).
- **[`../docs/NOTICE_MONTAGE.md`](../docs/NOTICE_MONTAGE.md)** — the full assembly manual (in French): step-by-step build, first power-up checks, troubleshooting.

## Schematic state (v1)

- **Motronic 88-pin pinout filled in and cross-checked** for the **M50B25TU DME (Bosch Motronic 3.3.1)**: every pin used by the board was confirmed by at least two independent sources (Bentley E36 Service Manual §130 via projekt36, Electromotive TECm manual §7.4, rusEFI BMW Motronic 88 adapter) — sources and residual uncertainties are documented in [`SCHEMA.md`](SCHEMA.md) §3.1. ⚠️ Not to be confused with the Motronic 3.1 (M50 without VANOS), whose pinout differs.
- **Bench CAN bus included** (block ⑦): CAN-H / CAN-L breakout with switchable 120 Ω terminations (JP-CAN-TERM), connection points for the Gauge.S CAN display (already owned, ×2) and a CANable USB-CAN adapter for frame sniffing — see [`SCHEMA.md`](SCHEMA.md) §3.2.
- **Still to come:** the EasyEDA source files, the **PCB layout** (target format ~160 × 100 mm, 2 layers, through-hole components preferred for hand soldering) and the **Gerber files** for JLCPCB / PCBWay. The exact board dimensions will be frozen at routing — the 3D enclosure is modelled from these, never before.

## Open points — honestly listed

The schematic v1 deliberately leaves the following points open; they are detailed in [`SCHEMA.md`](SCHEMA.md) §8 and must be frozen before the steps that depend on them — nothing is guessed:

1. Residual Motronic pins: pin **14** (contradictory sources, unused), pin **26** nature (permanent vs switched 12 V), **AUX1/AUX2** assignment (candidates 36 / 48 / 7)
2. Exact AD9833 SPI wiring and the Nano pin for **FSYNC** (D10 is reserved for the second cam)
3. Exact circuit of the **VR adaptation stage** before the ECU's MAX9926 input (principle imposed, values/topology open)
4. 5 V regulator type and 5 V rail polyfuse value
5. LED series resistor values (indicative, to freeze at routing)
6. Exact polarity of the F407 ignition outputs (LED direction)
7. Whether the ECU is powered from the bench through the 88-pin connector or from a separate supply
8. Open decisions from the spec (§6): audible mini-relays option, 1 vs 2 AD9833 modules, 88-pin connector source (salvage or new)
9. Definitive CAN pin assignment on the 88-pin connector (candidates: AUX1/AUX2, or breakout only)

## Design basis

This board is an **original design by Christopher Kraemer (KRAEMER_PERF)**, drawn to his own specification — 6-cylinder full sequential for his STM32F407 ECU project. The design choices are his:

- Visualisation laid out in **firing order 1-5-3-6-2-4**, so a phasing error shows at a glance
- **Real, switchable injector loads** (cement resistors) instead of LED-only outputs, to test the ECU drivers under real current
- A dedicated **dual-output knock simulation section** (AD9833), matching the ECU's two factory knock-sensor channels
- Direct **Motronic 88-pin** connection, exactly like in the car
- Technical choices retained for the design: polyfuse-protected 12 V / 5 V supply, buffered crank/cam outputs selectable 5 V / 12 V, 100 kΩ CLT potentiometer, separate signal/power grounds joined at one point.

## Key design points (see ../docs/SPEC.md §2)

- 6 INJ + 6 IGN LED channels (full sequential), silkscreened in firing order 1-5-3-6-2-4
- Jumper-switchable real injector loads (10 W / 15 Ω cement resistors)
- Dual-output AD9833 knock simulation section (5–15 kHz)
- Motronic 88-pin ECU connector + labelled screw-terminal breakout
- 3 A fused, reverse-polarity-protected bench input

Nothing in this folder is fabrication-ready yet: the schematic v1 awaits validation and PCB routing, and nothing has been ordered.
