<img src="/assets/images/processor.png" width="80%" height="80%" />

# Power Supply

> Understanding Battery Charging, Automatic Power Selection, Voltage Domains, and Switchable Peripheral Power

This article explains the power architecture of the [TENSTAR nRF52840 Pro Micro](../), including the onboard charger and the complete board schematic.

## Power Supply and Battery Operation

The power architecture is the most interesting aspect of the nRF52840 Pro Micro. Unlike a typical ESP32 development board, the external 3.3 V voltage regulator does **not** supply the MCU. Instead the nRF52840 operates in `High Voltage` mode, using its own internal voltage regulators. The external LDO is used to power peripherals.

<img src="images/tenstar_power_path.svg" width="100%" height="100%" />

<sup>Simplified power path based on the supplied schematic. The charger, automatic power selection, internal voltage regulators and switchable peripheral rail are separate functions.</sup>

### Power Domains

| Net / Rail | Battery Operation | USB Operation |
| --- | --- | --- |
| `USB+` / `VBUS` | No USB supply | Approximately 5 V |
| `BAT` (`B+` / `RAW`) | Actual battery voltage | Battery voltage while charging; charger output may be unstable without a cell |
| `VDDH` | Battery voltage via MOSFET | USB voltage minus the isolation diode's forward drop |
| `VDD_NRF` | `REG0` output, sets MCU GPIO logic voltage | `REG0` output, sets MCU GPIO logic voltage |
| `EXTVCC` (`VCC` header) | External LDO output, if enabled | External LDO output, if enabled |

Switching off `VCC` does not turn off `RAW`, `VDDH`, or the MCU. It only switches the external peripheral supply.

<img src="images/tenstar_schematic_vdd_bypass.webp" width="100%" height="100%" />

<sup>Decoupling capacitors on the MCU supply rail.</sup>

The external LDO output is nominally 3.3 V but may decrease as the battery discharges below the regulator's required input headroom. It is not a boost converter. Verify `VCC` under load near the end of the battery discharge curve.

The MCU's own GPIO voltage depends on `REG0` configuration (`UICR.REGOUT0`); the factory default is 1.8 V, and suitable bootloaders commonly configure 3.3 V. With a low battery, the actual rail may drop. **Measure the MCU `VDD` pad before assuming the GPIOs use 3.3 V logic.** The `VDD` and `VCC` nets are separate even when both measure approximately 3.3 V. GPIOs are not 5 V tolerant.

### `RAW` Is Not a 5 V Pin

One of the biggest surprises when coming from classic Pro Micro and ESP32 boards is the meaning of `RAW`. Both TENSTAR samples were examined with a multimeter:

| Measurement | Red Board | Black Board |
| --- | --- | --- |
| `RAW` to `B+` (unpowered) | Approx. 3 Ω | Approx. 3 Ω |
| Shorted probe resistance | Approx. 3 Ω | Approx. 3 Ω |
| `RAW` to `GND`, USB connected, no battery | 4.17 V | 4.17 V |
| `B+` to `B-`, USB connected, no battery | 4.17 V | 4.17 V |

The resistance measurement is consistent with a direct connection once probe resistance is accounted for. The voltage measurement demonstrates that `RAW` is on the battery / charger output side, not directly on the USB bus.

These are actual measurements on the two samples. The USB input voltage, charge current, `VDDH` voltage and current capability of `VCC` have not yet been measured.

> [!IMPORTANT]
> Never inject USB 5 V into `RAW`, `B+` or `VCC`. `RAW` is connected to the single-cell battery terminal, and applying 5 V could overcharge or damage a connected battery. Use USB-C for a 5 V input and `B+` / `B-` for a suitable protected 1S battery.

### Supplying 5 V Peripherals

Neither `RAW` nor `VCC` delivers regulated 5 V. There are two practical solutions:

