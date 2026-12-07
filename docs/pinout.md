# Pinout Reference
![alt text](images/edge-2-0-bottom.png)

This document describes the external pin assignments of the Leaf Edge Compute S3 board.

The board provides two 34-pin expansion headers (J3 and J8), exposing ESP32-S3 GPIOs, power rails, control signals, and additional hardware interfaces.

## Connector Overview

| Connector | Description |
|---|---|
| J3 | Power, system control, and battery-related signals |
| J8 | GPIO, I2C, battery monitoring, and solar input |

Both connectors use a 2 × 17 pin configuration.

Refer to the PCB silkscreen and hardware design files for physical orientation and connector numbering.

## J8 – GPIO & Interface Header

J8 exposes selected ESP32-S3 GPIOs and additional interface signals.

| Pin | Signal | Description |
|---:|---|---|
| 1 | GPIO46 | ESP32-S3 GPIO |
| 2 | GPIO45 | ESP32-S3 GPIO |
| 3 | GPIO41 | ESP32-S3 GPIO |
| 4 | GPIO42 | ESP32-S3 GPIO |
| 5 | GPIO39 | ESP32-S3 GPIO |
| 6 | GPIO40 | ESP32-S3 GPIO |
| 7 | GPIO37 | ESP32-S3 GPIO |
| 8 | GPIO38 | ESP32-S3 GPIO |
| 9 | GPIO35 | ESP32-S3 GPIO |
| 10 | GPIO36 | ESP32-S3 GPIO |
| 11 | GPIO34 | ESP32-S3 GPIO |
| 12 | GPIO48 | ESP32-S3 GPIO |
| 13 | GPIO26 | ESP32-S3 GPIO |
| 14 | GPIO33 | ESP32-S3 GPIO |
| 15 | GPIO15 | ESP32-S3 GPIO |
| 16 | GPIO21 | ESP32-S3 GPIO |
| 17 | GPIO18 | ESP32-S3 GPIO |
| 18 | GPIO16 | ESP32-S3 GPIO |
| 19 | SDA | I2C data |
| 20 | SCL | I2C clock |
| 21 | NC | Not connected |
| 22 | NC | Not connected |
| 23 | NC | Not connected |
| 24 | BQ_NTC | Battery temperature sensing |
| 25 | NC | Not connected |
| 26 | NC | Not connected |
| 27–30 | GND | Ground |
| 31–34 | SOLAR_IN | Solar panel input |

### GPIO Notes

GPIO signals are connected directly to the ESP32-S3 and operate at 3.3 V logic levels.

Check the ESP32-S3 datasheet and the board schematic before connecting external hardware. Not every GPIO is suitable for every peripheral function.

## J3 – Power & System Header

J3 is a 34-pin expansion header (2 × 17) exposing the board's power rails and selected system control signals.

| Pin | Signal | Description |
|---:|---|---|
| 1, 3, 5 | 3V3 | Regulated 3.3 V supply |
| 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 26, 28, 30, 32, 34 | GND | Ground |
| 7 | NC | Not connected |
| 9 | PWR_KEY | Power button for AXP2102 |
| 11 | BAT_AXP_NTC | Battery temperature sensing connection |
| 13 | AXP_LDO2 | AXP2101 LDO2 output |
| 15, 17, 19, 21, 23, 25 | VBAT | Battery voltage rail |
| 27, 29, 31, 33 | VBUS | USB power rail |

Refer to the schematic for detailed electrical connections and component specifications.

## Power Inputs

The board provides two external power input paths:

| Input | Maximum Voltage |
|---|---:|
| USB-C VBUS | 5 V |
| Solar Input | 6 V |

**Important:** Do not exceed the specified maximum input voltages. Verify polarity and the electrical requirements of the connected power source before connecting it.

## Logic Voltage

The ESP32-S3 GPIO interface uses 3.3 V logic.

External components connected to GPIOs must be compatible with this logic level.

## Hardware Design Files

The complete hardware design is available in this repository:

- `hardware/` – KiCad schematic and PCB layout
- `production/` – Manufacturing files
- `3d-models/` – Mechanical models

For electrical details, component connections, and design-specific information, refer to the schematic.