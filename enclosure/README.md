# Enclosure (3D printed)

**Status: to be modelled — after the PCB exists.** No STL files yet, on purpose: the case is dimensioned from the real, mounted PCB, never the other way round.

## What will live here

- The enclosure model files (source + STL exports) once the PCB is routed and measured.
- A cheap **PLA front-panel prototype** may come first, to validate every drilling and cut-out before the final print.

## Specification (from ../docs/SPEC.md §4)

- Closed two-part case (base + screwed front panel), printed on a **Creality K2 Plus, 0.6 mm nozzle**.
- **Front panel = control panel**, labelled like a real bench instrument, in the spirit of the "KRAEMER_PERF" ECU case:
  - Potentiometers labelled **RPM, TPS, MAP, IAT, CLT, O2** (+ SPARE)
  - **INJ 1–6** and **IGN 1–6** rows, numbered in firing order 1-5-3-6-2-4
  - Pump, check-engine and spare-output indicators, main switch, power LED
  - LED windows: bare 5 mm LEDs or a translucent filament diffuser insert — to be decided at prototyping
- **Openings:** Nano USB accessible without opening the case; side/rear window for the screw terminals; rear cut-out at the exact gauge of the chosen Motronic 88-pin connector; knock outputs and test points reachable.
- **Structure:** PCB standoffs / threaded inserts, non-slip feet, light side ventilation (the cement load resistors get warm under real load), removable front panel for servicing.

## Dimensions

- Working target: PCB ~160 × 100 mm → case ~175 × 115 × 55 mm (mounting margins and potentiometer / resistor heights included).
- **To be frozen only once the PCB is final** and measured in hand.

## Material and print settings

- **PETG recommended** (mechanical and thermal margin for a bench tool, easy to print). **ASA** as an alternative if the case lives near a heat source. **Avoid PLA** for the final part: it softens from ~55 °C and the load resistors run warm.
- 0.6 mm nozzle: 0.24–0.30 mm layers, at least 3 perimeters on the front panel, 25–40 % grid infill, front panel printed flat face-down on the bed for clean labels.