| Requirement | Solution |
| --- | --- |
| 5 V peripherals only while USB is connected | Use a separate USB supply or tap the verified `USB+` node on the board, within connector and PCB current limits. |
| 5 V peripherals during battery operation | Connect a suitable 5 V boost converter to `RAW` / `GND` and supply peripherals from its regulated output. |

The schematic identifies the anode of `NBD1` (`W5` diode) as a direct `USB+` connection. On the photographs the diode is directly below the `A19T` MOSFET (component 3 in the annotated image in the [board overview](../#board-hardware-red-versus-black)). Verify which solder pad is `USB+` with a multimeter: with no battery and USB connected, it should measure approximately 5 V. Do not assume orientation from the SMD marking alone. Use a separate USB breakout / supply for higher currents rather than overloading the miniature PCB traces.

For example, to operate a WS2812 LED strip from a battery, connect a suitable boost converter to `RAW` / `GND`, supply the strip from its 5 V output, and share `GND` with the MCU. A suitable 3.3 V-to-5 V data-level shifter is recommended for reliable operation within WS2812 input specifications. Short direct data connections sometimes work experimentally but are not guaranteed. Select a converter with low shutdown current and preferably true output disconnect; merely turning pixels black does not turn off their internal circuitry.

Do not draw substantial current from `RAW` while relying only on USB and the onboard charger. With a nominal 100 mA charger, a 4.17 V input and 90% boost efficiency, the idealized output current would be about 75 mA at 5 V (and no guarantee that the charger will regulate correctly without a battery). A battery can supply the difference, subject to its protection and discharge rating.

### Battery Charger

Both boards have a charger marked `LTH7R` in a five-pin SOT-23 package. The schematic specifies a `TP4054`-type single-cell linear charger. The exact manufacturer, maximum charge current, charge voltage tolerance and actual programming resistor values are not yet confirmed on our boards.

<img src="images/tenstar_schematic_charger.webp" width="100%" height="100%" />

| Schematic Component | Function |
| --- | --- |
| `NTP1` | Single-cell Li-Ion charger (`TP4054` in schematic) |
| `NPR3` | 10 kΩ charge-current programming resistor in schematic |
| `NPR4` | Optional 0 Ω link (not populated in schematic) |
| `NPR5` | 2 kΩ resistor in optional parallel branch |
| `NPD4` / `NPR2` | Charging status LED and series resistor |

Common listings for the nRF52840 Pro Micro and community documentation describe a nominal 100 mA charging current with an optional higher-current jumper (often advertised as 300 mA). Do not assume that this applies to every batch.

The illustrated programming network would put 2 kΩ in parallel with 10 kΩ when `NPR4` is bridged, giving approximately 1.67 kΩ. Depending on the actual charger transfer constant, the current could be significantly greater than 300 mA. The schematic and advertised jumper settings therefore need to be reconciled with measurements before any modification. The current-programming pads have not been electrically identified on these two samples.

Use a protected 1S Li-Ion / LiPo cell with a 4.2 V charge limit and a permitted charging current at least as high as the actual charger setting. Do not use LiFePO4 or primary cells on these battery terminals. The charger is not a substitute for battery over-discharge, overcurrent or short-circuit protection.

#### Charging and Power Path

When USB is connected, the diode provides power to the MCU and external LDO via `VDDH`, and the MOSFET is intended to isolate the battery from that rail. The battery charger can charge the cell independently of the MCU load. When USB is removed, the MOSFET supplies `VDDH` from `BAT`. This is a simple discrete power-path arrangement, not a sophisticated power-management IC.

<img src="images/tenstar_schematic_power_selection.webp" width="100%" height="100%" />

An external load connected to `RAW` (such as a 5 V boost converter) is on the battery terminal, not the system-power side. A load that continues drawing current during charging can prevent the charger from detecting its termination threshold. A larger load can even cause the battery to discharge with USB plugged in. For devices that only use such peripherals on battery power, use USB detection to disable the load while charging. Check the boost converter's leakage in the disabled state and verify charge termination with the actual battery.

### Switchable 3.3 V Peripheral Supply

The external voltage regulator is particularly helpful for battery-powered devices. It can shut down a connected display or sensor while the MCU continues to operate and maintain a BLE connection.

<img src="images/tenstar_schematic_peripheral_ldo.webp" width="100%" height="100%" />

The nRF52840 Pro Micro schematic connects the LDO's active-high enable input (`EN`) to `P0.13`, with a pull-up to `VDDH`. Unlike some other nice!nano-compatible designs, community reports for this board specify the following physical polarity:

| `P0.13` | External `VCC` |
| --- | --- |
| `LOW` | Off |
| `HIGH` | On (subject to adequate input voltage) |
| High impedance / reset | Normally on via pull-up, if present and effective |

The Arduino core or Zephyr device tree may use an active-low logical alias, or represent a different board. Verify the physical pin behavior by measuring `VCC` rather than relying on an abstract `enable` flag. The following Nordic GPIO example illustrates the intended low-level control while the MCU is running (not hardware-tested on these samples):

````cpp
#include <nrf_gpio.h>

// Physical P0.13: preload LOW before enabling output to avoid a glitch.
void initPeripheralPower() {
    nrf_gpio_pin_clear(NRF_GPIO_PIN_MAP(0, 13));
    nrf_gpio_cfg_output(NRF_GPIO_PIN_MAP(0, 13));
}

void peripheralPower(bool enabled) {
    if (enabled) {
        nrf_gpio_pin_set(NRF_GPIO_PIN_MAP(0, 13));
    } else {
        nrf_gpio_pin_clear(NRF_GPIO_PIN_MAP(0, 13));
    }
}
````

Ensure the pin retains the intended level in your chosen sleep mode and that your bootloader / framework does not reconfigure it. There may be a short interval during reset when `VCC` is enabled. Do not externally drive `P0.13` from `VDDH` or 5 V. The schematic's pull-up is weak by design, and the MCU GPIO logic supply can be lower than `VDDH`.

The nominal output rating of the external LDO is not established by its short top marking. Do not assume that a similarly marked regulator can continuously supply hundreds of milliamps on such a small PCB. Check its datasheet after identifying the actual part, measure voltage and temperature under load, and account for heat dissipation.

> [!TIP]
> If a sensor or display is switched off, its signal lines may still power it through input protection diodes. Put associated GPIOs in a safe state (typically high impedance or low as appropriate), and ensure I2C pull-ups are connected to the appropriate switched supply. Measure the complete system, not just the disconnected development board.

### USB Power Detection

The nRF52840 has a separate hardware `VBUS` input. The supplied board schematic connects this directly to `USB+`, which allows firmware to detect USB supply presence without any external GPIO or voltage divider.

````cpp
#include <nrf.h>

bool usbPowered =
    (NRF_POWER->USBREGSTATUS &
     POWER_USBREGSTATUS_VBUSDETECT_Msk) != 0;
````

The `POWER` peripheral also generates hardware events `USBDETECTED`, `USBREMOVED` and `USBPWRRDY`. The latter indicates that the USB regulator is ready, not that charging is complete. USB insertion / removal can be handled with events or interrupts, avoiding constant polling. Use the framework's power-event API if the Bluetooth stack owns the relevant hardware registers or interrupts.

This works with USB power supplies that do not establish a data connection. For example, a remote control could disable the 5 V LED boost converter whenever USB power is detected and re-enable it when running on battery. USB presence is **not** an indication of the actual charge current, battery presence or charging completion.

### Battery Voltage and SOC

The MCU's `SAADC` can internally measure `VDDHDIV5`, i.e. `VDDH` divided by five. On this board, `VDDH` is close to the battery voltage when running on battery (apart from MOSFET voltage drop).

| Condition | Can Firmware Estimate Battery SOC from `VDDH`? |
| --- | --- |
| Battery-only operation | ✅ Yes, approximately |
| USB connected | ❌ No, `VDDH` represents USB-derived system voltage |
| Charge current / charge completion | ❌ No, not exposed to the MCU by the schematic |

The board schematic includes a provision for an external battery divider, but the resistors (`NPR8` / `NPR9` in the reference) are marked not populated. The reverse-engineering author also found that the PCB connects the divider to `P0.24` rather than the intended `P0.04`. `P0.24` is not an ADC input, so just populating these resistors does not fix battery monitoring.

<img src="images/tenstar_schematic_battery_adc.webp" width="100%" height="100%" />

For a simple voltage-based SOC estimate (see [Nordic `SAADC` documentation](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/saadc.html)):

1. Detect USB presence first; if present, report battery voltage / SOC as unknown, or explicitly mark the last battery-only measurement as stale.
2. During battery operation, sample `VDDHDIV5` with the correct `SAADC` reference and gain (e.g. internal 0.6 V reference, gain 1/2 for up to 6 V at `VDDH`).
3. Convert the measured internal input voltage back to `VDDH` by multiplying by five. Average samples, calibrate against a multimeter, and disable the ADC after use.
4. Map the voltage to an approximate percentage using a discharge curve for the actual cell. Prefer measurement with large loads temporarily off, since load-induced voltage sag can significantly change the result.

For a 12-bit single-ended measurement with a 0.6 V reference and gain 1/2, the ideal scaling is `VDDH = raw * 0.6 / 4096 / 0.5 * 5`. Handle ADC offset, saturation and actual reference tolerance. Do not use SOC estimates as the sole battery protection mechanism.

If battery monitoring while charging is a requirement, add a correctly designed divider from `BAT` to one of the three exposed ADC pins, ensuring its output stays within both the ADC and GPIO voltage limits at all times. A high-resistance or switched divider minimizes continuous battery drain; account for acquisition time, leakage and input protection when the MCU is unpowered. A dedicated fuel gauge is more appropriate for accurate charge accounting.

A [community modification](https://github.com/sasodoma/nrf52840-promicro) removes the USB isolation and battery-selection components so that the MCU runs permanently from the battery terminal. While it enables `VDDH`-based monitoring during charging, it sacrifices the independent power path and can interfere with charging. It is not recommended as a general solution.

## Board Schematics

The supplied schematic was originally published at [NOLOGO's forum](https://chat.nologo.tech/d/80). A copy with an explanatory note on the battery ADC routing is available in the [reverse-engineered nRF52840 Pro Micro repository](https://github.com/sasodoma/nrf52840-promicro/blob/main/schematic.png), together with a KiCad reconstruction. 

It is a useful reference for the TENSTAR boards but not a manufacturer-confirmed production BOM for either sample. The individual circuit diagrams throughout this article are explanatory redraws of that schematic, not independently verified production schematics.

<img src="images/tenstar_schematic_original.webp" width="100%" height="100%" />

See the linked original full-resolution schematic for component details.</sup>

The most important schematic components for troubleshooting are:

| Designator | Function |
| --- | --- |
| `NTP1` | Li-Ion battery charger |
| `NPR3` / `NPR4` / `NPR5` | Charge-current programming network |
| `NPQ2` | Battery path MOSFET |
| `NBD1` | USB isolation diode (`W5` marking) |
| `NPU1` | External 3.3 V LDO |
| `NPR1` | External LDO enable pull-up |
| `NL1` / `NL3` / `NL4` | Internal regulator inductors |
| `NPR8` / `NPR9` | Unpopulated battery voltage divider provision |

> Tags: Nordic, nRF52840, Pro Micro, TENSTAR, Battery, LiIon, USB, LDO, DC/DC, SOC, Schematics

[Visit Page on Website](https://done.land/components/microcontroller/families/nordic/nrf52840/developmentboards/promicroclone/powersupply?037411121614261800) - created 2026-12-13 - last edited 2026-12-13
