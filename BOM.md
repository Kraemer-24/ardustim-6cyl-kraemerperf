# Bill of Materials — ArduStim 6-Cylinder Full Sequential

Prices observed on AliExpress on 2026-12-18. **Nothing has been ordered** — the selection below is a prepared cart, awaiting an explicit go-ahead.

## 0. Already in workshop stock / already owned — do NOT buy

Confirmed by KRAEMER_PERF on 2026-12-19:

| Item | Status | Role in the project |
|---|---|---|
| **LEDs** (workshop stock) | ✅ In stock | 12 INJ/IGN channels + pump, idle, check, spare outputs |
| **Resistors** (workshop stock) | ✅ In stock | LED series resistors, attenuators, misc. |
| **ESP32 boards** (workshop stock) | ✅ In stock (reserve) | **Not used in the v1 design** — kept in reserve; the simulator core is the Arduino Nano (cart §1) |
| **Gauge.S (Sorek) CAN display ×2** | ✅ Already owned (×2) | Bench CAN display: live "CAN dashboard" data from the ECU, raw CAN traffic logging on SD card, WiFi dashboard from a phone — see hardware/SCHEMA.md §3.2 |
| Bench power supply (current-limited) | ✅ In workshop | 12 V bench input |
| PETG / ASA filament | ✅ Workshop stock | Enclosure (see enclosure/README.md) |

The LED kit and resistor kit in the cart (§1) remain useful as top-up stock, but the workshop stock already covers the build's needs for these two lines.

## 1. Already selected (AliExpress cart, checked total: 125,93 € — NOT ordered)

| Item | Price observed | Role in the project |
|---|---|---|
| Arduino Nano USB-C | 4,89 € | Ardu-Stim core (crank D8, cam D9) |
| CJMCU-9833 AD9833 DDS module | 10,89 € (+3,06 € shipping) | Knock simulation section, 5–15 kHz sine |
| Type-K thermocouple simulator | 24,19 € | Testing the ECU's 6 EGT inputs (millivolts) |
| FNIRSI DSO510 oscilloscope | 42,59 € | Validation of every signal |
| USB-CAN CANable | 10,89 € | Checking CAN dashboard frames / knock data — **in the AliExpress cart, NOT ordered** |
| Cement resistors 10 W 15 Ω ×10 | 4,29 € | Real loads for the 6 injector outputs |
| WH148 potentiometers 10 kΩ ×10 | 2,99 € | TPS, MAP, IAT, O2, RPM, spares |
| 5 mm LED kit (100 pcs) | 2,30 € | 12 INJ/IGN channels + pump, check, spares |
| Metal-film resistor kit 300 pcs | 2,59 € | LED resistors, attenuators, misc. |
| Mini-K thermocouple connectors | 8,18 € (2 sets) | EGT simulator ↔ ECU hookup |
| MB-102 breadboard + Dupont wires | 4,59 € | Prototyping before the final PCB |
| Blade fuses 3 A ×10 | 1,44 € | 12 V input protection |
| Alligator-clip test leads ×10 | 4,39 € | Bench ↔ harness hookup during tests |
| **Total selected** | **125,93 €** | |

⚠️ **Known gap:** the fuse holder was removed from the cart during the 2026-12-18 cleanup. It must be re-added (a few euros) or the fuse wired in-line on the bench power cable.

## 2. To be added (not yet in the cart)

| Item | Estimate | Note |
|---|---|---|
| Fabricated PCB (×5) at JLCPCB or PCBWay | see §3 | The main item of the project |
| Screw terminals 2-pin, 5.00 mm pitch (Phoenix MKDS type) | ~3–6 € per lot | Power + CAN blocks J1 / JCAN1 / JCAN2 (unchanged) |
| Push-in spring terminal blocks, 3-position, 3.5 mm pitch — **Phoenix Contact PT 1,5/ 3-3,5-H** ×11 | ~1–2 € each, ~11–22 € for 11 (estimate, to verify) | **JB1–JB11 breakout blocks** on the PCB (footprint `TerminalBlock_Phoenix_PT-1,5-3-3.5-H_1x03_P3.50mm_Horizontal`) — tool-free rewiring between M50 / M52 pinouts; lever-type equivalents (e.g. WAGO 250 series, 3.5 mm) fit the same pads if preferred |
| Female Motronic 88-pin connector | salvage or ~15–30 € | Breaker / donor harness / new — price varies a lot, verify before buying |
| 100 kΩ potentiometer (CLT) | ~1–2 € | If not already in workshop stock |
| Mini 5 V relays ×2–4 (optional "audible" option) | ~3–5 € | Only if the relay option is chosen |
| 2nd AD9833 module (optional, 2 simultaneous knock channels) | ~11 € | Only if that option is chosen |
| Switches / jumpers / standoffs / enclosure hardware | ~3–5 € | Load switching, PCB mounting |
| PETG or ASA filament for the enclosure | workshop stock | See enclosure/README.md |
| **Subtotal additions (excl. PCB and 88-pin connector)** | **~20–40 €** | |

## 3. PCB fabrication cost (indicative ranges — to be confirmed by an online quote)

For a 2-layer PCB of roughly 160 × 100 mm (target format), quantity 5, standard finish:

- **JLCPCB:** typically 5–15 € for the 5 boards, economy shipping ~8–15 € → **~15–30 € delivered**
- **PCBWay:** typically slightly higher, **~20–40 € delivered** for the same configuration

These are realistic market ranges, **not verified prices**: the exact price depends on the final dimensions, options (colour, thickness) and shipping method. The quote will be generated once the routing is frozen. No assembly service (PCBA) is planned: hand soldering at the workshop, through-hole components preferred.

## 4. Total project budget (recap)

- Already selected on AliExpress: **125,93 €** (not ordered)
- Fabricated PCB, delivered: **~15–40 €**
- Small additions (terminals incl. the 11 push-in breakout blocks, hardware, 100 kΩ CLT pot…): **~20–40 €**
- 88-pin connector: **0 € (salvaged) to ~30 €**
- **Project total: ~160–235 €** depending on options, excluding the optional relays / 2nd AD9833
