# ArduStim 6-Cylinder Full Sequential — by KRAEMER_PERF

**Author:** KRAEMER_PERF

> ## ⚠️ PROJET EN COURS DE DÉVELOPPEMENT — RIEN N'EST TERMINÉ
>
> **Aucune partie de ce projet n'est finie, fabriquée ni validée à ce jour.**
> - Schéma de câblage v1 : prêt, non testé en réel
> - PCB v1 : routé, **non fabriqué, non testé** (empreinte connecteur 88 provisoire)
> - Version ESP32 + écran OLED : en conception
> - Firmware : non porté, non écrit pour la v2
> - Composants : sélectionnés, **rien n'a été commandé**
>
> Ce dépôt documente la conception au fur et à mesure. Ne fabriquez pas et n'utilisez pas ces fichiers en l'état : ils évolueront et peuvent contenir des erreurs non détectées.
>
> *Work in progress — nothing in this repository is finished, built or validated yet.*

## What is this?

A bench-test engine simulator for a home-built **Speeduino STM32F407 ECU** (BMW M50, Motronic 88-pin connector, turbo E36 application). It generates every signal the ECU expects from a real engine, so the ECU can be fully tested on the bench — no engine, no risk — before it ever goes near the car.

The design targets a **6-cylinder engine in full sequential** injection and ignition, firing order **1-5-3-6-2-4**.

## Assembled by KRAEMER_PERF — coming early February 2027

> 🔧 **Don't want to solder it yourself?** An assembly service is planned: the board **fully assembled and bench-tested by KRAEMER_PERF**, ready to plug into your ECU.
>
> **Status: COMING EARLY FEBRUARY 2027.** The service opens as soon as the first v1 board is fabricated and validated — the project is still in development and nothing is tested yet (see the banner above).
>
> With an assembled unit you can test your **Speeduino, MegaSquirt or rusEFI** ECU on the bench — every sensor, injector and ignition channel — *before* it goes anywhere near your engine.
>
> Contact: GitHub or Instagram **@kraemer_perf**.

## Features

- **12 output LEDs** — 6 injector + 6 ignition channels, silkscreened in firing order 1-5-3-6-2-4 so a phasing error is visible at a glance
- **Switchable real injector loads** — 10 W / 15 Ω cement resistors per injector channel (jumper-selectable: LED only, or LED + load) to validate the ECU injector drivers under real current. Ignition outputs stay LED-only on the bench.
- **Crank + cam generation** — Arduino Nano running the Ardu-Stim firmware, 60-2 crank wheel pattern (pin D8) and cam signal (pin D9, required for full sequential), RPM by potentiometer or PC interface (fixed / sweep)
- **Sensor simulation potentiometers (0–5 V)** — RPM, TPS, MAP, IAT, CLT (100 kΩ for a realistic temperature-sensor range), O2/wideband, plus spare channels
- **Knock simulation section** — AD9833 DDS module, adjustable sine from 5 to 15 kHz (M50 knock resonance zone), **two outputs** (one per factory knock sensor), adjustable level
- **Motronic 88-pin connector** — plugs straight into the ECU harness connector, exactly like in the car, plus labelled screw-terminal breakout / test points
- **EGT testing** — the ECU's 6 MAX31855 thermocouple inputs are tested with an external type-K thermocouple simulator (millivolt signals, mini-K connectors)
- **Protected bench power** — current-limited 12 V bench supply, 3 A fuse in series, reverse-polarity protection, separate signal/power grounds joined at one point
- **3D-printed enclosure** — closed two-part case with a fully labelled front panel (PETG), printed on a Creality K2 Plus

## Estimated budget

| Item | Estimate |
|---|---|
| Components (AliExpress selection, see [BOM.md](BOM.md)) | 125,93 € — selected, **not ordered** |
| Fabricated PCB (×5, JLCPCB / PCBWay) | ~15–40 € delivered |
| Small additions (terminals, hardware, 100 kΩ pot…) | ~10–20 € |
| 88-pin Motronic connector | 0 € (salvaged) to ~30 € |
| **Total project** | **~150–215 €** |

## Repository layout

- [`docs/NOTICE_MONTAGE.md`](docs/NOTICE_MONTAGE.md) — **assembly manual** (in French): step-by-step build, first power-up procedure, troubleshooting
- [`hardware/schema-cablage.svg`](hardware/schema-cablage.svg) — **schematic v1** (wiring diagram, 7 blocks, incl. the bench CAN bus)
- [`hardware/SCHEMA.md`](hardware/SCHEMA.md) — wiring tables: verified Motronic 88-pin pinout (M50B25TU, Motronic 3.3.1), Nano pinout, jumper settings, open points
- [`docs/SPEC.md`](docs/SPEC.md) — full design specification (in French)
- [`BOM.md`](BOM.md) — bill of materials (workshop stock, prepared cart — not ordered — and additions)
- [`hardware/`](hardware/) — schematic (v1 delivered) and PCB (to be routed)
- [`firmware/`](firmware/) — Ardu-Stim firmware notes and settings
- [`enclosure/`](enclosure/) — 3D-printed enclosure (modelled after the PCB is final)

## ⚠️ Bench safety — read before building or using

- Power the bench from a **current-limited supply with a 3 A fuse in series**, every session.
- **No engine, no real ignition coils, no real injectors** connected until every bench validation step in the spec has passed.
- The Ardu-Stim output is a **5 V square wave**: it must go through the proper adaptation stage before the ECU's VR conditioner input (MAX9926) — never wire it direct without adaptation, and validate on an oscilloscope first.
- Thermocouple (EGT) inputs accept **millivolts only** — never apply 5 V.
- Start the knock (AD9833) level at minimum and raise it progressively.
- Double-check the 88-pin wiring before every first power-up of a new configuration.

## Firmware

The crank/cam signal generation runs the **Ardu-Stim firmware** (open-source engine-simulator firmware, released under its own licence): https://github.com/speeduino/Ardu-Stim — see [`firmware/`](firmware/) for the settings used in this project.

The simulator board itself — schematic, PCB layout, feature set and 3D-printed enclosure — is an **original design by KRAEMER_PERF**, drawn to his own specification: 6-cylinder full sequential, dual-output AD9833 knock section, Motronic 88-pin integration.

## Licence

Hardware designs in this repository are released under the **CERN Open Hardware Licence Version 2 – Strongly Reciprocal (CERN-OHL-S v2)**. See the [LICENSE](LICENSE) file. The Ardu-Stim firmware itself remains under its own licence (see the Firmware section above; it is not redistributed here).

---

## En résumé (français)

Banc de test moteur pour calculateur Speeduino STM32F407 maison (BMW M50 turbo, prise Motronic 88 broches). Il simule tous les signaux d'un moteur réel — vilebrequin 60-2 + came pour le full sequential 6 cylindres (ordre 1-5-3-6-2-4), capteurs par potentiomètres (RPM, TPS, MAP, IAT, CLT, O2), cliquetis par AD9833 double sortie — et visualise les 12 sorties du calculateur (6 injecteurs avec charges réelles commutables + 6 allumages) par LED. Boîtier imprimé 3D en PETG. Projet en conception : **schéma v1 prêt** (voir [`hardware/schema-cablage.svg`](hardware/schema-cablage.svg) et la [notice de montage](docs/NOTICE_MONTAGE.md)), PCB à router, rien de commandé. Le cahier des charges complet est dans [`docs/SPEC.md`](docs/SPEC.md).
