<img src="/assets/images/power.jpg" width="80%" height="80%" />

# Buck Converters

> Producing a Fixed Lower DC Voltage from a Variable Higher Input Voltage, and Optionally Limit Current

A *Buck* (step-down) converter supplies a regulated voltage from a higher DC input. It is useful for powering 3.3 V or 5 V electronics from a 12 V or 24 V supply, making an adjustable bench supply, or driving high-power LEDs with a suitable constant-current stage.

## Overview

Choose a *Buck* when the input stays sufficiently above the target under load. If the available headroom is small, check [dropout and maximum duty cycle][section-dropout-and-maximum-duty-cycle]. For modest voltage drops and currents, compare the [*Buck*, LDO and resistor examples][parent-real-world-examples], especially for low-noise or deep-sleep loads. The [converter overview][parent-overview] covers supplies that need to step up or cross the output voltage.

## How Buck Works

The switch node `SW` carries pulses that reach approximately the input voltage. The inductor and output capacitor smooth the pulses into a regulated DC output. Applying raw PWM to a sensitive load would still expose it to full-voltage pulses.

<img src="images/buck.png" width="100%" height="100%" />

`S1` is usually a MOSFET. The simplified diagram omits the controller and input bypass capacitor.

### Switch On

Let's first look at the *Buck* converter when its high-frequency switch `S1` is turned *on*:

<img src="images/buck_on.png" width="100%" height="100%" />

Current flows from the input through the coil `L1` to the load. The diode `D1` blocks.

A coil opposes a change in current. As the current increases, the coil builds up a magnetic field and develops a voltage across its terminals. Part of the input voltage now appears across the coil, rather than across the load.

Unlike a resistor, though, an ideal coil does not dissipate this energy. Instead, it "invests" the energy in a magnetic field. Magnetic fields can store energy and give it back later. In contrast, the heat dissipated by a resistor is lost and cannot be given back later.


### Switch Off

In the second half of the operation, the *off* phase, the input voltage source is temporarily disconnected by `S1`. It does not supply energy to the output anymore at this point:

<img src="images/buck_off.png" width="100%" height="100%" />

Instead, the magnetic field starts to collapse, and the coil returns some of the energy it previously stored: Now the coil acts as an energy source and keeps the current flowing in the same direction through the load.

Of course, current can only flow when there is a closed circuit. Since the input source is disconnected, the *freewheeling diode* `D1` now provides a return path from `GND` to the switching node `SW`.

### Output Current And Ripple

When `S1` turns on again, the process repeats. In continuous conduction mode (`CCM`), the coil current never drops to zero. At light loads, the current may fall to zero before the next cycle starts (*discontinuous conduction mode*, `DCM`). Both are normal ways for a converter to operate.

The output capacitor `COUT` absorbs the difference between the changing inductor current and the current required by the load. It helps smooth the output voltage, which would otherwise have considerably more ripple.

### Regulating The Output Voltage: Duty Cycle

The effective output voltage produced by a *Buck* is determined by the fraction of time the switch is on. This is also called *duty cycle*. For an ideal converter in continuous conduction mode:

`VOUT = VIN × duty cycle`

With a 12 V input and a 5 V output, the ideal duty cycle is approximately 42%. The switch is on for 42% of each cycle and off for the remaining 58%.

<img src="images/buck_waveforms.png" width="100%" height="100%" />

The actual controller continually adjusts the switching pattern to compensate for changes in input voltage, load, and losses. At light loads it may also skip entire switching cycles.

## Different Topologies

The asynchronous circuit uses a freewheeling diode. Common examples include the `LM2596` and `XL4015`, with the `MP1584` among more compact high-frequency designs. In the synchronous circuit below, `S2` takes the diode's place.

<img src="images/buck_synchronous.png" width="100%" height="100%" />

During the off interval, a diode with a 0.4 V forward drop dissipates about 0.8 W at 2 A. A MOSFET with 20 mΩ on-resistance dissipates about 0.08 W at the same current. Those are losses **while conducting**. In the average over a cycle, the off-time fraction, diode conduction during dead time and switching losses matter too. The benefit can be especially noticeable at low duty cycle, when the freewheeling path conducts for much of the cycle. Compare actual [efficiency and light-load behavior][parent-efficiency---not-a-single-number].

<details><summary>When are multiphase converters and power modules useful?</summary><br/>

Multiphase *Buck* converters combine multiple synchronized switching stages, each with its own inductor, to share high load currents and reduce ripple. These are commonly used to power CPUs and other high-current electronics, but are less relevant for ordinary DIY power supplies.

