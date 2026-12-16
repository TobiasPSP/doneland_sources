<img src="/assets/images/power.jpg" width="80%" height="80%" />

# Buck-Boost Converters

> *Buck-Boost* Converters Raise Or Lower DC Voltage And Maintain Output Voltage Even When The Input Voltage Crosses It.

A [*Buck* converter](../buck) can *lower* a voltage, and a [*Boost* converter](../boost) can *raise* it. If the input voltage can be **both lower and higher** than the required output voltage, *Buck-Boost* converters come into play. They can do both, and automatically adapt to changes in the input voltage.

*Buck-Boost* converters are particularly useful in these scenarios:

* **Rechargeable Batteries:**    
  Rechargeable batteries show a natural voltage drop during discharge. A typical Li-ion cell operates within a voltage range of *2.8–4.2 V*. If you need to supply *3.3 V* to a battery-operated microcontroller, only a *Buck-Boost* converter can fully utilize the battery energy over its entire voltage range.     

* **Lab Bench Power Supplies:**   
  Lab bench power supplies are most useful if they can produce a wide range of output voltages. Since most affordable power supplies deliver fixed voltages like 5 V, 12 V, or 24 V, a *Buck-Boost* converter inside a lab bench power supply can deliver voltages *above and below* the input voltage.


## Overview

To understand when a *Buck-Boost* converter is appropriate, and how it works, let's take one of the typical use cases: powering a 3.3 V microcontroller in a battery-powered device. 


<img src="images/battery_voltage.png" width="100%" height="100%" />

A fully charged *Li-ion* cell supplies around 4.2 V, but its voltage gradually drops as the battery discharges. Depending on the cell and the application, you may stop using it at around 3.0 V.

A *Buck* converter would work just fine, but only for as long as the battery voltage stays somewhat above 3.3 V. It cannot harvest the battery energy below it, missing out on roughly 10–30% of the total battery capacity. 

A conventional *Boost* converter has the opposite problem: it cannot regulate the higher battery voltage down to 3.3 V. 

> This picture completely changes if your MCU required **5 V** instead of **3.3 V**: in this case, the *Boost* converter would be an excellent choice since the battery voltage stays well below **5 V** at all times. A *buck-boost* would still work but never use its *buck* functionality. So selecting the right converter type is always a matter of the use case.

### Not Automatically "Better"

A *Buck-Boost* converter isn't inherently better than a *Buck* or a *Boost* converter. Its strength is that it can **always** maintain the desired voltage whereas a simpler converter can *only raise* or *only lower* the voltage:

| Input Voltage | Output Voltage | Appropriate Converter | Voltage |
| --- | --- | --- | --- |
| 9–15 V | 5 V | *Buck* | lowering |
| 3.0–4.2 V (`1S` Li-ion) | 5 V | *Boost* | raising |
| 3.0–4.2 V (`1S` Li-ion) | 3.3 V | *Buck-Boost* | lowering *and* raising |
| 6.0–8.4 V (`2S` Li-ion) | 5 V | *Buck* | lowering |
| 9–15 V | 12 V | *Buck-Boost* | lowering *and* raising |

This flexibility comes at a price, though, which is why you don't want to use *buck-boost* when only *buck* **or** *bust* would suffice: a *Buck-Boost* can be more expensive, larger, and less efficient than an equally well-designed *Buck* or *Boost*.

### How They Differ from *Buck* and *Boost*

*Buck-Boost* converters use the same basic principle: High-frequency switches (MOSFETs) temporarily store energy in the magnetic field of a *coil* (inductor), and return it later. 

Depending on whether this is done *in addition* to the regular input voltage, or *intermittently* while the regular input voltage is temporarily turned off,  this can increase (*boost*) the output voltage, or lower (*buck* = oppose) it.

A *Buck-Boost* converter can **dynamically change** how the switches operate, so it can act as *Buck* at times, and as *Boost* at other times. This is what distinguishes it from a simple *Buck* or *Boost* converter.

### Different Topologies

There is more than one way to implement a *Buck-Boost* converter, so the  question is *how* the converter works, and which topology is best. 

This question is of **high practical relevance** as the topologies have different pros and cons.

Here is a quick comparison of the three most popular topologies found in DIY:

| Topology | MOSFETs | Diodes | Inductors | Control Complexity |
| --- | --- | --- | --- | --- |
| Asynchronous SEPIC | 1 | 1 | 2 | Low |
| Two-Switch Asynchronous | 2 | 2 | 1 | Medium |
| Four-Switch Synchronous | 4 | 0 | 1 | High |

