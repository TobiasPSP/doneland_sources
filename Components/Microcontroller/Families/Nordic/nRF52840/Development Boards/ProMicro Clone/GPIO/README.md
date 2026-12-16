<img src="/assets/images/processor.png" width="80%" height="80%" />

# GPIO

> Pin Assignments, Analog Inputs, Onboard LED, and Hardware Interfaces

This reference describes the GPIOs, pin assignments and interfaces of the [TENSTAR nRF52840 Pro Micro](../).

## GPIO

The nRF52840 itself provides up to 48 GPIOs. The TENSTAR board exposes 18 on the two side headers, plus three additional GPIOs near the antenna. Two of these 21 pins are multiplexed with NFC, so check their configuration before counting all 21 as ordinary digital inputs or outputs.

<img src="images/tenstar_pinout.svg" width="100%" height="100%" />

<sup>Pinout derived from the photographs of the actual boards, viewed from the component side with USB on the left.</sup>

### Power and Special Pins

| Board Pin | Function | Remark |
| --- | --- | --- |
| `B+` | Battery positive | Protected 1S 4.2 V Li-Ion / LiPo |
| `B-` | Battery negative | Common `GND` |
| `RAW` | Battery positive | Connected to `B+` on both tested boards; **not USB 5 V** |
| `GND` | Ground | Common to battery, USB, MCU and peripherals |
| `VCC` | Switchable peripheral power output | Nominal 3.3 V from separate LDO, not the MCU's `VDD` rail; not a normal power input |
| `RST` | Reset | Active low, normally `P0.18` configured as reset |
| `VDD` (rear SWD pad) | MCU logic supply / debug voltage reference | Not the same net as `VCC` and not USB 5 V |
| `DIO` / `CLK` (rear) | `SWDIO` / `SWDCLK` | For external SWD programming and debugging |
| `GND` (rear) | Debug ground | Common ground |

### Digital and Analog GPIOs

| Location | Silkscreen | Nordic GPIO | Special Notes |
| --- | --- | --- | --- |
| Side | `006`, `008` | `P0.06`, `P0.08` | Conventional UART `TX` / `RX` |
| Side | `017`, `020` | `P0.17`, `P0.20` | Conventional I2C `SDA` / `SCL` |
| Side | `022`, `024`, `011` | `P0.22`, `P0.24`, `P0.11` | Digital GPIO; `P0.24` has the unused / misrouted divider connection |
| Side | `100`, `104`, `106` | `P1.00`, `P1.04`, `P1.06` | Digital GPIO |
| Side | `031` | `P0.31` | ADC `AIN7`, digital GPIO |
| Side | `029` | `P0.29` | ADC `AIN5`, digital GPIO |
| Side | `002` | `P0.02` | ADC `AIN0`, digital GPIO |
| Side | `115`, `113`, `111` | `P1.15`, `P1.13`, `P1.11` | Digital GPIO |
| Side | `010`, `009` | `P0.10`, `P0.09` | `NFC2` / `NFC1`; use as GPIO only if configured accordingly |
| Inner | `101`, `102`, `107` | `P1.01`, `P1.02`, `P1.07` | Three extra GPIOs; watch soldering and wiring near the antenna |
| Internal | Not exposed | `P0.13` | Controls external `VCC` regulator, not spare GPIO |
| Internal | Not exposed | `P0.15` | Programmable LED |

The other ADC channels are not exposed as header pins. NFC pins can be configured as GPIO by the firmware / `UICR` setting, but NFC itself requires a suitable external antenna and matching circuit; there is no onboard NFC loop. See Nordic's [pin assignments](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/pin.html) for drive-strength and frequency restrictions on individual pins.

<img src="images/tenstar_schematic_headers_swd.webp" width="80%" height="80%" />

<sup>Header and SWD connections from the schematic. Use the board-view pinout above for physical orientation.</sup>

### Programmable LED

The board provides two LEDs. The schematic shows a user LED driven by `P0.15` through a series resistor (active high) and a separate charge indicator controlled by the charger. Verify the LED polarity in the actual board definition and on the board itself.

<img src="images/tenstar_schematic_user_led.webp" width="100%" height="100%" />

Many clones have swapped red and blue LEDs compared with the original nice!nano. Do not rely on the color to identify the charging LED. The programmable LED can be tested using the blink firmware below; the charger LED responds to USB power and battery charging independently of the MCU.

Turn the programmable LED off when measuring standby current. Even a small indicator LED consumes orders of magnitude more than the sleeping MCU.

## Interfaces

One important difference from fixed-pin MCUs is the nRF52840's flexible peripheral pin selection. Hardware UART, SPI, I2C (Nordic calls it `TWI`/`TWIM`), PWM and other peripherals can be routed to suitable GPIOs using the peripheral's `PSEL` registers. Moving I2C or SPI to different suitable pins does **not** inherently require software bit-banging. The framework and individual peripheral's electrical restrictions determine which configurations are available.

### Common Interface Pin Assignments

The following conventions follow the Pro Micro footprint (see [nice!nano pinout](https://nicekeyboards.com/docs/nice-nano/pinout-schematic/) and [RIOT Pro Micro nRF52840](https://api.riot-os.org/group__boards__pro-micro-nrf52840.html)). They are suggestions, not hard-wired bus connections. Check the actual BSP, particularly for SPI.

| Interface | Signal | Nordic GPIO / Board Pin |
| --- | --- | --- |
| UART | `TX` | `P0.06` / `006` |
| UART | `RX` | `P0.08` / `008` |
| I2C | `SDA` | `P0.17` / `017` |
| I2C | `SCL` | `P0.20` / `020` |
| SPI | `MOSI` | `P0.10` / `010` (NFC must be disabled) |
| SPI | `MISO` | `P1.11` / `111` |
| SPI | `SCK` | `P1.13` / `113` |
| SPI | `CS` | Any suitable free GPIO, selected by application |

If you need a high-speed SPI interface, consult the pin drive and peripheral specifications; select appropriate GPIOs instead of assuming that all pins can achieve the maximum advertised `SPIM` speed. A chip-select pin is usually assigned by the application.

### USB Serial Interface

No separate CH340 or CP2102 USB-to-UART chip is required. The USB-C connector connects to the nRF52840's native USB device hardware.

<img src="images/tenstar_schematic_usb.webp" width="100%" height="100%" />

Depending on firmware, the same connector can expose:

| USB Device Class | Typical Application |
| --- | --- |
| `CDC ACM` | Virtual COM port for logging and PC communication |
| `HID` | Keyboard, mouse, custom controls |
| `MSC` | Virtual disk for UF2 firmware upload or application data |
| `MIDI` | USB MIDI controller |

USB `CDC` must be implemented / enabled in firmware. A virtual serial port may disappear or change when switching from application to bootloader. UART on `P0.06`/`P0.08` is a separate hardware interface. USB `CDC` baud-rate settings are not the physical USB link speed.

In battery-powered firmware, never block forever waiting for a USB terminal to connect (e.g. `while (!Serial) {}`). A device running away from the PC should operate normally without USB.

> Tags: Nordic, nRF52840, Pro Micro, TENSTAR, GPIO, ADC, NFC, UART, SPI, I2C, USB, SWD

[Visit Page on Website](https://done.land/components/microcontroller/families/nordic/nrf52840/developmentboards/promicroclone/gpio?987642121614261700) - created 2026-12-13 - last edited 2026-12-13
