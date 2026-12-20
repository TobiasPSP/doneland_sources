<img src="/assets/images/lightning.png" width="100%" height="100%" />

# DC-DC Converters

> Changing DC Voltage, Providing Fixed Output Voltage, and Limiting Current

Batteries, USB ports, solar panels and power adapters often supply a different voltage from the one your project needs. A DC-DC converter adapts that voltage. Start with the source and load requirements, then choose a module you can verify at those conditions.

## Overview

Start with the **full input voltage range at the converter terminals**, including battery sag under load. Then compare it with the voltage your project needs.

| What the Load Needs | Choose | Example |
| --- | --- | --- |
| A regulated voltage below the minimum input | [*Buck*](https://done.land/components/power/powersupplies/dc-dc-converters/buck/) | 12 V to 5 V, or a two-cell Li-ion pack to 3.3 V |
| A regulated voltage above the maximum input | [*Boost*](https://done.land/components/power/powersupplies/dc-dc-converters/boost/) | 0.9–1.5 V from one AA cell to 3.3 V, or one Li-ion cell to 5 V |
| A regulated voltage when the input can fall on either side of the target | [*Buck-Boost*](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost/) | 9–15 V to 12 V, or one Li-ion cell to 3.3 V |
| A modest step-down with manageable heat and low switching noise | Linear regulator or LDO | 5 V USB to 3.3 V for a microcontroller |
| Current limiting for a small indicator LED | Series resistor | 3.3 V logic output driving an LED |

A *Buck* needs enough headroom at the lowest input voltage. If the source comes close to the target, check the regulator's dropout and maximum duty cycle. For a low-current auxiliary rail a charge pump may also be suitable. For isolation or a negative rail, start with the dedicated topologies described under [Galvanic Isolation][section-galvanic-isolation] and [*Buck-Boost*](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost/).

<img src="images/voltage_conversion_decision_tree_v2.png" width="100%" height="100%" />

### Resistor, LDO, and Switching Converter

* **Series resistor:** A resistor drops `I × R` volts and dissipates `I² × R` watts. That makes it useful for setting the approximate current through an indicator LED. The voltage drop changes with current, so a series resistor or voltage divider is a poor supply for a microcontroller that alternates between active and sleep modes.
* **Linear voltage regulator:** Feedback controls a pass device to keep the output voltage steady as the load varies. An LDO (*low-dropout regulator*) can do this with a small input-to-output voltage difference. Heat dissipation is approximately `(VIN − VOUT) × IOUT`, plus the regulator's own consumption. Check the package, PCB and ambient temperature before deciding how much heat it can handle.
* **Switching converter:** Switches transfer energy through inductors or capacitors. A suitable topology can lower, raise or invert the voltage with substantially less heat at higher power. Allow for switching ripple and noise if the load is sensitive.

### Real-World Examples

These are calculated examples. They assume 90% efficiency for the *Buck* and neglect the linear regulator's own current.

| Supply and Load | Linear Regulator Loss | *Buck* Loss | Practical Choice |
| --- | ---: | ---: | --- |
| 12 V to 5 V at 1 A | 7 W | 0.56 W | A *Buck* saves substantial heat. For actual automotive use, check the full input range and transients. |
| 5 V USB to 3.3 V at 400 mA | 0.68 W | 0.15 W | An LDO is an option if the board can dissipate the heat. At 300 mA, the two losses fall to 0.51 W and 0.11 W. For a sleeping microcontroller, compare the supplies' own current too. |
| 3.3 V GPIO to a nominal 3.0 V LED at 15 mA | 4.5 mW dropped across a series resistor | 5 mW at the assumed efficiency | A nominal 20 Ω resistor illustrates the calculation. Check the LED's forward-voltage range and the GPIO's current and output-voltage limits, especially with just 0.3 V of headroom. |

## How Switching Converters Work

A typical inductor-based converter uses one or more MOSFETs, an inductor and input and output capacitors. By changing the current through the inductor, the switches alternately store energy in its magnetic field and let that energy return to the circuit. The exact current paths depend on the topology. Feedback adjusts the switching pattern to regulate the output. The *duty cycle* is the fraction of a switching period for which a given switch is on.

<img src="images/converter_principle.png" width="100%" height="100%" />

### Asynchronous And Synchronous Converters

An *asynchronous* converter uses a diode to provide a current path when the main switch opens. In a *synchronous* design, a second MOSFET takes over that job. Its on-resistance can give substantially lower conduction losses, especially at high current. The controller adds a brief *dead time* so the paired switches cannot conduct together and short a supply rail. A MOSFET's body diode can still conduct during dead time or provide an unwanted current path when the converter is off.

### Switching Frequency And Size

Higher switching frequencies can allow smaller inductors and capacitors for a given ripple target. They also increase some switching and magnetic losses. Board layout, switching edges and filtering affect electromagnetic interference (`EMI`). Variable-frequency and pulse-skipping modes can add low-frequency ripple or audible coil whine, even in a converter with a nominal switching frequency well above hearing range.

## Voltage, Current, And Power

Output power equals input power minus the converter's losses. Use volts and amps to calculate watts, and express efficiency as a fraction in the current calculation.

* `POUT = VOUT × IOUT`
* `PIN = POUT / efficiency`
* `IIN ≈ POUT / (VIN × efficiency)` for the average input current at a steady operating point
* `Power lost = PIN − POUT`

<img src="images/voltage_current_power.png" width="100%" height="100%" />

For example, 12 V at 3 A is 36 W. At 80–90% efficiency, a converter needs about 40–45 W from its source. That works out to about **9.5–10.7 A at 4.2 V** or **13.3–15 A at 3.0 V** at the converter input. Use the loaded voltage, including drops in the source, wiring and connectors. Check the source's continuous current rating and size the wiring, connectors and protection for the actual current.

**Switch current, input current and output current are different ratings.** A chip's switch limit may refer to a peak or valley inductor current. Ripple, the operating point, inductor limits and board cooling all affect how much continuous output current is available. Look for output-current curves at your input and output voltages and check whether their conditions match your board.

## Efficiency - Not A Single Number

An advertised peak efficiency is measured under a particular set of conditions. Compare performance at the input voltage, output voltage and load you will actually use, including startup, idle and brief load peaks. Output capability also depends on ambient temperature, airflow, heatsinking and the PCB. Test continuous power after temperatures stabilize.

| Example Output Power | Loss at 95% | Loss at 90% | Loss at 80% |
| --- | ---: | ---: | ---: |
| 5 W | 0.26 W | 0.56 W | 1.25 W |
| 18 W | 0.95 W | 2.00 W | 4.50 W |

For battery-powered equipment, compare **quiescent current** (`Iq`, measured under the IC datasheet's stated conditions), **board input current with no load**, and **board input current in shutdown**. A power LED or feedback divider can dominate the module's idle current. Measure the board in the same operating states your project uses.

<details><summary>Where do losses come from, and what changes at light load?</summary><br/>

Resistive conduction losses rise with current squared. A rectifier diode dissipates roughly its forward drop times current while it conducts. MOSFET gate drive and switching transitions also consume energy, as do magnetic-core losses and the controller's own circuitry. When an inductor saturates, its inductance falls and current rises faster. Check both its saturation rating and its thermal current rating.

At light loads, a controller may use `PFM`, pulse skipping or burst operation to reduce switching losses. Forced `PWM` keeps switching more predictable for filtering, but may use more power. Some synchronous controllers allow negative inductor current in this mode and can feed energy back toward the input. If the module has a `MODE`, `PS` or `PS/SYNC` pin, check the datasheet for its thresholds, polarity and behavior.

</details>

## Galvanic Isolation

Many DIY converter modules share an input and output return. In these diagrams, **GND** is the circuit's common voltage reference and current return. A signal ground can be a separate reference for low-level signals. Chassis ground refers to the conductive enclosure or frame. Protective earth is a safety connection. Any bonds between these nodes depend on the equipment design.

An isolated DC-DC converter transfers energy across an isolation barrier, often using a transformer. An isolated *Flyback* is one example. Check the actual isolation rating and any external paths through cables, instruments or other connected equipment before stacking or combining outputs.

> [!NOTE]
> A cascade, in which one stage powers the input of the next, is different from stacking outputs to add voltages. Stacking common-return outputs can short a supply.

<details><summary>Why can three USB-powered single-cell chargers short a series pack?</summary><br/>

A [`TP4056`](https://www.toppwr.com/eproduct/view.php?id=478) is a single-cell **linear** charger. If three common-return charger boards are powered from the same USB supply and connected across three cells that are still wired in series, their input grounds tie the cell taps together. A tap can be the positive side of one cell and the negative side of the next. Joining those taps through the USB return can short a cell or part of the pack. Use a charger and protection intended for the complete series pack.

</details>

## Constant Voltage (CV) / Constant Current (CC)

In *constant-voltage* (`CV`) mode the converter holds the configured voltage while the load draws less than the set current. If the load would draw more, a converter with *constant-current* (`CC`) regulation reduces the voltage to maintain the set current, within its specified operating range.

<img src="images/cv_cc.png" width="100%" height="100%" />

The converter's internal switch-current limit protects the power stage. Adjustable output `CC` and short-circuit protection are separate features. In particular, some [*Boost* converters](https://done.land/components/power/powersupplies/dc-dc-converters/boost/#short-circuit-protection-and-setting-the-current-limit) can feed an output short even after the controller stops switching.

### Setting The Current Limit

Follow the board's documented adjustment procedure. Use a current-limited input supply and keep sensitive equipment disconnected while setting up.

1. Set and measure the desired no-load output voltage.
2. Verify which way the board's current adjustment works and start at its minimum setting.
3. Use a suitable power resistor or an electronic load in constant-resistance (`CR`) mode that would draw slightly more than the target current at the set voltage. Check the load's voltage, power and current ratings. Use the load's current readout or a suitably rated ammeter in series.
4. Increase the current setting until the measured current reaches the target. Confirm the output voltage falls below the `CV` setting under that load.

**Avoid shorting the output through an ammeter.** The charged output capacitor can discharge through the meter independently of the current regulation, and the converter or meter may be unable to withstand the fault.

## Features To Watch Out For

| Feature | What to Verify |
| --- | --- |
| `UVLO` (undervoltage lockout) | The voltage at which the converter starts, turns off and starts again. Use protection matched to the battery if the converter's cutoff is below the battery's permitted range. |
| `OVP`, `OCP`, `OTP` | Which voltage, current or temperature is monitored, the trigger range, and whether the converter limits, retries or latches off. |
| `CC` and short-circuit protection | Whether the module can regulate output current and how it responds to a short. |
| Load disconnect / true shutdown | Whether the input still feeds the output while disabled. |
| Output discharge | Whether the module drains the output capacitor after shutdown. The output can otherwise stay charged. |
| Reverse-current blocking | Whether an energized output, such as a battery, can feed back toward the input. Check this separately from load disconnect. |
| `DIM` / `PWM` | Supported dimming frequency, logic levels and timing. |
| Input regulation / `MPPT` | Whether the converter manages the load it presents to a solar panel or another limited source. |
| Bidirectional operation | Whether the controller supports controlled power transfer in both directions. |
| Galvanic isolation | Isolation rating and any external ground connections that can bridge the barrier. |

### Enable Pin (`EN`)

An enable input lets a microcontroller turn a supply on and off. Some modules tie `EN` to `VIN` or leave the pin inaccessible. Before connecting a GPIO, identify the module's actual wiring and check the regulator's pin polarity, guaranteed logic thresholds and absolute maximum ratings. A pull-up to `VIN` can expose the GPIO to an excessive voltage, including when it is high-impedance or unpowered. Choose a hardware-defined default state for reset and startup, and use suitable level-shifting when the voltage domains differ. A converter powering its own controller needs a way to start independently.

Check for backfeed through connected signal pins as well as through the power stage. For LED dimming, use a driver with a documented `DIM` input or a documented way to use `EN` for PWM. Soft-start and stored output charge can make an ordinary enable pin too slow for dimming.

## Choosing And Testing A Breakout Board

Two boards with the same IC can have different inductors, capacitors, cooling, wiring and connectors. Check the IC's **recommended operating range**, the board's component ratings and the limits documented for the actual module. Absolute maximum ratings describe stress limits. Account for the highest source voltage and transients, and check startup and continued operation at the lowest loaded input.

1. **Identify and inspect the board.** Read the chip markings and check the datasheet, capacitor ratings and jumper or pin configuration. Disconnect all sources and discharge capacitors before tracing unfamiliar wiring.
2. **Set the voltage.** Start with a current-limited source and verify the output at the board terminals before connecting your project.
3. **Sweep voltage and load.** Test both ends of the expected input range, startup into the intended load, no-load operation and sudden load changes. Check whether a large input surge trips the source or battery protection. Measure continuous load capacity and temperature after the board warms up.
4. **Measure efficiency and ripple.** Measure voltage and current at both sides under steady load. With appreciable ripple or pulsed current, use instrumentation that measures average power correctly. A short ground connection helps avoid false ringing when scoping an earth-compatible reference. Use a suitably rated differential probe or isolated input for floating measurements and keep the oscilloscope's protective earth connected.
5. **Check idle and shutdown.** Measure standby currents and verify output voltage, disconnect and backfeed with the connections and loads the project will actually use.

| Symptom | First Checks |
| --- | --- |
| Output falls or repeatedly restarts | Measure input voltage at the converter under load. Check source sag, connector and cable drops, input current limiting, startup inrush and `UVLO`. |
| Board overheats before reaching its advertised power | Check actual input and output power, inductor and switch current, ambient temperature and airflow. Compare with the continuous rating at that operating point. |
| Output rises in sleep or after a load disconnects | Check for a minimum load requirement, the control mode and load-step overshoot. A correctly rated dummy load can help where required, at a continuous energy cost. |
| Output looks noisy or a sensor misbehaves | Verify the probe setup. Use short power and return paths and the recommended input/output capacitors. Check ripple and EMI before adding a filter. Use the regulator's capacitance and ESR guidance to maintain stability. |
| Load stays partly powered when disabled | Check load disconnect, output discharge and backfeed through signal or power connections. |

## Specialized Converters

Some switching converters contain additional circuitry targeting specific use cases.


### [Battery Charging](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/)

A dedicated charger uses a charging algorithm matched to the battery chemistry. Its power stage may be linear or switching.

For conventional Li-ion batteries, the charger uses *constant-current* (`CC`) charging until the battery reaches its configured charging voltage, then switches to *constant-voltage* (`CV`) operation and terminates charging once the current has fallen below a defined threshold.

A general-purpose lab bench power supply can *imitate* the basic `CC/CV` phases, but it does not inherently know when a battery is fully charged or when charging should stop or restart.

Dedicated chargers may also provide safety-relevant features such as:

* Reduced-current precharge for cells that are below their normal operating voltage but are safe to recharge.
* Charge termination, safety timers, and battery temperature monitoring. If the charger and battery are separated by long leads, check the voltage at the battery terminals.
* Reverse-current protection to prevent the battery from discharging through the converter when the input supply is disconnected.
* Power-path management to supply a connected device while charging the battery.

For series-connected lithium cells, suitable individual cell protection and, where required, balancing are also necessary. A charger does not automatically replace a battery management system (`BMS`), and a `BMS` does not automatically replace a charger.

For unattended or permanently installed battery charging, always use a **dedicated charger**.

Use a generic `CV/CC` supply for supervised tests within the cell manufacturer’s limits. A `CV`-only converter or its internal switch-current limit is unsuitable as a charger. Do not attempt to recharge damaged cells or cells outside the manufacturer's permitted recovery limits.

### [Harvesting Solar Energy](https://done.land/components/power/powersupplies/solar/)

A solar panel is a voltage source that differs considerably from a fixed-voltage power supply. Drawing more current can cause its voltage to drop sharply. The challenge is to draw just enough current that the combination of voltage and current delivers the most power (the *maximum power point*).

<img src="images/solar_input_regulation.png" width="100%" height="100%" />

A converter with input-voltage regulation can improve energy yield from a solar panel by automatically reducing the current drawn from a panel when its voltage falls below a configured threshold. Unlike ordinary output current regulation, it adjusts the load presented to the *input* source. This helps keep the panel near a useful operating point.

#### Maximum Power Point Tracking (MPPT)
Simple implementations use a *fixed* input-voltage target chosen to approximate the panel's maximum-power voltage. They are inexpensive and often sufficiently effective for small solar panels. They are frequently advertised as `MPPT` (*Maximum Power Point Tracking*) even though they do *not* actively track a changing maximum power point.

More advanced `MPPT` controllers actively search for the optimum operating point as sunlight, panel temperature, and other conditions change. One common technique is *Perturb & Observe* (`P&O`): the controller changes the operating point slightly and observes whether power increases or decreases, then adjusts its next step accordingly.

For very small panels, compare the actual additional energy harvested with the controller's own consumption. A sophisticated algorithm is only beneficial if it produces a net gain for your project.

A solar battery charger also needs the correct charging algorithm for the battery.

### LED Drivers

High-power LEDs are typically best supplied with a controlled current rather than an arbitrary fixed voltage. A dedicated LED driver automatically adjusts its output voltage to maintain the selected LED current. Depending on the LED string and input voltage, it may use a *Buck*, *Boost*, or *Buck-Boost* topology.

#### Dimmable or Not?
Dimmable LED drivers often provide a `DIM` or `PWM` input that can rapidly turn the LED current on and off without repeatedly restarting the entire converter.

See [enable pin timing][section-enable-pin-en] if the driver has only an `EN` input.

### [Powerbanks](https://done.land/components/power/powersupplies/battery/chargers/)

Powerbank controllers integrate charging and discharging functions, often together with battery protection features, USB charging protocols, and battery level indicators.

For example, a simple `1S` powerbank uses a *Boost* converter to raise the battery voltage (nominally 3.7 V) to 5 V USB, and a *Buck* converter to lower an external 5 V USB supply to the charging voltage. [`IP5306`](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/ip5306/) is a good example of an integrated solution that can use a shared inductor for both tasks.

More advanced powerbank controllers support USB Power Delivery (`USB PD`) and may use a bidirectional *Buck-Boost* converter to accommodate charging and output voltages above or below the battery voltage. An example board is the [`IP2369`](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/ip2369/nouying45w/).

<img src="images/powerbank_power_paths.png" width="100%" height="100%" />

Depending on the implementation, two separate conversion stages can operate independently, or a shared converter stage alternates between charging the battery and supplying the load. A single shared stage cannot simultaneously transfer energy in both directions. Some implementations instead route external input power directly to the output while charging the battery.

This may look like an uninterruptible power supply (`UPS`), but switching between external power and battery operation can produce a brief voltage dip or power interruption that resets a connected microcontroller. The specific module may also switch off automatically when a load draws very little current.

If you need a genuine uninterrupted supply or an always-on powerbank for low-current electronics, explicitly test both behaviors. Bidirectional conversion, pass-through charging, and uninterrupted power are three different features.

## Dive Into The Individual Converter Types

Use these articles for current paths, controller examples and the bench checks specific to each topology.

| Article | What You Will Find There |
| --- | --- |
| [*Buck* Converters](https://done.land/components/power/powersupplies/dc-dc-converters/buck/) | Step-down regulation, comparison with LDOs, synchronous rectification, dropout, minimum on-time, and low-load overshoot |
| [*Boost* Converters](https://done.land/components/power/powersupplies/dc-dc-converters/boost/) | Step-up regulation, high input current, practical conversion ratios, shutdown current paths, and short-circuit limitations |
| [*Buck-Boost* Converters](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost/) | Step-up/down regulation, SEPIC, two-switch asynchronous and four-switch synchronous circuits, charge pumps, and other topologies |
| [Plug & Play Modules](https://done.land/components/power/powersupplies/dc-dc-converters/plug&playconverters/) | Integrated displays and controls, configurable limits, and bench supply applications |

## Further Reading

* [Texas Instruments: Choosing a Power Supply Topology](https://www.ti.com/document-viewer/lit/html/SLVAFJ4)
* [Texas Instruments: Buck, Boost and Buck-Boost Topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
* [Top Power ASIC: TP4056 single-cell linear charger](https://www.toppwr.com/eproduct/view.php?id=478)
* [Texas Instruments: LDO thermal design](https://www.ti.com/en-us/design-development/educational-resources/video/5845988024001)
* [Tektronix: probing power converters](https://www.tek.com/en/documents/application-note/probing-techniques-accurate-voltage-measurements-power-converters-oscillo)
* [Power Supplies And Voltage Regulators][parent-voltage-regulators]
* [Battery Charging](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/)
* [Solar Energy](https://done.land/components/power/powersupplies/solar/)

[section-galvanic-isolation]: #galvanic-isolation
[section-enable-pin-en]: #enable-pin-en
[parent-voltage-regulators]: ../#voltage-regulators

> Tags: DC-DC Converter, LDO, Switching Frequency, Converter Efficiency, Quiescent Current, Galvanic Isolation, Constant Voltage, Constant Current, Enable, Battery Charging, MPPT, LED Driver, Powerbank

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters?999486121116263818) - created 2026-12-15 - last edited 2026-12-20
