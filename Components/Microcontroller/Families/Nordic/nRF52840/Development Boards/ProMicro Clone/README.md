<img src="/assets/images/processor.png" width="80%" height="80%" />

# TENSTAR nRF52840 Pro Micro

> Affordable Pro Micro-Compatible Wireless Microcontroller Board with Integrated Li-Ion Charging and Exceptional Low-Power Potential

The **nRF52840 Pro Micro** is an inexpensive development board that is particularly interesting for battery-operated DIY projects. It combines the [Nordic nRF52840](../../) with native USB, Bluetooth LE, an integrated single-cell Li-Ion charger, automatic power source selection, and a switchable peripheral power supply.


<img src="images/tenstar_red_black.webp" width="80%" height="80%" />


<sup>Two boards purchased from TENSTAR: the red version carries the `TENSTAR ROBOT` branding, the black version does not. Both are marked `ProMicro NRF52840` on the reverse.</sup>

## Overview

Unlike many battery-enabled ESP32 boards, this board is designed from the outset for low-power wireless operation. You can build a wireless keyboard, remote control, or sensor that wakes immediately when needed and spends most of its time consuming very little energy.

### Board Design

The **nRF52840 Pro Micro** board is based on the popular [nice!nano](https://nicekeyboards.com/docs/nice-nano/) concept, originally intended to replace the *ATmega32U4*-based **SparkFun Pro Micro** in custom mechanical keyboards with a Bluetooth-capable, battery-powered MCU.

The **nRF52840 Pro Micro** is a low-cost compatible design, not an original **nice!nano**. The keyboard community has made these boards popular, but they are just as useful outside keyboards.

Numerous versions and names of this board can be confusing:

| Name | Meaning |
| --- | --- |
| Pro Micro | Original Arduino-compatible board form factor introduced by SparkFun |
| nice!nano | Original nRF52840-based wireless keyboard controller using the Pro Micro form factor |
| SuperMini nRF52840 | Former name of the inexpensive nice!nano-compatible board |
| nRF52840 Pro Micro | Current name of the board design; also written as ProMicro nRF52840 |
| TENSTAR | Commercial supplier of the red and black variants examined in this article |

Boards that look almost identical can consume vastly different amounts of energy. Even PCB color is not a reliable indicator of silicon revision, component quality, or standby current.

This article examines two actual TENSTAR samples, explains the underlying design, and summarizes known issues from the community. Electrical properties not yet measured on these samples are explicitly identified as such.

Boards purchased from other sources may differ from the samples described here.

### Board Details

The board has approximately the same footprint as a classic Pro Micro (roughly 33 × 18 mm, excluding the protruding USB connector) and provides considerably more functionality. It is a useful starting point for makers who want to explore Nordic MCUs without designing their own PCB.

| Feature | TENSTAR nRF52840 Pro Micro |
| --- | --- |
| MCU | Nordic nRF52840-QIAA, 64 MHz ARM Cortex-M4F |
| Flash / RAM | 1 MB / 256 KB, integrated into MCU |
| Radio | Bluetooth LE, IEEE 802.15.4 (Thread / Zigbee), proprietary 2.4 GHz |
| Antenna | Onboard ceramic 2.4 GHz antenna |
| USB | USB-C, native full-speed USB device (12 Mbit/s) |
| GPIOs | 18 on side headers, 3 additional inner GPIOs |
| Analog inputs | 3 exposed ADC-capable GPIOs, plus internal supply measurement |
| Battery | Single-cell 4.2 V Li-Ion / LiPo, solder pads / holes `B+` and `B-` |
| Charger | `LTH7R`-marked IC on both samples, nominally around 100 mA on common versions; verify |
| Power selection | Automatic battery / USB selection, separate from battery charger |
| Peripheral supply | Switchable nominal 3.3 V output (`VCC`), controlled by `P0.13` |
| Indicators | One programmable LED, one charging LED (colors vary) |
| Debug interface | SWD pads on reverse |
| Firmware upload | UF2 over native USB on boards shipped with a compatible bootloader |
| External memory | No external flash or PSRAM identified on these samples |

### Key Benefits

These are the primary benefits of the boards over other boards and MCUs:

| Strength | Why It Matters |
| --- | --- |
| **Low power** | A suitable board and firmware can achieve standby currents in the single-digit µA range. |
| **Battery operation** | Connect a protected 1S cell directly; no separate charger board is required. |
| **USB power detection** | Firmware knows when USB power is supplied, even without an active USB data connection. |
| **Battery voltage measurement** | No extra GPIO or external voltage divider required during battery operation. |
| **Switchable `VCC`** | Sensors, small displays and other suitable peripherals can be turned off without shutting down the MCU. |
| **Plenty of I/O** | Enough GPIOs for key matrices, independent buttons and several peripherals. |
| **Easy firmware upload** | UF2 makes programming as simple as copying a file to a virtual USB drive. |
| **Affordable** | Historically, these boards have been available for only a few euros. Prices can vary considerably over time. |

### When to Use a Different Board

The board is not ideal for every application. Consider alternatives for the following requirements:

| Requirement | Limitation / Alternative |
| --- | --- |
| Wi-Fi, web server, MQTT directly over Wi-Fi | No Wi-Fi hardware. Use an [ESP32](https://done.land/components/microcontroller/families/esp/esp32/) or a separate gateway. |
| Camera, large graphical display, extensive audio processing | Limited CPU and RAM, no PSRAM. ESP32-S3 or another more powerful MCU is often preferable. |
| High-speed digital protocol analysis | No RP2040/RP2350-style programmable I/O state machines. |
| Many analog sensors | Only three of the MCU's eight external analog inputs are brought out; consider an external ADC. |
| Battery monitoring during charging | The onboard circuitry prevents direct internal measurement of the actual battery voltage when USB is present. |
| USB host | USB device only; cannot directly host a USB keyboard, storage drive, etc. |
| Reliable, repeatable ultra-low-power hardware | Consider the original nice!nano or a documented board if you do not want to screen inexpensive clones yourself. |
| External RF antenna | No antenna connector. Avoid placing the ceramic antenna near metal, batteries, wires or large ground planes. |

## Board Hardware: Red versus Black

A close look at the two TENSTAR boards is particularly revealing. Despite different solder mask colors and MCU markings, both have very similar component placement and circuitry.

<img src="images/tenstar_components.webp" width="100%" height="100%" />

| # | Component | Function |
| --- | --- | --- |
| 1 | Li-Ion charger (`LTH7R`) | Charges the connected single-cell Li-Ion battery via USB |
| 2 | Battery-path MOSFET (`A19T`) | Automatically switches the system power supply between USB and battery |
| 3 | USB isolation diode (`W5`) | Prevents reverse current from the battery into the USB supply |
| 4 | External 3.3 V LDO | Provides the switchable peripheral supply (`VCC`), controlled by `P0.13` |
| 5 | 32 MHz crystal | High-frequency clock reference for the MCU and radio |
| 6 | 32.768 kHz crystal | Low-frequency clock reference for energy-efficient timing and BLE scheduling |
| 7 | nRF52840 MCU | Microcontroller with integrated radio, USB interface, and internal voltage regulators |
| 8 | 2.4 GHz ceramic antenna | Wireless communication via Bluetooth LE, Thread, Zigbee, and proprietary protocols |

### Subtle Differences
<img src="images/tenstar_power_macros.webp" width="80%" height="80%" />

| Component | Red Sample | Black Sample | Remark |
| --- | --- | --- | --- |
| MCU | `N52840 QIAAC0` | `N52840 QIAAD0` | Different silicon revision according to marking |
| Production marking | `2418BC` | `2351T…` | Red chip has a later apparent date code despite older silicon design |
| Li-Ion charger | `LTH7R` | `LTH7R` | Same visible marking; exact manufacturer not established |
| External LDO | `S2LC` | `S2WL` | Same visible manufacturer's logo; possibly `ME6211` family, not confirmed |
| Battery-path MOSFET | `A19T` | Appears to read `A19T` | Exact part number not established |
| USB isolation diode | `W5` | Faint `W5`-like marking | Marking does not establish diode type or reverse leakage |
| High-frequency crystal | `32.000` MHz | `32.000` MHz | Radio / high-frequency clock |
| Low-frequency crystal | `DA415C` | `A203L` | 32.768 kHz crystal, important for low-power timing |
| Antenna | Ceramic chip antenna | Ceramic chip antenna | Similar layout; RF performance not yet compared |
| External LDO `EN` pull-up | Not yet measured | Not yet measured | Crucial for standby current |

The red board has a `TENSTAR ROBOT` label on the reverse; the black board, also purchased from TENSTAR, only carries the `ProMicro NRF52840` label. Neither the similar component placement nor the identical-looking markings establish identical electrical properties.

<img src="images/tenstar_schematic_rf.webp" width="100%" height="100%" />

<sup>RF matching network and ceramic antenna. The reference does not specify the matching component values.</sup>

<details><summary>Additional Macro Photographs</summary><br/>

<img src="images/tenstar_macro_details.webp" width="100%" height="100%" />

<sup>Additional views of the charger, MOSFET, voltage regulator and low-frequency crystal.</sup>

</details>

### Silicon Revisions

<img src="images/tenstar_silicon.webp" width="80%" height="80%" />

<sup>The red sample is marked `QIAAC0`, the black sample `QIAAD0`. These markings correspond to Revision 1 and Revision 2, respectively, according to Nordic's errata documents.</sup>

The differences are not related to clock speed, memory, or radio features. Both are functionally the same nRF52840 MCU. However, Revision 2 fixes several hardware anomalies of Revision 1, two of which are especially relevant for a board operated directly from a Li-Ion battery in `High Voltage` mode.

| Nordic Errata | Rev. 1 (Red) | Rev. 2 (Black) | Practical Relevance |
| --- | --- | --- | --- |
| 192 | `LFRC` calibration frequency error | Fixed | Mainly relevant when using the internal low-frequency RC oscillator instead of the onboard crystal |
| 197 | `REG0` DC/DC can cause supply voltage collapse in low-power operation | Fixed | Important if using the internal high-voltage switching regulator |
| 201 | High-frequency clock startup event may occur twice | Fixed | Usually handled by established SDKs |
| 202 | Startup may fail in `High Voltage` mode under certain supply ramp / external-load conditions | Fixed | Relevant to reliable power-up and custom power circuitry |

Erratum 197 is especially interesting: on Revision 1, Nordic recommends using `REG0` in `LDO` mode, or preventing `REG0` from entering its ultra-low-power mode. The latter workaround raises `System ON idle` current to approximately 300 µA and does not support supplying external circuitry directly from the MCU’s `REG0` output. It therefore defeats much of the purpose of this MCU for ultra-low-power applications. `REG1`'s DC/DC converter is not affected by this specific anomaly.

The black sample could therefore have a power-efficiency and startup-reliability advantage at the silicon level. Whether that advantage materializes depends on the actual inductors, firmware configuration, power path and other PCB components. No controlled red-versus-black power or reliability benchmark has yet been performed.

> [!TIP]
> Do not assume that a more recently manufactured chip, or a more recently manufactured red PCB, contains a newer silicon revision. Also, community reports have documented chips with markings that do not match their electronic identification. Check the actual silicon variant before choosing workarounds.

### Identifying the Actual Silicon

In firmware compiled for the nRF52840, the Nordic CMSIS device header gives access to the factory-programmed information registers (`FICR`):

````cpp
#include <nrf.h>
#include <stdint.h>

uint32_t part = NRF_FICR->INFO.PART;
uint32_t variant = NRF_FICR->INFO.VARIANT;
uint32_t flash_kb = NRF_FICR->INFO.FLASH;
uint32_t ram_kb = NRF_FICR->INFO.RAM;

// Convert the four ASCII bytes in VARIANT into a readable string:
char silicon[5] = {
    (char)((variant >> 24) & 0xFF),
    (char)((variant >> 16) & 0xFF),
    (char)((variant >> 8) & 0xFF),
    (char)(variant & 0xFF),
    '\0'
};
````

Output `silicon` using the serial or logging interface of your framework. These are example values for the corresponding build codes, not yet readings from the two boards. Other production codes within the same revision are possible:

| `FICR.INFO.VARIANT` | Silicon |
| --- | --- |
| `AAC0` | Revision 1 |
| `AAD0` | Revision 2 |
| `AAF0` | Revision 3 |

For the register definitions, see [Nordic `FICR` documentation](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ficr.html). Read the current [Nordic compatibility matrix](https://docs.nordicsemi.com/r/bundle/comp_matrix_nrf52840/) and errata for the actual build code: [Revision 1](https://docs.nordicsemi.com/r/bundle/errata_nrf52840_rev1/), [Revision 2](https://docs.nordicsemi.com/r/bundle/errata_nrf52840_rev2/), [Revision 3](https://docs.nordicsemi.com/r/bundle/errata_nrf52840_rev3/). Also see the [community report of a marking mismatch](https://www.beachyuk.com/blog/connecting-and-testing-promicro-nrf52840-clones).

### Screening Newly Purchased Boards

When buying a batch of inexpensive nRF52840 Pro Micro boards, screen each board before soldering it into a project. This is particularly worthwhile because the current consumption can differ by orders of magnitude even when the boards look alike.

| Test | What to Record |
| --- | --- |
| Visual inspection | PCB marking, solder joints, MCU and regulator markings, connector and antenna condition |
| Bootloader and MCU identity | UF2 `Board-ID` and version, `FICR.INFO.PART` / `FICR.INFO.VARIANT`, flash and RAM |
| Battery / USB rails | `RAW` vs `B+`, `VDDH`, MCU `VDD`, `VCC` with USB and battery separately |
| Charge behavior | Actual current, termination voltage / current, correct LED indication, thermal behavior with a suitable protected cell |
| `VCC` control | Voltage at `VCC` with `P0.13` low and high, under a small known load |
| Idle baseline | Battery-side current after full reset, radio off, LEDs off, `VCC` off, peripherals disconnected |
| `System OFF` | Current with a controlled wake source and known RAM-retention settings |
| `System ON idle` | Current with intended clock and wake configuration; then with active BLE connection |
| ADC / GPIO wake-up | Check current before and after battery ADC measurement and enabling GPIO `SENSE` |
| Radio reliability | Advertising, connect / reconnect, range and repeated battery power cycles |

Use the same known-good firmware, supply voltage and measurement instrument for both PCB colors. Disconnect USB and SWD; neither should influence the battery-current measurement.

Record the voltage at the board under load. Start with a current-limited battery simulator or a suitable protected cell. Change one variable at a time (`VCC` enable, clock, radio, ADC, GPIO `SENSE`, regulator setting) to identify the source of excess current.

For the two boards examined here, the following findings are already established or still open:

| Finding | Status |
| --- | --- |
| Similar general PCB layout and power component markings | Visually confirmed |
| Different MCU top markings (`C0` / `D0`) | Visually confirmed; `FICR` verification pending |
| `RAW` and `B+` connected, `RAW` approximately 4.17 V from USB without battery | Measured on both |
| External LDO type and current capability | Not confirmed |
| `EN` pull-up value | Not measured |
| `W5` diode leakage | Not measured |
| Actual charger current / termination | Not measured |
| Actual `REG0` / `REG1` inductors and configuration | Schematic evidence only |
| Battery-only deep sleep, BLE idle, startup and RF comparison | Not yet measured |

## Further Reading

The following articles explain the board in more detail:

| Article | Content |
| --- | --- |
| [Programming](Programming/) | Development environments, board definitions, UF2 firmware upload, test firmware and SWD recovery |
| [GPIO](GPIO/) | Pinout, analog inputs, programmable LED, hardware interfaces and native USB |
| [Power Supply](Power%20Supply/) | Battery charging, voltage domains, switchable peripheral supply, USB detection, SOC estimation and complete board schematics |
| [Low-Power Operation](Low-Power%20Operation/) | Energy efficiency, sleep modes, known hardware issues, diagnostics and remedies |

### External Resources

| Resource | Content |
| --- | --- |
| [Nordic nRF52840 Product Specification](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/) | MCU electrical characteristics, peripherals, power modes |
| [Nordic reference circuitry](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ref_circuitry.html) | Recommended component values and power configurations |
| [Nordic compatibility matrix](https://docs.nordicsemi.com/r/bundle/comp_matrix_nrf52840/) | Silicon revisions, SDK compatibility, errata |
| [nice!nano documentation](https://nicekeyboards.com/docs/nice-nano/) | Original board concept and pinout (not identical clone circuitry) |
| [nRFMicro alternatives wiki](https://github.com/joric/nrfmicro/wiki/Alternatives#supermini-nrf52840) | nRF52840 Pro Micro variants and community-reported hardware issues |
| [nRF52840 Pro Micro reverse engineering](https://github.com/sasodoma/nrf52840-promicro) | Schematic, KiCad project, ADC routing and diode findings |
| [ZMK troubleshooting](https://zmk.dev/docs/troubleshooting/connection-issues) | BLE issues and low-frequency oscillator configuration |
| [Connecting and testing Pro Micro clones](https://www.beachyuk.com/blog/connecting-and-testing-promicro-nrf52840-clones) | Arduino setup and chip identification |

> Tags: Nordic, nRF52840, Pro Micro, TENSTAR, nice!nano, BLE, Battery, LiIon, USB, UF2, SWD, Low Power, Deep Sleep, Silicon Revisions, DC/DC, LDO, SOC, GPIO

[Visit Page on Website](https://done.land/components/microcontroller/families/nordic/nrf52840/developmentboards/promicroclone?956683121614261700) - created 2026-12-13 - last edited 2026-12-13
