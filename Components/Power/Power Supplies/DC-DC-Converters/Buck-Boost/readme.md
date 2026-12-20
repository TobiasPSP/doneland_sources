<img src="/assets/images/power.jpg" width="80%" height="80%" />

# Buck-Boost Converters

> *Buck-Boost* Converters Raise Or Lower DC Voltage And Maintain Output Voltage Even When The Input Voltage Crosses It.

A non-inverting *Buck-Boost* converter holds a positive output voltage when the input moves above or below it.

## Overview

A single Li-ion cell can sit on either side of a 3.3 V rail as it discharges:

<img src="images/battery_voltage.png" width="100%" height="100%" />

Say you want 12 V for a project and the voltage you have can vary between 9 and 15 V. A *Buck-Boost* can raise it when it’s low and lower it when it’s high.

If your input stays far enough above or below the voltage you want, a board that does only one of those jobs is usually simpler. The [selection table][parent-overview] can help you choose.

## Choosing A *Buck-Boost* Converter

Find the highest and lowest voltage the board will actually get. Check how much current the board can deliver at both ends and when the input is close to the output voltage. The [shared board checklist][parent-choosing-and-testing-a-breakout-board] shows how to verify this on the bench.

When only one pair of switches is working, a four-switch board can come close to the efficiency of a dedicated *Buck* or *Boost*. What happens to efficiency and ripple as it changes modes depends on the controller.

### Maximum Current

Use the [power and current calculation][parent-voltage-current-and-power]. A 5 V, 2 A load needs 3.70 A average input current at 3.0 V and 90% efficiency, just as it would with a dedicated *Boost*.

A 4 A **peak** switch limit can leave too little room for inductor ripple, component tolerances and battery sag.

### Enable, Load Disconnect And Current Regulation

Check the board's [enable input and protection features][parent-features-to-watch-out-for]. The path through MOSFET body diodes or auxiliary circuitry varies with topology and controller, so verify output disconnect and reverse-current behavior for the actual module.

For an adjustable `CV/CC` board, use the [loaded current-setting procedure][parent-setting-the-current-limit].

<img src="images/buck-boost-test-range.svg" width="100%" height="100%" />

## Testing A Breakout Board

Turn the input voltage down and then back up across the range you expect. Watch the output voltage and ripple, especially when the voltage you have is close to the voltage you want and the board changes how it switches.

Repeat with the device you’ll actually power or a similar load. Check that it starts at the lowest input voltage, especially if the device has a large capacitor that must charge at startup.

## Comparing Topologies

| Topology | Output | Why Choose It |
| --- | --- | --- |
| SEPIC | Positive | One switch, one diode, and two inductors or a coupled inductor. Relatively smooth input current in continuous conduction. |
| Two-switch asynchronous | Positive | One inductor and two rectifier diodes. A practical choice if the diode losses fit the design. |
| Four-switch synchronous | Positive | One inductor and four MOSFETs. Useful for compact, efficient designs across a wide input range. |
| Charge pump | Depends on circuit | No inductor. A good fit for some low-current rails. |
| Cascaded *Boost* and *Buck* | Positive | An option when using two existing modules. Both stages contribute losses. |
| Inverting *Buck-Boost* or Ćuk | Negative | Negative rails for analog circuits. The Ćuk has comparatively smooth input and output inductor currents in continuous conduction. |
| Flyback | Depends on windings | Can provide isolated or multiple outputs with a suitable transformer and circuit. |
| Zeta | Positive | Comparatively smooth output inductor current in continuous conduction. |

Most of these circuits share a common input and output return. For separately referenced outputs, see [galvanic isolation][parent-galvanic-isolation].

## SEPIC Converter (One-Switch)

A **SEPIC** uses two coils and an energy-transfer capacitor to produce a positive output.

<img src="images/sepic.png" width="100%" height="100%" />

The additional components make it possible to raise or lower the voltage without reversing its polarity. The input coil also helps smooth the current drawn from the power source.

In *continuous conduction mode* (`CCM`), the input current does not periodically drop to zero, which can be advantageous when the input source is sensitive to current pulses.

The two coils can be separate components or be combined in a suitably designed *coupled inductor* (two windings on a common magnetic core). This does not provide galvanic isolation.

* A SEPIC can be relatively inexpensive because the basic circuit requires just one controlled power switch.   
* The trade-off is that its power switch and diode have to handle comparatively high currents and voltages, and the extra coil and capacitor introduce additional losses.   
* Its output current is also pulsating at the rectifier, so a good output capacitor matters.

## Two-Switch Asynchronous Converter

This topology is very similar to a four-switch synchronous converter, but uses just *two* MOSFETs and conventional rectifier diodes in place of the other two. Both designs require just one coil and produce a positive output voltage:

