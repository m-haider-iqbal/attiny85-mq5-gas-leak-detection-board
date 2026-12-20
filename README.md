# ATtiny85 MQ-5 Gas Leak Detection Board

UNI-008 is a compact gas detection hardware prototype designed for kitchen gas monitoring. It combines an ATtiny85 microcontroller, an MQ-5 gas sensor module interface and two relay alarm outputs on a custom PCB.

![PCB 3D render](design-visuals/pcb-3d-render-perspective.png)

## Hardware specifications

| Feature | Design |
| --- | --- |
| Microcontroller | ATtiny85 |
| Gas sensor interface | MQ-5 module |
| Alarm outputs | Two SPDT relays with PC817 optocouplers and BC848 transistor drivers |
| User interface | Buzzer, status LEDs and two-position DIP switch |
| Power | 5 V rail, Micro-USB connector |
| PCB | Two-layer FR-4, 1.6 mm nominal thickness (original fabrication job) |
| Design tool | KiCad |

## Repository contents

- [KiCad project](pcb-design/attiny85-mq5-gas-leak-detection-board.kicad_pro) — schematic and PCB layout.
- [Fabrication files](pcb-design/fabrication-files/) — original Gerbers and drill files.
- [Design visuals](design-visuals/) — PCB 3D renders.
- [Mechanical design](mechanical-design/) — MQ-2 sensor STEP model used for PCB visualization.

## Project status

Historical prototype. Firmware, gas calibration and safety validation results are not included. The original fabrication files have not been verified against the current PCB revision. This design is not a validated gas safety alarm. The original USB connector STEP model was not supplied.
