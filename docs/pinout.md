# PoE-Stepper V6 pinout

## Connectors

### CN1: Stepper motor (JST XH, 2.5 mm)

| Pin | Signal | TMC2209 pin |
|---|---|---|
| 1 | A2 | OA2 (21) |
| 2 | A1 | OA1 (24) |
| 3 | B1 | OB1 (26) |
| 4 | B2 | OB2 (1) |

Coil A is pins 1–2, coil B is pins 3–4.

### J1: Encoder and J2: OLED (Qwiic, JST-SH 1 mm)

Both connectors share one I2C bus.

| Pin | Signal | ESP32-S3 |
|---|---|---|
| 1 | GND | |
| 2 | 3.3 V | |
| 3 | SDA | IO7 |
| 4 | SCL | IO6 |

AS5600 encoder at address 0x36, SSD1306 OLED at 0x3C. There are no I2C pull-ups on this board, so the encoder board provides them.

### J3: GPIO (JST-SH 1 mm, 4-pin)

| Pin | Signal | ESP32-S3 |
|---|---|---|
| 1 | GND | |
| 2 | 3.3 V | |
| 3 | EX_GPIO_A | IO5 |
| 4 | EX_GPIO_B | IO8 |

### J4: Limit 1 and J5: Limit 2 (JST-SH 1 mm, 2-pin)

| Pin | J4 | J5 |
|---|---|---|
| 1 | GND | GND |
| 2 | IO1 | IO2 |

Wire each switch between the signal pin and GND, and enable the internal pull-up.

### USB1: USB-C

| Pin | Signal | Goes to |
|---|---|---|
| A5 / B5 | CC1 / CC2 | 5.1 kΩ to GND each |
| A6 | D+ | ESD protection, 22 Ω, ESP32-S3 IO20 |
| A7 | D− | ESD protection, 22 Ω, ESP32-S3 IO19 |
| B4, B9 | VBUS | 1 A fuse, diode, VIN |
| B1, B12, shell | GND | |

### RJ1: Ethernet with PoE (MagJack)

| Pin | Signal | Goes to |
|---|---|---|
| 1 / 2 | TD+ / TD− | CH390H MDITP / MDITN |
| 3 / 6 | RD+ / RD− | CH390H MDIRP / MDIRN |
| 4 / 5 | Centre taps | 1 µF to GND |
| 9 / 10 | PoE V+ / V− | PoE module input, TVS diode |
| 11 / 12 | Yellow LED | 3.3 V / 470 Ω to CH390H LED1 (speed) |
| 13 / 14 | Green LED | 3.3 V / 470 Ω to CH390H LED2 (activity) |
| Shield | GND | |

### DC input (optional, not fitted)

| Part | Pin 1 | Pin 2 |
|---|---|---|
| DC2 screw terminal (3.5 mm) | GND | +12 V |
| DC1 barrel jack (alternative) | +12 V | GND |

Fit only one of DC1 and DC2; they share board space. Maximum input is 18 V.

### Buttons and LEDs

| Part | Function | Connection |
|---|---|---|
| SW1 | RESET | ESP32-S3 EN to GND |
| SW2 | BOOT | ESP32-S3 IO0 to GND. Hold it while pressing RESET to enter download mode |
| LED1 | WS2812B status LED | DIN from IO4 through 470 Ω, 3.3 V |
| LED2 | Power LED | On whenever 3.3 V is present |

## ESP32-S3 GPIO map

| GPIO | Function | Notes |
|---|---|---|
| IO0 | BOOT button | Strapping pin |
| IO1 | Limit switch 1 | Enable the internal pull-up |
| IO2 | Limit switch 2 | Enable the internal pull-up |
| IO4 | WS2812B data | GRB order |
| IO5 | Spare GPIO A (J3) | |
| IO6 | I2C SCL | |
| IO7 | I2C SDA | |
| IO8 | Spare GPIO B (J3) | |
| IO9 | TMC2209 STEP | |
| IO10 | TMC2209 DIR | |
| IO11 | TMC2209 ENN | Low = outputs on; pulled high, so the motor is off at boot |
| IO12 | TMC2209 UART | Single wire, driver address 0 |
| IO13 | TMC2209 DIAG | Stall / fault |
| IO14 | CH390H reset | Active low |
| IO15 | CH390H MISO | |
| IO16 | CH390H MOSI | |
| IO17 | CH390H SCK | |
| IO18 | CH390H CS | |
| IO19 / IO20 | USB D− / D+ | Native USB |
| IO21 | CH390H INT | |

Free: IO3, IO26, IO33–IO42, IO43/IO44 (UART0), IO45–IO48.

## TMC2209 setup

| Setting | Value |
|---|---|
| UART address | 0 (MS1 and MS2 to GND) |
| Clock | Internal (CLK to GND) |
| Current sensing | External, 100 mΩ on BRA and BRB |
| VREF | About 0.9 V (10 kΩ / 2.2 kΩ from 5VOUT), which caps the current at about 0.7 A RMS |
| Firmware registers | `internal_Rsense = 0`, `I_scale_analog = 1`, `vsense = 0`; calculate current with 0.1 Ω + 0.02 Ω |

The TMC2209's temperature flags (otpw, ot and t120–t157 in DRV_STATUS) replace a separate temperature sensor.