<img src="images/two_switch.png" width="100%" height="100%" />

The controller coordinates the two active switches, while the diodes conduct automatically whenever they are forward-biased.

* *Buck* **Mode:** When the input voltage is sufficiently higher than the desired output voltage, the controller switches `S1` on and off while `S2` remains off. `D1` provides the freewheeling current path, and `D2` conducts the current delivered to the output while the inductor current is flowing.
* ***Buck-Boost* mode** — when the input gets close to or drops below the voltage you want, a controller such as the `LM5118` starts using both switches.

  With both switches on, the coil stores energy and the output capacitor powers the load. With both off, the coil sends energy to the output through `D1` and `D2`.

  The controller adjusts the switching to keep the output voltage steady.

Compared to a SEPIC converter, this topology requires only one coil and no additional energy-transfer capacitor, but **requires two actively controlled power switches**.

Compared to a four-switch synchronous converter, the two-switch design requires fewer MOSFETs and simpler gate-drive circuitry. Its main disadvantage is the forward voltage drop of the two diodes: especially at low output voltages and high currents, these losses can considerably reduce efficiency and generate heat.

Typical controller ICs include the [`LM5118`](https://www.ti.com/product/LM5118) and [`LM25118`](https://www.ti.com/product/LM25118) from Texas Instruments.

## Four-Switch Synchronous Converter

These converters use four *MOSFETs*, with both switching stages sharing a single coil:

<img src="images/four_switch.png" width="100%" height="100%" />

A controller works the two pairs of switches, one pair on each side of the coil. The MOSFETs can save some of the heat you’d get with diodes.

<details><summary>How much voltage must each switch block?</summary><br/>

In the simplified four-switch bridge, each switch typically blocks the voltage on its own side. In a SEPIC, a switch can see roughly the two voltages added together, plus any brief spikes.

</details>

Many controllers keep one switch pair in a fixed state when the input is well away from the output, reducing switching losses. See [synchronous rectification][parent-asynchronous-and-synchronous-converters] for the general principle.

<img src="images/four_switch_modes.png" width="100%" height="100%" />

<details><summary>Which switches are active in each mode?</summary><br/>

### *Buck* Mode: Input Voltage Is Higher

When the input voltage is sufficiently higher than the desired output voltage, the converter can leave switch `S4` turned on and `S3` turned off. This effectively connects the right side of the coil to the output.

The two switches on the left (`S1` and `S2`) now form a synchronous *Buck* converter:

* `S1` **on:** the input supplies energy to the load and builds up the magnetic field in the coil.
* `S2` **on:** the input is temporarily disconnected, and the coil continues supplying energy to the load as its magnetic field diminishes.

### *Boost* Mode: Input Voltage Is Lower

When the input voltage is sufficiently lower than the desired output voltage, the converter can leave switch `S1` turned on and `S2` turned off. This connects the left side of the coil to the input.

The two switches on the right (`S3` and `S4`) now form a synchronous *Boost* converter:

* `S3` **on:** current flows from the input through the coil to ground, building up its magnetic field. The output capacitor supplies the load during this phase.
* `S4` **on:** the coil releases energy into the output. Its voltage adds to the input voltage, allowing the circuit to supply a higher voltage.

In either mode, the active pair of switches is controlled so that both switches in a pair never conduct simultaneously in normal operation. A short *dead time* helps prevent a short circuit across the supply rails.

### *Buck-Boost* Mode: Voltages Are Similar

When the two voltages are close, there is little voltage headroom for either a conventional *Buck* or *Boost* circuit. The controller may now operate both pairs of switches, or alternate between switching patterns, to maintain regulation.

If the battery spends much of its time close to the voltage you want, pay particular attention to this part of the range. Check whether the output stays steady as the input moves above and below the target.

The changeover depends on the controller. A good one limits unnecessary switching, output ripple and repeated flipping between modes.

</details>

## Other Converter Topologies

<details><summary>How do the different buck-boost circuits work?</summary><br/>

### Charge Pumps

*Charge pumps* (also known as *switched-capacitor converters*) use a *capacitor* instead of an *inductor* to temporarily store energy.

Switches rearrange the capacitors to transfer charge. The circuit determines the ideal no-load ratio, and the controller can regulate the actual output.

<img src="images/charge_pump_topologies.svg" width="100%" height="100%" />


| Topology | Typical Voltage Ratio |
| --- | --- |
| Voltage Doubler | 2× |
| Voltage Tripler | 3× |
| Voltage Divider | 0.5× |
| Voltage Inverter | -1× |
| Dickson Charge Pump | Multiple voltage stages |
| Reconfigurable Charge Pump | Selectable ratios, e.g., 0.5×, 1×, 2× |

They can be extremely compact and inexpensive, so they are often used to generate **auxiliary voltages**, e.g., negative supply voltages or elevated gate voltages for high-side MOSFET driver ICs. Charge pumps are not typically used as part of a conventional power supply, even though sophisticated charge pump *buck-boost converters* do exist, like [`LTC3245`](https://www.analog.com/en/products/ltc3245.html):

- 2.7–38 V input voltage
- 3.3 V, 5 V or adjustable output voltage
- Up to 250 mA output current
- 20 µA quiescent current in `Burst Mode`
- Only three external capacitors for a basic fixed-voltage supply
- No inductor required

Compare efficiency and available output current across the input range. A charge pump can be efficient near its natural conversion ratios.

### Cascaded *Buck* And *Boost* Converters

It is also possible to feed the output of one converter into the input of another. For example, a *Boost* converter can first raise a variable input voltage to a sufficiently high intermediate voltage, and a *Buck* converter can then reduce it to the desired output voltage:

<img src="images/cascade.png" width="100%" height="100%" />

Two boards can be handy if you already have them or want to control the stages separately. Allow for the losses in both boards unless your circuit can bypass one stage when it isn’t needed.

For example, two stages that are each 95% efficient are 90.25% efficient together.

### Inverting *Buck-Boost* Converter

The traditional *Buck-Boost* converter uses just one controlled switch, one diode, one coil and an output capacitor:

<img src="images/inverting.png" width="100%" height="100%" />

<details><summary>How does the inverting circuit produce a negative voltage?</summary><br/>

When the switch is turned on, current flows from the input through the coil to ground, and the coil stores energy in its magnetic field. The diode blocks, and the output capacitor supplies the load.

When the switch opens, the coil attempts to keep current flowing in the same direction. To do so, the voltage at its upper terminal becomes negative, the diode conducts, and energy is transferred to the output capacitor and the load.

</details>

The output voltage can be smaller or larger in *magnitude* than the input voltage, but its polarity is reversed. For example, a 5 V input can be used to produce -3.3 V or -12 V (within the circuit's ratings).

This is useful for supplying negative voltage rails to operational amplifiers and other analog circuits. It is not suitable for directly powering an ordinary positive-voltage device with the same ground reference.

### Flyback Converter

A **Flyback** converter is closely related to the traditional inverting *Buck-Boost* converter. Its transformer can provide isolation and multiple output voltages.

Instead of a simple coil, it uses two or more windings on a common magnetic core (a *flyback transformer*).

* **Switch on:** The primary winding stores energy in the magnetic field while the output diode blocks. The output capacitor supplies the load.
* **Switch off:** The stored energy is transferred to the output through the secondary winding and rectifier diode.

The ratio of the windings helps determine the output voltage, making it possible to raise or lower the input voltage and even generate multiple output voltages.

The main advantage of the Flyback topology is that it can provide **galvanic isolation**: the input and output circuits do not need to share a common ground. This is useful for isolated power supplies and for supplying circuits that must operate at independent ground potentials.

Non-isolated implementations are also possible.

The trade-off is that a suitable flyback transformer and additional circuitry are required. Typical controller ICs include the [`UC3842`](https://www.ti.com/product/UC3842), [`LT8301`](https://www.analog.com/en/products/lt8301.html), and [`LT8302`](https://www.analog.com/en/products/lt8302.html).

For a circuit diagram and further details, see [Texas Instruments: Flyback Converter](https://www.ti.com/document-viewer/lit/html/SLVAFK6).

### Ćuk Converter

A **Ćuk** converter also uses two coils and an energy-transfer capacitor, but produces a negative output voltage:

<img src="images/cuk.png" width="100%" height="100%" />

Its input and output inductors can keep currents comparatively smooth in continuous conduction mode. This makes it interesting for noise-sensitive negative power rails.

The additional components, capacitor current stress and inverting output make it less attractive as a general-purpose power supply for microcontrollers.

### Zeta Converter

A **Zeta** converter (also called an *inverse SEPIC*) rearranges similar components to produce another non-inverting *Buck-Boost* topology:

<img src="images/zeta.png" width="100%" height="100%" />

Unlike the SEPIC, the Zeta converter places an inductor in series with the output, helping smooth the current delivered to the load. This is useful for applications requiring low output ripple.

Its input current, however, is pulsating, and its high-side switch requires suitable drive circuitry.

</details>

## Popular *Buck-Boost* Regulators

<details><summary>Which chips or boards are examples?</summary><br/>

Here are some regulator chips used in compact converter designs or larger ready-to-use modules. The links lead to product pages and manufacturer datasheets.

| Regulator | Manufacturer | Typical Application |
| --- | --- | --- |
| [`TPS63000`](https://www.ti.com/product/TPS63000) | Texas Instruments | Compact low-voltage battery-powered devices |
| [`TPS63020`](https://www.ti.com/product/TPS63020) | Texas Instruments | Low-voltage applications requiring higher switch current |
| [`TPS63802`](https://www.ti.com/product/TPS63802) | Texas Instruments | Compact low-power battery designs with low quiescent current |
| [`TPS63070`](https://www.ti.com/product/TPS63070) | Texas Instruments | Wider input voltage range (up to 16 V operating input) |
| [`LTC3780`](https://www.analog.com/en/products/ltc3780.html) | Analog Devices | Higher-power adjustable converters with external MOSFETs |
| [`LM5176`](https://www.ti.com/product/LM5176) | Texas Instruments | Higher-power wide-input-range designs with external MOSFETs |
| [`XL6009`](https://www.electrokit.com/upload/quick/ea/c8/2f91_XL6009.pdf) | XLSEMI | Inexpensive SEPIC modules (also used in *Boost* converters) |
| [`LM3478`](https://www.ti.com/product/LM3478) | Texas Instruments | SEPIC and Flyback designs with an external MOSFET |
| [`LT3757`](https://www.analog.com/en/products/lt3757.html) | Analog Devices | SEPIC, Flyback, and inverting converter designs |
| [`LM5118`](https://www.ti.com/product/LM5118) | Texas Instruments | Higher-power two-switch asynchronous converters |
| [`LM25118`](https://www.ti.com/product/LM25118) | Texas Instruments | Two-switch asynchronous converters with a lower maximum input voltage than the `LM5118` |
| [`LTC3245`](https://www.analog.com/en/products/ltc3245.html) | Analog Devices | Inductorless *Buck-Boost* charge pump for low-power devices |
| [`MC34063A`](https://www.ti.com/product/MC34063A) | Texas Instruments | Inexpensive traditional inverting *Buck-Boost* converters |
| [`LT8362`](https://www.analog.com/en/products/lt8362.html) | Analog Devices | Compact SEPIC and inverting converter designs |
| [`UC3842`](https://www.ti.com/product/UC3842) | Texas Instruments | Traditional Flyback power supplies with an external MOSFET |
| [`LT8301`](https://www.analog.com/en/products/lt8301.html) | Analog Devices | Compact isolated Flyback converters |
| [`LT8302`](https://www.analog.com/en/products/lt8302.html) | Analog Devices | Higher-current isolated Flyback converters |
| [`LM2611`](https://www.ti.com/product/LM2611) | Texas Instruments | Compact inverting Ćuk converters for specialized applications |
| [`TPS40200`](https://www.ti.com/product/TPS40200) | Texas Instruments | Asynchronous controller also used in Zeta designs |

These are examples, not interchangeable chips. When purchasing a board, check that its actual design supports the desired voltage, current, low-power behavior and enable control.

</details>

## Further Reading

<details><summary>Where can I look up the circuit and ratings?</summary><br/>

* [Texas Instruments: Calculating a Four-Switch Buck-Boost Power Stage](https://www.ti.com/lit/an/slva535b/slva535b.pdf)

* [Texas Instruments: Choosing the Right Power Supply Topology](https://www.ti.com/document-viewer/lit/html/SLVAFJ4)
* [Texas Instruments: *Buck*, *Boost* and *Buck-Boost* Topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
* [Texas Instruments: SEPIC and Zeta Topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ6)
* [Texas Instruments: Inverting *Buck-Boost* and Ćuk Topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ7)
* [Analog Devices: Synchronous Inverse SEPIC (Zeta)](https://www.analog.com/en/resources/app-notes/an-1075.html)
* [Texas Instruments: *Buck-Boost* Mode Transition and `EMI`](https://www.ti.com/document-viewer/lit/html/SSZT405/GUID-65E25033-654E-43CA-829F-394B65851694)

</details>

[parent-overview]: ../#overview
[parent-galvanic-isolation]: ../#galvanic-isolation
[parent-asynchronous-and-synchronous-converters]: ../#asynchronous-and-synchronous-converters
[parent-choosing-and-testing-a-breakout-board]: ../#choosing-and-testing-a-breakout-board
[parent-voltage-current-and-power]: ../#voltage-current-and-power
[parent-features-to-watch-out-for]: ../#features-to-watch-out-for
[parent-setting-the-current-limit]: ../#setting-the-current-limit

> Tags: Buck-Boost, SEPIC, Two-Switch Buck-Boost, Four-Switch Buck-Boost, Mode Transition, Charge Pump, Inverting Buck-Boost, Flyback, Ćuk, Zeta

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost?244843120916264048) - created 2026-12-15 - last edited 2026-12-19
