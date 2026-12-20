<img src="/assets/images/power.jpg" width="80%" height="80%" />

# Boost Converters

> Increasing Voltage and Optionally Limiting Current

A *Boost* (step-up) converter supplies a regulated voltage from a lower DC input.

## Overview

Use a *Boost* to run a 3.3 V circuit from an AA cell, make 5 V USB from one [Li-ion cell](https://done.land/components/power/powersupplies/battery/batterytypes/), or run a 12 V device from a lower-voltage battery. A version with current control can also drive LEDs wired in series.

Some USB power banks can agree on a higher USB voltage with the device they’re powering. See [power banks in the overview][parent-powerbanks] for how they handle charging and powering the load.

If the input can exceed the target, a conventional *Boost* can pass that higher voltage to the load through its rectifier. Use the [topology comparison][parent-overview] to choose a *Buck* or *Buck-Boost* where appropriate.

### Use A Higher Battery Voltage Instead?

Say you want 12 V at 1.5 A from a single Li-ion cell. That’s 18 W, which takes about 5.41 A from the cell at 3.7 V if the converter is 90% efficient.

At 3.0 V, the same project needs about 6.67 A. Check whether your battery and wiring can handle that as the cell runs down.

<details><summary>How much does a higher battery voltage help?</summary><br/>

A perfect converter with no losses would draw 4.86 A at 3.7 V. At 90% efficiency, the same 18 W output needs about 2.70 A from a nominal 7.4 V pack or 1.35 A from a nominal 14.8 V pack.

Check the full voltage range while the project is running and choose a converter that suits it.

</details>

<img src="images/boost-power-example.svg" width="100%" height="100%" />

## Choosing A Boost Converter

Start with the [shared board checklist][parent-choosing-and-testing-a-breakout-board]. Make sure the highest voltage you have stays below the voltage you want from the board.

Then check the other end of the range. Can the board start at the voltage you’ll have when the battery is nearly flat?

### Maximum Duty Cycle And Step-Up Ratio

Check the biggest voltage increase the board can manage **at the current your project needs**. A board that reaches the voltage with nothing connected may struggle when you plug in the project.

<details><summary>What sets the limit on the voltage increase?</summary><br/>

The ideal sum suggests that the output keeps rising as the switch stays on for closer to 100% of each cycle.

In a real board, the switch needs some off-time to send energy to the output. The current, voltage and heat ratings of the parts also set limits.

</details>

The board needs time with its switch off to send energy to the output. A big step-up leaves less time to do that, while the coil and switch carry more current for much of the cycle.

That extra current can make the board hotter. The switch and diode also have to handle the higher voltage and any brief spikes.

Some controllers can stretch the range by changing how fast they switch. Check the board’s ratings before relying on that feature.

For very high step-up ratios, a different battery configuration, a converter designed specifically for high voltage, or a different topology may be more sensible than pushing an ordinary *Boost* module to its limits.

<img src="images/boost-starting-and-running.svg" width="100%" height="100%" />

### Minimum Input Voltage: Startup Versus Operation

Check whether you can turn the project off and start it again when the battery is low. Some low-voltage boost converters keep running below the voltage they need to start.

For example, the `TPS61022` can continue operating down to 0.5 V within its operating limits, but requires at least 1.8 V for startup. This distinction is crucial if you want to restart a device from a single depleted battery.

### Adjusting The Output Voltage

Before connecting your project, put a meter across the output. Turn the board’s small adjustment screw until you see the voltage you want.

On many *Boost* boards, turning the screw won’t bring the voltage below what passes through the coil and diode. If you also need to turn the voltage down, you’ll need a different type of board.

<img src="images/boost_feedback.png" width="100%" height="100%" />

<details><summary>How does the adjustment screw set the voltage?</summary><br/>

The screw turns a potentiometer, which adjusts the resistor divider feeding the chip’s feedback pin (`FB`). The chip changes how it switches until that pin matches its internal reference voltage (`VREF`).

For the conventional divider in the drawing, `VOUT = VREF × (1 + R1 / R2)`. If you want to fit fixed resistors instead, check the reference voltage and recommended resistor values for the chip you have.

</details>

### Maximum Current

Check two currents when choosing a boost board. The source must supply the current the board draws at the lowest input voltage, and the board must deliver the required current to your project.

A *Boost* draws more current, on average, from the battery than it sends to the device it powers. Check what it needs at the lowest voltage your battery will reach while running the project.

<details><summary>What current does the coil carry?</summary><br/>

Use input and output power to work out how the two currents relate. In steady operation the coil carries about the average input current, with a higher peak as the current rises during each cycle.

</details>

<details><summary>How much current would a 5 V, 2 A load draw from a single cell?</summary><br/>

For example, assume you want to supply a 5 V load drawing 2 A from a single Li-ion cell, and the converter is 90% efficient:

| Battery Voltage | Output Power | Approx. Average Input Current |
| --- | --- | --- |
| 4.2 V | 10 W | 2.65 A |
| 3.7 V | 10 W | 3.00 A |
| 3.0 V | 10 W | 3.70 A |

Use the [input-current calculation][parent-voltage-current-and-power] at your operating point.

Even a converter with a 4 A peak switch-current limit may therefore struggle with the above load at low battery voltage, since the current also has ripple and the current limit needs margin. Battery internal resistance and wiring voltage drops make the situation worse.

> When a listing says “2 A,” check whether it means the current the board draws or the current it can deliver. A converter drawing up to 2 A at 3 V and running at 85% efficiency can deliver only about 0.43 A at 12 V. A 2 A **peak** switch limit can mean even less at the output.

</details>

Check the datasheet's current ratings at your actual input and output voltages. A breakout board's coil saturation current, PCB copper area, connectors and cooling may impose additional limits.

Do not rely on the current printed in a product title.

<img src="images/boost-battery-sag.svg" width="100%" height="100%" />

### Battery Voltage Sag

A *Boost* converter supplying a constant load increases its input current as the input voltage drops. If the input source is a battery with high internal resistance, this can cause the battery voltage to drop further, which in turn demands even more current.

If the output keeps restarting, measure the input voltage at the converter while the project runs. A battery that sags under load can trip its protection early or leave you with an unstable output. Check for excessive heating at the battery and wiring too.

Test at the lowest expected battery voltage with the battery you’ll actually use or a suitable substitute that behaves like it under load.

## Enable Pin (`EN`)

This diagram shows an illustrative active-high input. Check the board wiring and [GPIO compatibility][parent-enable-pin-en] before using it.

<img src="images/boost_enable.png" width="100%" height="100%" />

### True Shutdown And Output Disconnect

Turning off a conventional *Boost* can still leave the output partly powered. On a 5 V board fed with 3.7 V, the output can sit near 3.7 V minus the voltage dropped by the diode.

That happens because current can still travel from `VIN` through the coil and diode to `VOUT` with `S1` off.

The same path can cause a surge when you connect power. The output capacitor can start charging before the board’s soft-start has a chance to act.

<img src="images/boost_passthrough.png" width="100%" height="100%" />

If you need the device to turn fully off, look for a board with **load disconnect**. The [`TPS61099`](https://www.ti.com/product/TPS61099) can do this internally, while the [`TPS61178`](https://www.ti.com/product/TPS61178) can drive an external disconnect switch.

If you use an external switch on the input, check that it can handle both the normal current and the surge when you turn the board on.

Check [reverse-current blocking][parent-features-to-watch-out-for] separately if something can feed power into the output. On an asynchronous board the main diode blocks the main path backwards, but other parts of the circuit can still pass current.

## Constant Voltage (`CV`) / Constant Current (`CC`)

Set adjustable output current with a [rated test load][parent-setting-the-current-limit]. With an LED string, check open-load protection or set an appropriate voltage ceiling on a `CV/CC` board.

If a string opens, the controller can drive the output upward in its attempt to restore current.

### Short-Circuit Protection And Setting The Current Limit

<img src="images/boost_short.png" width="100%" height="100%" />

A conventional *Boost* can feed an output short through the inductor and rectifier with the switch off. The switch-current limit cannot interrupt this path.

Use a design with documented short-circuit protection where needed. [TI's TPS61088 reference design](https://www.ti.com/tool/PMP9779) illustrates a separate disconnect circuit.

For [battery charging][parent-battery-charging], use a dedicated charger. If the source voltage is above a deeply discharged battery's terminal voltage, a conventional *Boost* power stage can feed it through the rectifier outside the intended current-control loop.

## Testing A Breakout Board

Along with the [shared bench checks][parent-choosing-and-testing-a-breakout-board], verify startup and continuous load at the lowest input voltage, inrush when connecting the source and output voltage when disabled. Check overshoot when removing a heavy load: stored inductor energy can still charge the output capacitor while the controller responds.

## How Boost Works

A *Boost* converter works very much like a *Buck* converter: it temporarily stores energy in the magnetic field of a coil (inductor) and returns it later.

The clever difference is *when* the stored energy is returned:

* **Buck:** stores some of the input energy in a magnetic field while supplying the load. When the input is switched off, the coil continues supplying the load from its stored energy.
* **Boost:** stores energy in the coil, then returns that energy **in addition to** the energy provided by the input power source. The voltage produced by the coil is added to the input voltage.

Here is the basic circuit:

<img src="images/boost.png" width="100%" height="100%" />

It uses the same fundamental components as an asynchronous *Buck* converter, just arranged differently: a high-frequency switch `S1` (typically a MOSFET), a coil `L1`, a diode `D1`, and an output capacitor `COUT`. The controller and input bypass capacitor are omitted to illustrate the operating principle.

The schematics use simplified switch symbols to show the MOSFET switching states.

Unlike a *Buck* converter, the switch `S1` is not placed in series with the input voltage. Instead, it connects the switching node `SW` to `GND`.

### Switch On

When `S1` turns on, it closes a circuit from `VIN` through the coil to `GND`:

<img src="images/boost_on.png" width="100%" height="100%" />

The coil opposes sudden changes in current. Current gradually increases and builds up a magnetic field, storing energy in the coil.

At this point, `SW` is close to 0 V, so the diode `D1` blocks. The input is not directly supplying the output during this phase.

Instead, the output capacitor `COUT` temporarily supplies the load from the energy it stored during the preceding switching cycle.

> The coil slows the rise in current at first, but the current can still climb high enough to damage the coil or switch if `S1` stays on. The controller must turn the switch off in time and monitor current.

### Switch Off

When `S1` turns off, the current through the coil cannot suddenly stop. The magnetic field starts to collapse, and the coil develops a voltage of the opposite polarity to that in the first phase:

<img src="images/boost_off.png" width="100%" height="100%" />

The voltage from the coil adds to the input voltage. The voltage at `SW` rises until `D1` conducts and sends current to the output capacitor and the device you’re powering.

Both the input power source and the energy previously stored in the coil supply the output. This is how the converter produces a voltage that is **higher** than the input voltage.

The output capacitor receives energy during this phase, replenishing the energy it used to supply the load while `S1` was on.

### Input And Output Ripple

The controller turns `S1` on and off at high frequency. In continuous conduction mode (`CCM`), the current through the coil never drops to zero.

At light loads, it may drop to zero before the next cycle begins (*discontinuous conduction mode*, `DCM`). Both are normal ways for the converter to operate.

The output capacitor smooths the otherwise pulsating output current. Unlike a *Buck* converter, the basic *Boost* topology places the inductor in series with the input, so it is the input current that is comparatively smooth in `CCM`.

The output capacitor has a particularly important role because the rectifier delivers current only during part of each cycle.

### Regulating The Output Voltage: Duty Cycle

<details><summary>How does the switching time affect the output voltage?</summary><br/>

The controller holds the output steady by changing how long `S1` stays on. A longer on-time gives a higher ideal step-up ratio.

For an ideal converter whose coil current stays above zero (`CCM`):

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

</details>

## Different Topologies

<details><summary>How does a boost converter step voltage up?</summary><br/>

The conventional asynchronous *Boost* uses a diode after the inductor. That diode carries output current during the off interval, making its forward drop a significant loss at low output voltage or high current.

Synchronous designs use a controlled MOSFET in this path.

<img src="images/boost_synchronous.png" width="100%" height="100%" />

The diagram shows a built-in diode in each MOSFET. The output-side diode can still pass current to the output when switching stops, unless something else breaks that path.

If you need the device to lose power completely, see [true shutdown][section-true-shutdown-and-output-disconnect].

<details><summary>Which specialized converters can also step up?</summary><br/>

For most DIY projects, the asynchronous or synchronous *Boost* converter is sufficient. There are a few alternatives worth knowing about:

* **Multiphase Boost:** uses several parallel switching stages, each with its own coil, to share high input currents and reduce ripple. These are useful for higher-power designs but add circuitry and cost.
* **Charge pump** — uses switched capacitors to raise the voltage, often by a set ratio such as 2×. It can suit a small extra voltage, such as a MOSFET gate driver needs.

  For higher current, a regulated *Boost* with a coil usually gives you more choices.
* **Flyback** — uses coils wound together to transfer energy. The ratio between the windings can help you reach a higher voltage.

  A suitably designed Flyback can also keep input and output electrically separate. Its circuit works differently from an ordinary *Boost*.
* **Power Modules:** integrate the coil along with the controller and switching components. This is a packaging concept rather than a separate topology and can make circuit design much easier.

See the [*Buck-Boost* converter article](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost/) for more information about charge pumps and *Flyback* converters.

</details>

</details>

## Popular Boost Controllers

<details><summary>Which chips or boards are examples?</summary><br/>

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

</details>

## Further Reading

<details><summary>Where can I look up the circuit and ratings?</summary><br/>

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

</details>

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

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/boost?295625111804254647) - created 2025-11-03 - last edited 2026-12-19
