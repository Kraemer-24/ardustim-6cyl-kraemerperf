# Hardware

**Status: to come.** No schematic or PCB has been routed yet — this folder is a placeholder for the design files.

## What will live here

- The **schematic** of the simulator board, created in EasyEDA (source files + PDF export).
- The **PCB layout** (target format ~160 × 100 mm, 2 layers, through-hole components preferred for hand soldering) and the **Gerber files** used for fabrication at JLCPCB / PCBWay.
- The exact board dimensions, once measured/frozen — the 3D enclosure is modelled from these, never before.

## Design basis

This board is an **original design by Christopher Kraemer (KRAEMER_PERF)**, drawn in EasyEDA to his own specification — 6-cylinder full sequential for his STM32F407 ECU project. The design choices are his:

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

Nothing in this folder is fabrication-ready yet, and nothing has been ordered.
