<img src="/assets/images/processor.png" width="80%" height="80%" />

# nRF52840 Microcontroller

> Ultra-Low-Power Wireless Microcontroller With Bluetooth LE, Thread, Zigbee, Native USB, And Sophisticated Power Management

The *nRF52840* from [Nordic Semiconductor](../) is a particularly interesting alternative to [ESP32](https://done.land/components/microcontroller/families/esp/esp32/) when you want to build a battery-operated device: a wireless remote control, a sensor that runs for months on a battery, or even a wireless keyboard.

Unlike many general-purpose microcontrollers, the *nRF52840* was designed from the outset for energy-efficient wireless communication. Its low power consumption is not limited to deep sleep: it can retain its state, react to external events, and maintain a Bluetooth LE connection while the CPU spends most of its time asleep.

## Overview

Nordic [announced the nRF52840 in December 2016](https://ns-sc10-prod-northeurope-cm.azurewebsites.net/Nordic-news/2016/12/New-Product-nRF52840-Bluetooth-low-energy-SoC), just as Bluetooth 5 was introduced. [Volume production was announced in March 2018](https://www.nordicsemi.com/Nordic-news/2018/03/Volume-production-of-the-Nordic-Semiconductor-nRF52840-SoC).

Its original target was not the DIY market, but commercial devices that needed reliable wireless communication with very little energy: computer peripherals, wearables, fitness sensors, smart-home sensors, industrial IoT devices and remote controls. Compared to its predecessor, the *nRF52832*, it provided four times the RAM, twice the flash, a more capable radio and native USB.

### Relevant nRF52 Models

The *nRF52840* is one member of the nRF52 family. It is often the easiest starting point for DIY because its memory and interfaces leave more room for experiments.

| MCU | Flash | RAM | USB Device | IEEE 802.15.4 | High-Voltage Supply |
| --- | --- | --- | --- | --- | --- |
| nRF52832 | Up to 512 KB | Up to 64 KB | ❌ | ❌ | ❌ |
| nRF52833 | 512 KB | 128 KB | ✅ | ✅ | ✅ |
| nRF52840 | 1 MB | 256 KB | ✅ | ✅ | ✅ (package dependent) |

For new commercial designs, Nordic's newer nRF53 and nRF54 families are also worth considering. For DIY, the availability of affordable boards, existing firmware and libraries can be more important than having the latest MCU.

See the [Nordic nRF52 series overview](https://www.nordicsemi.com/Products/nRF52-Series) and [nRF52840 product page](https://www.nordicsemi.com/Products/nRF52840).


## Quick Selection Guide

The nRF52840 is a good choice when a project is dominated by waiting for events or communicating small amounts of data wirelessly rather than performing sustained high-speed computation.

| You Want To... | Good Choice? | Remark |
| --- | --- | --- |
| Build a battery-operated wireless remote or keyboard | ✅ Excellent | Low-power GPIO wake, BLE HID or custom wireless protocol |
| Build a sensor that transmits every few minutes | ✅ Excellent | Low idle current and autonomous peripherals |
| Build a USB-to-BLE gateway | ✅ Excellent | Native USB and BLE central/peripheral functionality |
| Build a Zigbee or Thread sensor | ✅ Good | Supported radio; choose compatible SDK and device role |
| Build a Matter-over-Thread endpoint | ✅ Possible | Check available flash/RAM and SDK support for the intended application |
| Connect directly to your home WiFi or MQTT broker via WiFi | ❌ | Use a WiFi-capable ESP32 or an external gateway |
| Play audio through a typical Bluetooth speaker | ❌ | No Bluetooth Classic A2DP or standard LE Audio isochronous transport |
| Connect I2S microphones or DACs | ✅ Good | Basic digital audio capture/playback; limited processing and memory |
| Drive WS2812 LEDs | ✅ Good | PWM/EasyDMA; LEDs and their power supply dominate consumption |
| Drive a large graphical touchscreen or camera | ⚠️ Limited | Prefer ESP32-S3 or another MCU with larger memory and display/camera interfaces |
| Build a flexible high-speed digital protocol analyzer | ⚠️ Limited | RP2040/RP2350 with PIO is often more suitable |
| Measure analog signals with laboratory-grade precision | ⚠️ Limited | Use an external ADC and suitable reference/front end |
| Power a small project from a 1S Li-Ion cell | ✅ Good | High-voltage capable package and suitable external power circuitry required |


## Real-World ESP32 Comparison

Since many DIY makers are already familiar with ESP32 microcontrollers, using the popular **ESP32-S3** as a reference makes it easier to put the **nRF52840**'s capabilities, strengths, and limitations into practcal perspective:

### Versatility vs. Power Efficiency
While [ESP32 microcontrollers](https://done.land/components/microcontroller/families/esp/esp32/) excel at **versatility**, the *nRF52840* excels at **energy efficiency**. Both are excellent general-purpose microcontrollers, but they have been designed with different priorities.

ESP32 combines considerable computational power, generous memory, and WiFi connectivity, making it an excellent choice for anything from simple home automation devices to sophisticated multimedia applications.

The *nRF52840*, on the other hand, is particularly attractive for battery-powered devices. It combines an exceptionally power-efficient radio with sophisticated power management and intelligent peripherals that can operate largely independently of the CPU, allowing the CPU to remain asleep for much of the time without compromising responsiveness.

### Integrated LiIon Battery Support
Unlike ESP32, the *nRF52840* is also designed to operate directly from a single Li-ion battery (when using a compatible chip package). It features integrated voltage regulation and can measure its own supply voltage, enabling battery state-of-charge (SOC) estimation without additional circuitry or sacrificing GPIOs. Only battery charging and protection require external components.

### Comparison Table
Here is a quick comparison with the popular ESP32-S3:

| Feature | ESP32-S3 | nRF52840 |
|---|---|---|
| Primary strength | **Versatility** | **Energy efficiency** |
| Deepest sleep current (chip only) | 7 µA | **0.4 µA** |
| Real-world active current (development board, radio off) | 30–80 mA | **3–15 mA** |
| Real-world active current (development board, radio in use) | 80–150 mA (WiFi) | **5–20 mA (BLE)** |
| Real-world deep sleep current (generic development board) | 0.5–5 mA | **5–100 µA** |
| Real-world deep sleep current (power-optimized development board) | 10–30 µA | **2–10 µA** |
| Native battery support | Requires external voltage regulator and voltage monitoring circuitry | **Direct Li-ion supply, integrated voltage regulation and voltage monitoring** |
| Radio | **WiFi**, Bluetooth LE | Bluetooth LE, **Thread, Zigbee, proprietary 2.4 GHz** |
| CPU | **Dual-core Xtensa LX7** | Single-core ARM Cortex-M4F |
| Clock speed | **240 MHz** | 64 MHz |
| Computational power (CoreMark) | **614 single-core / 1182 dual-core** | 212 |
| Flash memory | **Typically 4–16 MB** | 1 MB |
| Internal RAM | **512 KB** | 256 KB |
| PSRAM | **Optional, typically 2–16 MB** | Not supported |
| GPIOs | Up to 45 | **Up to 48** |
| ADC | 12-bit, 20 channels | 12-bit, 8 channels, programmable gain |
| Native USB | Device and host | Device only |

> The real-world current consumption figures are rough estimates for typical development boards without external peripherals. Actual consumption depends heavily on board design, firmware, radio activity, and power management. Poorly designed boards of either family can consume substantially more. The radio figures represent active operation rather than the average consumption of an optimized wireless application.

In particular, **the deep sleep current specified in MCU datasheets can be misleading for DIY projects**: inefficient voltage regulators, permanently illuminated power LEDs, USB-to-UART chips, battery charging circuitry, and even poorly dimensioned pull-up resistors can increase standby consumption by several orders of magnitude.

Sources: [ESP32-S3 Specifications](https://www.espressif.com/en/products/socs/esp32-s3/), [nRF52840 Product Specification](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/), [Espressif Current Consumption Measurement Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-guides/current-consumption-measurement-modules.html), [ESP32 Board-Level Power Measurements](https://www.qoitech.com/blog/esp32-s3-c3-c6-sleep-power-consumption/), [Seeed XIAO nRF52840](https://www.seeedstudio.com/Seeed-XIAO-BLE-nRF52840-p-5201.html).

For projects involving cameras, graphical displays, web servers, or large amounts of data, ESP32 is typically the better choice. For wireless remote controls, keyboards, wearable devices, and autonomous sensors that are expected to operate for months or even years on a battery, the *nRF52840* is often the more appropriate microcontroller.

## Why It Became Popular In DIY

The same requirements apply to many DIY projects. A wireless keyboard or remote control, for example, needs to react immediately to a key press, but should consume virtually no energy the rest of the time.

Several developments made the chip accessible beyond its original industrial audience:

| Development | Why It Matters |
| --- | --- |
| [Arduino support](https://github.com/adafruit/Adafruit_nRF52_Arduino) | Familiar C++ development environment and reusable libraries |
| [CircuitPython support](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather) | Interactive programming and easy access to Bluetooth LE |
| [UF2 bootloaders](https://github.com/adafruit/Adafruit_nRF52_Bootloader) | Firmware can be installed by copying a file to a virtual USB drive on compatible boards |
| [ZMK](https://zmk.dev/) | Open-source firmware for wireless keyboards, including split keyboards |
| Compact, inexpensive development boards | No need to design a radio PCB or solder the bare chip |

In particular, the wireless mechanical keyboard community helped establish the *nRF52840* as a readily available DIY microcontroller. The combination of low power consumption, native USB and Bluetooth LE makes it equally useful for many other types of wireless controls.

## Features And Specifications

| Feature | nRF52840 |
| --- | --- |
| CPU | Single-core 32-bit Arm Cortex-M4F, 64 MHz |
| Floating point / DSP | Single-precision FPU, DSP instructions |
| Internal flash | 1 MB |
| Internal RAM | 256 KB |
| GPIOs | Up to 48, depending on chip package |
| Normal supply (VDD) | 1.7–3.6 V |
| High-voltage supply (VDDH) | 2.5–5.5 V (not available on QFN48) |
| GPIO logic level | VDD, not VDDH; not 5 V tolerant |
| Bluetooth LE | 1M, 2M and Coded PHY (long range) |
| IEEE 802.15.4 | 2.4 GHz, 250 kbit/s (Thread, Zigbee) |
| Proprietary radio | 2.4 GHz, up to 2 Mbit/s |
| Radio TX power | Up to +8 dBm |
| NFC | NFC-A tag, including wake on field detection |
| USB | Full-speed USB device, 12 Mbit/s |
| ADC | 8 external analog inputs, 12-bit native resolution, up to 200 ksample/s; oversampling available |
| Internal ADC inputs | VDD and VDDH/5 |
| DAC | ❌ |
| PWM | 4 units, 4 output channels per unit |
| SPI | Up to 4 master interfaces (one up to 32 MHz); peripheral resources shared |
| QSPI | Dedicated external flash interface, up to 32 MHz |
| I2C | Up to 2 master/slave interfaces |
| UART | 2 with EasyDMA |
| Digital audio | I2S and PDM |
| Timers / RTC | 5 × 32-bit timers, 3 low-frequency real-time counters |
| Hardware event routing | PPI (Programmable Peripheral Interconnect) |
| DMA | EasyDMA on supported peripherals |
| Quadrature decoder | Hardware support for rotary encoders |
| Security | CryptoCell 310, hardware random number generator, AES and other cryptographic acceleration |
| Debug | SWD (Serial Wire Debug) |
| Chip temperature | Internal temperature sensor |
| Operating temperature | -40 to +85 °C |

These are chip capabilities, not a promise that all resources are exposed or available simultaneously on a particular development board. Some peripherals share hardware instances or are reserved by a radio stack.

See the official [nRF52840 Product Specification](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/keyfeatures_html5.html).

### UART And USB Support

The nRF52840 can connect directly to a USB host without a separate CH340 or CP2102 USB-to-UART converter. It can act as a virtual COM port, keyboard, mouse, or another USB device, provided the appropriate firmware implements that functionality.

| Function | Supported? | Remark |
| --- | --- | --- |
| USB CDC (virtual COM port) | ✅ | Implemented by firmware; no physical UART required |
| USB HID | ✅ | Keyboard, mouse, custom HID device |
| USB mass storage | ✅ | Used by UF2 bootloaders, for example |
| USB host | ❌ | Cannot directly host a USB keyboard or flash drive |
| USB supply detection | ✅ | Independent of USB enumeration and data communication |
| USB firmware upload | ✅ | Requires a compatible pre-installed bootloader |
| Hardware debugging over native USB | ❌ | Use SWD and a suitable debug probe |

Unlike ESP32, there is no universal factory ROM USB flashing workflow for the nRF52840. A blank chip normally needs to be programmed via *SWD*. Many DIY boards come with a USB bootloader, so no additional programmer is needed for routine firmware uploads.

### Form Factor

The nRF52840 is available in three chip packages. They have the same CPU and memory configuration but not necessarily the same electrical capabilities.

| Package Code | Package | Dimensions | Remark |
| --- | --- | --- | --- |
| QIAA | aQFN73 | 7 × 7 mm | Up to 48 GPIOs, supports high-voltage supply |
| QFAA | QFN48 | 6 × 6 mm | Fewer GPIOs; normal-voltage supply only |
| CKAA | WLCSP | approx. 3.54 × 3.61 mm | Very compact wafer-level package, demanding PCB assembly |

> [!IMPORTANT]
> In the QFN48 package, VDD and VDDH are internally connected. Do not apply a 4.2 V Li-Ion battery or USB 5 V directly to these supply pins. The high-voltage supply mode described later applies only to the compatible packages.

For DIY, a pre-assembled radio module or development board is generally a better starting point than a bare chip. RF layout, antenna matching and the power-supply circuitry are already taken care of (provided the design is good).

See [Nordic pin assignments](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/pin.html) and [reference circuitry](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ref_circuitry.html).

### Memory

Unlike the ESP32 family, all production nRF52840 chip variants have the same internal flash and RAM: 1 MB and 256 KB, respectively.

| Memory | Practical Use |
| --- | --- |
| Internal flash (1 MB) | Firmware, persistent configuration, radio stack and bootloader (if used) |
| Internal RAM (256 KB) | Application variables, protocol buffers, stacks and DMA buffers |
| External QSPI flash (optional) | Large data files, logs, resources and, where supported, execute-in-place code |
| PSRAM | No supported memory-mapped PSRAM expansion comparable to ESP32-S3 |

A radio stack and bootloader may occupy a significant part of the internal flash. Likewise, Bluetooth, Thread and Matter require RAM for their own buffers. The advertised memory is therefore not all available to the application.

The memory is plentiful for most wireless sensors and controllers, but can quickly become a bottleneck for graphics. A single 320×480 RGB565 frame buffer already requires 307,200 bytes (300 KiB), more than the entire internal RAM. Use small displays, partial drawing buffers or an MCU with more memory for graphics-heavy projects.

## Identifying nRF52840

The middle line of the chip marking identifies the package, memory variant and silicon revision. For example, `QIAAC0` can be split into `QI` (package), `AA` (function variant) and `C0` (hardware build code prefix).

This is particularly useful when buying inexpensive development boards: apparently identical boards may contain different silicon revisions, even if they were purchased from the same vendor.

### Reading Chip Information From Firmware

The chip has factory-programmed information registers (*FICR*) that can be read without modifying flash or configuration. The following example uses Nordic's CMSIS device header and prints the part number, hardware variant and memory configuration.

````cpp
#include <nrf.h>
#include <stdio.h>
#include <stdint.h>

void printChipInfo()
{
    const uint32_t v = NRF_FICR->INFO.VARIANT;
    const char variant[] = {
        char(v >> 24), char(v >> 16),
        char(v >> 8), char(v), '\0'
    };

    printf("Part:    nRF%lX\n", (unsigned long)NRF_FICR->INFO.PART);
    printf("Variant: %s\n", variant);
    printf("Flash:   %lu KB\n", (unsigned long)NRF_FICR->INFO.FLASH);
    printf("RAM:     %lu KB\n", (unsigned long)NRF_FICR->INFO.RAM);
}
````

Route `printf()` to USB CDC, UART or another console in your development environment. The example is a function to include in firmware, not a standalone uploadable program. In Arduino, you can instead print these values using `Serial`.

| FICR Register | Address | Content |
| --- | --- | --- |
| INFO.PART | 0x10000100 | Part number (0x52840) |
| INFO.VARIANT | 0x10000104 | ASCII-encoded variant/build information |
| INFO.PACKAGE | 0x10000108 | Chip package |
| INFO.RAM | 0x1000010C | RAM in KB |
| INFO.FLASH | 0x10000110 | Flash in KB |

If you have an SWD debug probe and access protection is not enabled, these registers can also be inspected without replacing the installed firmware. A USB connection alone does not provide direct access to them unless the installed firmware or bootloader specifically supports that operation.

See [FICR documentation](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ficr.html) and the [compatibility matrix](https://docs.nordicsemi.com/r/bundle/comp_matrix_nrf52840/page/comp/nrf52840/nrf52840_ic_revision_overview.html).

## Power Management

This is arguably the most interesting aspect of the nRF52840 for DIY projects. Understanding its power architecture pays off when designing battery-operated devices.

### Supply Voltage And GPIO Voltage

The MCU supports two distinct supply configurations. In normal-voltage mode, VDD and VDDH are connected and supplied with a regulated voltage. In high-voltage mode, an internal regulator (*REG0*) converts the higher voltage at VDDH to the lower voltage at VDD.

<img src="images/nrf52840_power_domains.svg" width="100%" height="100%" />

<sup>Simplified power architecture: USB VBUS is a separate supply input for the USB interface. The diagram does not include required external components, charging or source selection.</sup>

| | Normal-Voltage Mode | High-Voltage Mode |
| --- | --- | --- |
| Supply | VDD and VDDH connected | VDDH only |
| Input voltage | 1.7–3.6 V | 2.5–5.5 V |
| GPIO logic voltage | Equals supply voltage | Equals regulated VDD (1.8–3.3 V, configurable) |
| REG0 | Bypassed | LDO or DC/DC |
| REG1 | LDO or DC/DC | LDO or DC/DC |
| Direct 1S Li-Ion supply | ❌ | ✅ (with suitable battery protection) |
| QFN48 compatible | ✅ | ❌ |

The GPIO voltage does not automatically become 5 V just because the chip is supplied with 5 V at VDDH. In high-voltage mode, it is configured via `UICR.REGOUT0` (factory default 1.8 V). Firmware or a bootloader may already have programmed this to a different voltage, commonly 3.3 V. Sufficient input headroom is required to maintain the selected output voltage.

> [!IMPORTANT]
> The nRF52840 does not contain a Li-Ion charger, battery protection circuit or automatic USB/battery power-path selector. These features, if present, are implemented externally. Also, VDD in high-voltage mode is not a general-purpose high-current power supply for displays or LED strips.

### Internal Switching Regulators

Both regulator stages can operate as linear regulators (*LDO*) or more efficient switching regulators (*DC/DC*). Their switching electronics are built into the MCU, but both DC/DC stages require external inductors and suitable decoupling components.

| Stage | Function | Enable Register |
| --- | --- | --- |
| REG0 | VDDH to VDD (high-voltage mode) | `NRF_POWER->DCDCEN0` |
| REG1 | VDD to internal system supply | `NRF_POWER->DCDCEN` |

The chip defaults to LDO operation after reset. Some development frameworks enable DC/DC operation during initialization. Check the actual PCB circuitry, silicon revision and SDK configuration before changing these registers. Never enable a DC/DC stage if its external circuitry is missing or unsuitable.

See the [POWER peripheral documentation](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/power.html) and [reference designs](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ref_circuitry.html).

### Sleep Modes

There are two fundamentally different low-power states:

| Feature | System ON (Idle) | System OFF |
| --- | --- | --- |
| Typical chip current at 3 V, minimal configuration | 1.5 µA (RTC wake, no RAM retention) | 0.4 µA (no RAM retention) |
| CPU | Asleep, resumes on interrupt | Powered down; wake causes reset |
| Application state | Can be retained | Must be restored, except explicitly retained RAM/registers |
| RTC wake | ✅ | ❌ |
| GPIO wake | ✅ | ✅ |
| Maintain Bluetooth connection | ✅ (periodic radio events increase average current) | ❌ |
| Typical use | Wireless remote, connected sensor | Shipping mode, long-term standby with external wake |

The datasheet figures are idealized chip-level currents under specific conditions. Retaining RAM, running clocks, active peripherals, connected radio activity and external circuitry increase real-world current.

For a wireless remote, System ON is often the better choice: there is no need to reboot or re-establish the Bluetooth connection for each button press. GPIO `SENSE` and the GPIOTE PORT event can wake the CPU when any of several buttons is operated, without continuously polling them. For the lowest idle current, choose the low-power PORT-event approach rather than allocating high-accuracy GPIOTE channels unnecessarily.

### USB Power Detection

The chip has a dedicated VBUS input for the USB interface and can detect whether USB power is present, even when no data connection has been established (for example, when plugged into a USB wall charger).

````cpp
bool usbPowered =
    (NRF_POWER->USBREGSTATUS & POWER_USBREGSTATUS_VBUSDETECT_Msk) != 0;
````

| Hardware Event | Function |
| --- | --- |
| `USBDETECTED` | USB supply detected |
| `USBREMOVED` | USB supply removed |
| `USBPWRRDY` | Internal USB regulator ready |

These events can be handled by interrupts rather than polling. When using an SDK or radio stack, use its corresponding driver/event API to avoid conflicting ownership of the POWER interrupt.

This is especially helpful when implementing separate operating profiles for USB-powered and battery-powered use. It detects voltage at the VBUS pin, however, not whether the battery is charging, and it only works if the circuit actually connects USB power to VBUS.

### Measuring Battery Voltage And SOC

The internal ADC (*SAADC*) can measure two supply voltages without connecting a voltage divider to an external GPIO:

| ADC Input | Measures |
| --- | --- |
| `VDD` | MCU logic supply voltage |
| `VDDHDIV5` | One fifth of the VDDH input voltage |

If a single-cell Li-Ion battery supplies VDDH directly (or via a low-resistance power-path MOSFET), measuring VDDH provides an approximate battery voltage. If the battery feeds a separate regulated supply, or USB power is selected instead, this measurement no longer represents the battery voltage.

The voltage can be converted to an approximate *state of charge* (SOC) using a lookup table appropriate for the battery chemistry. Measure with high-current peripherals disabled where practical to minimize the effect of voltage sag. For `VDDHDIV5`, Nordic specifies an ADC acquisition time of at least 10 µs.

This works well for a simple battery indicator or low-battery warning. For accurate SOC, charging-current measurements or coulomb counting, use a dedicated battery fuel gauge.

See [SAADC documentation](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/saadc.html).

## Autonomous Peripherals (PPI And EasyDMA)

While the nRF52840 is not a particularly fast MCU, its peripherals can perform many repetitive tasks without involving the CPU. This is a key reason for its energy efficiency.

* *PPI* connects peripheral events to hardware tasks, without a software interrupt in between.
* *EasyDMA* transfers data between supported peripherals and RAM without having the CPU move each byte or sample.

| Example | Hardware Approach |
| --- | --- |
| Periodic analog measurement | Timer/RTC event triggers ADC sample via PPI |
| Reading a pulse width | GPIO event captures timer value via PPI |
| Driving addressable LEDs | PWM sequences transferred from RAM by EasyDMA |
| Periodic sensor data exchange | SPI or UART with EasyDMA |

Only the processing of the collected data, or higher-level control, needs the CPU. This can improve timing determinism as well as reduce energy consumption. It does not replace the programmable I/O state machines found on RP2040/RP2350: PPI links existing peripheral functions rather than executing arbitrary pin-level programs.

## Real-World Power Consumption

When comparing boards, always measure current at the actual supply input, without a USB cable or attached debug probe unless those are part of the intended operating mode. A power LED, external regulator, pull-up resistor, flash chip or boost converter can consume far more than the MCU itself.

An illustrative example for a 500 mAh battery (idealized calculation, ignoring battery self-discharge, conversion losses and usable capacity):

| Average Current | Theoretical Runtime |
| --- | --- |
| 10 µA | 5.7 years |
| 100 µA | 208 days |
| 1 mA | 21 days |
| 10 mA | 50 hours |

The important figure is average current over a realistic usage cycle, including radio events and peripheral loads, not the lowest sleep current you can achieve in a test program. Use Nordic's [Online Power Profiler](https://www.nordicsemi.com/Products/Online-Power-Profiler) for radio and duty-cycle estimates.

## Caveats: Silicon Revisions

Like most complex MCUs, the nRF52840 has hardware anomalies (*errata*) that Nordic documents along with recommended workarounds. The revisions do not increase CPU speed or memory; they primarily address hardware behavior.

| Production Revision | Example Chip Marking | FICR Variant Pattern | Practical Relevance |
| --- | --- | --- | --- |
| 1 | QIAAC0 | `AACx` | REG0 DC/DC limitation in high-voltage mode, among other errata |
| 2 | QIAAD0 | `AADx` | Fixes several clock and power-management anomalies |
| 3 | QIAAF0 | `AAFx` | Later production silicon; revised debug access protection behavior |

Here, `x` represents a production digit. There were also pre-production engineering samples; consult the compatibility matrix for their distinct markings. A manufacturing date alone does not reliably identify the revision.

### Changes From Revision 1 To Revision 2

| Erratum | Issue Fixed | Practical Impact |
| --- | --- | --- |
| 192 | Low-frequency internal RC oscillator calibration error | More reliable timing when the internal LFRC is used |
| 197 | REG0 DC/DC output can drop on entering low-power modes | Particularly important for direct battery supply via VDDH |
| 201 | High-frequency clock startup event can occur twice | Relevant to low-level event handling |
| 202 | Startup may fail in high-voltage mode | More reliable startup under affected conditions |

Erratum 197 is especially relevant: on Revision 1, use REG0 as an LDO, or apply Nordic's workaround that prevents REG0 from entering ultra-low-power mode. The latter incurs approximately 300 µA in System ON idle and does not support external circuitry supply. REG1 DC/DC is not affected by this specific anomaly.

For a new battery-powered project using REG0 DC/DC, Revision 2 or 3 is preferable. If the circuit uses normal-voltage mode or REG0 in LDO mode, the older silicon may work equally well in practice.

### Errata That Still Matter

Even Revision 3 has hardware anomalies. In particular, Nordic's errata update dated May 11, 2026 documents several issues that can increase idle current by hundreds of microamps. They are conditional, not inevitable consequences of using these peripherals.

| Erratum | Peripheral | Potential Consequence |
| --- | --- | --- |
| 78 | TIMER | Higher current if stopped without appropriate shutdown handling |
| 195 | SPIM3 | Residual current after disabling the peripheral |
| 241 / 276 | SAADC | Approximately 400 µA extra current under the documented conditions |
| 246 | System sleep | Intermittent additional current when entering sleep |
| 275 | COMP | Approximately 300 µA extra current under the documented conditions |
| 277 | GPIO SENSE | Approximately 300 µA extra idle current with a specific rapid DETECT transition sequence |

For example, erratum 277 can occur when the combined GPIO DETECT signal changes from low to high to low to high within 0.5 µs and the sense condition remains active. Nordic suggests avoiding that transition sequence or using latched detection (`LDETECT`). This is particularly interesting when using GPIO wake-up for multiple push buttons.

Use a maintained SDK where possible, and verify whether it implements the relevant workarounds. Older community bootloaders and libraries may not contain fixes documented after their release. When developing bare-metal firmware, check the errata yourself.

| Official Reference | Use |
| --- | --- |
| [Revision 1 Errata](https://docs.nordicsemi.com/r/bundle/errata_nrf52840_rev1/) | Older production chips |
| [Revision 2 Errata](https://docs.nordicsemi.com/r/bundle/errata_nrf52840_rev2/) | Updated power-management silicon |
| [Revision 3 Errata](https://docs.nordicsemi.com/r/bundle/errata_nrf52840_rev3/) | Later production chips |
| [Erratum 197](https://docs.nordicsemi.com/r/bundle/errata_nrf52840_rev1/page/err/nrf52840/rev1/latest/anomaly_840_197.html) | REG0 DC/DC limitation |
| [Compatibility Matrix](https://docs.nordicsemi.com/r/bundle/comp_matrix_nrf52840/page/comp/nrf52840/nrf52840_ic_revision_overview.html) | Identify revisions and compatible software |

## Firmware And Debug Access

A USB bootloader is convenient, but does not make all nRF52840 firmware files interchangeable. An application must match the bootloader's flash layout, any required radio stack, and the board's hardware configuration.

| Issue | What To Check |
| --- | --- |
| UF2 firmware does not start | Application flash address, SoftDevice version (if used), board target |
| USB disappears after flashing | Firmware may not implement USB CDC; re-enter bootloader if available |
| GPIO levels unexpectedly low | Actual VDD and `UICR.REGOUT0` configuration |
| Cannot connect via SWD | Access port protection (APPROTECT), probe wiring, silicon revision |
| Higher-than-expected sleep current | Debug mode, clocks, peripheral shutdown, chip errata and external circuitry |

Revision 3 introduced updated access-port protection behavior. If a debug probe cannot read a protected chip, a recovery procedure may be possible via the control access port. **Recovery erases the existing flash and user configuration**, including an installed bootloader. Do not use it just to identify a working chip.

## Radio

The nRF52840 is a multiprotocol 2.4 GHz radio MCU. Rather than offering WiFi as ESP32 does, it is designed for shorter exchanges of data with low energy overhead.

### Supported Radio Technologies

| Technology | Data Rate (Raw PHY) | Typical Use |
| --- | --- | --- |
| Bluetooth LE 1M | 1 Mbit/s | Standard BLE sensors and peripherals |
| Bluetooth LE 2M | 2 Mbit/s | Faster transfers at suitable signal levels |
| Bluetooth LE Coded PHY | 125 / 500 kbit/s | Greater link budget at reduced data rate |
| IEEE 802.15.4 | 250 kbit/s | Thread and Zigbee |
| Proprietary 2.4 GHz | Up to 2 Mbit/s | Custom links, Nordic Enhanced ShockBurst (ESB) |
| ANT | Protocol-dependent | Sports and fitness devices; check stack availability/licensing |
| NFC-A | Tag interface (13.56 MHz) | Tap-to-pair or NFC wake; not a general NFC reader |

Actual application throughput is lower than the raw radio data rate. Radio range depends on both endpoints, the antenna, surroundings, PHY and transmit power. There is only one 2.4 GHz radio: compatible multiprotocol stacks share it in time rather than transmitting on multiple protocols simultaneously.

### Bluetooth LE

Bluetooth LE is particularly attractive because smartphones, tablets and most PCs already support it.

| Technique | Appropriate For |
| --- | --- |
| Advertising | Broadcasting small amounts of data without establishing a connection; ordinary advertisements are not acknowledged |
| GATT connection | Bidirectional communication with characteristics, notifications and indications |
| HID over GATT | Standard wireless keyboards, mice and other HID devices |
| Bluetooth Mesh | Low-rate distributed control networks with appropriate device roles |

For custom remotes, a GATT connection is often more useful than HID because arbitrary application data can be exchanged in both directions. The connection interval and peripheral latency are important tuning parameters for responsiveness and average current consumption. BLE link-layer reliability does not by itself confirm that a remote application actually performed an action: use an application-level acknowledgement when this matters.

Nordic provides a free [nRF Connect for Mobile](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-mobile) app for exploring BLE devices, their services and characteristics without having to write a companion app first.

### Proprietary Radio (Enhanced ShockBurst)

If both ends of a wireless link are under your control, Bluetooth LE is not mandatory. Nordic's Enhanced ShockBurst (ESB) implements a lightweight packet protocol with optional acknowledgements and automatic retransmissions. It can be an interesting alternative for custom point-to-point links or latency-sensitive remote controls.

Unlike BLE, it is not natively supported by smartphones or ordinary PC Bluetooth adapters. A second compatible radio MCU can act as a USB gateway. Security and higher-level application behavior must be designed separately.

### Zigbee, Thread And Matter

The IEEE 802.15.4 radio is also used by *Zigbee* and *Thread*. These are distinct networking protocols, and a compatible software stack is required in addition to the hardware.

| Technology | Remark |
| --- | --- |
| Zigbee | Low-power mesh network, typically requires a coordinator |
| Thread | IPv6-based low-power mesh network; a border router connects it to other IP networks |
| Matter | Application-layer smart-home standard; uses Thread or WiFi/Ethernet for operational communication, and often BLE for commissioning |

The nRF52840 can implement Matter-over-Thread devices, but does not have native WiFi. A battery-powered sleepy end device is generally a better match for the chip than a permanently listening router. Check the SDK compatibility and resource requirements before selecting the chip for a new Matter device.

## Development Environments

There is more than one way to develop firmware for the nRF52840. Choose according to the libraries, abstraction level and wireless protocol you need.

| Environment | Best Suited For |
| --- | --- |
| [Arduino (Adafruit nRF52 core)](https://github.com/adafruit/Adafruit_nRF52_Arduino) | Quick DIY prototypes and familiar Arduino libraries, compatible board targets |
| [PlatformIO Nordic nRF52](https://docs.platformio.org/en/latest/platforms/nordicnrf52.html) | Reproducible project configurations with supported board/framework combinations |
| [CircuitPython](https://circuitpython.org/downloads) | Rapid experimentation and interactive scripts on supported boards |
| [nRF Connect SDK](https://www.nordicsemi.com/Products/Development-software/nrf-connect-sdk) | Nordic's Zephyr-based SDK, advanced wireless protocols and low-power design |
| [Zephyr](https://docs.zephyrproject.org/latest/) | Open-source RTOS with drivers, Bluetooth and a broad board ecosystem |
| [nRF5 SDK](https://docs.nordicsemi.com/r/bundle/sdk_nrf5_v17.1.0/) | Legacy firmware using Nordic SoftDevices; in maintenance mode |
| [ZMK](https://zmk.dev/docs) | Wireless keyboard and input-device firmware |

> [!TIP]
> If you are new to Nordic microcontrollers, the free [Nordic Developer Academy](https://academy.nordicsemi.com/) is a particularly useful resource. Its courses cover Bluetooth LE, firmware development and low-power fundamentals. For more advanced hardware and firmware questions, consult [Nordic DevZone](https://devzone.nordicsemi.com/).

For most simple DIY projects, an existing Arduino-compatible core is a convenient entry point. For new, more complex wireless products, the nRF Connect SDK is the official starting point. Whatever the environment, verify support for the chosen board, bootloader and silicon revision before installing firmware.

> Tags: Microcontroller, Nordic, nRF52, nRF52840, Bluetooth LE, BLE, Zigbee, Thread, Matter, ESB, NFC, USB, UF2, SWD, EasyDMA, PPI, Battery, Low Power, SOC

[Visit Page on Website](https://done.land/components/microcontroller/families/nordic/nrf52840?919177121614261700) - created 2026-12-13 - last edited 2026-12-13