And below is a more detailed comparison:

| # | Topology | Size | Cost | Efficiency | Controllers | Switching Frequency | DIY Relevance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | **SEPIC** | ⭐⭐ | ⭐⭐⭐ | ⭐ - ⭐⭐ | `XL6009`, `LM3478`, `LT3757` | ⭐⭐ | ⭐⭐⭐ |
| 2 | Two-Switch **Asynchronous** | ⭐⭐ | ⭐⭐⭐ | ⭐⭐ - ⭐⭐⭐ | `LM5118`, `LM25118` | ⭐⭐ | ⭐⭐ |
| 3 | Four-Switch **Synchronous** | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | `TPS63020`, `TPS63070`, `LTC3780` | ⭐⭐ - ⭐⭐⭐ | ⭐⭐⭐ |
| 4 | *Buck-Boost* **Charge Pump** | ⭐⭐⭐ | ⭐⭐⭐ | ⭐ - ⭐⭐⭐ | `LTC3245` | ⭐⭐ | ⭐⭐ |
| 5 | **Cascaded** *Buck*/*Boost* | ⭐ | ⭐⭐ | ⭐ - ⭐⭐ | `LM2596` + `MT3608` | ⭐ - ⭐⭐⭐ | ⭐ |
| 6 | **Inverting** *Buck-Boost* | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ - ⭐⭐⭐ | `MC34063`, `LT8362` | ⭐ - ⭐⭐⭐ | ⭐ |
| 7 | **Flyback** | ⭐⭐ | ⭐⭐ | ⭐⭐ - ⭐⭐⭐ | `UC3842`, `LT8301`, `LT8302` | ⭐ - ⭐⭐ | ⭐⭐ |
| 8 | **Ćuk** | ⭐⭐ | ⭐⭐ | ⭐⭐ - ⭐⭐⭐ | `LT3757`, `LM2611` | ⭐⭐ - ⭐⭐⭐ | — |
| 9 | **Zeta** | ⭐⭐ | ⭐⭐ | ⭐⭐ - ⭐⭐⭐ | `TPS40200` | ⭐ - ⭐⭐ | — |

This is what the stars mean:

* **Size:** ⭐ Bulky – ⭐⭐⭐ Compact
* **Cost:** ⭐ Expensive – ⭐⭐⭐ Inexpensive
* **Efficiency:** ⭐ Low – ⭐⭐⭐ High
* **Switching Frequency:** ⭐ Low (<200 kHz), ⭐⭐ Medium (200 kHz–1 MHz), ⭐⭐⭐ High (>1 MHz)
* **DIY:** — Not relevant to typical DIY projects; ⭐ Rare – ⭐⭐⭐ Common

All ratings are relative. Actual size, cost, and efficiency depend
on the implementation, output power, voltage ratio, and load.


### Asynchronous = Cheap = Bulky & Hot

Most inexpensive breakout boards of this type use older, relatively simple controller ICs with numerous external components and comparatively low switching frequencies. 

Lower switching frequencies require larger inductors and capacitors, while the use of conventional rectifier diodes reduces efficiency and adds even more heat.

At higher power levels, they require bulky heat sinks on top of already large boards.

### Synchronous = Small and Powerful

Modern *four-switch synchronous converters* are often **a much better choice**. They still appear to be less familiar to many DIY makers, despite an increasing number of affordable breakout boards becoming available.

Many modern synchronous converters use highly integrated ICs that already incorporate all four MOSFETs and can operate at much higher switching frequencies. This enormously reduces the size of external components.

At the same time, synchronous rectification significantly reduces conduction losses, and sophisticated controllers optimize the transitions between *Buck* and *Boost* operation. 

As a result, these converters can be **extremely small** despite being much more powerful, and generate **less heat**. They can have an enormous *power density*. And today, they are not even much more expensive, with an increasing number of breakout boards surfacing on *AliExpress* and elsewhere.

### Niche Topologies

Most other *Buck-Boost* topologies serve specialized purposes and are less relevant for typical DIY projects:

* **Cascaded** *Buck*/*Boost*:    
Combines two independent converters. This can be a pragmatic solution when suitable converters are already at hand, but the additional conversion stage increases size and reduces overall efficiency.   
* **Inverting** *Buck-Boost*:     
A simple and inexpensive way of generating a negative supply voltage, e.g., for operational amplifiers and analog circuits.
* **Flyback:**     
Useful when **galvanic isolation** or multiple independent output voltages are required. Commonly found in isolated power supplies and mains-powered chargers.
* **Ćuk:**     
Typically generates a negative output voltage while providing low input and output current ripple, making it interesting for noise-sensitive analog applications.
* **Zeta:**      
Similar to *SEPIC* but with continuous output current and consequently low output current ripple. Useful for specialized power supplies.

