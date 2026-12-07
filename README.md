# Leaf Edge Compute S3

![alt text](docs/images/Leaf-Edge-Compute-S3.jpeg)

Open hardware reference platform built around the ESP32-S3, designed for [leaf-edge](https://github.com/leafai-io/leaf-edge), Leaf AI's sensor-agnostic firmware runtime.

Leaf Edge Compute S3 is our reference hardware implementation: designed, developed, and built by Leaf AI. It provides a known-good hardware platform for running leaf-edge, connecting external interfaces, and developing custom embedded applications.

The leaf-edge firmware is not tied to this board. It can run on other compatible ESP32-S3 hardware as well.

## Specifications

<!-- TODO: fill in verified hardware specifications -->

| | |
|---|---|
| MCU | ESP32-S3 |
| Internal SRAM | 512 KB |
| Flash | To be verified against the fitted module |
| Power Input (USB-C VBUS) | 5 V max. |
| Power Input (Solar) | 6 V max. |
| LoRa | RFM95 / SX1262 variant |
| Storage | microSD |
| USB-to-UART | CP2102 |
| Power Management | AXP2101 |
| PCB | 4-layer |
| Dimensions | 45 × 50 mm |
| Expansion Interface | 68-pin |

## Hardware
![alt text](docs/images/edge-2-0-top.png)

Leaf Edge Compute S3 combines processing, connectivity, storage, and power management in a compact, modular design.

The hardware is designed to serve as a reusable computing foundation for environmental monitoring, embedded systems, and automation applications.

## Pinout
![alt text](docs/images/edge-2-0-bottom.png)

See [`docs/pinout.md`](docs/pinout.md) for the complete pin assignment and interface reference.

## Hardware Design

The complete hardware design is available in this repository.

- [Schematic (PDF)](hardware/schematic/schematic.pdf)
- [KiCad Project](hardware/pcb/)
- [KiCad Library](hardware/library/)
- [Bill of Materials](production/bom/)
- [Manufacturing Files](production/gerbers/)
- [3D Models](3d-models/)

### KiCad Library

To make custom hardware development easier, we provide a dedicated KiCad library for Leaf Edge Compute S3.

The library includes reusable schematic symbols and PCB footprints, allowing developers to integrate the compute module into their own interface and carrier boards without having to recreate the component definitions from scratch.

This makes it easier to build custom hardware around the Leaf Edge Compute S3 while keeping the original module design unchanged.

## Software

### leaf-edge Firmware

[leaf-edge](https://github.com/leafai-io/leaf-edge) is the open-source firmware runtime for ESP32-S3 devices.

It provides generic hardware operations, communication, and local program execution without requiring sensor-specific logic in the firmware.

See the firmware repository for build instructions, flashing, and technical documentation.

### Mycel Studio

[Mycel Studio](https://mycel.studio) provides the environment for configuring and managing Leaf Edge devices.

Device Models, Sensor and Actuator Profiles, runtime programs, and automation workflows connect the hardware to the wider Mycel Studio platform.

The hardware and firmware can also be used independently with custom software.

## Get a board

<!-- TODO: add purchase link and/or build-your-own instructions -->

The hardware design files are provided in this repository for inspection, modification, and independent manufacturing.

## Repository layout

```text
hardware/     KiCad project (schematic, PCB layout)
production/   Gerbers, BOM, pick-and-place
docs/         Pinout, images, hardware documentation
3d-models/    STEP files
```

## License

CERN-OHL-S-2.0 (strongly reciprocal).

See [`LICENSE`](LICENSE) for the complete license terms.