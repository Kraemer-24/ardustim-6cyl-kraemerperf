# Hardware

**Status: schematic v1 + PCB v1 routed (2026-12-19), Gerber exported — nothing ordered. Human checks listed in the PCB v1 section below are required before fabrication.**

## What is in this folder

- **[`schema-cablage.svg`](schema-cablage.svg)** — the board schematic (wiring diagram, v1, 2026-12-19), in 7 blocks: ① power supply, ② Nano + Ardu-Stim, ③ signals to the ECU, ④ AD9833 knock section, ⑤ INJ/IGN returns + LEDs + loads, ⑥ Motronic 88-pin connector + spring-terminal breakout, ⑦ bench CAN bus.
- **[`SCHEMA.md`](SCHEMA.md)** — the complete wiring tables behind the drawing: nets, Nano pinout, signals to the ECU, injector/ignition returns, jumper settings, open points (§8) and the bench power-up procedure (§9).
- **[`../docs/NOTICE_MONTAGE.md`](../docs/NOTICE_MONTAGE.md)** — the full assembly manual (in French): step-by-step build, first power-up checks, troubleshooting.
- **[`kicad/`](kicad/)** — the KiCad 7 project (schematic + routed PCB + custom `KP` symbol/footprint libraries).
- **[`gerber/ardustim-kraemerperf-gerber.zip`](gerber/ardustim-kraemerperf-gerber.zip)** — Gerber set + Excellon drill file, ready to upload to JLCPCB.
- **[`apercu-carte.png`](apercu-carte.png)** — top-view render of the routed board.

## PCB v1 (2026-12-19)

- **Board:** 160 × 100 mm, 2 layers, through-hole throughout (hand soldering). 103 components, 76 nets, 35 vias.
- **Fabrication parameters retained:** 2 layers, **1.6 mm**, **black solder mask**, **HASL** finish, **quantity 5**.
- **Routing:** KiCad 7 + Freerouting; power nets (+12 V / +5 V / GND_PWR / injector returns) widened selectively up to 1.0 mm, pre-routed 2.0 mm power buses. Grounds `GND_SIG` / `GND_PWR` kept separate, joined at a single star point (NT1) as specified.
- **Verification (custom DRC on the KiCad geometry engine — KiCad 7.0 has no CLI DRC):** **0 shorts, 0 unconnected nets, 0 edge-clearance violations**; minimum measured clearance 0.20 mm (design rule 0.2 mm; the two tightest spots are at potentiometer mounting lugs, exactly 0.20 mm).
- **Update 2026-12-19 — breakout blocks are now push-in spring terminals:** JB1–JB11 use the footprint `TerminalBlock_Phoenix:TerminalBlock_Phoenix_PT-1,5-3-3.5-H_1x03_P3.50mm_Horizontal` (**Phoenix Contact PT 1,5 push-in spring**, 3 positions, 3.5 mm pitch) instead of the previous 4Ucon screw blocks. The PT pads coincide **exactly** with the old footprint (same pad positions, 2.4 mm pads, 1.2 mm drills), so **no track was moved or re-routed**; the board was re-verified after the swap (**0 shorts, 0 unconnected, min clearance 0.20 mm** — unchanged) and the Gerber set + preview were regenerated. Why: the 88-pin harness plug is a wired (crimp) connector whose wires land on JB1–JB11; spring clamps let that wiring be **rearranged in minutes, without tools or soldering**, when switching between ECU pinouts — **M50 (Bosch Motronic 3.3.1) vs M52 (Siemens MS41): same 88-pin plug, different pinout**. The power/CAN screw blocks (J1, JCAN1, JCAN2 — Phoenix MKDS) are unchanged. Note: the PT body is ≈ 0.9 mm deeper toward the board centre than the old screw block (courtyard), with no new overlap (one pre-existing courtyard overlap, MH1/JB1, actually disappeared).
- **Open points of SCHEMA §8 frozen for this v1 (choices, not guesses):** 5 V regulator = **LM7805 (TO-220)**; LED series resistors = **470 Ω** (IGN channels) / **1 kΩ** (INJ + aux channels, 12 V rail); AD9833 **FSYNC → Nano D7**, SPI on D11/D13; **CAN on terminal block only** (no 88-pin assignment); **AUX1 → pin 36** (EVAP purge), **AUX2 → pin 48** (A/C relay) — the two candidate pins from SCHEMA §3.1; crank/cam buffers = 2N7000 open-drain with pull-ups to the JP-LVL rail (5 V default).
- ⚠️ **Before ordering — human checks:** (1) the Motronic 88 footprint is a **2×44 / 2.54 mm placeholder geometry** — measure the real connector before fabrication; (2) 2N7000 pin order (assumed S-G-D) and IGN LED polarity (SCHEMA §8.6) to confirm on the bench; (3) several courtyard boxes overlap in dense areas (cement resistors vs LEDs/jumpers, CAN parts vs potentiometers, DPWR LED vs mounting hole MH4) — parts are not shorted, but mechanical fit must be checked at assembly; (4) the VR adaptation stage is **not** on this board (test points / breakout only), as per SCHEMA §3.