## #1 SEPIC Converter (One-Switch)

A **SEPIC** (*Single-Ended Primary-Inductor Converter*) uses **two inductors** and an energy-transfer capacitor to create a positive output voltage:

<img src="images/sepic.png" width="100%" height="100%" />

The additional components make it possible to raise or lower the voltage without reversing its polarity. The input coil also helps smooth the current drawn from the power source. 

In *continuous conduction mode* (`CCM`), the input current does not periodically drop to zero, which can be advantageous when the input source is sensitive to current pulses.

The two coils can be separate components or be combined in a suitably designed *coupled inductor* (two windings on a common magnetic core). This does not provide galvanic isolation.

* A SEPIC can be relatively inexpensive because the basic circuit requires just one controlled power switch.   
* The trade-off is that its power switch and diode have to handle comparatively high currents and voltages, and the extra coil and capacitor introduce additional losses.   
* Its output current is also pulsating at the rectifier, so a good output capacitor matters.

## #2 Asynchronous (Two-Switch)

This topology is very similar to a four-switch synchronous converter, but uses just *two* MOSFETs and conventional rectifier diodes in place of the other two. Both designs require just one coil and produce a positive output voltage:

<img src="images/two_switch.png" width="100%" height="100%" />

The controller coordinates the two active switches, while the diodes conduct automatically whenever they are forward-biased.

* *Buck* **Mode:** When the input voltage is sufficiently higher than the desired output voltage, the controller switches `S1` on and off while `S2` remains off. `D1` provides the freewheeling current path, and `D2` conducts the current delivered to the output while the inductor current is flowing.
* *Buck-Boost* **Mode:** When the input voltage approaches or drops below the desired output voltage, controllers such as the `LM5118` activate both switches. With both switches on, the coil stores energy while the output capacitor supplies the load. With both switches off, the coil releases energy into the output through `D1` and `D2`. The controller adjusts the switching pattern to regulate the output voltage.

Compared to a SEPIC converter, this topology requires only one coil and no additional energy-transfer capacitor, but **requires two actively controlled power switches**.

Compared to a four-switch synchronous converter, the two-switch design requires fewer MOSFETs and simpler gate-drive circuitry. Its main disadvantage is the forward voltage drop of the two diodes: especially at low output voltages and high currents, these losses can considerably reduce efficiency and generate heat.

