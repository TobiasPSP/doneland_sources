<img src="/assets/images/processor.png" width="80%" height="80%" />

# Low-Power Operation

> Energy-Efficient Firmware, Standby Current, Hardware Caveats, and Troubleshooting

If you aim to develop ultra low power consumption devices with the [TENSTAR nRF52840 Pro Micro](../), you need to know the power saving states supported by *nRF52840* and how to diagnose unusually high standby current.

## Performance and Energy Efficiency

The primary reason to select this board over an ESP32 or another general-purpose microcontroller board is **real-world energy efficiency**, especially when you design battery-operated devices.

While many MCUs appear energy-efficient on paper, the combined effects of supporting circuitry, firmware and wireless communication often result in considerably higher real-world power consumption than the datasheet suggests.

The *nRF52840* and its well-designed development boards make it considerably easier to achieve genuinely low power consumption in real-world applications.

To take full advantage of the MCU's energy efficiency, your firmware must make appropriate use of its low-power operating modes and autonomous peripherals.

### `System ON` versus `System OFF`

Rather than making a simple distinction between active operation and deep sleep, the *nRF52840* offers a particularly useful idle state that combines low power consumption with **low response latency**.

| Mode | CPU / Radio | Wake-Up | Use Case |
| --- | --- | --- | --- |
| `Active` | CPU running, peripherals and radio active as required | n/a | Processing, communication |
| `System ON idle` | CPU sleeps, selected peripherals and timers may remain active | Interrupt or peripheral event; resumes execution | BLE-connected remote controls, periodic sensors |
| `System OFF` | Most hardware shut down; no maintained BLE connection | Supported wake-up sources, including configured GPIO `SENSE`; reset on wake-up | Long-term standby when reconnecting and restarting are acceptable |

For a wireless remote control that must respond promptly and retain an established Bluetooth LE connection, `System ON idle` is usually more appropriate than `System OFF`, despite the latter's lower datasheet current consumption.

Several firmware settings influence average power consumption:

| Setting | Impact on Energy Efficiency |
| --- | --- |
| `Connection Interval` | Longer intervals reduce the frequency of BLE radio activity but can increase response latency |
| `Peripheral Latency` | Allows a connected BLE peripheral to skip permitted connection events when idle, subject to the negotiated connection parameters |
| `Advertising Interval` | Longer intervals reduce power consumption while advertising, but may increase discovery and connection times |
| `TX Power` | Reducing radio transmission power can save energy when only short communication distances are required |
| `LFCLK` | Low-frequency clock source and calibration requirements influence standby consumption |
| `DC/DC` | Switching regulators can improve power conversion efficiency, provided the silicon revision and supporting circuitry permit their use |
| GPIO `SENSE` | Enables event-driven wake-up from sleep instead of continuously polling push buttons or other digital inputs |
| `PPI` / `EasyDMA` | Allow peripherals to perform tasks and transfer data independently of the CPU, reducing the time the CPU needs to remain active |
| External `VCC` | Switching off the peripheral voltage regulator via `P0.13` can eliminate unnecessary external power consumption |

The key to energy-efficient firmware is not necessarily to use the deepest available sleep mode, but to maximize the time spent in the most energy-efficient mode that still meets the application's functional requirements.

### Real-World Consumption

The following figures illustrate both the potential of these boards and the considerable differences in power consumption that can result from hardware variations and firmware configurations.

| Operating Condition | Indicative Current | Evidence / Qualification |
| --- | --- | --- |
| MCU in `System OFF` | Around 0.4 µA at 3 V; 0.95 µA at 5 V on `VDDH` (3.3 V `REG0` output) | [Nordic chip-level typical figures](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/_tmp/nrf52840/autodita/current/parameters.i_sleep.html) without RAM retention, wake on reset; not complete board current |
| Board in `Active` mode, running simple code | A few mA | Independent community measurements, firmware-dependent |
| Good nRF52840 Pro Micro board in sleep mode, external `VCC` off | **4–20 µA** | Community measurements across boards; not yet measured on our samples |
| Suspect `W5` isolation diode | Around 60 µA in sleep mode | Individual reverse-engineering report |
| Incorrect `EN` pull-up resistor | Around 700 µA with external `VCC` off | Reported early board defect |
| After flashing, before reset | Around 7 mA | Individual TENSTAR report; abnormal operating condition |

