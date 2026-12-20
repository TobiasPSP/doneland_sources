<img src="/assets/images/power.jpg" width="80%" height="80%" />

# Boost Converters

> Increasing Voltage and Optionally Limiting Current

A *Boost* (step-up) converter supplies a regulated voltage from a lower DC input.

## Overview

Typical uses include running a 3.3 V circuit from an AA cell, supplying 5 V USB from a single [Li-ion cell](https://done.land/components/power/powersupplies/battery/batterytypes/), powering a 12 V device from a smaller battery, and driving a series LED string with a constant-current stage. Some USB power banks also support higher negotiated output voltages. See [power banks in the overview][parent-powerbanks] for their charging and output paths.

If the input can exceed the target, a conventional *Boost* can pass that higher voltage to the load through its rectifier. Use the [topology comparison][parent-overview] to choose a *Buck* or *Buck-Boost* where appropriate.

### Use A Higher Battery Voltage Instead?

For 12 V at 1.5 A (18 W) from one Li-ion cell, average input current at 3.7 V is 4.86 A in the lossless case and 5.41 A at 90% efficiency. It rises to 6.67 A at 3.0 V at the same efficiency. At nominal pack voltages of 7.4 V and 14.8 V, the same power needs about 2.70 A and 1.35 A respectively, with a suitable converter. Check the entire loaded voltage range and select the topology accordingly.

## How Boost Works

A *Boost* converter works very much like a *Buck* converter: it temporarily stores energy in the magnetic field of a coil (inductor) and returns it later.

The clever difference is *when* the stored energy is returned:

* **Buck:** stores some of the input energy in a magnetic field while supplying the load. When the input is switched off, the coil continues supplying the load from its stored energy.
* **Boost:** stores energy in the coil, then returns that energy **in addition to** the energy provided by the input power source. The voltage produced by the coil is added to the input voltage.

Here is the basic circuit:

<img src="images/boost.png" width="100%" height="100%" />

It uses the same fundamental components as an asynchronous *Buck* converter, just arranged differently: a high-frequency switch `S1` (typically a MOSFET), a coil `L1`, a diode `D1`, and an output capacitor `COUT`. The controller and input bypass capacitor are omitted to illustrate the operating principle. The schematics use simplified switch symbols to show the MOSFET switching states.

Unlike a *Buck* converter, the switch `S1` is not placed in series with the input voltage. Instead, it connects the switching node `SW` to `GND`.

### Switch On

When `S1` turns on, it closes a circuit from `VIN` through the coil to `GND`:

<img src="images/boost_on.png" width="100%" height="100%" />

The coil opposes sudden changes in current. Current gradually increases and builds up a magnetic field, storing energy in the coil.

At this point, `SW` is close to 0 V, so the diode `D1` blocks. The input is not directly supplying the output during this phase. Instead, the output capacitor `COUT` temporarily supplies the load from the energy it stored during the preceding switching cycle.

> A coil is not a permanent current limiter. If `S1` were left on indefinitely, the current could become extremely large and damage the switch or the coil. The converter controller must turn the switch off in time and monitor current.

### Switch Off

When `S1` turns off, the current through the coil cannot suddenly stop. The magnetic field starts to collapse, and the coil develops a voltage of the opposite polarity to that in the first phase:

<img src="images/boost_off.png" width="100%" height="100%" />

This voltage is added to the input voltage. The voltage at `SW` rises until `D1` conducts. Now there is a new closed circuit through the coil, diode, output capacitor and load.

Both the input power source and the energy previously stored in the coil supply the output. This is how the converter produces a voltage that is **higher** than the input voltage.

The output capacitor receives energy during this phase, replenishing the energy it used to supply the load while `S1` was on.

### Input And Output Ripple

The controller turns `S1` on and off at high frequency. In continuous conduction mode (`CCM`), the current through the coil never drops to zero. At light loads, it may drop to zero before the next cycle begins (*discontinuous conduction mode*, `DCM`). Both are normal ways for the converter to operate.

The output capacitor smooths the otherwise pulsating output current. Unlike a *Buck* converter, the basic *Boost* topology places the inductor in series with the input, so it is the input current that is comparatively smooth in `CCM`. The output capacitor has a particularly important role because the rectifier delivers current only during part of each cycle.

### Regulating The Output Voltage: Duty Cycle

The controller adjusts the fraction of time `S1` is on (*duty cycle*) to regulate the output voltage. The longer the on phase, the greater the ideal step-up ratio. For an ideal converter in `CCM`:

`VOUT = VIN / (1 - duty cycle)`

The duty cycle is expressed as a fraction, so 50% is 0.5. For example, producing 12 V from 5 V ideally requires a duty cycle of around 58%:

<img src="images/boost_waveforms.png" width="100%" height="100%" />

| Input Voltage | Output Voltage | Ideal Duty Cycle |
| --- | --- | --- |
| 5 V | 10 V | 50% |
| 5 V | 12 V | 58.3% |
| 5 V | 20 V | 75% |
| 5 V | 50 V | 90% |

In practice, the controller adjusts its switching pattern to compensate for component losses and changes in load and input voltage. At light loads, it may also skip entire switching cycles.

## Different Topologies

The conventional asynchronous *Boost* uses a diode after the inductor. That diode carries output current during the off interval, making its forward drop a significant loss at low output voltage or high current. Synchronous designs use a controlled MOSFET in this path.

<img src="images/boost_synchronous.png" width="100%" height="100%" />

Both MOSFET body diodes are shown. The output-side diode can still feed the output from the input when switching stops, unless additional circuitry breaks that path. See [true shutdown][section-true-shutdown-and-output-disconnect].

<details><summary>Which specialized converters can also step up?</summary><br/>

For most DIY projects, the asynchronous or synchronous *Boost* converter is sufficient. There are a few alternatives worth knowing about:

* **Multiphase Boost:** uses several parallel switching stages, each with its own coil, to share high input currents and reduce ripple. These are useful for higher-power designs but add circuitry and cost.
* **Charge Pump:** uses switched capacitors instead of coils to raise the voltage, typically by a fixed ratio such as 2×. These can be useful for small auxiliary supplies, e.g. MOSFET gate drivers. A regulated inductive *Boost* converter generally offers greater flexibility at higher currents.
* **Flyback:** uses coupled windings to transfer energy. The winding ratio can help obtain a high step-up ratio, and a suitably designed *Flyback* can also provide galvanic isolation. This is a different topology, not simply a conventional *Boost* with a second winding.
* **Power Modules:** integrate the coil along with the controller and switching components. This is a packaging concept rather than a separate topology and can make circuit design much easier.

See the [*Buck-Boost* converter article](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost/) for more information about charge pumps and *Flyback* converters.

</details>

## Choosing A Boost Converter

Use the [shared board checklist][parent-choosing-and-testing-a-breakout-board]. For a conventional *Boost*, check that the source stays below the target and that the module starts at your lowest loaded input voltage.

### Maximum Duty Cycle And Step-Up Ratio

As the duty cycle approaches 100%, the ideal formula appears to predict an almost unlimited output voltage. Unfortunately, this is not how real converters behave.

The controller needs to turn the switch off for long enough to transfer energy to the output. At large step-up ratios, the available time becomes very short, while the inductor and switch must carry relatively high currents for much of the switching cycle. Resistive losses become significant, and the switch and rectifier must withstand the higher output voltage plus any switching transients.

In practice, the maximum duty cycle, minimum off-time, current limit, voltage ratings, and thermal design all restrict the achievable output voltage and power. Some controllers can change their switching frequency to extend the conversion range.

For very high step-up ratios, a different battery configuration, a converter designed specifically for high voltage, or a different topology may be more sensible than pushing an ordinary *Boost* module to its limits.

### Minimum Input Voltage: Startup Versus Operation

Specialized low-voltage *Boost* converters can operate from a nearly depleted AA battery. Some can even continue operating with an input voltage well below 1 V. However, the controller may need a significantly higher voltage to start.

For example, the `TPS61022` can continue operating down to 0.5 V within its operating limits, but requires at least 1.8 V for startup. This distinction is crucial if you want to restart a device from a single depleted battery.

### Adjusting The Output Voltage

Many adjustable converters measure their output voltage via a voltage divider connected to the feedback pin (`FB`):

<img src="images/boost_feedback.png" width="100%" height="100%" />

The controller compares the voltage at `FB` with an internal reference voltage (`VREF`) and adjusts the switching pattern until they match. For a conventional positive feedback divider, the output voltage is given by `VOUT = VREF × (1 + R1 / R2)`.

Breakout boards often replace part of the divider with a potentiometer, allowing you to adjust the output voltage. Do not assume that a newly purchased board is already set to a safe voltage. Set and measure it before connecting sensitive equipment. If you replace the potentiometer with fixed resistors, check the regulator's actual feedback voltage and recommended resistor values.

With many inexpensive modules, adjusting the potentiometer below the input voltage appears to have no effect. This is not necessarily a fault: a conventional *Boost* converter cannot reduce its output voltage below the voltage supplied through its coil and diode.

### Maximum Current

One of the most common misunderstandings when buying a *Boost* converter is confusing its *switch current limit* with its *continuous output current*.

Unlike a *Buck* converter, a *Boost* converter draws a higher average input current than the current it supplies to the load. This is possible because it is energy, not current, that is conserved. The inductor carries approximately the input current on average in steady-state operation, and its peak current is higher due to ripple.

For example, assume you want to supply a 5 V load drawing 2 A from a single Li-ion cell, and the converter is 90% efficient:

| Battery Voltage | Output Power | Approx. Average Input Current |
| --- | --- | --- |
| 4.2 V | 10 W | 2.65 A |
| 3.7 V | 10 W | 3.00 A |
| 3.0 V | 10 W | 3.70 A |

Use the [input-current calculation][parent-voltage-current-and-power] at your operating point.

Even a converter with a 4 A peak switch-current limit may therefore struggle with the above load at low battery voltage, since the current also has ripple and the current limit needs margin. Battery internal resistance and wiring voltage drops make the situation worse.

> A module advertised as "2 A" is not necessarily capable of producing 2 A at its output. For example, assuming a continuous input current limit of 2 A and 85% efficiency, a converter supplied with 3 V can produce only around 0.43 A at 12 V. A 2 A peak switch-current limit can yield even less.

Check the datasheet's current ratings at your actual input and output voltages. A breakout board's coil saturation current, PCB copper area, connectors and cooling may impose additional limits. Do not rely on the current printed in a product title.

### Battery Voltage Sag

A *Boost* converter supplying a constant load increases its input current as the input voltage drops. If the input source is a battery with high internal resistance, this can cause the battery voltage to drop further, which in turn demands even more current.

This can result in repeated startup attempts, premature battery protection cutoff, unstable output voltage, or excessive heating of the battery and wiring. Test the converter at the lowest expected battery voltage with the real battery or a suitably representative power source, not just a stiff lab bench supply at nominal voltage.

## Enable Pin (`EN`)

This diagram shows an illustrative active-high input. Check the board wiring and [GPIO compatibility][parent-enable-pin-en] before using it.

<img src="images/boost_enable.png" width="100%" height="100%" />

### True Shutdown And Output Disconnect

Stopping `S1` leaves a conventional *Boost* with a path from `VIN` through the inductor and rectifier to `VOUT`. With a 3.7 V input, a disabled 5 V module may still partly power the load at about the input voltage minus the diode drop. The same path can cause inrush by charging the output capacitor at connection, before the controller's soft-start takes effect.

<img src="images/boost_passthrough.png" width="100%" height="100%" />

If the load must turn fully off, check for a built-in disconnect, such as on the [`TPS61099`](https://www.ti.com/product/TPS61099), or a gate driver for an external disconnect, such as on the [`TPS61178`](https://www.ti.com/product/TPS61178). Size any external input switch for steady current and inrush. Check [reverse-current blocking][parent-features-to-watch-out-for] separately. An asynchronous rectifier blocks the main reverse path, while auxiliary circuitry can still provide another path.

## Constant Voltage (`CV`) / Constant Current (`CC`)

Set adjustable output current with a [rated test load][parent-setting-the-current-limit]. With an LED string, check open-load protection or set an appropriate voltage ceiling on a `CV/CC` board. If a string opens, the controller can drive the output upward in its attempt to restore current.

### Short-Circuit Protection And Setting The Current Limit

<img src="images/boost_short.png" width="100%" height="100%" />

A conventional *Boost* can feed an output short through the inductor and rectifier with the switch off. The switch-current limit cannot interrupt this path. Use a design with documented short-circuit protection where needed. [TI's TPS61088 reference design](https://www.ti.com/tool/PMP9779) illustrates a separate disconnect circuit.

For [battery charging][parent-battery-charging], use a dedicated charger. If the source voltage is above a deeply discharged battery's terminal voltage, a conventional *Boost* power stage can feed it through the rectifier outside the intended current-control loop.

## Testing A Breakout Board

Along with the [shared bench checks][parent-choosing-and-testing-a-breakout-board], verify startup and continuous load at the lowest input voltage, inrush when connecting the source and output voltage when disabled. Check overshoot when removing a heavy load: stored inductor energy can still charge the output capacitor while the controller responds.

## Popular Boost Controllers

Here are some popular *Boost* controller and regulator ICs used in ready-to-use breakout boards, along with examples of modern devices worth considering for new designs. The links lead to manufacturer documentation where available.

| Regulator | Manufacturer | Type | Typical Application |
| --- | --- | --- | --- |
| [`MT3608`](https://www.lcsc.com/product-detail/C84817.html) | Aerosemi | Asynchronous | Tiny, inexpensive adjustable modules, 1.2 MHz |
| [`XL6009`](https://www.datasheetq.com/en/pdf-html/883988/Xlsemi/1page/XL6009.html) | XLSEMI | Asynchronous | Inexpensive adjustable modules; also used in `SEPIC` circuits |
| [`LM2577`](https://www.ti.com/product/LM2577) | Texas Instruments | Asynchronous | Older adjustable modules, 52 kHz |
| [`LM3478`](https://www.ti.com/product/LM3478) | Texas Instruments | Asynchronous | Higher-voltage or higher-power designs with external MOSFET |
| [`LM5155`](https://www.ti.com/product/LM5155) | Texas Instruments | Asynchronous | Flexible designs with external MOSFET |
| [`TPS61023`](https://www.ti.com/product/TPS61023) | Texas Instruments | Synchronous | Compact, low-input-voltage battery supplies |
| [`TPS61022`](https://www.ti.com/product/TPS61022) | Texas Instruments | Synchronous | Low-input-voltage, higher-current battery supplies |
| [`TPS61088`](https://www.ti.com/product/TPS61088) | Texas Instruments | Synchronous | Higher-power compact battery-powered supplies |
| [`TPS61099`](https://www.ti.com/product/TPS61099) | Texas Instruments | Synchronous | Ultra-low-power designs with true shutdown |
| [`TPS61178`](https://www.ti.com/product/TPS61178) | Texas Instruments | Synchronous | Higher output voltages, external load-disconnect control |
| [`LTC3122`](https://www.analog.com/en/products/ltc3122.html) | Analog Devices | Synchronous | Compact step-up supplies with output disconnect |

The `MT3608` is a particularly common choice for inexpensive DIY projects. Its compact size and low price are attractive, but module advertising does not guarantee a particular continuous output current, and its conventional asynchronous power stage does not provide true shutdown on its own.

The `XL6009` is a good example of why you should identify the actual board topology rather than just the regulator chip: it can be used as a conventional *Boost* or as a *Buck-Boost* converter in a `SEPIC` configuration, depending on the external circuitry.

These are examples, not interchangeable chips. When purchasing a board, check that its actual design supports the desired voltage, current, low-power behavior and enable control.

## Further Reading

* [Texas Instruments: Calculating a Boost Power Stage](https://www.ti.com/lit/an/slva372d/slva372d.pdf)

* [Texas Instruments: Choosing the Right Power Supply Topology](https://www.ti.com/document-viewer/lit/html/SLVAFJ4)
* [Texas Instruments: Buck, Boost and Buck-Boost Topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
* [Texas Instruments: Working with Boost Converters](https://www.ti.com/lit/an/snva731/snva731.pdf)
* [Texas Instruments: `TPS61088` synchronous boost regulator](https://www.ti.com/product/TPS61088)
* [Texas Instruments: `TPS61099` ultra-low-power boost regulator with true shutdown](https://www.ti.com/product/TPS61099)
* [Texas Instruments: `TPS61022` low-input-voltage boost regulator](https://www.ti.com/product/TPS61022)
* [Texas Instruments: Output Short-Circuit Protection Reference Design](https://www.ti.com/tool/PMP9779)
* [Analog Devices: `LTC3122` boost regulator with output disconnect](https://www.analog.com/en/products/ltc3122.html)
* [Related article: *Buck* Converters](https://done.land/components/power/powersupplies/dc-dc-converters/buck/)
* [Related article: *Buck-Boost* Converters](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost/)

[parent-powerbanks]: ../#powerbanks
[parent-overview]: ../#overview
[section-true-shutdown-and-output-disconnect]: #true-shutdown-and-output-disconnect
[parent-choosing-and-testing-a-breakout-board]: ../#choosing-and-testing-a-breakout-board
[parent-voltage-current-and-power]: ../#voltage-current-and-power
[parent-enable-pin-en]: ../#enable-pin-en
[parent-features-to-watch-out-for]: ../#features-to-watch-out-for
[parent-setting-the-current-limit]: ../#setting-the-current-limit
[parent-battery-charging]: ../#battery-charging

> Tags: Boost, Step-Up, Duty Cycle, Step-Up Ratio, Input Current, Battery Voltage Sag, Feedback Divider, Load Disconnect, Short-Circuit Protection

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/boost?295625111804254647) - created 2025-11-03 - last edited 2026-12-20