A *power module*, in contrast, is a packaging concept rather than a separate topology. Some regulators already integrate the coil along with the controller and MOSFETs. They simplify circuit design and can be very compact, but usually cost more than an equivalent discrete design.

</details>

## Choosing A Buck Converter

Use the [shared board checklist][parent-choosing-and-testing-a-breakout-board], then check both duty-cycle limits at the actual load.

### Dropout And Maximum Duty Cycle

A *Buck* converter cannot necessarily produce 5 V from a 5.5 V input. It may require additional voltage headroom to compensate for losses and for its controller's maximum duty cycle.

For example, a converter limited to a duty cycle of 90% needs at least 5.56 V (ideally) to produce 5 V. Real losses increase the required voltage further.

Some modern synchronous converters support *100% duty cycle*: the high-side MOSFET remains on when the input approaches the desired output voltage. The output then follows the input, minus the voltage drop across the MOSFET and coil. This makes such regulators particularly useful for battery-powered devices, but they still cannot raise the voltage.

If the load needs an absolutely stable 3.3 V even after the battery voltage falls below it, a [*Buck-Boost* converter](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost/) is the appropriate choice.

### Minimum Duty Cycle

The opposite problem can occur when converting a very high input voltage to a very low output voltage. The MOSFET cannot be switched on for an arbitrarily short time. At high switching frequencies, the controller's minimum on-time can therefore restrict the maximum step-down ratio.

For example, at 2 MHz, converting 24 V to 1.2 V requires an ideal on-time of just 25 ns. Not every controller can produce such short pulses. Some controllers reduce the effective switching frequency or skip pulses to maintain regulation. Always check the permitted input/output voltage combinations in the datasheet.

### Adjusting The Output Voltage

Many adjustable converters measure their output voltage via a voltage divider connected to the feedback pin (`FB`):

<img src="images/buck_feedback.png" width="100%" height="100%" />

The controller compares the voltage at `FB` with an internal reference voltage (`VREF`) and adjusts the switching pattern until they match. For a conventional positive feedback divider, the output voltage is given by `VOUT = VREF × (1 + R1 / R2)`.

Breakout boards often replace part of the divider with a potentiometer, allowing you to adjust the output voltage. Do not assume that a newly purchased board is already set to a safe voltage. Set and measure it before connecting sensitive equipment. If you replace the potentiometer with fixed resistors, check the regulator's actual feedback voltage and recommended resistor values.

### Maximum Current

One of the most common misunderstandings when buying a converter is confusing its *switch current limit* with its *continuous output current*.

Unlike a *Boost* converter, a *Buck* converter typically draws less average current from the input than it supplies to the load. Use the power balance to relate the two currents. The inductor, however, carries the output current on average in steady-state operation, and its peak current is higher due to ripple.

For example, assume you want to supply a 5 V load drawing 2 A and the converter is 90% efficient:

| Input Voltage | Output Power | Approx. Average Input Current |
| --- | --- | --- |
| 6 V | 10 W | 1.85 A |
| 12 V | 10 W | 0.93 A |
| 24 V | 10 W | 0.46 A |

Use the [input-current calculation][parent-voltage-current-and-power] at your operating point.

Despite drawing less than 1 A from a 12 V source, the coil and switching components must still handle the 2 A output current plus appropriate margin for ripple. A 3 A current limit therefore does not necessarily mean that the board can continuously supply 3 A to the load.

Check the datasheet's current ratings at your actual input and output voltages. A breakout board's coil saturation current, PCB copper area, connectors and cooling may impose additional limits. Do not rely on the current printed in a product title.

## Enable Pin (`EN`)

This diagram shows an illustrative active-high input. Check [enable wiring and GPIO levels][parent-enable-pin-en] for the actual module before making the connection.

<img src="images/buck_enable.png" width="100%" height="100%" />

### True Shutdown And Output Disconnect

The high-side switch normally interrupts the main input-to-output path when a *Buck* is disabled. Its body diode may still conduct back toward the input if the output is externally powered. Check [load disconnect, discharge and reverse-current blocking][parent-features-to-watch-out-for] separately.

## Constant Voltage (`CV`) / Constant Current (`CC`)

Some adjustable *Buck* boards have a separate output-current control for LED loads or bench use. Follow the [loaded current-setting procedure][parent-setting-the-current-limit] and verify the board's fault behavior. For battery charging, use a [dedicated charger][parent-battery-charging].

## Testing A Breakout Board