These figures are indicative and do not represent a controlled comparison of identical workloads. Published measurements may refer to different operating modes, supply voltages, firmware configurations and measurement instruments.

Keep in mind that a connected BLE device wakes up periodically to maintain its wireless connection. Its average current consumption will therefore be higher than its idle current between radio events.

### Measuring Power Consumption

When optimizing battery-powered devices, instantaneous current consumption alone is of limited value. What ultimately determines battery life is the **average current consumption** over a representative operating period, including sleep, processing and wireless communication.

Ideally, use a measurement instrument capable of capturing short radio bursts while accurately resolving idle currents in the µA range, such as the [Nordic Power Profiler Kit II (PPK2)](https://done.land/tools/devices/powerprofiler/).

A conventional multimeter can be useful for measuring static current consumption. However, automatic range switching (*autoranging*), voltage drop across the measurement circuit (*burden voltage*) and limited sampling rates can interfere with MCU operation, cause unexpected resets or hide brief current peaks.

> [!TIP]
> Before optimizing individual firmware settings, establish the baseline current consumption of your development board without external peripherals, USB or a connected programmer. This helps distinguish actual firmware improvements from hardware-related power consumption.

## Caveats: Low-Power Operation

The *nRF52840* is extremely energy-efficient, but that does not automatically make every *development board* equally efficient that uses it. If power optimization is important for your project, there are a number of tweaks and strategies worth trying.

Before diving into these details of power consumption, troubleshooting, and hardware optimization, keep one thing in mind:

***"A board that already consumes just a few µA does not need fixing."***

Likewise, if your application does not need to run for months or years on a single battery charge, your power consumption requirements may be considerably less demanding: **Optimize for your actual application, not for the lowest possible current reading.**

### Community Findings
The following community findings apply to various boards and production lots, not necessarily our two TENSTAR samples described in the [board overview](../#board-hardware-red-versus-black). 

The principal sources are the [nRFMicro community wiki (board-specific section)](https://github.com/joric/nrfmicro/wiki/Alternatives#supermini-nrf52840), the [reverse-engineered nRF52840 Pro Micro project](https://github.com/sasodoma/nrf52840-promicro), [TENSTAR issue #87](https://github.com/joric/nrfmicro/issues/87), and [independent nRF52840 Pro Micro power measurements](https://cool-web.de/nrf/nrf52840-stromverbrauch-deepsleep-promicro-supermini-nicenano-board-platformio.htm).

| Id | Symptom | Possible Cause | How to Check |
| --- | --- | --- | --- |
| 1 | Around 0.7 mA with external `VCC` disabled | Incorrect LDO `EN` pull-up (5.6 kΩ) | Measure resistor and compare current with `P0.13` high / low |
| 2 | Around 60 µA rather than 4 µA with `VCC` disabled | Excessive reverse leakage in `W5` isolation diode | Compare diode forward drop and battery-side current, isolate diode for definitive test |
| 3 | Around 7 mA after firmware upload, even after unplugging USB | Post-flashing state reported on a red TENSTAR board | Reset once or fully power-cycle with USB disconnected, then measure again |
| 4 | BLE connection / startup problems | Poor or unsuitable 32.768 kHz crystal, clock configuration | Compare known-good firmware using external crystal vs calibrated internal `LFRC` |
| 5 | Inefficient power conversion or unstable operation with DC/DC enabled | Silicon revision limitations or unsuitable external inductors | Identify silicon revision, verify external inductors and check regulator configuration |
| 6 | Hundreds of µA of unexplained sleep current | MCU hardware errata affecting sleep, ADC or GPIO wake-up | Check applicable silicon errata and isolate individual peripherals in firmware |
| 7 | High current only with attached peripherals | Peripheral standby consumption or back-powering through GPIOs | Disconnect external peripherals and compare standby current |

### #1 Incorrect LDO Enable Pull-Up Resistor

Early nRF52840 Pro Micro boards have been reported to use a 5.6 kΩ pull-up between `VDDH` and the power-control net. The schematic shows a **10 MΩ** pull-up (`NPR1`), a much more appropriate value for an ultra-low-power board.

When the firmware pulls `P0.13` low to shut down external `VCC`, current flows through this resistor directly to ground through the MCU pin. Paradoxically, on affected boards, activating the power-saving feature itself creates a permanent current drain.

<img src="images/tenstar_enable_pullup.svg" width="100%" height="100%" />

At a battery voltage of 4.0 V, the approximate current through the pull-up alone is:

| Resistance | Additional Current with `VCC` Off | Ideal Battery Life from 1000 mAh (This Resistor Alone) |
| --- | --- | --- |
| 5.6 kΩ | 714 µA | 58 days |
| 500 kΩ | 8 µA | 14 years (theoretical) |
| 600 kΩ | 6.7 µA | 17 years (theoretical) |
| 1 MΩ | 4 µA | 29 years (theoretical) |
| 10 MΩ | 0.4 µA | Not a meaningful real-world lifetime; cell self-discharge dominates |

The battery life calculation is deliberately idealized: `capacity / current`, with no other loads, self-discharge, protection circuit or aging. It illustrates how a seemingly minor resistor can dominate standby current, not how long a real battery will last.

Correcting this resistor has been reported to reduce standby consumption from over 700 µA to under 20 µA.

The wiki reports a change to higher-value resistors around April 2024. Subsequent black and red TENSTAR lots have reportedly used values of 500 kΩ or higher (600 kΩ or 10 MΩ also reported). These reports are not proof that all later boards were fixed, and the resistance on our samples has not yet been measured.

#### Identifying the Resistor

On the schematic, look for `NPR1` between `VDDH` and `POWER_PIN`, the latter connected to `P0.13` and the LDO enable pin (`EN`). It is specified as a 0201 component (0.6 × 0.3 mm). See the [community repair illustration](https://github.com/joric/nrfmicro/wiki/Alternatives#supermini-issue-fixes) and the [reverse-engineered KiCad project](https://github.com/sasodoma/nrf52840-promicro) for placement guidance.

The actual parts are unmarked and may move between PCB batches. The exact `NPR1` physical location has not been continuity-verified on our samples. Do not desolder an arbitrary nearby resistor based only on its appearance.

<img src="images/tenstar_schematic_peripheral_ldo.webp" width="100%" height="100%" />

<sup>The switchable peripheral regulator and its enable pull-up, as specified by the reference schematic.</sup>

1. Disconnect both USB and battery and allow the capacitors to discharge.
2. Identify `VDDH` at the system side of the `W5` diode / external LDO input, and identify the LDO `EN` node from the verified pinout of the fitted regulator and PCB continuity. Do not confuse `VDDH` with `VDD`, `EXTVCC` or `RAW`.
3. Trace the tiny resistor between these two nodes and measure across it. In-circuit readings may be affected by semiconductors and parallel paths; a low or ambiguous reading should be confirmed by lifting one end if necessary.
4. Verify the suspected issue electrically: at a fixed battery supply voltage, measure the board current with `VCC` on and off and the MCU in an otherwise identical, controlled idle / sleep state. A difference consistent with `VDDH / R` supports the diagnosis, but regulator quiescent current also changes between states.

#### Remedy

If the incorrect 5.6 kΩ resistor is present, replacing it with the schematic's intended 10 MΩ value is preferable to simply removing it, since it establishes a default state for `EN` while the MCU is resetting. Community reports also describe removing it, but `EN` can then float before firmware takes control.

Alternatively, a resistor in the range of 500 kΩ to 1 MΩ can already reduce the additional current drain to just a few µA, while providing a stronger pull-up than a 10 MΩ resistor. Verify reliable startup and shutdown of the external voltage regulator across the entire battery voltage range.

This is delicate microsoldering work. Work on an unpowered PCB under magnification, protect adjacent components and retest `VCC` startup, shutdown and standby current. If a board already meets the current target, there is no reason to modify it.

### #2 Excessive Reverse Leakage from the USB Isolation Diode

The component marked `W5`, directly below the battery-path MOSFET, is `NBD1` in the schematic. It isolates the USB input when battery power is supplying `VDDH`. Its reverse leakage can discharge the battery even when the MCU is asleep.

<img src="images/tenstar_schematic_power_selection.webp" width="100%" height="100%" />

The author of the [reverse-engineered schematic and KiCad project](https://github.com/sasodoma/nrf52840-promicro#sleep-current-problems) reported approximately 4 µA sleep current on some boards and approximately 60 µA on others, with `EXTVCC` disabled. The difference was traced to the diode by swapping components. The intended `BAT60B`-type Schottky diode showed a lower forward voltage, while suspect parts showed about 0.7 V.

| Diagnostic Observation | Interpretation |
| --- | --- |
| Forward drop around 0.2–0.4 V at the meter's test current | Consistent with a Schottky diode |
| Forward drop around 0.6–0.8 V | Consistent with an ordinary silicon junction, not proof of excessive reverse leakage |
| Elevated current only when battery powered | Investigate reverse leakage through USB path and charger |

Disconnect battery and USB for diode-mode tests. In-circuit measurements are only indicative. To conclusively compare leakage, isolate the diode and measure reverse current at the appropriate voltage and temperature with a suitably sensitive meter.

The `W5` marking alone does not establish its type. Schottky diodes can themselves have considerable reverse leakage, especially at elevated temperatures.

#### Remedy

If the diode is conclusively implicated, replace it with a suitable low-leakage diode of the correct package, polarity, voltage rating and current capability. The `BAT60B` is the reported intended Schottky diode; verify its reverse leakage characteristics at operating voltage and temperature.

Retest USB supply operation and confirm that the board does not feed USB `VBUS` when running from battery.

The actual forward drop and reverse leakage of the two TENSTAR diodes have not yet been tested. There is no reason to replace them preemptively.

### #3 Excessive Current After Flashing

In [issue #87](https://github.com/joric/nrfmicro/issues/87), a red TENSTAR board was reported to draw about 7 mA after double-resetting into the bootloader, uploading firmware and removing USB. A single reset or battery power-cycle restored low-power operation.

This is an important practical trap: a board that appears defective may simply be in a different state after flashing.

#### Remedy

Always reset or fully power-cycle the board before measuring low-power firmware. Disconnect USB as well as the SWD probe, otherwise they may continue to supply power or influence the measured state.

Remember that disconnecting USB alone does not power-cycle the board when a battery is still connected. Either temporarily disconnect all power sources or briefly connect `RST` to `GND` once.

The underlying cause of this report is not established, and it has not been reproduced on our boards.

### #4 Low-Frequency Crystal

Both TENSTAR boards have separate 32 MHz and 32.768 kHz crystals. The low-frequency clock is central to low-power timers and radio scheduling.

<img src="images/tenstar_schematic_clocks.webp" width="100%" height="100%" />

Some nRF52840 Pro Micro users report poor BLE operation associated with the external low-frequency crystal. A useful diagnostic is to configure the firmware to use the internal calibrated low-frequency RC oscillator (`LFRC`) instead.

#### Remedy

For ZMK, follow the current [connection troubleshooting documentation](https://zmk.dev/docs/troubleshooting/connection-issues), which describes `CONFIG_CLOCK_CONTROL_NRF_K32SRC_RC=y` for appropriate configurations. Clock Kconfig names and calibration settings vary by SDK version.

For other frameworks, select the supported `LFRC` option and appropriate accuracy / calibration settings.

A successful change is evidence pointing towards the external oscillator or its configuration, not necessarily proof that the crystal itself is defective.

The internal oscillator has different accuracy and calibration power costs, and the Revision 1 RC calibration anomaly should be handled by the SDK where the appropriate workaround is implemented.

There is no need to change a working crystal configuration solely because the board is a clone.

### #5 Internal DC/DC Regulators: Can We Use Them?

The *nRF52840* has two internal regulator stages (`REG0` and `REG1`). Both support switching conversion with suitable external inductors in the appropriate supply configuration. The nRF52840 Pro Micro schematic includes these tiny components, which are easy to mistake for ceramic capacitors in photographs.

<img src="images/tenstar_schematic_mcu_power.webp" width="100%" height="100%" />

| Schematic Component | Specified Value | Function |
| --- | --- | --- |
| `NL1` | 3.3 µH (0402) | `REG0` DC/DC, between `DCCH` and `VDD_NRF` |
| `NL3` | 15 nH (0402) | `REG1` DC/DC series inductor |
| `NL4` | 10 µH (0402) | `REG1` DC/DC series inductor |

There is a noteworthy discrepancy: Nordic's [aQFN73 high-voltage reference circuitry](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ref_circuitry.html) specifies 10 µH inductors for both regulator stages, with particular current ratings and other component requirements.

The nRF52840 Pro Micro schematic shows only 3.3 µH for `REG0`. Whether the schematic is inaccurate or the board really contains a different inductor has not been established.

In addition, the silicon revision of the MCU plays an important role:

| Regulator / Board | Status |
| --- | --- |
| `REG1` DC/DC, red and black | Not affected by erratum 197; schematic shows supporting circuit, but actual component values / configuration still need verification |
| `REG0` DC/DC, red (Revision 1 marking) | Erratum 197 restricts use in low-power operation; `LDO` mode is preferable for a first low-power baseline |
| `REG0` DC/DC, black (Revision 2 marking) | Silicon anomaly fixed, but suitability of actual `REG0` inductor circuit remains unverified |

On Revision 1 silicon, Nordic provides a workaround that allows `REG0` to operate in `DC/DC` mode by preventing it from entering its ultra-low-power mode. However, this raises `System ON idle` current to approximately 300 µA, largely defeating the purpose of using this MCU in ultra-low-power applications.

Using `REG0` in `LDO` mode avoids this problem at the expense of potentially reduced conversion efficiency. Revision 2 fixes this particular silicon anomaly.

See [Nordic erratum 197](https://docs.nordicsemi.com/r/bundle/errata_nrf52840_rev1/page/err/nrf52840/rev1/latest/anomaly_840_197.html) for technical details and the official workarounds.

#### Recommendations

Registers `POWER.DCDCEN` and `POWER.DCDCEN0` control `REG1` and `REG0` respectively (where supported).

Before enabling either, verify the required LC circuitry against the official reference design, consult the silicon errata, and check the framework's existing regulator settings. Do not enable both blindly.

Incorrect switching-regulator components or configurations can cause unstable supply rails, resets or loss of debug access.

A comparison using identical firmware with `REG0` in `LDO` mode and a verified `REG1` configuration is a sensible baseline for comparing the two PCB variants.

Only after establishing the actual `REG0` inductor and silicon variant should we compare `REG0` LDO and DC/DC efficiency on the newer chip.

This is one area where the black TENSTAR boards examined in this article have a potential advantage over their red counterparts: their newer silicon removes a restriction on how the internal voltage regulators can be used in ultra-low-power applications.

### #6 Other Silicon-Related Low-Power Issues

Even Revision 2 and later silicon have documented conditions that can cause unexpected current draw. The latest errata should be checked when measuring strange standby behavior, especially when using bare-metal firmware or an older SDK.

| Errata | Possible Effect |
| --- | --- |
| 246 | Intermittent additional current when entering sleep |
| 275 | Around 300 µA additional static current after enabling the comparator under specified conditions |
| 276 | Around 400 µA additional static current after disabling the `SAADC` in scan mode under specified conditions |
| 277 | Around 300 µA additional static current with GPIO `SENSE` enabled under specified conditions |

These are conditional silicon anomalies, not unavoidable costs of using these features. Not every anomaly affects every silicon revision.

The GPIO `SENSE` and `SAADC` anomalies are especially relevant to battery-powered push-button devices that wake on GPIO and measure their own battery voltage.

#### Remedy

Consult the corresponding errata for the actual silicon revision, precise triggering conditions and manufacturer workarounds.

Some SDK versions implement applicable workarounds automatically. Check the version instead of assuming all are handled automatically.

When investigating unexplained standby consumption, temporarily disable individual MCU peripherals in firmware and measure the resulting changes in current consumption. This can help narrow down the cause before applying a specific workaround.

Nordic maintains separate errata documentation for the different silicon revisions:

| Silicon Revision | Chip Marking (QIAA Package) | Documentation |
| --- | --- | --- |
| Revision 1 | `QIAAC0` | [Revision 1 errata](https://docs.nordicsemi.com/r/bundle/errata_nrf52840_rev1/) |
| Revision 2 | `QIAAD0` | [Revision 2 errata](https://docs.nordicsemi.com/r/bundle/errata_nrf52840_rev2/) |
| Revision 3 | `QIAAF0` | [Revision 3 errata](https://docs.nordicsemi.com/r/bundle/errata_nrf52840_rev3/) |

> [!TIP]
> When optimizing firmware for ultra-low-power operation, make it a habit to check the MCU errata. Even a perfectly designed development board can exhibit unexpected power consumption due to silicon anomalies. Conversely, replacing hardware components will not fix a problem caused by an MCU anomaly that requires a firmware workaround.

### #7 External Peripheral Power Consumption

Even when the MCU itself consumes just a few µA in sleep mode, attached peripherals can easily increase overall power consumption by several orders of magnitude.

Typical candidates are:

| Peripheral | Potential Issue |
| --- | --- |
| WS2812 LEDs | Consume current even when all LEDs are turned off in software |
| OLED and TFT displays | Display-off commands do not necessarily eliminate standby current |
| Voltage converters | Quiescent current, even without an external load |
| Sensor breakout boards | Built-in voltage regulators, power LEDs and pull-up resistors |
| I2C devices | Current through pull-up resistors when bus lines are held low |
| Unpowered peripherals | Parasitic power supply through connected GPIOs |

This is precisely why the TENSTAR boards feature a separate, software-controlled voltage regulator for external peripherals. By pulling `P0.13` low, the external `VCC` supply can be turned off while the MCU continues to operate.

There is one caveat, though: turning off the peripheral supply does not necessarily eliminate its power consumption. If a connected GPIO continues to output a high logic level, current may flow through the peripheral's input protection circuitry and partially power the device (*back-powering*).

#### Remedy

Before switching off peripheral power, make sure that connected GPIOs are configured appropriately, i.e. as high-impedance inputs without pull-up resistors, or at a suitable logic level. Also consider external pull-up resistors connected to permanently powered voltage rails.

Peripherals powered directly from `RAW` or from a separate voltage converter are not affected by switching off `VCC`. They require their own power management, for example via the converter's `EN` pin or a dedicated load switch.

Note that disabling a voltage converter via its `EN` pin does not necessarily disconnect its output from the input supply. This depends on the converter topology and whether it supports *true output disconnection*.

When investigating excessive standby consumption, always measure the development board without any external circuitry first. Once you have established its baseline consumption, reconnect individual peripherals and determine their contribution to the overall energy budget.

### Conclusion

Despite the relatively long list of potential issues, the nRF52840 Pro Micro remains an exceptionally capable and affordable development board for battery-powered DIY projects. Some of the reported hardware issues concern earlier production batches, and even affected boards can often be fixed without replacing the entire board.

The important lesson is that ultra-low-power operation is not something you automatically get by purchasing an energy-efficient MCU. It is the result of a combination of suitable silicon, well-designed supporting circuitry, appropriate firmware and careful peripheral power management.

Fortunately, many of these issues can be identified with simple current measurements. Before investing time in optimizing your firmware or modifying hardware, establish the actual standby consumption of your particular board.



> Tags: Nordic, nRF52840, Pro Micro, TENSTAR, BLE, Low Power, Deep Sleep, Silicon Revisions, DC/DC, LDO

[Visit Page on Website](https://done.land/components/microcontroller/families/nordic/nrf52840/developmentboards/promicroclone/low-poweroperation?002753121614261800) - created 2026-12-13 - last edited 2026-12-13