## Schematic state (v1)

- **Motronic 88-pin pinout filled in and cross-checked** for the **M50B25TU DME (Bosch Motronic 3.3.1)**: every pin used by the board was confirmed by at least two independent sources (Bentley E36 Service Manual §130 via projekt36, Electromotive TECm manual §7.4, rusEFI BMW Motronic 88 adapter) — sources and residual uncertainties are documented in [`SCHEMA.md`](SCHEMA.md) §3.1. ⚠️ Not to be confused with the Motronic 3.1 (M50 without VANOS), whose pinout differs.
- **Bench CAN bus included** (block ⑦): CAN-H / CAN-L breakout with switchable 120 Ω terminations (JP-CAN-TERM), connection points for any CAN dashboard display of the user's choice (Speeduino CAN dashboard format) and a CANable USB-CAN adapter for frame sniffing — see [`SCHEMA.md`](SCHEMA.md) §3.2.
- **Still to come:** the EasyEDA source files. The **PCB layout** (160 × 100 mm, 2 layers, through-hole) and the **Gerber files** for JLCPCB are delivered — see the PCB v1 section below. The 3D enclosure can now be modelled from the frozen board dimensions.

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

This board is an **original design by KRAEMER_PERF**, drawn to his own specification — 6-cylinder full sequential for his STM32F407 ECU project. The design choices are his:

- Visualisation laid out in **firing order 1-5-3-6-2-4**, so a phasing error shows at a glance
- **Real, switchable injector loads** (cement resistors) instead of LED-only outputs, to test the ECU drivers under real current
- A dedicated **dual-output knock simulation section** (AD9833), matching the ECU's two factory knock-sensor channels
- Direct **Motronic 88-pin** connection, exactly like in the car
- Technical choices retained for the design: polyfuse-protected 12 V / 5 V supply, buffered crank/cam outputs selectable 5 V / 12 V, 100 kΩ CLT potentiometer, separate signal/power grounds joined at one point.

## Key design points (see ../docs/SPEC.md §2)

- 6 INJ + 6 IGN LED channels (full sequential), silkscreened in firing order 1-5-3-6-2-4
- Jumper-switchable real injector loads (10 W / 15 Ω cement resistors)
- Dual-output AD9833 knock simulation section (5–15 kHz)
- Motronic 88-pin ECU connector + labelled push-in spring-terminal breakout (JB1–JB11, reconfigurable M50/M52)
- 3 A fused, reverse-polarity-protected bench input

The PCB v1 Gerber set is exported and passed the geometry checks above, but it is **not** fabrication-released until the human checks in the PCB v1 section are done (the Motronic 88 footprint geometry is the blocking one). Nothing has been ordered.