In addition to the [shared bench checks][parent-choosing-and-testing-a-breakout-board], test at minimum input for dropout and at maximum input for minimum on-time. Watch what happens when the device goes from full load to sleep: the inductor can keep charging the output briefly, and a simple diode-rectified stage cannot actively sink the extra current. A synchronous stage can sink current only if the controller allows it. Check no-load voltage and load-step overshoot before connecting sensitive electronics.

## Popular Buck Controllers

Here are some popular *Buck* controller ICs used in ready-to-use breakout boards, along with examples of modern devices worth considering for new designs. The links lead to manufacturer documentation where available.

| Regulator | Manufacturer | Type | Typical Application |
| --- | --- | --- | --- |
| [`LM2596`](https://www.ti.com/product/LM2596) | Texas Instruments | Asynchronous | Inexpensive adjustable modules, 150 kHz |
| [`XL4015`](https://done.land/components/power/powersupplies/dc-dc-converters/buck/xl4015/) | XLSEMI | Asynchronous | Larger adjustable `CV/CC` boards, 180 kHz |
| [`XL4005`](https://www.xlsemi.com/datasheet/XL4005-EN.pdf) | XLSEMI | Asynchronous | Adjustable higher-current modules, 300 kHz |
| [`LM2678`](https://www.ti.com/product/LM2678) | Texas Instruments | Asynchronous | Higher-current step-down supplies |
| [`MP1584`](https://www.monolithicpower.com/en/products/power-management/switching-converters-controllers/step-down-buck/converters/mp1584.html) | Monolithic Power Systems | Asynchronous | Compact, inexpensive high-frequency modules |
| [`MP2315`](https://www.monolithicpower.com/en/products/power-management/switching-converters-controllers/step-down-buck/converters/mp2315.html) | Monolithic Power Systems | Synchronous | Compact high-frequency modules |
| [`LMR51430`](https://www.ti.com/product/LMR51430) | Texas Instruments | Synchronous | Compact wide-input-range supplies, 500 kHz or 1.1 MHz |
| [`TPS62160`](https://www.ti.com/product/TPS62160) | Texas Instruments | Synchronous | Small low-voltage supplies with power saving and 100% duty cycle |
| [`TPS62840`](https://www.ti.com/product/TPS62840) | Texas Instruments | Synchronous | Ultra-low-power battery designs, typical quiescent current of 60 nA |

The [`XL4015` from XLSEMI](https://done.land/components/power/powersupplies/dc-dc-converters/buck/xl4015/) is a particularly common choice for DIY projects requiring adjustable voltage and current. Its nominal chip ratings do not guarantee the same continuous output current on every breakout board.

These are examples, not interchangeable chips. When purchasing a board, check that its actual design supports the desired voltage, current, low-power behavior and enable control.

## Further Reading

* [Texas Instruments: Calculating a Buck Power Stage](https://www.ti.com/lit/an/slva477c/slva477c.pdf)

* [Texas Instruments: Choosing the Right Power Supply Topology](https://www.ti.com/document-viewer/lit/html/SLVAFJ4)
* [Texas Instruments: Buck, Boost and Buck-Boost Topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
* [Texas Instruments: `LM2596` product page and datasheet](https://www.ti.com/product/LM2596)
* [XLSEMI: `XL4015` datasheet](https://www.xlsemi.com/datasheet/XL4015-EN.pdf)
* [Texas Instruments: `TPS62840` ultra-low-power step-down converter](https://www.ti.com/product/TPS62840)
* [Related article: *Boost* Converters](https://done.land/components/power/powersupplies/dc-dc-converters/boost/)
* [Related article: *Buck-Boost* Converters](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost/)

[section-dropout-and-maximum-duty-cycle]: #dropout-and-maximum-duty-cycle
[parent-real-world-examples]: ../#real-world-examples
[parent-overview]: ../#overview
[parent-efficiency---not-a-single-number]: ../#efficiency---not-a-single-number
[parent-choosing-and-testing-a-breakout-board]: ../#choosing-and-testing-a-breakout-board
[parent-voltage-current-and-power]: ../#voltage-current-and-power
[parent-enable-pin-en]: ../#enable-pin-en
[parent-features-to-watch-out-for]: ../#features-to-watch-out-for
[parent-setting-the-current-limit]: ../#setting-the-current-limit
[parent-battery-charging]: ../#battery-charging

> Tags: Buck, Step-Down, Synchronous Rectification, Duty Cycle, Dropout, Minimum On-Time, Feedback Divider, Load Transients

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/buck?517503120916263948) - created 2026-12-15 - last edited 2026-12-20
