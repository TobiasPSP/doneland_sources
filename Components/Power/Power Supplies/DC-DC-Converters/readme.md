<img src="/assets/images/lightning.png" width="100%" height="100%" />

# DC-DC Converters

> Choose and test a converter for the voltage and current your project needs

The battery, USB port or adapter you already have may give you a different voltage from the one your project needs. A DC-DC converter bridges that gap.

Start with the voltage you have and the voltage you want. Then check how much current your project needs and whether the board you’re considering can deliver it.

## Overview

Compare the full input range with the output voltage you want. If you’re using a battery, check its voltage range across its different state-of-charges (SOC). A single (1S) lithium cell, for example, can provide substantially different voltages in the range of 2.5-4.2 V, depending on its SOC.

| What the Load Needs | Choose | Example |
| --- | --- | --- |
| A regulated voltage below the minimum input | [*Buck*](https://done.land/components/power/powersupplies/dc-dc-converters/buck/) | 12 V to 5 V, or a two-cell Li-ion pack to 3.3 V |
| A regulated voltage above the maximum input | [*Boost*](https://done.land/components/power/powersupplies/dc-dc-converters/boost/) | 0.9–1.5 V from one AA cell to 3.3 V, or one Li-ion cell to 5 V |
| A regulated voltage when the input can fall on either side of the target | [*Buck-Boost*](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost/) | 9–15 V to 12 V, or one Li-ion cell to 3.3 V |
| A modest step-down with manageable heat and low switching noise | Linear regulator or LDO | 5 V USB to 3.3 V for a microcontroller |
| Current limiting for a small indicator LED | Series resistor | 3.3 V logic output driving an LED |

If the voltage you have only just reaches the voltage you want, check how much extra a *Buck* needs to work. The datasheet usually gives a dropout or maximum duty-cycle limit.

A charge pump can be an option for a small extra voltage with very little current. For an isolated or negative output, see [Galvanic Isolation][section-galvanic-isolation] and [*Buck-Boost*](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost/).

<img src="images/voltage_conversion_decision_tree_v2.png" width="100%" height="100%" />

<details><summary>When is a resistor, linear regulator, or switching converter useful?</summary><br/>

### Resistor, LDO, and Switching Converter

**Series resistor**

When you want to power a low-current indicator LED, the easiest way is to add a series resistor. Choose its value for the voltage you have and the LED you’re using.

A resistor drops more voltage when more current flows. That makes it a poor choice for a microcontroller that keeps switching between active and sleep modes.

**Linear regulator and LDO**

A linear regulator adjusts itself to keep the voltage steady as the current changes. An LDO (*low-dropout regulator*) is useful when the voltage you have is only a little higher than the voltage you want.

Check how hot it will get at your current. The chip package, the circuit board and the air around it all affect how much heat it can get rid of.

**Switching converter**

If the voltage difference or current is large, a switching converter can save a lot of heat. Choose a *Buck*, *Boost* or *Buck-Boost* to suit the job, and check for switching noise if the device you’re powering is sensitive to it.

<details><summary>How much heat will the resistor or regulator make?</summary><br/>

A resistor drops `I × R` volts and gives off `I² × R` watts of heat.

A linear regulator gives off about `(VIN − VOUT) × IOUT` watts, plus the power the regulator itself uses.

A switching converter moves energy through an inductor or capacitors. Different circuits can lower, raise or invert the voltage.

</details>

### Real-World Examples

These are calculated examples. They assume 90% efficiency for the *Buck* and neglect the linear regulator's own current.

| Supply and Load | Linear Regulator Loss | *Buck* Loss | Practical Choice |
| --- | ---: | ---: | --- |
| 12 V to 5 V at 1 A | 7 W | 0.56 W | A *Buck* saves substantial heat. For actual automotive use, check the full input range and transients. |
| 5 V USB to 3.3 V at 400 mA | 0.68 W | 0.15 W | An LDO is an option if the board can dissipate the heat. At 300 mA, the two losses fall to 0.51 W and 0.11 W. For a sleeping microcontroller, compare the supplies' own current too. |
| 3.3 V GPIO to a nominal 3.0 V LED at 15 mA | 4.5 mW dropped across a series resistor | 5 mW at the assumed efficiency | A nominal 20 Ω resistor illustrates the calculation. Check the LED's forward-voltage range and the GPIO's current and output-voltage limits, especially with just 0.3 V of headroom. |

</details>

## Choosing And Testing A Breakout Board

Check the ratings for the board you’re buying, even if you recognize the chip. Its coil, capacitors, cooling, wiring and connectors can change what it can handle.

Use the chip’s **recommended operating range** and the board’s own ratings. Absolute maximum ratings describe stress limits.

Check the highest voltage the board will see, including brief spikes. Then check whether it starts and keeps working at the lowest voltage you’ll have while the project is running.

<img src="images/dc-dc-test-order.svg" width="100%" height="100%" />

1. **Check the board.** Read the chip markings and check the datasheet, capacitor ratings and jumper or pin settings.

   Disconnect everything that powers the board and discharge the capacitors before tracing unfamiliar wiring.
2. **Set the voltage.** Start with a current-limited source and verify the output at the board terminals before connecting your project.
3. **Try the highest and lowest input voltages.** Test startup with the device connected, check what happens with nothing connected, and try a sudden change in how much current it draws.

   Watch for a surge that trips the source or battery protection. Let the board warm up before judging how much current it can deliver continuously.
4. **Measure efficiency and ripple.** Measure voltage and current at the input and output while the project draws a steady current. Use equipment that can measure average power correctly if the current is pulsing or there is a lot of ripple.

   With a scope connected to an earth-compatible reference, a short ground lead helps avoid showing ringing that isn’t really there. For a floating measurement, use a suitably rated differential probe or isolated input and keep the scope’s protective earth connected.
5. **Check idle and shutdown.** Measure standby currents and verify output voltage, disconnect and backfeed with the connections and loads the project will actually use.

<img src="images/dc-dc-fault-first-check.svg" width="100%" height="100%" />

| Symptom | First Checks |
| --- | --- |
| Output falls or repeatedly restarts | Measure input voltage at the converter under load. Check source sag, connector and cable drops, input current limiting, startup inrush and `UVLO`. |
| Board overheats before reaching its advertised power | Check actual input and output power, inductor and switch current, ambient temperature and airflow. Compare with the continuous rating at that operating point. |
| Output rises in sleep or after a load disconnects | Check for a minimum load requirement, the control mode and load-step overshoot. A correctly rated dummy load can help where required, at a continuous energy cost. |
| Output looks noisy or a sensor misbehaves | Verify the probe setup. Use short power and return paths and the recommended input/output capacitors. Check ripple and EMI before adding a filter. Use the regulator's capacitance and ESR guidance to maintain stability. |
| Load stays partly powered when disabled | Check load disconnect, output discharge and backfeed through signal or power connections. |

## Voltage, Current, And Power

When choosing a power source, check how much current the converter will draw from it. Start with the power your project needs at the output, then allow for the power the board loses as heat.

Use volts and amps to calculate watts. In the formulas, write efficiency as a fraction, such as 0.90 for 90%.

* `POUT = VOUT × IOUT`
* `PIN = POUT / efficiency`
* `IIN ≈ POUT / (VIN × efficiency)` for the average input current at a steady operating point
* `Power lost = PIN − POUT`

<img src="images/voltage_current_power.png" width="100%" height="100%" />

Say you want 12 V at 3 A. That’s 36 W out, so a converter that’s 80–90% efficient needs about 40–45 W in.

That means **9.5–10.7 A at 4.2 V**, or **13.3–15 A at 3.0 V**, measured at the converter input. The current can rise as the battery runs down.

Use the voltage you measure at the converter while the project is running. Check that the source can deliver that current continuously and that the wires, connectors and protection can handle it.

When a listing says “4 A,” check what that number refers to. The current through the switch, the current from your battery, and the current your project can draw are three separate figures.

Look for the board’s output-current curve at the voltage you have and the voltage you want. Cooling, the coil’s rating and how much the current rises and falls during each cycle all affect how much current you can draw continuously.

<details><summary>What does a switch-current limit measure?</summary><br/>

A controller can measure the current at the top or bottom of its rise and fall through the coil. Check the datasheet to see whether it uses a peak or valley limit.

</details>

## Efficiency - Not A Single Number

If a board advertises “up to” a certain efficiency, check the numbers at the voltage and current you’ll actually use. Look at what happens when your project starts, idles and briefly draws extra current.

How much power the board can deliver also depends on the circuit board, heatsink, airflow and surrounding temperature. Let the board warm up before judging what it can deliver continuously.

| Example Output Power | Loss at 95% | Loss at 90% | Loss at 80% |
| --- | ---: | ---: | ---: |
| 5 W | 0.26 W | 0.56 W | 1.25 W |
| 18 W | 0.95 W | 2.00 W | 4.50 W |

<img src="images/dc-dc-efficiency-heat.svg" width="100%" height="100%" />

If the project runs on batteries, measure what the whole board draws with nothing connected to the output and again when it’s turned off. Repeat for the sleep and active states your project actually uses.

The chip’s **quiescent current** (`Iq`) applies to the conditions given in its datasheet. The board’s power light and the resistors it uses to measure output voltage can draw more than the chip does at idle.

<details><summary>Where do losses come from, and what changes at light load?</summary><br/>

Resistive conduction losses rise with current squared. A rectifier diode dissipates roughly its forward drop times current while it conducts.

MOSFET gate drive and switching transitions also consume energy, as do magnetic-core losses and the controller's own circuitry. When an inductor saturates, its inductance falls and current rises faster.

Check both its saturation rating and its thermal current rating.

At light loads, a controller may use `PFM`, pulse skipping or burst operation to reduce switching losses. Forced `PWM` keeps switching more predictable for filtering, but may use more power.

Some synchronous controllers allow negative inductor current in this mode and can feed energy back toward the input. If the module has a `MODE`, `PS` or `PS/SYNC` pin, check the datasheet for its thresholds, polarity and behavior.

</details>

## Galvanic Isolation

On many DIY boards, input and output share the same `GND`.

If you want to connect two outputs end to end to add their voltages, check whether their grounds are already connected. A shared connection can short one of the outputs.

<details><summary>Do GND, signal ground and earth mean the same thing?</summary><br/>

In these diagrams, `GND` is the circuit’s common voltage reference and current return. A sensitive signal can have a separate reference called signal ground.

Chassis ground refers to the conductive frame or enclosure. Protective earth is a safety connection.

Which points are bonded together depends on the equipment.

</details>

Look for a converter with rated isolation if you need input and output to stay electrically separate. An isolated *Flyback*, for example, transfers energy across the barrier using a transformer.

Before joining or stacking outputs, check the isolation rating and look for other connections through cables, instruments or other equipment.

> [!NOTE]
> A cascade, in which one stage powers the input of the next, is different from stacking outputs to add voltages. Stacking common-return outputs can short a supply.

<details><summary>Why can three USB-powered single-cell chargers short a series pack?</summary><br/>

A [`TP4056`](https://www.toppwr.com/eproduct/view.php?id=478) is a single-cell **linear** charger. If three common-return charger boards are powered from the same USB supply and connected across three cells that are still wired in series, their input grounds tie the cell taps together.

A tap can be the positive side of one cell and the negative side of the next. Joining those taps through the USB return can short a cell or part of the pack.

Use a charger and protection intended for the complete series pack.

</details>

## Constant Voltage (CV) / Constant Current (CC)

In *constant-voltage* (`CV`) mode the converter holds the configured voltage while the load draws less than the set current. If the load would draw more, a converter with *constant-current* (`CC`) regulation reduces the voltage to maintain the set current, within its specified operating range.

<img src="images/cv_cc.png" width="100%" height="100%" />

When choosing a board with adjustable output current, check its documented response to an output short. A current setting and an internal switch limit describe different functions from short-circuit protection.

Some [*Boost* converters](https://done.land/components/power/powersupplies/dc-dc-converters/boost/#short-circuit-protection-and-setting-the-current-limit) can feed an output short even after the controller stops switching.

### Setting The Current Limit

Follow the board's documented adjustment procedure. Use a current-limited input supply and keep sensitive equipment disconnected while setting up.

<img src="images/dc-dc-current-limit-test.svg" width="100%" height="100%" />

1. Set and measure the desired no-load output voltage.
2. Verify which way the board's current adjustment works and start at its minimum setting.
3. Use a power resistor or an electronic load in constant-resistance (`CR`) mode. At the voltage you set, it should try to draw a little more than the current you want to limit it to.

   Check its voltage, power and current ratings. Read the current from the electronic load or use a suitably rated meter in series.
4. Increase the current setting until the measured current reaches the target. Confirm the output voltage falls below the `CV` setting under that load.

**Avoid shorting the output through an ammeter.** The charged output capacitor can discharge through the meter independently of the current regulation, and the converter or meter may be unable to withstand the fault.

## Features To Watch Out For

Choose protections for the fault you need to handle. Check how the board responds to a short or an input voltage outside its operating range. If power can come into the output from elsewhere, check reverse-current blocking too.

<details><summary>What do the other protection and control labels mean?</summary><br/>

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

</details>

<img src="images/dc-dc-disabled-output.svg" width="100%" height="100%" />

### Enable Pin (`EN`)

Look for a pin marked `EN` if you want your microcontroller to switch the board on and off. Some boards connect it directly to `VIN` or make it hard to reach.

Before wiring the pin, find out which signal turns the board on, what voltages it recognizes as high and low, and the highest voltage the pin can tolerate. An onboard pull-up to `VIN` can put too much voltage on a GPIO, even while the microcontroller is off or its pin is floating.

Use a suitable level shifter if the two devices use different signal voltages. Decide what the converter should do while the microcontroller resets, and set that state in the wiring.

If the converter powers that same microcontroller, make sure the converter can start on its own.

If something stays powered after you turn the converter off, check whether current is coming back through a signal wire or through the converter itself.

To dim LEDs, look for a documented `DIM` input or a board whose instructions say you can pulse `EN`. A normal enable pin may start too slowly, or the output capacitor may keep the LEDs on between pulses.

## Specialized Converters

If you’re charging a battery, drawing power from a solar panel, or dimming LEDs, look for a board designed for that job. The extra controls depend on what the converter is meant to power.


<img src="images/dc-dc-charger-decisions.svg" width="100%" height="100%" />

### [Battery Charging](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/)

For unattended or permanently installed battery charging, use a **dedicated charger** matched to the battery. It controls when to reduce the current and when to stop charging.

<details><summary>What does a dedicated lithium-ion charger do?</summary><br/>

For conventional Li-ion batteries, the charger uses *constant-current* (`CC`) charging until the battery reaches its configured charging voltage, then switches to *constant-voltage* (`CV`) operation and terminates charging once the current has fallen below a defined threshold.

A general-purpose lab bench power supply can *imitate* the basic `CC/CV` phases, but it does not inherently know when a battery is fully charged or when charging should stop or restart.

Dedicated chargers may also provide safety-relevant features such as:

* Reduced-current precharge for cells that are below their normal operating voltage but are safe to recharge.
* Charge termination, safety timers, and battery temperature monitoring. If the charger and battery are separated by long leads, check the voltage at the battery terminals.
* Reverse-current protection to prevent the battery from discharging through the converter when the input supply is disconnected.
* Power-path management to supply a connected device while charging the battery.

</details>

For series-connected lithium cells, suitable individual cell protection and, where required, balancing are also necessary. A charger does not automatically replace a battery management system (`BMS`), and a `BMS` does not automatically replace a charger.

Use a generic `CV/CC` supply for supervised tests within the cell manufacturer’s limits. A `CV`-only converter or its internal switch-current limit is unsuitable as a charger.

Do not attempt to recharge damaged cells or cells outside the manufacturer's permitted recovery limits.

### [Harvesting Solar Energy](https://done.land/components/power/powersupplies/solar/)

A solar panel’s voltage can fall sharply if you draw too much current. There’s a point where its voltage and current together give you the most power, called the *maximum power point*.

<img src="images/solar_input_regulation.png" width="100%" height="100%" />

A converter with input-voltage regulation can ease off when the panel voltage drops below the set value. That can get more useful power out of the panel.

This setting controls what the converter draws from the panel. Output current regulation controls what the converter sends to your project.

#### Maximum Power Point Tracking (MPPT)
<details><summary>When is a tracking controller useful?</summary><br/>

On a small solar setup, a fixed panel-voltage setting may be enough. You choose a voltage close to the panel’s best operating point.

Some boards call this `MPPT` (*Maximum Power Point Tracking*). Check whether the board really follows changes in the best operating point or simply holds the voltage you set.

A tracker can adjust as sunlight and panel temperature change.

<details><summary>How does Perturb & Observe find the best point?</summary><br/>

With *Perturb & Observe* (`P&O`), the controller makes a small adjustment and checks whether the panel delivers more or less power. It uses that result to decide which way to move next.

</details>

For very small panels, compare the actual additional energy harvested with the controller's own consumption. A sophisticated algorithm is only beneficial if it produces a net gain for your project.

</details>

A solar battery charger also needs the correct charging algorithm for the battery.

<img src="images/dc-dc-led-driver.svg" width="100%" height="100%" />

### LED Drivers

High-power LEDs are typically best supplied with a controlled current rather than an arbitrary fixed voltage. A dedicated LED driver automatically adjusts its output voltage to maintain the selected LED current.

Depending on the LED string and input voltage, it may use a *Buck*, *Boost*, or *Buck-Boost* topology.

#### Dimmable or Not?
Dimmable LED drivers often provide a `DIM` or `PWM` input that can rapidly turn the LED current on and off without repeatedly restarting the entire converter.

See [enable pin timing][section-enable-pin-en] if the driver has only an `EN` input.

### [Powerbanks](https://done.land/components/power/powersupplies/battery/chargers/)

Powerbank controllers integrate charging and discharging functions, often together with battery protection features, USB charging protocols, and battery level indicators.

A power bank with one Li-ion cell can use a *Boost* to turn the cell’s nominal 3.7 V into 5 V USB. To recharge the cell, a *Buck* can lower the external 5 V to the charging voltage.

The [`IP5306`](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/ip5306/) is an example of a chip that can use the same coil for both jobs.

More advanced powerbank controllers support USB Power Delivery (`USB PD`) and may use a bidirectional *Buck-Boost* converter to accommodate charging and output voltages above or below the battery voltage. An example board is the [`IP2369`](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/ip2369/nouying45w/).

<img src="images/powerbank_power_paths.png" width="100%" height="100%" />

Depending on the implementation, two separate conversion stages can operate independently, or a shared converter stage alternates between charging the battery and supplying the load. A single shared stage cannot simultaneously transfer energy in both directions.

Some implementations instead route external input power directly to the output while charging the battery.

This may look like an uninterruptible power supply (`UPS`), but switching between external power and battery operation can produce a brief voltage dip or power interruption that resets a connected microcontroller. The specific module may also switch off automatically when a load draws very little current.

If you need a genuine uninterrupted supply or an always-on powerbank for low-current electronics, explicitly test both behaviors. Bidirectional conversion, pass-through charging, and uninterrupted power are three different features.

## How Switching Converters Work

A switching converter uses short bursts of current to move energy from its input to its output. In many converters, a coil stores energy during part of each cycle and gives it back during another part.

The controller watches the output voltage and adjusts the switching to keep it where you set it. Engineers call the fraction of time the switch is on the *duty cycle*.

<details><summary>Which parts are inside the converter?</summary><br/>

A typical inductor-based board uses one or more MOSFET switches, an inductor (coil), and capacitors at the input and output.

The way those parts are connected determines where the current flows during each part of the switching cycle.

</details>

<img src="images/converter_principle.png" width="100%" height="100%" />

### Asynchronous And Synchronous Converters

In an *asynchronous* converter, a diode gives the current somewhere to go when the main switch turns off. A *synchronous* converter uses a second switch for that job, which can save heat, especially at higher currents.

<details><summary>How does the second switch save power?</summary><br/>

A MOSFET can lose less power while conducting than a diode. The controller adds a short pause called *dead time* so the two switches don’t turn on together and short a power rail.

A diode built into the MOSFET can still carry current during that pause. Depending on the circuit, it can also leave a path for current after the converter is turned off.

</details>

### Switching Frequency And Size

A faster-switching board can often use smaller coils and capacitors. Faster switching can also cost some efficiency, so compare how the boards perform at the voltage and current you’ll actually use.

<details><summary>Where do switching noise and coil whine come from?</summary><br/>

Switching produces electrical noise, known as electromagnetic interference (`EMI`). Board layout, the sharpness of the switching edges, and filtering all affect it.

Some boards skip pulses or vary their frequency at light loads. That can add slower changes to the output voltage or make the coil whine, even when the normal switching frequency is above what you can hear.

</details>

## Dive Into The Individual Converter Types

Use these articles for current paths, controller examples and the bench checks specific to each topology.

| Article | What You Will Find There |
| --- | --- |
| [*Buck* Converters](https://done.land/components/power/powersupplies/dc-dc-converters/buck/) | Step-down regulation, comparison with LDOs, synchronous rectification, dropout, minimum on-time, and low-load overshoot |
| [*Boost* Converters](https://done.land/components/power/powersupplies/dc-dc-converters/boost/) | Step-up regulation, high input current, practical conversion ratios, shutdown current paths, and short-circuit limitations |
| [*Buck-Boost* Converters](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost/) | Step-up/down regulation, SEPIC, two-switch asynchronous and four-switch synchronous circuits, charge pumps, and other topologies |
| [Plug & Play Modules](https://done.land/components/power/powersupplies/dc-dc-converters/plug&playconverters/) | Integrated displays and controls, configurable limits, and bench supply applications |

## Further Reading

<details><summary>Where can I read more about converter selection and testing?</summary><br/>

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

</details>

> Tags: DC-DC Converter, LDO, Switching Frequency, Converter Efficiency, Quiescent Current, Galvanic Isolation, Constant Voltage, Constant Current, Enable, Battery Charging, MPPT, LED Driver, Powerbank

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters?999486121116263818) - created 2026-12-15 - last edited 2026-12-19
