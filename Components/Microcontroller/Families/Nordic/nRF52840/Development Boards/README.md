<img src="/assets/images/processor.png" width="80%" height="80%" />

# nRF52840 Development Boards

> Understanding Nordic nRF52840 Development Boards and Picking the Best-Suited Board for your Project

There is a surprisingly wide range of development boards based on *nRD52840*, from inexpensive keyboard controllers and thumbnail-sized sensor boards to professional development kits with integrated programmers.

Unlike the many different MCU models in the ESP32 family, all of the boards discussed here **use the same nRF52840 MCU**. 

Their processing speed, internal memory, and basic radio capabilities are therefore the same. What makes them different is the **supporting hardware**: power supply, battery charger, antenna, exposed GPIOs, onboard sensors, external memory, and programming interface.

For battery-powered devices, such differences can be far more important than the MCU itself.

## Popular Boards

All of these boards use the same MCU, so their main differences are the additional hardware they provide, the number of accessible GPIOs, size, and cost:


| Development Board | Image / Photo | Cost | Li-Ion Charger | Compact Size | 20+ GPIOs | Integrated Debugger | External Flash | Onboard Sensors | Switchable Peripheral Power | Expansion System |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **[TENSTAR nRF52840 Pro Micro](./TENSTAR%20nRF52840%20Pro%20Micro/)** | <img src="images/tenstar_pro_micro.webp" width="150" alt="TENSTAR nRF52840 Pro Micro" /> | ⭐ | ✅ | ✅ | ✅ | — | — | — | ✅ | Pro Micro |
| [nice!nano v2](https://nicekeyboards.com/docs/nice-nano/) | [link](https://nicekeyboards.com/nice-nano/) | ⭐⭐⭐ | ✅ | ✅ | ✅ | — | — | — | ✅ | Pro Micro |
| [Seeed Studio XIAO nRF52840](https://wiki.seeedstudio.com/XIAO_BLE/) | [link](https://www.seeedstudio.com/Seeed-XIAO-BLE-nRF52840-p-5201.html) | ⭐⭐ | ✅ | ✅ | — | — | ✅ 2 MB | — | — | XIAO |
| [Seeed Studio XIAO nRF52840 Sense](https://wiki.seeedstudio.com/XIAO_BLE/) | [link](https://www.seeedstudio.com/Seeed-Studio-XIAO-nRF52840-Sense-Pre-Soldered-p-6330.html) | ⭐⭐ | ✅ | ✅ | — | — | ✅ 2 MB | ✅ IMU, Mic | — | XIAO |
| [Seeed Studio XIAO nRF52840 Plus](https://wiki.seeedstudio.com/XIAO_BLE/) | [link](https://wiki.seeedstudio.com/XIAO_BLE/) | ⭐⭐ | ✅ | ✅ | ✅ | — | ✅ 2 MB | — | — | XIAO |
| [Seeed Studio XIAO nRF52840 Sense Plus](https://wiki.seeedstudio.com/XIAO_BLE/) | [link](https://wiki.seeedstudio.com/XIAO_BLE/) | ⭐⭐ | ✅ | ✅ | ✅ | — | ✅ 2 MB | ✅ IMU, Mic | — | XIAO |
| [Adafruit Feather nRF52840 Express](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather) | [link](https://www.adafruit.com/product/4062) | ⭐⭐⭐⭐ | ✅ | — | ✅ | — | ✅ 2 MB | — | — | FeatherWing |
| [Adafruit Feather nRF52840 Sense](https://learn.adafruit.com/adafruit-feather-sense) | [link](https://www.adafruit.com/product/4516) | ⭐⭐⭐⭐⭐ | ✅ | — | ✅ | — | ✅ 2 MB | ✅ Multiple | — | FeatherWing |
| [Adafruit ItsyBitsy nRF52840 Express](https://learn.adafruit.com/adafruit-itsybitsy-nrf52840-express) | [link](https://www.adafruit.com/product/4481) | ⭐⭐⭐ | — | ✅ | ✅ | — | ✅ 2 MB | — | — | — |
| [Arduino Nano 33 BLE Rev2](https://docs.arduino.cc/hardware/nano-33-ble-rev2/) | [link](https://docs.arduino.cc/hardware/nano-33-ble-rev2/) | ⭐⭐⭐ | — | — | ✅ | — | — | ✅ IMU | — | Nano |
| [Arduino Nano 33 BLE Sense Rev2](https://docs.arduino.cc/hardware/nano-33-ble-sense-rev2/) | [link](https://docs.arduino.cc/hardware/nano-33-ble-sense-rev2/) | ⭐⭐⭐⭐ | — | — | ✅ | — | — | ✅ Multiple | — | Nano |
| [SparkFun Pro nRF52840 Mini](https://learn.sparkfun.com/tutorials/sparkfun-pro-nrf52840-mini-hookup-guide) | [link](https://learn.sparkfun.com/tutorials/sparkfun-pro-nrf52840-mini-hookup-guide/introduction) | ⭐⭐⭐⭐⭐ | ✅ | — | ✅ | — | — | — | — | Qwiic |
| [Makerdiary nRF52840-MDK](https://wiki.makerdiary.com/nrf52840-mdk/) | [link](https://wiki.makerdiary.com/nrf52840-mdk/) | ⭐⭐⭐⭐ | — | — | ✅ | ✅ DAPLink | ✅ 8 MB | — | — | — |
| [Nordic nRF52840 Dongle](https://www.nordicsemi.com/Products/Development-hardware/nrf52840-dongle) | [link](https://www.nordicsemi.com/Products/Development-hardware/nrf52840-dongle) | ⭐⭐ | — | — | — | — | — | — | — | — |
| [Makerdiary nRF52840-MDK USB Dongle](https://wiki.makerdiary.com/nrf52840-mdk-usb-dongle/) | [link](https://makerdiary.com/products/nrf52840-mdk-usb-dongle) | ⭐⭐ | — | — | — | — | — | — | — | — |
| [Nordic nRF52840 DK](https://www.nordicsemi.com/Products/Development-hardware/nRF52840-DK) | [link](https://www.nordicsemi.com/Products/Development-hardware/Nrf52840-DK) | ⭐⭐⭐⭐⭐ | — | — | ✅ | ✅ J-Link | ✅ 8 MB | — | — | Arduino Uno |

### Comparison Criteria

The table weighs *board-specific features*:

| Feature | Meaning |
| --- | --- |
| Cost | Approximate typical retail price: <br/>⭐ below €10<br/>⭐⭐ €10–19<br/>⭐⭐⭐ €20–29<br/>⭐⭐⭐⭐ €30–44<br/>⭐⭐⭐⭐⭐ €45 and above.<br/>(*more stars indicate higher price, not necessarily better quality*) |
| Li-Ion Charger | **Charging** circuitry, not just battery power input. |
| Compact Size | PCB dimensions of approximately 40 x 25 mm or less, excluding protruding connectors. |
| 20+ GPIOs | At least 20 accessible GPIOs, potentially including additional solder pads and multiplexed NFC pins. |
| Integrated Debugger | Separate onboard programming and hardware debugging circuitry. A USB bootloader alone does not qualify. |
| External Flash | External flash memory beyond the 1 MB already integrated into the MCU. |
| Onboard Sensors | Integrated application sensors such as accelerometers, gyroscopes, microphones, and environmental sensors. |
| Switchable Peripheral Power | Dedicated peripheral supply that can be switched off by firmware while the MCU continues to operate. |
| Expansion System | Compatibility with an established accessory ecosystem or expansion board form factor. |



> [!NOTE]
> More checkmarks do not necessarily make a board better. For ultra-low-power applications, additional components can actually be a disadvantage if they cannot be completely powered down. An inexpensive, minimalist board may be a much better choice than a fully equipped development kit.


Board names and hardware revisions matter. For example, the **XIAO Sense** and **Sense Plus** have sensors that the respective standard models do not have, and the original **Arduino Nano 33 BLE Sense** uses different sensors from the **Rev2** version. 

Always check the exact variant before selecting libraries or ordering accessories.

### Which Board Should I Choose?

| Application | Good Starting Point | Reason |
| --- | --- | --- |
| Battery-powered wireless remote with many buttons | nRF52840 Pro Micro or nice!nano | great bang for the buck |
| Small wearable or a wireless sensor | XIAO nRF52840 | Small footprint  |
| Motion- or sound-triggered wireless device | XIAO nRF52840 Sense |  accelerometer, gyroscope, and microphone |
| Compact with many GPIOs | XIAO nRF52840 Plus or ItsyBitsy | many GPIOs but no charger integrated |
| Beginner-friendly | Feather nRF52840 Express | Well-documented, connectors |
| Sensor experiments and TinyML | Arduino Nano 33 BLE Sense Rev2 or Feather Sense | Many onboard sensors; less additional wiring |
| USB receiver for a wireless remote | Nordic nRF52840 Dongle | Plugs directly into the PC |
| Developing and debugging custom low-level firmware | Nordic nRF52840 DK or Makerdiary MDK | Onboard debugger |
| Thread / Zigbee protocol development | Nordic DK, with a second radio-capable board or dongle | Reference hardware, SDK examples |

## GPIO Count and Form Factor

The nRF52840 offers 48 GPIOs at the chip level, but not every development board makes them all available. 

Some pins are occupied by oscillators, onboard sensors, external flash, LEDs, battery voltage measurement circuitry, or other board-specific functions. The package or wireless module used on a particular board can further limit the accessible pins.

| Board / Form Factor | Practical Consideration |
| --- | --- |
| Pro Micro-compatible | Roughly 33 x 18 mm for the TENSTAR boards examined here; 18 side-header GPIOs and three extra inner GPIOs, including two multiplexed NFC pins |
| XIAO | Around 21 x 18 mm; standard versions have 11 general-purpose edge pins, Plus versions provide more connections including underside pads |
| ItsyBitsy | Around 36 x 18 mm; 21 digital I/O pins according to Adafruit, six of which can be analog inputs |
| Feather | Larger breadboard-friendly format, with battery connector and expansion accessory ecosystem |
| Arduino Nano | Familiar 45 x 18 mm format; 3.3 V logic despite similarity to classic 5 V Nano boards |
| Nordic Dongle | 15 GPIOs on castellated contacts; direct USB connection rather than a conventional breadboard layout |
| Nordic DK | Large development kit with extensive header access, buttons, LEDs, and debugging facilities |

Unlike many older MCUs, Nordic's peripheral pin selection is flexible. Interfaces such as UART, SPI, I2C (`TWI` / `TWIM`), and PWM can be assigned to suitable GPIOs using the relevant `PSEL` registers, subject to the peripheral's electrical restrictions and framework support.

This is particularly useful on a small board: you are not necessarily restricted to the pins labeled `SDA`, `SCL`, `TX`, or `RX`. 

However, don't confuse the freedom to reassign peripherals with the ability to make every GPIO an analog input. The nRF52840 has eight external `SAADC` input channels, and a board may expose only a subset.

> [!IMPORTANT]
> The nRF52840 uses ports `P0` and `P1`. A board's printed pin name, an Arduino pin number, and the actual Nordic GPIO name can be three different things. For example, Nordic GPIO `P1.04` has the raw linear number `36`, but that number need not be the corresponding Arduino pin index. Always use the pinout and board definition for your exact board.

## Power Supply Architecture

This is where nRF52840 development boards differ most significantly, which is important for battery-powered DIY projects.

The MCU supports normal-voltage and high-voltage supply configurations. 

Depending on the board design, the internal regulator can accept a higher supply voltage at `VDDH` and generate the MCU logic supply at `VDD`. Other boards use an external regulator and operate the MCU from an already regulated supply. 

See Nordic's [power supply documentation](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/power.html) and [reference circuitry](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ref_circuitry.html).

| Board Feature | Why It Matters |
| --- | --- |
| Integrated battery charger | Eliminates a separate charging module, but does not necessarily provide battery protection |
| Automatic USB / battery power selection | Lets the MCU operate while a battery is charging; the actual charging and load-sharing circuitry must be checked |
| Low-quiescent-current regulator | Essential if the device spends most of its time asleep |
| Switchable peripheral supply | Allows external displays, sensors, and LEDs to be physically turned off while the MCU remains operational |
| Battery voltage measurement | Useful for detecting low battery voltage and estimating remaining charge; the measurement may behave differently while USB is connected |
| Power indicator LEDs | Can consume far more current than a sleeping MCU; check whether they can be disabled |
| External DC/DC components | Determine whether the internal switching regulators can actually be used |

The meaning of labels such as `RAW`, `BAT`, `VIN`, `VCC`, `3V3`, and `VBUS` is board-specific. On the TENSTAR nRF52840 Pro Micro examined in the detailed article, for example, `RAW` is connected to the single-cell battery terminal, **not** to the 5 V USB input. Applying 5 V to it could damage or overcharge a connected battery.

Likewise, a USB-C connector does not mean that the GPIOs are 5 V tolerant. Check the actual logic voltage before connecting external devices, especially 5 V Arduino accessories or LED strips.

## Battery Charging and Battery Monitoring

The MCU can be powered from a single LiIon/LiPo cell, so this is featured in all boards. An integrated charger **added on board-level** can be one of the biggest practical advantages. A (BMS-protected) rechargeable lithium cell can then be connected directly to the dedicated battery terminals and charged via the USB connector.

### Charge Current
With integrated chargers, always check the actual charge current: Small cells (i.e. used inside keyboards and wearables) may require a much lower charge current than is supplied. 

The original nice!nano v2 documents two charge-current settings (100 mA and 500 mA). Inexpensive compatible boards can use different chargers and programming resistors. The XIAO family provides its own charging and battery measurement circuit; on the standard XIAO nRF52840 (Sense), Seeed documents the `READ_BAT_ENABLE` control and the `AIN7_BAT` measurement input. These board-specific details are not interchangeable.


*Test the charging current before permanently attaching a battery that may not be able to handle the charging current.*



## Onboard Sensors and External Memory

Some boards have sensor-equipped variants. The XIAO Sense adds motion sensing and a digital microphone; the Feather Sense and Arduino Nano 33 BLE Sense provide broader environmental sensor capabilities. This can save wiring and keep the device very small.

On the contrary, permanently powered sensors, RGB LEDs, and external flash contribute to standby power consumption. Select a simpler board if you do not actually need those components as they may wreck low energy consumption.

Many XIAO and Adafruit Express boards add 2 MB of external QSPI flash. This is especially useful for CircuitPython files and data logging. It does not increase the MCU's 256 KB RAM, nor is it automatically available as additional application flash in every framework. Makerdiary's MDK goes even further with 8 MB of external QSPI flash.

*Extensive memory requirements may be an indicator that nRF52840 is no longer the best choice for your particular use case in the first place.*

### Antenna and Wireless Interfaces

All nRF52840 boards have the same underlying multiprotocol 2.4 GHz radio, but their usable range depends on the antenna design, enclosure, orientation, and surrounding objects. Some use a PCB antenna, others a ceramic antenna or a shielded radio module.

Bluetooth LE, Thread, Zigbee, and proprietary 2.4 GHz protocols require suitable firmware. Support at the chip level does not mean that every board ships with these protocol stacks or that all Arduino libraries support them. 

The nRF52840 has neither Wi-Fi nor Bluetooth Classic. A Thread border router, Zigbee coordinator, or a BLE gateway is a separate system function that requires the right software and network interfaces.

NFC on the nRF52840 is an NFC-A **tag** interface, not a general-purpose NFC reader. It requires a suitable external antenna and matching circuit. 

If the `NFC1` and `NFC2` pins are available on a board, they may alternatively be configured as GPIOs, subject to the hardware and `UICR` configuration.

*If you encounter an nRF52840 board advertised as supporting LoRa, remember that LoRa requires a separate radio chip, such as the SX1262. The Nordic MCU itself does not provide sub-GHz LoRa communication.*

## Programming and Development

Unlike many ESP32 devices, the nRF52840 has no immutable ROM USB firmware-upload bootloader. The native USB hardware is present, but a working USB bootloader or external programmer is necessary to install new applications. 

This makes the factory configuration of a board particularly relevant.

| Programming Method | Typical Boards | What You Need |
| --- | --- | --- |
| `UF2` mass-storage bootloader | nice!nano, many Pro Micro-compatible boards, XIAO, Adafruit Express | USB data cable and a compatible `.uf2` file |
| Arduino USB bootloader | Arduino Nano 33 BLE (Sense) | Arduino IDE with the appropriate board package, or compatible command-line tools |
| Nordic USB `DFU` | Nordic nRF52840 Dongle | nRF Connect Programmer or compatible `nrfutil` tools, appropriate application image |
| Integrated `SWD` debugger | Nordic DK, Makerdiary MDK | USB cable and supported debugger tools (J-Link or DAPLink respectively) |
| External `SWD` programmer | Boards with accessible debug pads | Compatible programmer, correct target voltage, `SWDIO`, `SWDCLK`, and `GND` connections |

`UF2` is a file format, not a guarantee of firmware compatibility. Two boards with identical MCUs can have different flash layouts, bootloaders, wireless stacks, pin assignments, and peripheral power controls. 

On boards using a Nordic `SoftDevice`, the application must match the installed stack and its memory layout. Save `INFO_UF2.TXT` (if present) before experimenting with bootloader updates.

An integrated debugger is particularly valuable if you want to examine low-level registers, step through code, or recover from an incorrectly programmed bootloader. 

Nordic's DK even provides a debug-out connection for supported external targets. A USB dongle is not a replacement for a debugger, even though it can be programmed with custom firmware.

### Choosing a Framework



Since all programming environments (like *ArduinoIDE* or *platformio*) target the nRF52840 MCU and not a particular development board, they can all potentially work with *any* nRF52840-based development board.

However, the IDE needs a **framework** that breaks down the abstract commands to board hardware level. Such frameworks are called *Arduino*, *CircuitPython*, *Zephyr*, etc. 

#### Board Definition File Required
And here is the caveat: each framework uses **board definitions** that exactly define a given development board. Each board definition defines GPIO mappings, clock sources, voltage regulators, external flash, onboard peripherals, and the bootloader's memory layout. So in order to sensibly use a given framework, you **must ensure that your particular development board is supported** by the framework, in other words: that a board definition for your board type already exists.

If that is not the case, you can still program your board with the framework and IDE **provided you manually (and correctly) put together all of your board specs in your own board definition file** which is not trivial, to say the least.

The following tables list available board definitions for the individual development boards. Some are provided by the board manufacturer or framework maintainers, while others are community-maintained.

### Supported Board Definition Files

#### TENSTAR Pro Micro nRF52840 (SuperMini)

| Framework / Environment | Board Definition |
|---|---|
| Arduino IDE | `SuperMini nRF52840` ([nRFMicro Boards](https://github.com/pdcook/nRFMicro-Arduino-Core)) |
| PlatformIO / Arduino | `nicenano` ([Community BSP](https://github.com/ICantMakeThings/Nicenano-NRF52-Supermini-PlatformIO-Support)) |
| CircuitPython | [supermini_nrf52840](https://circuitpython.org/board/supermini_nrf52840/) |
| Zephyr | `promicro_nrf52840/nrf52840/uf2` |
| ZMK | `nice_nano_v2` (compatible target) |

Arduino and PlatformIO support is community-maintained. Hardware differences between individual clones may require adjustments.

#### nice!nano v2

| Framework / Environment | Board Definition |
|---|---|
| Arduino IDE | `SuperMini nRF52840` ([nRFMicro Boards](https://github.com/pdcook/nRFMicro-Arduino-Core)) |
| PlatformIO / Arduino | `nicenano` ([Community BSP](https://github.com/ICantMakeThings/Nicenano-NRF52-Supermini-PlatformIO-Support)) |
| CircuitPython | [nice_nano](https://circuitpython.org/board/nice_nano/) |
| Zephyr | `promicro_nrf52840/nrf52840/uf2` |
| ZMK | `nice_nano_v2` |

ZMK provides dedicated keyboard firmware support, whereas general-purpose Arduino development relies on community-maintained board packages.

#### Seeed Studio XIAO nRF52840 / Sense

| Framework / Environment | Board Definition |
|---|---|
| Arduino IDE | `Seeed XIAO nRF52840` |
| Arduino IDE (Sense) | `Seeed XIAO nRF52840 Sense` |
| PlatformIO / Arduino | `seeed-xiao-afruitnrf52-nrf52840` |
| PlatformIO / Arduino Mbed | `seeed-xiao-mbed-nrf52840` |
| CircuitPython | [Seeed_XIAO_nRF52840_Sense](https://circuitpython.org/board/Seeed_XIAO_nRF52840_Sense/) |
| Zephyr | `xiao_ble/nrf52840` |
| Zephyr (Sense) | `xiao_ble/nrf52840/sense` |

Seeed provides two Arduino board packages: one based on the Adafruit nRF52 core and another based on Mbed OS. Library compatibility may differ between the two. See the [official Seeed documentation](https://wiki.seeedstudio.com/XIAO_BLE/). PlatformIO requires the appropriate Seeed-supported platform package.

#### Seeed Studio XIAO nRF52840 Plus / Sense Plus

| Framework / Environment | Board Definition |
|---|---|
| Zephyr / nRF Connect SDK | `xiao_nrf52840_plus` |
| Zephyr / nRF Connect SDK (Sense Plus) | `xiao_nrf52840_plus/nrf52840/sense` |

The Plus variants are electrically similar to their regular counterparts but expose additional GPIO pins. Dedicated board definitions are preferable to ensure access to these additional pins.

#### Adafruit Feather nRF52840 Express

| Framework / Environment | Board Definition |
|---|---|
| Arduino IDE | `Adafruit Feather nRF52840 Express` |
| PlatformIO / Arduino | `adafruit_feather_nrf52840` |
| CircuitPython | [feather_nrf52840_express](https://circuitpython.org/board/feather_nrf52840_express/) |
| Zephyr | `adafruit_feather_nrf52840/nrf52840` |
| Zephyr (UF2 bootloader) | `adafruit_feather_nrf52840/nrf52840/uf2` |

Arduino support is provided by the [Adafruit nRF52 Arduino Core](https://github.com/adafruit/Adafruit_nRF52_Arduino).

#### Adafruit ItsyBitsy nRF52840 Express

| Framework / Environment | Board Definition |
|---|---|
| Arduino IDE | `Adafruit ItsyBitsy nRF52840 Express` |
| PlatformIO / Arduino | `adafruit_itsybitsy_nrf52840` |
| CircuitPython | [itsybitsy_nrf52840_express](https://circuitpython.org/board/itsybitsy_nrf52840_express/) |
| Zephyr | `adafruit_itsybitsy/nrf52840` |

Older Zephyr versions use the board name `adafruit_itsybitsy_nrf52840`.

#### Arduino Nano 33 BLE / BLE Sense

| Framework / Environment | Board Definition |
|---|---|
| Arduino IDE | `Arduino Nano 33 BLE` |
| PlatformIO / Arduino | `nano33ble` |
| CircuitPython | [arduino_nano_33_ble](https://circuitpython.org/board/arduino_nano_33_ble/) |
| Zephyr | `arduino_nano_33_ble@rev1/nrf52840` |
| Zephyr (Sense) | `arduino_nano_33_ble@rev1/nrf52840/sense` |

CircuitPython requires replacing the original Arduino bootloader.

#### Arduino Nano 33 BLE / BLE Sense Rev2

| Framework / Environment | Board Definition |
|---|---|
| Arduino IDE | `Arduino Nano 33 BLE` |
| CircuitPython | [arduino_nano_33_ble_rev2](https://circuitpython.org/board/arduino_nano_33_ble_rev2/) |
| Zephyr | `arduino_nano_33_ble@rev2/nrf52840` |
| Zephyr (Sense) | `arduino_nano_33_ble@rev2/nrf52840/sense` |

The second hardware revision uses different onboard sensors, making revision-specific board definitions particularly important for the Sense variant.

#### SparkFun Pro nRF52840 Mini

| Framework / Environment | Board Definition |
|---|---|
| Arduino IDE | `SparkFun Pro nRF52840 Mini` |
| CircuitPython | [sparkfun_nrf52840_mini](https://circuitpython.org/board/sparkfun_nrf52840_mini/) |
| Nordic nRF5 SDK | Custom board configuration |

SparkFun provides [instructions for adding its board definition](https://learn.sparkfun.com/tutorials/nrf52840-development-with-arduino-and-circuitpython/arduino-installation) to the Adafruit nRF52 Arduino Core.

#### Makerdiary nRF52840 MDK

| Framework / Environment | Board Definition |
|---|---|
| PlatformIO | `nrf52840_mdk` |
| CircuitPython | [makerdiary_nrf52840_mdk](https://circuitpython.org/board/makerdiary_nrf52840_mdk/) |
| Zephyr | `nrf52840_mdk/nrf52840` |

Board documentation: [Makerdiary](https://wiki.makerdiary.com/nrf52840-mdk/) · [PlatformIO](https://docs.platformio.org/en/latest/boards/nordicnrf52/nrf52840_mdk.html) · [Zephyr](https://docs.zephyrproject.org/latest/boards/makerdiary/nrf52840_mdk/doc/index.html)

#### Makerdiary nRF52840 MDK USB Dongle

| Framework / Environment | Board Definition |
|---|---|
| CircuitPython | [makerdiary_nrf52840_mdk_usb_dongle](https://circuitpython.org/board/makerdiary_nrf52840_mdk_usb_dongle/) |
| Zephyr | `nrf52840_mdk_usb_dongle/nrf52840` |

Board documentation: [Makerdiary](https://wiki.makerdiary.com/nrf52840-mdk-usb-dongle/) · [Zephyr](https://docs.zephyrproject.org/latest/boards/makerdiary/nrf52840_mdk_usb_dongle/doc/index.html)

#### Nordic nRF52840 Dongle (PCA10059)

| Framework / Environment | Board Definition |
|---|---|
| CircuitPython | [pca10059](https://circuitpython.org/board/pca10059/) |
| Zephyr / nRF Connect SDK | `nrf52840dongle/nrf52840` |
| Nordic nRF5 SDK (legacy) | `PCA10059` |

#### Nordic nRF52840 DK (PCA10056)

| Framework / Environment | Board Definition |
|---|---|
| Arduino IDE (Adafruit Core) | `Nordic nRF52840 DK` |
| CircuitPython | [pca10056](https://circuitpython.org/board/pca10056/) |
| Zephyr / nRF Connect SDK | `nrf52840dk/nrf52840` |
| Nordic nRF5 SDK (legacy) | `PCA10056` |

The Nordic DK is the reference development board for the nRF52840 and is particularly well suited for development using Nordic's own SDK. Its Arduino board definition is provided by Adafruit but is not officially supported by Adafruit.

## Screening Inexpensive Boards

The low-cost Pro Micro-compatible boards are particularly attractive for DIY because they offer sophisticated battery features in a small form factor. 

However, visually identical boards can contain different silicon revisions or supporting components. PCB color is not proof of quality, and a more recent date code does not necessarily indicate a more recent silicon revision.

For a battery-powered project, a simple incoming inspection is worthwhile:

1. Identify the exact board, MCU marking, available pinout, and installed bootloader. If appropriate, read the electronic silicon identifier in `FICR.INFO.VARIANT` and compare it with Nordic's [compatibility matrix](https://docs.nordicsemi.com/r/bundle/comp_matrix_nrf52840/) and errata.
2. Verify firmware upload and recovery with a simple LED blink application before connecting external circuitry.
3. Check battery terminal polarity, rail voltages, charger behavior, and whether a claimed switchable supply actually turns off.
4. Measure the board's standby current on battery power, with USB and the debugger disconnected and no external peripherals attached. Reset after uploading firmware.
5. Test wireless stability and verify the antenna has adequate clearance in the intended enclosure.

The [detailed TENSTAR board article](./TENSTAR%20nRF52840%20Pro%20Micro/) discusses these checks, common component-related issues, and remedies in much more detail.

## Further Reading

| Resource | Content |
| --- | --- |
| [nRF52840 Product Specification](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/) | Official MCU specifications, peripherals, power modes, and electrical characteristics |
| [Nordic Developer Academy](https://academy.nordicsemi.com/) | Free training in Bluetooth LE, nRF Connect SDK, and embedded development |
| [Zephyr Board Documentation](https://docs.zephyrproject.org/latest/boards/index.html) | Hardware descriptions, board identifiers, programming instructions |
| [ZMK Supported Hardware](https://zmk.dev/docs/hardware) | Popular wireless keyboard controllers and board support |
| [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader) | USB firmware upload, UF2, and supported board configurations |
| [CircuitPython Board Downloads](https://circuitpython.org/downloads) | Board-specific Python firmware and bootloader requirements |
| [nRFMicro Community Wiki](https://github.com/joric/nrfmicro/wiki/Alternatives) | Pro Micro-compatible wireless keyboard boards and known hardware variations |
| [Nordic Power Profiler Kit II](https://www.nordicsemi.com/Products/Development-hardware/Power-Profiler-Kit-2) | Current measurements and energy optimization |

> Tags: Nordic, nRF52840, Development Board, Bluetooth LE, Thread, Zigbee, Pro Micro, nice!nano, XIAO, Feather, Arduino, USB, UF2, SWD, Battery, Low Power

[Visit Page on Website](https://done.land/components/microcontroller/families/nordic/nrf52840/developmentboards?935290121614261700) - created 2026-12-13 - last edited 2026-12-13
