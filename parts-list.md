# FPV Drone – Materials List

**Project:** TSA UAV Operation Lifeline  
**Status:** Current materials and planned additions  
**Last price check:** October 13, 2026

## Main Materials List

| # | Item | Qty | Specifications / Purpose | Shop | Cost | Open Source |
|---|---|---:|---|---|---:|---|
| 01 | Emax ECO II 2004 3000KV Motor | ×4 | 4-inch props, 4S, ~1,170 g thrust each | Pyro Drone | $53.60 ($13.40 ea) | N/A |
| 02 | SpeedyBee F405 V2 AIO 40A | ×1 | Flight controller + 4× ESC. Runs Betaflight + Bluejay; includes BEC for servos. | Race Day Quads | $92.49 | Betaflight · Bluejay |
| 03 | RadioMaster RP1 V2 Receiver | ×1 | ExpressLRS 2.4 GHz nano; relays stick/switch commands from radio. | RadioMaster | $18.99 | ExpressLRS |
| 04 | Caddx Ant Camera (4:3) | ×1 | FPV pilot view; readable indoors for Mission 1 markers. | Race Day Quads | $19.49 | N/A |
| 05 | HGLRC Zeus Nano VTX (5.8 GHz) | ×1 | Sends camera feed to goggles and judges' screen; runs on 5V. | Race Day Quads | $22.99 | N/A |
| 06 | CNHL Black 4S 1300 mAh LiPo (XT60) | ×2 | Two packs so one can fly while the other charges. | Race Day Quads | $48.98 ($24.49 ea) | N/A |
| 07 | Gemfan Hurricane 4023 Props (tri-blade) | ×5 sets | Low pitch for stable hover; extra sets for breakage. | Race Day Quads | $19.95 | N/A |
| 08 | Raspberry Pi Pico (RP2040) | ×3 | Runs payload code (claw, electromagnet, status LED). One on drone, one for programming, one spare. | Raspberry Pi | $12.00 ($4.00 ea) | Payload code (Rust) |
| 09 | EMAX ES08MA II Servo | ×2 (1 spare) | One for Medical Supply Pod claw; code timing set for this servo. Must come with servo horn. | Race Day Quads | $26.98 | N/A |
| 10 | Adafruit 5V Electromagnet | ×1 | Holds Rescue Figure's steel washer when powered; Pico turns it off to release. ~300 mA at 5V. *(Possible addition)* | Adafruit | $9.95 | N/A |
| 11 | Logic-Level MOSFET Switch Module | ×1 | Pico's 3.3V GPIO controls electromagnet without powering it directly. *(Possible addition)* | Circuit Rocks | $5–10 est. | N/A |
| 12 | 1N5819 Schottky Flyback Diode | ×1 | Protects switching circuit from voltage spike when magnet turns off (if not included in MOSFET module). *(Possible addition)* | Various | $0.10–1 est. | N/A |
| 13 | Small Parts Kit | — | XT60 power lead, status LED, 330 Ω resistor, 3/8″ × 1½″ washers (practice payloads), wire, M2 screws, battery strap. | Various | ~$15 est. | N/A |
| 14 | PETG+ Filament | +1 spool | Used for majority of base parts of drone. | Already Have | $0 | N/A |
| 15 | Torsion Springs | 3 + 2 spare | 0.5mm wire, 8mm OD, 90°. Holds fingers closed. | TBD | ~$6 | N/A |
| 16 | Compression Spring | 1 + 1 spare | 10mm OD, 20mm length. Returns collar down. | TBD | ~$5 | N/A |
| 17 | Braided Fishing Line | 1 spool | 10lb test. Connects servo horn to collar. | TBD | ~$5 | N/A |
| 18 | Small Screw Eyes | ×4 | M2 size. Routes line on collar and shaft. | TBD | ~$4 | N/A |
| 19 | Loctite Threadlocker | 1 small bottle | Blue (removable). Stops pivot bolts vibrating loose. | TBD | ~$5 | N/A |

## Estimated Project Cost

| Category | Estimated Cost |
|---|---:|
| Main drone components (original list) | ~$345 |
| Claw mechanism components | ~$25 |
| **Combined estimated total** | **~$370** |
