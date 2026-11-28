# PoE-Stepper

A stepper motor controller that runs on a single Ethernet cable. One board takes Power over Ethernet, drives a stepper motor with a TMC2209, and connects to your network over Ethernet or Wi-Fi with an ESP32-S3. I built it to tilt window blinds from Home Assistant, but it works for any small stepper project that needs power and a network connection in one cable.

![PoE-Stepper V6 board render](images/PoE-Stepper_V6_render.png)

> **Work in progress.** The V6 boards are on order and haven't been built or tested yet. Expect changes to the hardware and the files in this repo once they arrive.

## Features

- **Power over Ethernet:** an isolated DP1440-12V2A PoE module (12 V, 2 A) powers the whole board from one cable.
- **Optional DC input:** a footprint for a 3.5 mm screw terminal (or a DC barrel jack) if you'd rather use a 12 V supply. It isn't fitted by default.
- **Stepper driver:** TMC2209, controlled over single-wire UART, with StealthChop and stall detection (DIAG). External 100 mΩ sense resistors and a hardware current limit of about 0.7 A RMS.
- **Microcontroller:** ESP32-S3-MINI-1U-N8 with an external U.FL antenna for Wi-Fi.
- **Wired Ethernet:** CH390H Ethernet controller over SPI, with a MagJack RJ45.
- **Encoder:** Qwiic (JST-SH) connector for a separate AS5600 magnetic encoder board.
- **Display:** second Qwiic connector for an SSD1306 OLED.
- **Inputs:** two limit switch connectors and a spare GPIO header.
- **Status LED:** one WS2812B addressable RGB LED.
- **USB-C:** for programming and power during development. USB power alone isn't enough to run the motor.

## Specifications

| | |
|---|---|
| Board size | 99.2 × 32.9 mm |
| Layers | 4 (Top / GND / Power / Bottom), JLC04161H-7628 stack-up |
| Input power | PoE through the DP1440-12V2A module, or 12 V DC (6–18 V) on the optional terminal |
| Motor current | About 0.7 A RMS maximum (set in hardware by VREF), adjustable lower in firmware |
| Motor connector | 4-pin JST XH, 2.5 mm pitch |
| Logic supply | AP63203 3.3 V buck converter |
| Protection | 2 A resettable fuse, TVS diodes on the DC input and the PoE input, USB ESD protection |

## Firmware pin map

| Function | ESP32-S3 GPIO |
|---|---|
| TMC2209 STEP | IO9 |
| TMC2209 DIR | IO10 |
| TMC2209 ENN (low = on) | IO11 |
| TMC2209 UART | IO12 |
| TMC2209 DIAG | IO13 |
| CH390H CS / SCK / MOSI / MISO | IO18 / IO17 / IO16 / IO15 |
| CH390H INT | IO21 |
| CH390H reset | IO14 |
| WS2812B status LED | IO4 |
| I2C SDA / SCL (encoder, OLED) | IO7 / IO6 |
| Limit switch 1 / 2 | IO1 / IO2 |
| Spare GPIO (J3) | IO5, IO8 |
| BOOT button | IO0 |

The limit switch and spare GPIO inputs have no external pull-ups, so enable the ESP32's internal pull-ups in firmware. See [docs/pinout.md](docs/pinout.md) for every connector pin.

## Repo contents

| Folder | What's in it |
|---|---|
| [`hardware/schematic`](hardware/schematic) | Schematic (PDF) |
| [`hardware/gerber`](hardware/gerber) | Gerber and drill files, ready for JLCPCB |
| [`hardware/assembly`](hardware/assembly) | BOM and pick-and-place files for JLCPCB assembly (LCSC part numbers) |
| [`hardware/3d`](hardware/3d) | STEP model of the assembled board, for enclosure design |
| [`docs`](docs) | Full pinout, plus the pinout table printed on the back of the board |
| [`images`](images) | Board renders |

## Ordering

The board is designed for JLCPCB's PCB and assembly service:

1. Upload `hardware/gerber/PoE-Stepper_V6_Gerber.zip`, choose 4 layers and the **JLC04161H-7628** stack-up.
2. Turn on assembly and upload `hardware/assembly/BOM.csv` and `hardware/assembly/PickAndPlace.csv`.
3. Check that every part is in stock before ordering. Several parts are JLCPCB "extended" parts, which add a small setup fee each.

The DC input connectors (DC1, DC2) are left out of the BOM on purpose. Solder one by hand if you want to power the board from DC instead of PoE.

## Firmware

The firmware is written with ESP-IDF and connects to Home Assistant over MQTT, with a built-in web page for setup and control. It's still in development for this board and will be added here once the V6 hardware is tested.

## Status

- [x] Schematic and PCB layout (V6)
- [x] V6 boards ordered
- [ ] Build and test
- [ ] Publish firmware
- [ ] Encoder board and enclosure

## License

This hardware is licensed under the [CERN Open Hardware Licence Version 2 – Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0). You can use, modify, make and sell it, as long as you share your changes under the same licence.
