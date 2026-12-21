# Klipper Config Generator

A dependency-free browser tool for generating and reviewing a Klipper `printer.cfg`.

The generator includes:

- Popular mainboards and CAN/USB toolheads
- Stepper driver setup for TMC2209, TMC2240, and TMC5160
- CoreXY, Cartesian, and CoreXZ kinematics
- 2Z, 3Z, and 4Z leveling configurations
- Extruder presets
- English, German, and Greek interface labels
- Direct `printer.cfg` download

Open the [live app](https://nikdfzz-duplicate.github.io/klipper-config-generator/) or run it locally by opening `index.html`.

## Pin and configuration verification

The generated file is a starting point, not a substitute for printer-specific verification. Always confirm MCU serial IDs, CAN UUIDs, endstops, probe offsets, gantry/levelling geometry, and heater/PID settings before printing.

## Local development

No build or dependencies are required:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
