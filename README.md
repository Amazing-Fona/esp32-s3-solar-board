# ESP32-S3 Solar + Battery Board

An ESP32-S3 board that charges a single Li-ion cell from a small solar panel or USB-C, designed for projects that sleep most of the time and run on their own outdoors. Designed in KiCad, two layers, 36 × 70 mm.

![3D render of the board](docs/images/board-3d-angled.png)

> **Status: design only.** This board has passed KiCad's design rule check but has not been manufactured or tested yet. Check it yourself before ordering.

## Features

- **ESP32-S3-WROOM-1** module with native USB on GPIO19 / GPIO20, so there's no USB-to-serial chip
- **Solar input** (5–6 V panel, screw terminal) and **USB-C** input, each through a PMEG2010 Schottky diode so neither can feed the other
- **BQ24074 charger** with power path: the board runs from the input while the cell charges, and the charger backs off its input current to hold the panel at about 4.5 V instead of collapsing it
- **Charge current about 494 mA** (1.8 kΩ on ISET), a charge LED, and a power-good signal on GPIO11
- **XC6220 3.3 V regulator** (1 A, about 8 µA quiescent current)
- **Switched sensor rail**: a P-MOSFET turns 3V3_SW on and off from GPIO12, so sensors draw nothing while the board sleeps. It feeds the Qwiic port and a header pin
- **Battery and panel voltage** on GPIO9 and GPIO10, through high-value dividers
- **Qwiic** (JST SH) I²C port on GPIO13 (SDA) / GPIO14 (SCL), with pull-ups on the switched rail
- USB-C with 5.1 kΩ CC resistors and USBLC6-2SC6 ESD protection
- **RESET** and **BOOT** buttons, two 12-pin 2.54 mm headers, and a copper-free keep-out under the antenna

## Pinout

| Pin | Left header (J5) | Right header (J6) |
|----:|------------------|-------------------|
| 1 | GPIO4 | TXD0 (GPIO43) |
| 2 | GPIO5 | RXD0 (GPIO44) |
| 3 | GPIO6 | GPIO1 |
| 4 | GPIO7 | GPIO2 |
| 5 | GPIO15 | GPIO42 |
| 6 | GPIO16 | GPIO41 |
| 7 | GPIO17 | GPIO40 |
| 8 | GPIO18 | GPIO39 |
| 9 | GPIO8 | GPIO38 |
| 10 | VSYS (charger output) | GPIO21 |
| 11 | 3V3 | 3V3_SW (switched) |
| 12 | GND | GND |

| GPIO | Used for |
|-----:|----------|
| 9 | Battery voltage (1 M / 1 M divider, so half the cell voltage) |
| 10 | Panel voltage (1 M / 330 k divider, so about a quarter of the panel voltage) |
| 11 | Charger power-good, active low (input present) |
| 12 | Sensor power, active low (pull low to switch 3V3_SW on) |
| 13 / 14 | I²C SDA / SCL on the Qwiic port |
| 19 / 20 | USB D− / D+ |

## Connectors

| Connector | What it is |
|-----------|------------|
| J2 (screw terminal) | Solar panel, 5–6 V nominal. **+** is pin 1, marked on the board. The charger's input withstands up to 10.5 V |
| J3 (JST PH, 2 mm) | One Li-ion / LiPo cell. **+** is pin 1, marked on the board. Cells don't all wire their plugs the same way: check yours before plugging it in |
| J4 (JST SH, Qwiic) | GND, 3V3_SW, SDA, SCL |
| J1 (USB-C) | Programming and charging |

## Files

| Path | What it is |
|------|------------|
| `kicad/` | KiCad 7 project: schematic and PCB (`kicad/3d/` holds a stand-in model for the Qwiic connector) |
| `gerbers/` | Gerber and drill files |
| `esp32s3_solar_board_gerbers.zip` | The same Gerbers, zipped for uploading to a board house |
| `BOM.csv` | Parts list (C3 and C7 go on the bottom side) |
| `docs/schematic.pdf` | Schematic as a PDF |
| `docs/drc_report.txt` | KiCad design rule check report |

## Design notes

- **Charger mode.** EN2 is tied to GND and EN1 to 3.3 V, which sets a 500 mA input limit. The charger's input-voltage regulation (about 4.5 V) only works in this mode, so it suits solar panels. At power-up, before 3.3 V exists, the limit is 100 mA until the regulator starts. The 1.5 kΩ ILIM resistor only matters if EN2 is pulled high.
- **Charge current.** 1.8 kΩ on ISET gives about 494 mA. Use a cell of 500 mAh or more, or raise the resistor for a smaller cell.
- **Input diodes.** Each input drops about 0.35 V across its diode. From USB the charger sees about 4.6 V, close to its 4.5 V input regulation, so USB charging may slow down when the board is busy.
- **No over-discharge cut-off.** The charger doesn't disconnect a flat cell. Use a protected cell, or have the firmware read GPIO9 and go to deep sleep below about 3.3 V.
- **No temperature sensing.** The charger's TS pin has a fixed 10 kΩ resistor. Replace it with the cell's 10 kΩ NTC thermistor if it has one.
- **Power tracks are 0.25 mm.** That's the widest that fits the charger's 0.5 mm-pitch pins, and fine at 0.5 A.
- **No power switch.** Unplug the cell to turn the board fully off.
- **Relaxed rules.** Hole clearance is set to 0.15 mm, which the stock USB4105 footprint needs. The minimum drill is 0.2 mm, for the module's thermal vias.
- **USB routing.** The USB pair isn't impedance-controlled. That's fine for the S3's full-speed USB (12 Mbps).

## Board images

| Top copper | Bottom copper |
|---|---|
| ![Top copper](docs/images/layout-top-copper.png) | ![Bottom copper](docs/images/layout-bottom-copper.png) |

## Video

A walkthrough of every design decision is on the Amazing Fona YouTube channel.

## License

Copyright 2026 Fona Erhabor.

This hardware design is licensed under the [CERN Open Hardware Licence Version 2 – Permissive](LICENSE) (CERN-OHL-P-2.0). You may use, modify, make and sell it, provided you keep this notice and the licence with the design.

Source location: https://github.com/Amazing-Fona/esp32-s3-solar-board