Typical controller ICs include the [`LM5118`](https://www.ti.com/product/LM5118) and [`LM25118`](https://www.ti.com/product/LM25118) from Texas Instruments.

## #3 Synchronous (Four-Switch)

These converters use four *MOSFETs*, with both switching stages sharing a single coil:

<img src="images/four_switch.png" width="100%" height="100%" />

The two MOSFETs on the left control how energy enters the coil, and the two MOSFETs on the right control how energy leaves it. A controller coordinates the four switches. Using MOSFETs in place of conventional rectifier diodes substantially reduces conduction losses. 

This is called **synchronous rectification**: the MOSFET that replaces a diode is *actively* switched on and off in **synchrony** with the main switching MOSFET. In the context of DC-DC converters, **synchronous rectification** and **synchronous converter** are closely related.

The flexible and clever part of this concept is that the four switches do not necessarily need to switch continuously. Many regulators can operate as a dedicated *Buck* or *Boost* converter whenever the input voltage permits it.

Synchronous converters typically require a dedicated controller IC because the MOSFETs need to be actively controlled with precise timing.

| Advantage | Description |
| --- | --- |
| Higher Efficiency | Low MOSFET conduction losses and the ability to operate as a dedicated *Buck* or *Boost* converter when appropriate. |
| Single Inductor | Fewer magnetic components, reducing cost, size, and energy losses. |
| Fewer Passive Components | No additional energy-transfer capacitor as required by SEPIC, Zeta, and Ćuk converters. |
| Lower Component Stress | MOSFETs typically need to withstand only the respective input or output voltage, rather than their sum. |
| Higher Power Density | Lower losses and fewer bulky passive components enable more compact designs. |
| Higher Output Currents | Particularly well suited for low-voltage, high-current applications. |
| Non-Inverting Output | Unlike traditional inverting *Buck-Boost* and Ćuk converters, the output retains the input voltage polarity. |
| Bidirectional Operation | With an appropriate controller, the same circuit can transfer energy in either direction. |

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

<img src="images/four_switch_modes.png" width="100%" height="100%" />

Exactly how a converter handles this transition depends on its controller. Better implementations aim to minimize unnecessary switching, voltage ripple and rapid toggling between operating modes. This matters because a battery-powered device may spend a substantial part of its operating time in this region.

> Four-switch synchronous converters are an excellent choice for DIY battery-powered applications: they combine high efficiency, a common ground, positive output voltage, and compact circuitry.


## #4 Charge Pumps

*Charge pumps* (also known as *switched-capacitor converters*) use a *capacitor* instead of an *inductor* to temporarily store energy. 

You cannot simply replace the inductors with capacitors, and the underlying operating principle of a charge pump is fundamentally different:

* **Inductive converters:** Store energy in a magnetic field and regulate voltage primarily by varying the switching duty cycle.
* **Charge pumps:** Store energy in an electric field and convert voltage by dynamically rearranging capacitors into series and parallel configurations.

<img src="images/charge_pump_topologies.svg" width="100%" height="100%" />


So charge pumps have their own topologies:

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

The priority here is **small footprint**, not efficiency. For battery-powered MCUs, a modern synchronous *buck-boost* converter remains the best choice.


## #5 Cascaded *Buck* And *Boost* Converters

It is also possible to simply connect two individual converters in series. For example, a *Boost* converter can first raise a variable input voltage to a sufficiently high intermediate voltage, and a *Buck* converter can then reduce it to the desired output voltage:

<img src="images/cascade.png" width="100%" height="100%" />

This can be convenient when you already have suitable modules, or when independently controlling the two stages solves a particular design problem. The disadvantage is that energy passes through two conversion stages, unless a suitable bypass arrangement is provided. If both converters are 95% efficient, the combined efficiency is just 90.25%.


## #6 Inverting *Buck-Boost* Converter

The traditional *Buck-Boost* converter uses just one controlled switch, one diode, one coil and an output capacitor:

<img src="images/inverting.png" width="100%" height="100%" />

When the switch is turned on, current flows from the input through the coil to ground, and the coil stores energy in its magnetic field. The diode blocks, and the output capacitor supplies the load.

When the switch opens, the coil attempts to keep current flowing in the same direction. To do so, the voltage at its upper terminal becomes negative, the diode conducts, and energy is transferred to the output capacitor and the load.

The output voltage can be smaller or larger in *magnitude* than the input voltage, but its polarity is reversed. For example, a 5 V input can be used to produce -3.3 V or -12 V (within the circuit's ratings).

This is useful for supplying negative voltage rails to operational amplifiers and other analog circuits. It is not suitable for directly powering an ordinary positive-voltage device with the same ground reference.

## #7 Flyback Converter

A **Flyback** converter is closely related to the traditional inverting *Buck-Boost* converter, and one of its important use cases is that it **can** galvanically isolate input and output (no common ground). Not *every* Flyback converter actually provides galvanic isolation, though.

### How it works
Instead of a simple coil, it uses two or more windings on a common magnetic core (a *flyback transformer*).

* **Switch on:** The primary winding stores energy in the magnetic field while the output diode blocks. The output capacitor supplies the load.
* **Switch off:** The stored energy is transferred to the output through the secondary winding and rectifier diode.

The ratio of the windings helps determine the output voltage, making it possible to raise or lower the input voltage and even generate multiple output voltages.

### Galvanic Isolation
The main advantage of the Flyback topology is that it can provide **galvanic isolation**: the input and output circuits do not need to share a common ground. This is useful for isolated power supplies and for supplying circuits that must operate at independent ground potentials. Non-isolated implementations are also possible.

The trade-off is that a suitable flyback transformer and additional circuitry are required. Typical controller ICs include the [`UC3842`](https://www.ti.com/product/UC3842), [`LT8301`](https://www.analog.com/en/products/lt8301.html), and [`LT8302`](https://www.analog.com/en/products/lt8302.html).

For a circuit diagram and further details, see [Texas Instruments: Flyback Converter](https://www.ti.com/document-viewer/lit/html/SLVAFK6).

## #8 Ćuk Converter

A **Ćuk** converter also uses two coils and an energy-transfer capacitor, but produces a negative output voltage:

<img src="images/cuk.png" width="100%" height="100%" />

Its input and output inductors can keep currents comparatively smooth in continuous conduction mode. This makes it interesting for noise-sensitive negative power rails. The additional components, capacitor current stress and inverting output make it less attractive as a general-purpose power supply for microcontrollers.


## #9 Zeta Converter

A **Zeta** converter (also called an *inverse SEPIC*) rearranges similar components to produce another non-inverting *Buck-Boost* topology:

<img src="images/zeta.png" width="100%" height="100%" />

Unlike the SEPIC, the Zeta converter places an inductor in series with the output, helping smooth the current delivered to the load. This is useful for applications requiring low output ripple. Its input current, however, is pulsating, and its high-side switch requires suitable drive circuitry.



## Comparing Topologies

| Topology | Output Polarity | Inductors | Typical Strength | Typical Disadvantage |
| --- | --- | ---: | --- | --- |
| Four-switch synchronous | Positive | 1 | High efficiency, compact | More complex controller |
| Two-switch non-inverting | Positive | 1 | Fewer controlled switches | Diode losses |
| SEPIC | Positive | 2* | Smooth input current | Extra components, pulsed output current |
| Zeta | Positive | 2* | Smooth output current | Extra components, pulsed input current |
| Inverting *Buck-Boost* | Negative | 1 | Simple negative supply | Inverted polarity, pulsed currents |
| Ćuk | Negative | 2* | Smooth input and output currents | Extra components, inverted polarity |
| Cascaded *Buck*/*Boost* | Positive | 2 | Modular and easy to prototype | Two conversion stages |
| Flyback | Positive or negative | 1 flyback transformer | Optional isolation, multiple outputs | Specialized transformer and additional circuitry |
| *Buck-Boost* Charge Pump | Positive | 0 | Compact, no inductor | Efficiency depends strongly on voltage ratio |

*\* Two inductors can sometimes be implemented as two windings on one magnetic core. Current continuity assumes continuous conduction mode (`CCM`).*

The conventional implementations of these topologies are *non-isolated*, except for the isolated Flyback variant. If you need electrical isolation between input and output, consider an appropriately designed isolated Flyback converter.

## Efficiency

Since a *Buck-Boost* converter can both raise and lower voltage, why not use it for everything? Because a dedicated *Buck* or *Boost* converter is usually simpler, may be less expensive, and can be more efficient.

### Where Energy Is Lost

The ability to switch between two operating modes comes at a cost. Depending on the topology and operating point, there may be additional switches, diode voltage drops, coil windings and control circuitry. Each can contribute to losses:

* **Conduction Losses:** MOSFETs have a small but non-zero resistance, coils have winding resistance, and diodes introduce a forward voltage drop. Resistive losses rise with the square of the current.
* **Switching Losses:** each time a MOSFET changes state, energy is consumed by its gate drive and during switching transitions. Higher switching frequencies often allow smaller components but can increase these losses.
* **Magnetic Losses:** the coil dissipates some energy in its winding and magnetic core.
* **Control Circuitry:** the regulator itself needs power, even if the attached device needs very little.

A modern synchronous four-switch converter can nevertheless achieve efficiency close to that of a dedicated *Buck* or *Boost* converter, especially when it only switches one of the two switch pairs. There is no universal efficiency penalty for the *Buck-Boost* topology.

### Efficiency Is Not A Single Number

Manufacturers often advertise *up to 95% efficiency* (or more). This is a peak value measured under particular conditions, and tells you little about how the converter behaves in your actual project.

Compare efficiency at the intended output voltage and load, at both ends of your input voltage range, and near the point where the converter changes operating modes. For battery-powered devices, also check light-load efficiency and current consumption when the load is asleep.

For example, a 5 V device drawing 1 A receives 5 W. At 90% efficiency, its converter draws about 5.56 W from the battery and dissipates about 0.56 W. At 80% efficiency, it draws 6.25 W and dissipates 1.25 W. On a tiny breakout board, that additional heat can be quite significant.

## Choosing A *Buck-Boost* Converter

Ready-to-use converter boards can be deceptively similar. Two boards using the same regulator chip may behave very differently, depending on their coil, capacitors, thermal design, voltage configuration and how the manufacturer has wired the control pins.

### Input And Output Voltage Range

Always check the *operating* voltage range in the datasheet, not just the absolute maximum ratings or the voltage range printed on the seller's page.

* **Minimum Input Voltage:** can the converter still start and supply the intended load when the battery is almost discharged? The voltage required for startup may differ from the minimum voltage for continued operation.
* **Maximum Input Voltage:** allow margin for a fully charged battery, supply tolerances and transient voltage spikes. Check the ratings of the board's capacitors, too.
* **Output Voltage:** not every converter supports arbitrary output voltages. Many boards are fixed at 3.3 V or 5 V, while others use a feedback resistor network or potentiometer.
* **Undervoltage Lockout (`UVLO`):** protects the converter from operating below its specified range. Its threshold may be much too low to protect a Li-ion battery from over-discharge. Use appropriate battery protection or a dedicated low-voltage cutoff.

### Maximum Current

One of the most common misunderstandings when buying a converter is confusing its *switch current limit* with its *output current*.

A chip advertised as a 4 A *Buck-Boost* converter may refer to a 4 A peak or typical switch/inductor-current limit. It does not necessarily mean that the board can continuously supply 4 A to the load. Especially in *Boost* mode, the input current can be substantially higher than the output current because energy is conserved, not current.

For example, assume you want to supply a 5 V load drawing 2 A from a `1S` Li-ion battery, and the converter is 90% efficient:

| Battery Voltage | Output Power | Approx. Average Input Current |
| --- | ---: | ---: |
| 4.2 V | 10 W | 2.65 A |
| 3.7 V | 10 W | 3.00 A |
| 3.0 V | 10 W | 3.70 A |

The relationship is `I_IN = (V_OUT × I_OUT) / (V_IN × efficiency)`, where efficiency is expressed as a fraction (0.90 in this example).

Even a converter with a 4 A peak switch-current limit may therefore struggle with the above load at low battery voltage, since the inductor current also has ripple and the current limit needs margin. Battery internal resistance and wiring voltage drops make the situation worse.

Check the datasheet's output-current curves at your actual input and output voltages. A breakout board's coil saturation current, PCB copper area, connectors and cooling may impose additional limits. Do not rely on the current printed in a product title.

### Quiescent Current And Power Save Mode

For battery-powered microcontroller projects, the converter can easily consume more energy than the microcontroller itself.

Many modern converters support a low-power operating mode (`PFM`, pulse skipping, or a similar technique). Rather than continuously switching at a fixed frequency, they transfer small packets of energy only when needed. This can dramatically improve efficiency when the load draws very little current, although it can change the ripple and noise spectrum.

Some regulators expose a `PS`, `MODE` or `PS/SYNC` pin, allowing you to select automatic power saving or forced `PWM` operation. The pin's polarity and available modes depend on the chip.

* **Quiescent Current (`Iq`):** usually refers to the current needed by the regulator under defined operating conditions. It is not necessarily the total no-load input current of the board.
* **No-Load Current:** the actual current the entire operating converter board draws with nothing connected to its output, including any feedback divider, indicator LED and other components.
* **Shutdown Current:** the current the board draws when disabled. This is a different specification again.

When designing for long battery life, measure the board in all three relevant application states: active, sleeping, and disabled. A permanently lit power LED alone may consume far more current than a modern low-power converter IC.

## Enable Pin (`EN`)

Many converter chips provide an `EN` (*Enable*) pin. This is particularly useful when a microcontroller needs to selectively turn a power-hungry device on and off, such as a display, sensor or LED strip.

Unfortunately, inexpensive converter boards often permanently enable the chip by tying `EN` to the input voltage, directly or via a resistor. Some do not even expose the pin.

Before connecting `EN` to a microcontroller `GPIO`, investigate how the board is wired:

* **Logic Thresholds:** check the regulator's guaranteed high and low thresholds against the actual `GPIO` output voltage. Check `EN` absolute maximum ratings as well.
* **Pull-Up Resistor:** a pull-up to `VIN` can expose the `GPIO` to a voltage higher than its supply voltage, particularly when the pin is high-impedance or the microcontroller is off. Do not assume a series resistor makes this safe. Driving the pin low also consumes current through the pull-up.
* **Default State:** if the converter must remain off while the microcontroller is resetting, starting up or unpowered, arrange for a hardware-defined disabled state. Depending on the board, this may require removing a pull-up and fitting a pull-down resistor (100 kΩ can be a starting point for an active-high `EN` input, provided leakage, internal bias and thresholds allow it).

A `GPIO` can directly control `EN` only if the voltage domains, leakage currents and logic thresholds are compatible. Otherwise use a suitable transistor or level-shifting circuit. And if the converter powers the microcontroller itself, a default-off arrangement needs a separate startup or latching mechanism.

> Before modifying an unknown board, disconnect all power sources, discharge the capacitors and identify the actual resistor connections with the datasheet and a multimeter. In-circuit resistance readings alone may be misleading.

### PWM Dimming

In *some* cases, the `EN` pin can also be used for `PWM` dimming of LEDs by rapidly enabling and disabling the converter. This only works well if the converter supports sufficiently fast startup and shutdown, and preferably explicitly supports `PWM` dimming.

Many general-purpose converters implement a *soft start* to gradually raise the output voltage when enabled. In addition, the output capacitor may continue supplying the load after the converter is disabled. Both effects interfere with `PWM` dimming and can cause nonlinear brightness control, flickering, or a very limited dimming range.

Unless the datasheet explicitly supports `PWM` dimming via `EN`, it is generally better to leave the converter running and use a separate MOSFET to switch the LEDs, or use a dedicated LED driver with a `DIM` input.

### True Shutdown And Output Disconnect

Disabling a converter does not necessarily disconnect its output from the input. A conventional *Boost* converter, for example, may have a permanent path from its input via the coil and rectifier diode to the output, even when it is disabled.

Some *Buck-Boost* regulators explicitly support *true shutdown* or *load disconnect*. Others may allow a current path through semiconductor body diodes or other circuitry. Check the datasheet and the board design, and verify the behavior in practice.

Also distinguish three separate features:

* **Load Disconnect:** prevents the input from continuing to supply the load while the regulator is disabled.
* **Output Discharge:** actively drains the output capacitor after shutdown, if supported. Otherwise the output may retain its voltage for a while.
* **Reverse-Current Blocking:** prevents an externally powered output from feeding energy back into the input. This is not automatically guaranteed by load disconnect.

If the powered device shares signal lines with another device, those signal lines may also back-feed its supply through protection diodes. Switching off the converter alone may not completely remove power.

***Output Disconnect* may be an important feature in battery-operated devices to ensure that no unexpected power paths drain the battery when the device is off.**

## Constant Voltage (`CV`) / Constant Current (`CC`)

Most small *Buck-Boost* boards are *constant voltage* regulators. Their internal current limit is a protection mechanism, not necessarily a stable, user-adjustable constant-current output.

Some larger boards provide separate adjustments for output voltage and output current. They can operate in `CV` or `CC` mode and are useful for powering LEDs or certain charging applications.

For battery charging, however, a generic `CV/CC` converter is not automatically a complete charger. It may lack charge termination, chemistry-specific voltage control, temperature monitoring, reverse-current protection, precharge or cell balancing. Use a suitable charging circuit for the battery chemistry and configuration.

### Short-Circuit Protection And Setting The Current Limit

Converters with adjustable `CC` can provide short-circuit protection by reducing the output voltage whenever the configured current limit is reached. However, **not every converter can sustain a short circuit** indefinitely, and some topologies have an electrical path from input to output that the controller cannot interrupt.

While sellers often recommend shorting the output with an ammeter to adjust the current limit, this can destroy the converter if the current limit is initially set too high or if the board does not support sustained short circuits.

A much safer approach is to connect an electronic load or a suitable power resistor:

* Set the desired output voltage with no load connected.
* Set the `CC` adjustment to its minimum current setting (verify the adjustment direction first).
* Connect a suitable load that would normally draw slightly more than the desired current.
* Slowly increase the current limit until the desired current flows. The output voltage drops automatically while the converter operates in `CC` mode.

Ideally, use a current-limited bench power supply as the input power source for additional protection during adjustment.

Keep in mind that adjustable `CC` does not automatically imply short-circuit protection. Only short the output if the converter is explicitly designed to tolerate this.

## Testing A Breakout Board

Before using an unfamiliar board in a project, a variable bench power supply and an electronic load can help determine what the converter actually delivers:

1. **Identify the regulator:** check the chip marking and datasheet, inspect the coil and capacitor ratings, and identify the `EN` and mode pin configuration.
2. **Set the output voltage:** use a current-limited power supply and a multimeter before connecting sensitive equipment.
3. **Sweep the input voltage:** slowly move through the entire expected input range, including the region where the input and output voltages are equal. Repeat at realistic loads.
4. **Increase the load:** determine the maximum *continuous* output current at the lowest input voltage and monitor board temperature. Stay within component ratings.
5. **Measure efficiency:** measure input and output voltage and current at the board terminals under steady load. Calculate `efficiency = (V_OUT × I_OUT) / (V_IN × I_IN) × 100%`. For strongly pulsed signals, use instruments capable of measuring actual average power.
6. **Check ripple and transients:** if you have an oscilloscope, observe output voltage during startup, changes in load, and the *Buck-Boost* transition. Use a short probe ground connection; a long ground clip can introduce misleading ringing.
7. **Check low-power states:** measure no-load and shutdown currents, verify that `EN` behaves as intended, and test for unwanted voltage or current at the disabled output using a safe representative load.

Pay particular attention to *startup*: a converter that can sustain a given load may still fail to start into that load, especially if the load has large capacitors or significant inrush current.

## Popular *Buck-Boost* Regulators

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

## Further Thoughts

### Fixed-Frequency Vs. Variable-Frequency Operation

Many converters operate at a fixed switching frequency when supplying a significant load. At low loads, they may skip individual switching cycles or reduce the switching frequency to save energy. This is particularly useful for battery-powered devices that spend most of their time sleeping.

Variable-frequency operation can introduce additional low-frequency ripple or audible noise. Fixed-frequency operation can make it easier to filter unwanted electrical noise (`EMI`), which can matter for audio circuits, sensitive analog measurements, and radio receivers. If the controller exposes a mode pin, try both modes in your actual project.

### Inductor Saturation

The coil on a breakout board can be a limiting factor, even if the regulator IC itself is rated for considerably higher currents. An inductor can only sustain a certain magnetic flux before its core starts to saturate. At this point, its inductance drops and the current can rise very rapidly.

A small inexpensive coil may therefore cause a converter to lose efficiency, overheat, or hit its internal current limit long before reaching the advertised output power. Check the inductor's saturation current and thermal current rating when available. Remember that peak inductor current is not the same as average output current.

### Forced `PWM` And Reverse Current

Some synchronous converters can be configured to operate in *forced `PWM`* mode. In this mode, the controller may continue switching even when the load draws very little current. Depending on the controller, the current through the coil can temporarily become negative.

This can be useful for keeping the switching frequency predictable, but it can increase power consumption and, in some designs, transfer energy back to the input. This matters when an external device can also supply voltage to the output. Check whether the regulator supports reverse-current blocking, especially if multiple power sources are connected to the same circuit.

### Minimum Load

Some converters require a minimum load to maintain their specified output voltage. Others may produce more ripple or behave differently when there is almost no load. This is particularly relevant when powering microcontrollers that switch between active and deep-sleep states.

Test the output both with a realistic load and with the device asleep. A permanent load resistor may help certain converters operate correctly, but it also wastes energy and is generally undesirable in battery-powered projects.

### Peak Vs. Continuous Output Power

A breakout board advertised as a 100 W converter may only be able to deliver this power briefly, at favorable input and output voltages, or with additional cooling. The maximum continuous power can be considerably lower.

When comparing boards, check their temperatures and output voltage under the intended load after they have warmed up. Also test short load peaks separately: a device may draw much more current during startup, radio transmission, or motor acceleration than it does on average.

### Battery Protection Vs. Converter `UVLO`

A converter's undervoltage lockout (`UVLO`) is designed to stop the converter from operating below its specified input voltage. It is not necessarily designed to protect the battery.

For example, a converter capable of operating down to 1.8 V may continue discharging a Li-ion cell well beyond its recommended cutoff voltage. Use an appropriate battery protection circuit or a dedicated low-voltage cutoff rather than relying solely on the converter. If the cutoff automatically restarts the converter, make sure that the battery voltage recovering after shutdown does not cause repeated restart cycles.

## Further Reading

* [Texas Instruments: Choosing the Right Power Supply Topology](https://www.ti.com/document-viewer/lit/html/SLVAFJ4)
* [Texas Instruments: *Buck*, *Boost* and *Buck-Boost* Topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
* [Texas Instruments: SEPIC and Zeta Topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ6)
* [Texas Instruments: Inverting *Buck-Boost* and Ćuk Topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ7)
* [Analog Devices: Synchronous Inverse SEPIC (Zeta)](https://www.analog.com/en/resources/app-notes/an-1075.html)
* [Texas Instruments: *Buck-Boost* Mode Transition and `EMI`](https://www.ti.com/document-viewer/lit/html/SSZT405/GUID-65E25033-654E-43CA-829F-394B65851694)

> Tags: Buck-Boost, Voltage, Regulator, DC-DC, Step-Up, Step-Down, SEPIC, Zeta, Constant Voltage, Constant Current, CV, CC, EN, True Shutdown, Quiescent Current

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/buck-boost?244843120916264048) - created 2026-12-15 - last edited 2026-12-15
