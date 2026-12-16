<img src="/assets/images/power.jpg" width="80%" height="80%" />

# Boost Converters

> Producing A Fixed Higher DC Voltage From A Variable Lower Input Voltage, And Optionally Limiting Current

Transformers are the typical way of changing voltage in **AC**, directly using its magnetic field. With **DC**, there is no natural magnetic field. That's why *Boost* converters uses a high-frequency electronic switch to create a magnetic field. It is also called a *Step-Up Converter*, and is essentially the opposite of a [*Buck* converter](../buck).


Unlike a conventional bulky and heavy transformer, the basic circuit requires just a single coil, and can regulate its output voltage electronically.


## Overview

*Boost* converters are used in scenarios where the available DC voltage is lower than the voltage required by your device:

* **Battery Operation:**    
  Power a device or microcontroller from one or more [battery cells](https://done.land/components/power/powersupplies/battery/batterytypes/). For example, a single Li-ion cell can supply a regulated 5 V to a microcontroller board, and a single AA battery can supply 3.3 V to a suitable low-power circuit.
* **USB Power Banks:**    
  Many small Li-ion power banks use a single cell (`1S`) with a voltage ranging from around 2.8–4.2 V. A *Boost* converter turns this into a regulated 5 V USB supply. More sophisticated power banks can also provide the higher voltages supported by `USB PD` (Power Delivery), e.g. 9 V, 12 V (where supported), 15 V or 20 V.
* **12 V Devices:**    
  Many devices originally designed for automotive systems require a 12 V supply. A *Boost* converter can produce this voltage from a much smaller battery pack, provided the battery can supply the required power.
* **LEDs:**    
  High-power LEDs connected in series may need a higher voltage than the available power source provides. A suitable constant-current *Boost* converter can automatically adjust the voltage to maintain the desired LED current.


### Not Automatically The Best Solution

A *Boost* converter can be incredibly useful, but it obviously does not create additional energy, the *wattage* stays the same. So the *higher* you raise the voltage on the target side, the *higher* will the **currents** get on the source side. 

For example, assume you need 12 V at **1.5 A** (18 W) from a single Li-ion cell:

* At 3.7 V, an ideal lossless converter needs **4.86 A** from the cell.
* At 90% efficiency, it actually needs **5.41 A**.
* Once the cell voltage drops to 3.0 V, the input current rises to hefty **6.67 A** at the same efficiency.

So an ordinary **1.5 A** device may suddenly require a battery, wiring, connectors, and protection circuitry capable of carrying around **7 A**. Voltage drops and conversion losses can increase this requirement further.

The *input current* required is often the most limiting factor in Boost converter setups.

#### Use A Higher Battery Voltage Instead?

The problem with high *input current* is directly related to the amount of voltage you need to raise. 

For the same 18 W output at 90% conversion efficiency, a 7.4 V (`2S`) source needs just 2.70 A. A 14.8 V (`4S`) source needs just 1.35 A if a suitable converter can operate at that voltage. These examples use nominal battery voltages; always check the complete discharge range.


### Other Regulator Types

A conventional *Boost* converter can only *raise* the input voltage. If the input can exceed the required output voltage, it cannot reduce it. A conventional design may actually pass the higher voltage straight through to the load (minus a small voltage drop).

If the input voltage is always higher than your desired output voltage, use a [*Buck* converter](../buck). If the input voltage can fluctuate above and below your desired output voltage, use a [*Buck-Boost* converter](../buck-boost).

| Input Voltage | Output Voltage | Appropriate Converter | Voltage |
| --- | --- | --- | --- |
| 0.9–1.5 V (AA battery) | 3.3 V | *Boost* | raising |
| 3.0–4.2 V (`1S` Li-ion) | 5 V | *Boost* | raising |
| 6.0–8.4 V (`2S` Li-ion) | 12 V | *Boost* | raising |
| 9–15 V | 12 V | *Buck-Boost* | lowering and raising |
| 12 V | 5 V | *Buck* | lowering |
| 3.0–4.2 V (`1S` Li-ion) | 3.3 V | *Buck-Boost* | lowering and raising |

## How Boost Works

A *Boost* converter works very much like a *Buck* converter: it temporarily stores energy in the magnetic field of a coil (inductor) and returns it later.

The clever difference is *when* the stored energy is returned:

* **Buck:** stores some of the input energy in a magnetic field while supplying the load. When the input is switched off, the coil continues supplying the load from its stored energy.
* **Boost:** stores energy in the coil, then returns that energy **in addition to** the energy provided by the input power source. The voltage produced by the coil is added to the input voltage.

Here is the basic circuit:

<img src="images/boost.png" width="100%" height="100%" />

It uses the same fundamental components as an asynchronous *Buck* converter, just arranged differently: a high-frequency switch `S1` (typically a MOSFET), a coil `L1`, a diode `D1`, and an output capacitor `COUT`. The controller and input bypass capacitor are omitted to illustrate the operating principle. The schematics use simplified switch symbols to show the MOSFET switching states.

Unlike a *Buck* converter, the switch `S1` is not placed in series with the input voltage. Instead, it connects the switching node `SW` to `GND`.

### Phase 1: "Borrowing Energy"

When `S1` turns on, it closes a circuit from `VIN` through the coil to `GND`:

<img src="images/boost_on.png" width="100%" height="100%" />

The coil opposes sudden changes in current. Current gradually increases and builds up a magnetic field, storing energy in the coil.

At this point, `SW` is close to 0 V, so the diode `D1` blocks. The input is not directly supplying the output during this phase. Instead, the output capacitor `COUT` temporarily supplies the load from the energy it stored during the preceding switching cycle.

> A coil is not a permanent current limiter. If `S1` were left on indefinitely, the current could become extremely large and damage the switch or the coil. The converter controller must turn the switch off in time and monitor current.

### Phase 2: Raising The Voltage

When `S1` turns off, the current through the coil cannot suddenly stop. The magnetic field starts to collapse, and the coil develops a voltage of the opposite polarity to that in the first phase:

<img src="images/boost_off.png" width="100%" height="100%" />

This voltage is added to the input voltage. The voltage at `SW` rises until `D1` conducts. Now there is a new closed circuit through the coil, diode, output capacitor and load.

Both the input power source and the energy previously stored in the coil supply the output. This is how the converter produces a voltage that is **higher** than the input voltage.

The output capacitor receives energy during this phase, replenishing the energy it used to supply the load while `S1` was on.

### Borrow, Add, And Repeat...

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

### Why Very High Step-Up Ratios Are Challenging

As the duty cycle approaches 100%, the ideal formula appears to predict an almost unlimited output voltage. Unfortunately, this is not how real converters behave.

The controller needs to turn the switch off for long enough to transfer energy to the output. At large step-up ratios, the available time becomes very short, while the inductor and switch must carry relatively high currents for much of the switching cycle. Resistive losses become significant, and the switch and rectifier must withstand the higher output voltage plus any switching transients.

In practice, the maximum duty cycle, minimum off-time, current limit, voltage ratings, and thermal design all restrict the achievable output voltage and power. Some controllers can change their switching frequency to extend the conversion range.

For very high step-up ratios, a different battery configuration, a converter designed specifically for high voltage, or a different topology may be more sensible than pushing an ordinary *Boost* module to its limits.

### Switching Frequency And Component Size

Higher switching frequencies shorten the individual on and off phases. This often permits smaller coils and capacitors while maintaining acceptable current and voltage ripple.

At the same time, each switching transition consumes some energy. Higher switching frequencies can therefore decrease efficiency. The best frequency is a compromise between component size, efficiency, ripple and electrical noise.

## Different Topologies

In DIY electronics, two basic *Boost* converter implementations dominate: **asynchronous** (one controlled switch and one diode) and **synchronous** (two controlled switches). Both produce a positive output voltage and normally share a common ground with their input.

| Topology | MOSFETs | Diodes | Inductors | Control Complexity |
| --- | --- | --- | --- | --- |
| Asynchronous | 1 | 1 | 1 | Low |
| Synchronous | 2 | 0* | 1 | Medium |

*\* No separate rectifier diode is required; the MOSFETs have intrinsic body diodes. Older asynchronous designs may use a bipolar transistor rather than a MOSFET.*

| Topology | Size | Cost | Efficiency | Controllers | Switching Frequency | DIY Relevance |
| --- | --- | --- | --- | --- | --- | --- |
| **Asynchronous** | ⭐ | ⭐⭐⭐ | ⭐ | `LM2577`, `XL6009`, `MT3608` | ⭐⭐ | ⭐⭐⭐ |
| **Synchronous** | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | `TPS61023`, `TPS61088`, `LTC3122` | ⭐⭐⭐ | ⭐⭐⭐ |

Stars are rough estimates, exceptions exist:

* **Size:** ⭐ Bulky – ⭐⭐⭐ Compact
* **Cost:** ⭐ Expensive – ⭐⭐⭐ Inexpensive
* **Efficiency:** ⭐ Low – ⭐⭐⭐ High
* **Switching Frequency:** ⭐ Low (<200 kHz), ⭐⭐ Medium (200 kHz–1 MHz), ⭐⭐⭐ High (>1 MHz)
* **DIY:** ⭐ Rare – ⭐⭐⭐ Common

All ratings are relative estimates for typical DIY implementations. Switching frequency depends on the individual controller rather than on the topology alone.

### Risks At Very Low Load Currents

Some *Boost* converters have difficulties maintaining their output voltage when the load draws very little current. Since the controller cannot arbitrarily shorten its switching pulses, each pulse may transfer more energy than the load actually consumes.

Unless the controller can skip switching cycles or otherwise compensate, excess energy accumulates in the output capacitor, causing the output voltage to rise above the configured voltage (*overvoltage*). A sudden reduction in load current can also produce a voltage overshoot, e.g. when a microcontroller enters deep sleep or a high-power LED is switched off.

This is particularly relevant to simpler asynchronous converters because their rectifier diode prevents them from actively drawing current back from the output. Synchronous designs may overcome this limitation if their controller permits reverse inductor current, but neither topology is inherently immune to voltage overshoot.

Before connecting sensitive electronics, verify that the converter maintains a stable output voltage both with no load and during sudden load changes, preferably using an oscilloscope. If the converter requires a minimum load, a suitable resistor (*dummy load*) across the output may help maintain regulation, albeit at the expense of permanently wasting some energy.

## Asynchronous = Simple And Inexpensive

The basic *Boost* circuit discussed above represents a simple *asynchronous* (or *non-synchronous*) converter: Only `S1` needs to be actively controlled. The rectifier diode `D1` conducts automatically when the voltage at `SW` is sufficiently higher than the output voltage.

These converters are extremely common in inexpensive DIY breakout boards, e.g. the ubiquitous small `MT3608` modules and the somewhat larger `XL6009` boards. Older designs such as the `LM2577` use relatively low switching frequencies and require larger coils and capacitors. The `MT3608`, on the other hand, switches at 1.2 MHz and can be quite compact despite being asynchronous.

The main disadvantage is the rectifier diode. A Schottky diode with a forward voltage of 0.4 V dissipates 0.8 W while conducting 2 A. This is the loss during conduction, not the average loss over the entire switching cycle. In a *Boost* converter, the diode conducts during the off phase, and its average current equals the output current in normal steady-state operation.

Especially at low output voltages or high output currents, the diode can become an important source of power loss and heat.

## Synchronous = Small And More Efficient

Modern *synchronous* converters replace the rectifier diode with a **second MOSFET** (`S2`):

<img src="images/boost_synchronous.png" width="100%" height="100%" />

This is called **synchronous rectification** because the MOSFET that replaces the diode is actively switched on and off in synchrony with the main switching MOSFET `S1`.

* **Phase 1:** `S1` is on, `S2` is off, and the input charges the coil's magnetic field. The output capacitor supplies the load.
* **Phase 2:** `S1` is off, `S2` is on, and the input and coil jointly supply the output.

The controller must precisely coordinate both switches and insert a short *dead time* to prevent them from conducting simultaneously (which could short the output to ground, a condition called *shoot-through*). The intrinsic body diodes provide a temporary current path during dead time when required.

At 2 A, a MOSFET with an on-resistance of 20 mΩ dissipates just 0.08 W while conducting, compared to 0.8 W for the diode in the previous example. In the actual circuit, the rectifier current is pulsating, and total losses also depend on switching frequency and voltage ratio.

| Advantage | Description |
| --- | --- |
| Higher Efficiency | Lower rectifier conduction losses, particularly at high currents and low output voltages. |
| Less Heat | Lower losses reduce cooling requirements. |
| Higher Power Density | More output power can fit onto a smaller board. |
| Compact Components | Many modern regulator ICs integrate both MOSFETs and support high switching frequencies. |
| Battery Life | Modern regulators often combine synchronous rectification with low-power operating modes. |

Synchronous converters require a more sophisticated controller, and the additional gate-drive and switching losses can be relevant at very light loads. For battery-operated devices, look at the regulator's actual light-load performance rather than choosing a converter solely because it is synchronous.

> Do not confuse synchronous rectification with true shutdown: the body diode of `S2` can still conduct from `VIN` to `VOUT` even with the MOSFET switched off. Output disconnect is a separate feature that must be supported by the actual circuit.

## Specialized Step-Up Converters

For most DIY projects, the asynchronous or synchronous *Boost* converter is sufficient. There are a few alternatives worth knowing about:

* **Multiphase Boost:** uses several parallel switching stages, each with its own coil, to share high input currents and reduce ripple. These are useful for higher-power designs but add circuitry and cost.
* **Charge Pump:** uses switched capacitors instead of coils to raise the voltage, typically by a fixed ratio such as 2×. These can be useful for small auxiliary supplies, e.g. MOSFET gate drivers. A regulated inductive *Boost* converter generally offers greater flexibility at higher currents.
* **Flyback:** uses coupled windings to transfer energy. The winding ratio can help obtain a high step-up ratio, and a suitably designed *Flyback* can also provide galvanic isolation. This is a different topology, not simply a conventional *Boost* with a second winding.
* **Power Modules:** integrate the coil along with the controller and switching components. This is a packaging concept rather than a separate topology and can make circuit design much easier.

See the [*Buck-Boost* converter article](../buck-boost) for more information about charge pumps and *Flyback* converters.

## Optimizing Efficiency

Raising a voltage can be more demanding than lowering it, particularly when converting from a very low battery voltage to a much higher output voltage. The main reason is the high current on the input side, which increases losses in the coil, main switching MOSFET, wiring, and battery itself.

However, a *Boost* converter is not inherently less efficient than every *Buck* converter. Modern integrated designs such as the `TPS61088` can achieve very high efficiency under favorable operating conditions. The voltage ratio, output power, components, and controller all matter.

The main sources of loss are:

* **Conduction Losses:** MOSFETs and coil windings have electrical resistance, and rectifier diodes introduce a forward voltage drop. Resistive losses rise with the square of the current.
* **Switching Losses:** each time a MOSFET changes state, energy is consumed by its gate drive and during switching transitions. Higher switching frequencies can increase these losses.
* **Magnetic Losses:** the magnetic core of the coil dissipates some energy through hysteresis and eddy currents.
* **Control Circuitry:** the regulator itself needs power, even if the attached device needs very little.

### Efficiency Is Not A Single Number

Manufacturers often advertise *up to 95% efficiency* (or more). This is a peak value measured under particular conditions and tells you little about how the converter behaves in your actual project.

Compare efficiency at the intended output voltage and load, at both ends of your input voltage range, and at very light loads if you are designing a battery-powered device.

For example, a 12 V device drawing 1.5 A receives 18 W:

| Efficiency | Input Power | Power Lost As Heat |
| --- | --- | --- |
| 95% | 18.95 W | 0.95 W |
| 90% | 20.00 W | 2.00 W |
| 80% | 22.50 W | 4.50 W |

On a small breakout board, 4.5 W of heat can be a very serious problem. At low battery voltages, the increased input current can also cause substantial losses outside the converter, e.g. in the battery and supply wiring.

## Choosing A Boost Converter

Ready-to-use converter boards can be deceptively similar. Two boards using the same regulator chip may behave very differently, depending on their coil, capacitors, thermal design, voltage configuration and how the manufacturer has wired the control pins.

### Input And Output Voltage Range

Always check the *operating* voltage range in the datasheet, not just the absolute maximum ratings or the voltage range printed on the seller's page.

* **Minimum Input Voltage:** can the converter start and supply the intended load when the battery is almost discharged? The voltage required for startup may be considerably higher than the minimum voltage for continued operation.
* **Maximum Input Voltage:** check both the regulator's rating and the configured output voltage. A conventional *Boost* converter cannot lower the voltage if the input rises above the output setting.
* **Maximum Output Voltage:** allow margin for switching spikes and check the ratings of the switch, rectifier and output capacitors. A regulator capable of producing 28 V does not automatically make a breakout board with a 25 V output capacitor safe at 28 V.
* **Undervoltage Lockout (`UVLO`):** protects the converter from operating below its specified range. Its threshold may be much too low to protect a Li-ion battery from over-discharge. Use appropriate battery protection or a dedicated low-voltage cutoff.

### Maximum Duty Cycle And Step-Up Ratio

For a converter limited to a maximum duty cycle of 90%, the ideal `CCM` formula gives a step-up ratio of 10×, or 30 V from a 3 V input. In reality, losses and the required current limit the available voltage and power, so do not design right at this boundary.

Some breakout boards can reach their advertised maximum output voltage with a multimeter attached, but fail to maintain it with a real load connected. Always evaluate the actual input/output voltage combination at your intended output current.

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

The relationship is `I_IN = (V_OUT × I_OUT) / (V_IN × efficiency)`, where efficiency is expressed as a fraction (0.90 in this example).

Even a converter with a 4 A peak switch-current limit may therefore struggle with the above load at low battery voltage, since the current also has ripple and the current limit needs margin. Battery internal resistance and wiring voltage drops make the situation worse.

> A module advertised as "2 A" is not necessarily capable of producing 2 A at its output. For example, assuming a continuous input current limit of 2 A and 85% efficiency, a converter supplied with 3 V can produce only around 0.43 A at 12 V. A 2 A peak switch-current limit can yield even less.

Check the datasheet's current ratings at your actual input and output voltages. A breakout board's coil saturation current, PCB copper area, connectors and cooling may impose additional limits. Do not rely on the current printed in a product title.

### Battery Voltage Sag

A *Boost* converter supplying a constant load increases its input current as the input voltage drops. If the input source is a battery with high internal resistance, this can cause the battery voltage to drop further, which in turn demands even more current.

This can result in repeated startup attempts, premature battery protection cutoff, unstable output voltage, or excessive heating of the battery and wiring. Test the converter at the lowest expected battery voltage with the real battery or a suitably representative power source, not just a stiff lab bench supply at nominal voltage.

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

<img src="images/boost_enable.png" width="100%" height="100%" />

A `GPIO` can directly control `EN` only if the voltage domains, leakage currents and logic thresholds are compatible. Otherwise use a suitable transistor or level-shifting circuit. And if the converter powers the microcontroller itself, a default-off arrangement needs a separate startup or latching mechanism.

> Before modifying an unknown board, disconnect all power sources, discharge the capacitors and identify the actual resistor connections with the datasheet and a multimeter. In-circuit resistance readings alone may be misleading.

### True Shutdown And Output Disconnect

This is one of the most important practical differences between a conventional *Buck* and *Boost* converter.

When a conventional *Boost* converter is disabled, the switch `S1` no longer switches, but there is still an electrical connection from `VIN` through the coil `L1` and the rectifier diode `D1` to `VOUT`:

<img src="images/boost_passthrough.png" width="100%" height="100%" />

With a 3.7 V battery and a 5 V *Boost* converter, for example, the disabled converter may still supply a voltage just below the battery voltage to the load. The load may remain partially powered, draw significant current, or behave unpredictably when supplied with this insufficient voltage.

A synchronous converter may suffer from exactly the same problem because its rectifier MOSFET has an intrinsic body diode.

#### Look For True Shutdown

Some modern regulators explicitly support *true shutdown* or *load disconnect*. They incorporate additional circuitry that interrupts the input-to-output path when disabled, or provide a control signal for an external disconnect MOSFET. For example, the `TPS61099` supports true shutdown, while the `TPS61178` provides a gate driver for an external disconnect switch.

If you are using `EN` to turn a display, sensor or LED strip completely off, look for this feature. Otherwise, add a suitable load switch or switch the converter's input power instead. A dedicated input switch must be rated for the actual (potentially high) input current and inrush current.

Also distinguish three separate features:

* **Load Disconnect:** prevents the input from continuing to supply the load while the regulator is disabled.
* **Output Discharge:** actively drains the output capacitor after shutdown, if supported. Otherwise the output may retain its voltage for a while.
* **Reverse-Current Blocking:** prevents an externally powered output from feeding energy back into the input. This is not automatically guaranteed by load disconnect.

An asynchronous *Boost* converter's ordinary rectifier diode naturally blocks the main reverse-current path from the output to the input. However, auxiliary circuitry may provide other paths, and synchronous converters can behave differently. If reverse-current blocking is important, verify it in the datasheet and on the actual board.

If the powered device shares signal lines with another device, those signal lines may also back-feed its supply through protection diodes. Switching off the converter alone may not completely remove power.

### Using `EN` For `PWM` Dimming

In some cases, the `EN` pin can also be used for `PWM` dimming of LEDs by rapidly enabling and disabling the converter. This only works well if the converter supports sufficiently fast startup and shutdown, and preferably explicitly supports `PWM` dimming.

Many general-purpose converters implement a *soft start* to gradually raise the output voltage when enabled. In addition, the output capacitor may continue supplying the load after the converter is disabled. Both effects interfere with `PWM` dimming and can cause nonlinear brightness control, flickering, or a very limited dimming range.

Unless the datasheet explicitly supports `PWM` dimming via `EN`, it is generally better to leave the converter running and use a separate MOSFET to switch appropriately current-limited LEDs, or use a dedicated LED driver with a `DIM` input.

With a conventional *Boost* converter, the pass-through voltage may even keep the LEDs partially illuminated while `EN` is low. True shutdown or a separate suitable switch may be required.

## Constant Voltage (`CV`) / Constant Current (`CC`)

Most small *Boost* boards are *constant voltage* regulators (`CV`). Their internal current limit is a protection mechanism, not necessarily a stable, user-adjustable constant-current output.

Some boards provide separate adjustments for output voltage and output current. They can operate in `CV` or `CC` mode and are useful for powering LEDs or certain charging applications.

Essentially, in `CC` mode, the converter **automatically sets the output voltage**:

* **Upper Boundary:**    
  The configured maximum regulated voltage is determined by your `CV` setting.
* **Effective Voltage:**    
  When the current starts to exceed the set `CC` threshold, the converter **automatically lowers the voltage** until the current stays at or slightly below the `CC` current that you have set, provided the converter can still regulate at that voltage.

### Short-Circuit Protection And Setting The Current Limit

Unlike a *Buck* converter, a conventional *Boost* converter cannot simply lower its output voltage all the way to zero by reducing the duty cycle. When the output voltage falls sufficiently below the input voltage, the coil and rectifier diode provide a direct current path from the input to the output:

<img src="images/boost_short.png" width="100%" height="100%" />

If you short the output, current can flow from the input through `L1` and `D1` straight into the short circuit. Even if the controller turns `S1` off completely, it cannot interrupt this path. This can destroy the diode, coil, PCB traces or the input power source, unless the design incorporates separate protection.

> **Never short the output of an unknown Boost converter to adjust its current limit.** Even an adjustable `CC` setting, a switch-current limit or a controller with thermal shutdown does not automatically protect the converter from a short circuit.

A much safer approach is to connect an electronic load (in constant-resistance mode) or a suitable power resistor:

* Set the desired output voltage with no load connected.
* Set the `CC` adjustment to its minimum current setting (verify the adjustment direction first).
* Choose a suitable load that would normally draw slightly more than the desired current at the configured `CV` voltage. Select its resistance so that, at the desired current, the voltage across it is still safely above the highest input voltage. Make sure that the resistor or electronic load can safely dissipate the power involved.
* Connect the load using a current-limited bench power supply as the input power source. If necessary, begin with a lighter load and increase the load gradually while observing output voltage and current.
* Slowly increase the current limit until the desired current flows. The output voltage drops below the configured `CV` voltage while the converter operates in `CC` mode.

The input current limit is an important additional precaution here. Even with `CC` set to its minimum, the current through the load may not fall to zero: the pass-through path can still supply current. Use a load resistance and a safe input-current limit that keep even this uncontrolled current within the ratings of the board and load. If the output voltage falls below the range in which the converter can regulate, do not interpret the resulting current as its `CC` setting. Do not exceed the continuous current rating of the converter board.

If your application requires the voltage to drop below `VIN` while limiting the output current, a conventional *Boost* converter is not appropriate without additional current-control or disconnect circuitry. A suitable *Buck-Boost* `CV/CC` converter may be a better choice.

Some modern *Boost* regulators have explicit output short-circuit protection, or control an additional series MOSFET that disconnects the load. For example, Texas Instruments provides a separate [output short-circuit protection reference design](https://www.ti.com/tool/PMP9779) for the `TPS61088`. Always verify what the complete breakout board actually implements.

### Battery Charging

A *Boost* converter with adjustable constant-current and constant-voltage settings (`CC/CV`) may be useful for supplying a charging circuit when the available source voltage is lower than the required battery charging voltage. A generic converter, however, is not a safe and full-featured lithium battery charger.

Specifically, it may lack these important functions:

* No user input protection (you manually set `CC` and `CV`, and incorrect settings may damage the battery or cause a fire).
* No temperature monitoring (charging does not stop automatically if the battery becomes too hot or too cold).
* No precharge (deeply discharged lithium cells may require a reduced initial charging current instead of the full configured `CC` current).
* No charge termination (the converter does not end charging when current tapers off during the `CV` phase).
* No reverse-current protection guaranteed for the complete board (an attached battery may feed energy back into its circuitry when the input power supply is switched off).
* No individual cell monitoring or balancing for multi-cell battery packs, unless implemented by separate circuitry.

Another important limitation is specific to the *Boost* topology: the battery being charged may initially be at a lower voltage than the converter's input. In that case, the direct input-to-output current path can bypass the converter's normal current regulation. The input must remain sufficiently below the battery voltage throughout charging, or additional protection and current control must be provided.

Use a dedicated battery charger appropriate for your battery chemistry and configuration. Do not connect a lithium battery directly to a generic `CV`-only converter, and do not rely on a converter's internal switch-current limit as a charging-current limit.

## Testing A Breakout Board

Before using an unfamiliar board in a project, a variable bench power supply and an electronic load can help determine what the converter actually delivers:

1. **Identify the regulator:** check the chip marking and datasheet, inspect the coil and capacitor ratings, and identify the `EN` and mode pin configuration.
2. **Set the output voltage:** use a current-limited power supply and a multimeter before connecting sensitive equipment. Stay within the actual board's voltage ratings.
3. **Sweep the input voltage:** slowly move through the entire expected input range, including the lowest battery voltage. Repeat at realistic loads. Also verify that the input cannot exceed the configured output voltage in your application.
4. **Increase the load:** determine the maximum *continuous* output current across the intended input range, particularly at the lowest input voltage, and monitor board temperature. Keep an eye on the input current and stay within component ratings.
5. **Measure efficiency:** measure input and output voltage and current at the board terminals under steady load. Calculate `efficiency = (V_OUT × I_OUT) / (V_IN × I_IN) × 100%`. For strongly pulsed signals, use instruments capable of measuring actual average power.
6. **Check ripple and transients:** if you have an oscilloscope, observe output voltage during startup, sudden changes in load, and especially when the load is removed. Use a short probe ground connection; a long ground clip can introduce misleading ringing.
7. **Check low-power states:** measure no-load and shutdown currents, verify that `EN` behaves as intended, and test for unwanted voltage or current at the disabled output using a safe representative load.

> If using an earth-referenced oscilloscope, connect the probe ground only to a node that can safely be tied to protective earth. Do not clip it to a switching node. High-voltage *Boost* converters can produce dangerous voltages even from a low-voltage battery. Use appropriately rated equipment, avoid exposed live connections, and discharge and verify output capacitors before touching the board.

Pay particular attention to *startup*: a converter that can sustain a given load may still fail to start into that load, especially if the load has large capacitors or significant inrush current. Check startup at the lowest expected battery voltage, rather than only testing whether the converter remains operating when input voltage is gradually reduced.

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

## Further Thoughts

### Fixed-Frequency Vs. Variable-Frequency Operation

Many converters operate at a fixed switching frequency when supplying a significant load. At low loads, they may skip individual switching cycles or reduce the switching frequency to save energy. This is particularly useful for battery-powered devices that spend most of their time sleeping.

Variable-frequency operation can introduce additional low-frequency ripple or audible noise. Fixed-frequency operation can make it easier to filter unwanted electrical noise (`EMI`), which can matter for audio circuits, sensitive analog measurements, and radio receivers. If the controller exposes a mode pin, try both modes in your actual project.

### Inductor Saturation

The coil on a breakout board can be a limiting factor, even if the regulator IC itself is rated for considerably higher currents. An inductor can only sustain a certain magnetic flux before its core starts to saturate. At this point, its inductance drops and the current can rise very rapidly.

A small inexpensive coil may therefore cause a converter to lose efficiency, overheat, or hit its internal current limit long before reaching the advertised output power. Check the inductor's saturation current and thermal current rating when available. In a conventional *Boost* converter, the average inductor current is approximately the input current. The peak current is higher because of ripple, and both can be substantially higher than the output current.

### Forced `PWM` And Reverse Current

Some synchronous converters can be configured to operate in *forced `PWM`* mode. In this mode, the controller may continue switching even when the load draws very little current. Depending on the controller, the current through the coil can temporarily become negative.

This can be useful for keeping the switching frequency predictable, but it can increase power consumption and, in some designs, transfer energy back to the input. This is especially important if the input is a battery or a power supply that cannot safely absorb reverse current. This matters when an external device can also supply voltage to the output. Check whether the regulator supports reverse-current blocking, especially if multiple power sources are connected to the same circuit.

### Minimum Load

Some converters require a minimum load to maintain their specified output voltage. Others may produce more ripple or behave differently when there is almost no load. This is particularly relevant when powering microcontrollers that switch between active and deep-sleep states.

Test the output both with a realistic load and with the device asleep. A permanent load resistor may help certain converters operate correctly, but it also wastes energy and is generally undesirable in battery-powered projects.

### Peak Vs. Continuous Output Power

A breakout board advertised as a 100 W converter may only be able to deliver this power briefly, at favorable input and output voltages, or with additional cooling. The maximum continuous power can be considerably lower.

When comparing boards, check their temperatures and output voltage under the intended load after they have warmed up. Also test short load peaks separately: a device may draw much more current during startup, radio transmission, or motor acceleration than it does on average.

### Battery Protection Vs. Converter `UVLO`

A converter's undervoltage lockout (`UVLO`) is designed to stop the converter from operating below its specified input voltage. It is not necessarily designed to protect the battery.

For example, a converter capable of operating down to 1.8 V may continue discharging a Li-ion cell well beyond its recommended cutoff voltage. Use an appropriate battery protection circuit or a dedicated low-voltage cutoff rather than relying solely on the converter. If the cutoff automatically restarts the converter, make sure that the battery voltage recovering after shutdown does not cause repeated restart cycles.

### Input And Output Capacitors And Wiring

The input current of a conventional *Boost* converter is relatively smooth in continuous conduction mode (`CCM`), but it can be very high. An input capacitor close to the regulator still matters: long wires, battery internal resistance, and rapidly changing currents can produce unwanted voltage drops, ringing and transients.

Unlike a *Buck* converter, the *Boost* converter delivers energy to the output in pulses through the rectifier. The output capacitor must supply the entire load current during the on phase of `S1`. Its capacitance, voltage rating, equivalent series resistance (`ESR`) and ripple-current capability can have a substantial effect on output ripple and reliability.

Use the capacitors recommended by the manufacturer, keep the power connections short, and allow adequate voltage margin. Adding arbitrarily large capacitors is not always the solution: inrush current, cable inductance and regulator stability can also matter.

### Input Inrush Current

In a conventional *Boost* converter, the direct path from `VIN` through `L1` and `D1` can charge the output capacitor as soon as the battery is connected, even before the controller starts switching. The controller's soft-start feature may not limit this initial current surge.

This can trip battery protection, damage a switch, or cause sparks when connecting a battery. If your application uses large output capacitors, consider a converter with controlled output disconnect and startup, or suitable external inrush-current limiting.

### Output Voltage Overshoot And Open Loads

When a *Boost* converter supplies a heavy load, the coil stores a considerable amount of energy. If you suddenly disconnect the load, some of this energy may still be transferred to the output capacitor before the controller has reacted. This can produce a brief voltage overshoot.

This is particularly important with constant-current LED drivers. When an LED string is disconnected or fails open, the driver may try to raise its output voltage in an attempt to reach the configured current. Always check that it has a safe maximum output voltage or explicit open-load protection. With a `CV/CC` board, set a sensible `CV` limit before connecting the LEDs.

### Electrical Noise And Sensitive Loads

The switching node `SW` carries fast voltage transitions, making it a potential source of electrical noise. Keep it away from antenna traces, analog inputs and sensor wiring. If you are designing your own board, follow the manufacturer's recommended layout, especially for the high-current switching loop, rectifier, output capacitor and feedback network.

An additional filter or a low-noise linear regulator after the converter can be useful for particularly sensitive analog circuitry. Check that the added circuitry remains stable and has sufficient voltage headroom.

## Further Reading

* [Texas Instruments: Choosing the Right Power Supply Topology](https://www.ti.com/document-viewer/lit/html/SLVAFJ4)
* [Texas Instruments: Buck, Boost and Buck-Boost Topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
* [Texas Instruments: Working with Boost Converters](https://www.ti.com/lit/an/snva731/snva731.pdf)
* [Texas Instruments: `TPS61088` synchronous boost regulator](https://www.ti.com/product/TPS61088)
* [Texas Instruments: `TPS61099` ultra-low-power boost regulator with true shutdown](https://www.ti.com/product/TPS61099)
* [Texas Instruments: `TPS61022` low-input-voltage boost regulator](https://www.ti.com/product/TPS61022)
* [Texas Instruments: Output Short-Circuit Protection Reference Design](https://www.ti.com/tool/PMP9779)
* [Analog Devices: `LTC3122` boost regulator with output disconnect](https://www.analog.com/en/products/ltc3122.html)
* [Related article: *Buck* Converters](../buck)
* [Related article: *Buck-Boost* Converters](../buck-boost)

> Tags: Boost, Voltage, Regulator, Constant Voltage, Constant Current, CV, CC, DC-DC, Step-Up, Synchronous, EN, True Shutdown, Load Disconnect, Quiescent Current

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/boost?295625111804254647) - created 2025-11-03 - last edited 2026-12-15
