<img src="/assets/images/power.jpg" width="80%" height="80%" />

# Buck Converters

> Producing a Fixed Lower DC Voltage from a Variable Higher Input Voltage, and Optionally Limit Current

A resistor can easily lower a DC voltage (i.e. in a voltage divider), and for low currents and small voltage differences, this is a good approach. It has two drawbacks, though:

* **Heat:**    
  Excess electrical energy is converted to heat and lost.
* **No Fixed Voltage:**    
  Resulting voltage depends on the actual current drawn.

A **linear voltage regulator** solves the second problem by adjusting its internal resistance to maintain a **fixed** output voltage, but it still dissipates excess energy as heat and is unsuitable for higher currents and/or large voltage differences.

A **buck** converter is an **efficient** way of lowering DC voltage because it doesn't waste excess energy, produces fixed output voltages and much less heat.
It is also called a **Step-Down Converter**.

## Overview
*Buck* converters are used in scenarios where...

* ...you have a high voltage difference between input and output
* ...you need low conversion losses
* ...you deal with high(er) currents
* ...you want to control the output voltage based on current (to keep current constant)

This translates into these real-world use-cases:

* **Powering Microcontrollers:**   
  Produce fixed 3.3 V or 5 V from a 12 V or 24 V power supply, or from a battery pack (*high voltage difference*).
* **Battery-Powered Devices:**      
  Make full use of battery energy (*high conversion efficiency*)
* **Lab Bench Power Supplies:**    
  Generate adjustable output voltages from an inexpensive fixed-voltage power supply (*high currents*).
* **LEDs:**     
  use a *Buck* converter with constant-current (CC) limit to supply high-power LEDs (*automatic voltage regulation based on current*)

### LDOs versus Buck

A *Buck* converter can be substantially more efficient than a lossy linear voltage regulator, provided you need substantial currents and/or have a significant voltage difference. But a *Buck* is not a catch-all and certainly not always superior.

Depending on the use case, an LDO (Low-Dropout Regulator), simple linear voltage regulator, or just a simple resistor may be more effective.

#### Scenario #1

Assume you need 5 V at 1 A from a 12 V source:

* A linear regulator dissipates 7 W as heat.
* A *Buck* converter operating at 90% efficiency dissipates just 0.56 W.

The higher efficiency of a *Buck* is not for free: 

* *Switching noise* and *voltage ripple* may require additional filtering, especially with sensitive loads.
* More space and more components than a simple and tiny *LDO* chip.

Still, the benefits in this scenario outweigh the disadvantages.

#### Scenario #2

With lower currents and/or lower voltage differences, this easily slides into edge cases: assume you need 3.3 V at 300 mA from a 5 V USB supply for a microcontroller board:

* A linear regulator dissipates 0.51 W as heat.
* A *Buck* converter operating at 90% efficiency dissipates just 0.11 W.

While the *Buck* converter seems still more efficient on paper, the difference in power loss is now just 0.4 W. On the cost side:

* Converter itself may now consume considerably more current than an ultra-low-power linear regulator.   
* Tiny remaining efficiency advantage no longer justifies cost, complexity, space, switching noise, and voltage ripple anymore.

Since many microcontrollers often spend most of their time in deep sleep states with much less power consumption, the absolute energy savings become even smaller, and an ultra-low-power linear regulator **may actually consume less energy overall** than a *Buck*.

#### Conclusion

* For small currents and/or small voltage differences, always include LDOs or even a simple resistor into your options. 

  Simple resistors are **suitable for a sufficiently predictable constant load current only**, i.e. an LED. A microcontroller with relatively high variable load - drawing several hundred milliamps during operation and just a few microamps in sleep mode - is a particularly unsuitable candidate and always requires at least a linear voltage regulator.

* Once currents start to raise above a few hundred mA, or once your input voltage is considerably higher than your target voltage, a *Buck* becomes an increasingly sensible choice.


### Other Regulator Types
While *Buck* converters can only *lower* the input voltage, there are also *Boost* converters (*raise* the voltage) and *Buck-Boost* (do both). They all work fundamentally the same. 

Which of these you need depends entirely on the kind of voltage conversion you need:

| Input Voltage | Output Voltage | Appropriate Converter | Voltage |
| --- | --- | --- | --- |
| 12 V | 5 V | *Buck* | lowering |
| 6.0–8.4 V (`2S` Li-ion) | 3.3 V | *Buck* | lowering |
| 3.0–4.2 V (`1S` Li-ion) | 3.3 V | *Buck-Boost* | lowering and raising |
| 3.0–4.2 V (`1S` Li-ion) | 5 V | *Boost* | raising |
| 5 V | 3.3 V, low current | *Buck* or linear regulator | lowering |



## How Buck Works


A *Buck* converter uses a high-frequency switch that turns the input voltage on and off in rapid succession. This is the *switching frequency* (which is why these converters are also called *switching power supplies*). 

Depending on the controller, the switching frequency can range from tens of kilohertz to several megahertz.

### Buck is not PWM

If the converter would simply switch the output on and off at high frequency, this would be `PWM` (pulse-width modulation): you would get a mix of *full input voltage* and *zero*. This technique is used for *dimming* and *controlling motors* but **`PWM` does not lower the voltage**.

This is important to understand because it is a common misconception: turning on and off a voltage in rapid succession lowers the voltage **on average** but still keeps the spikes with full input voltage. This would still destroy voltage-sensitive components such as microcontrollers or LEDs.

What's needed on top is a mechanism to equal out the pulses, so you get a relatively constant voltage and not a series of full-voltage pulses. 

In its most primitive form, this could be a big capacitor, but since it would tend to charge towards the peak voltage and could cause excessive charging currents, it would still not work.

Instead, a conventional *Buck* converter adds a *coil* (inductor), a *diode*, and a *capacitor* to temporarily store part of the energy that the input provides. Here is a circuit diagram showing the fundamental components:

<img src="images/buck.png" width="100%" height="100%" />

The high-frequency switch `S1` is typically a MOSFET. 

The controller and input bypass capacitor are omitted so you can focus on the basic operating principle.

### Phase 1: "Borrowing Energy"

Let's first look at the *Buck* converter when its high-frequency switch `S1` is turned *on*:

<img src="images/buck_on.png" width="100%" height="100%" />

Current flows from the input through the coil `L1` to the load. The diode `D1` blocks.

A coil opposes a change in current. As the current increases, the coil builds up a magnetic field and develops a voltage across its terminals. Part of the input voltage now appears across the coil, rather than across the load.

Unlike a resistor, though, an ideal coil does not dissipate this energy. Instead, it "invests" the energy in a magnetic field. Magnetic fields can store energy and give it back later. In contrast, the heat dissipated by a resistor is lost and cannot be given back later.


### Phase 2: Running From Borrowed Energy Only

In the second half of the operation, the *off* phase, the input voltage source is temporarily disconnected by `S1`. It does not supply energy to the output anymore at this point:

<img src="images/buck_off.png" width="100%" height="100%" />

Instead, the magnetic field starts to collapse, and the coil returns some of the energy it previously stored: Now the coil acts as an energy source and keeps the current flowing in the same direction through the load.

Of course, current can only flow when there is a closed circuit. Since the input source is disconnected, the *freewheeling diode* `D1` now provides a return path from `GND` to the switching node `SW`.

### Borrow, Return, And Repeat...

When `S1` turns on again, the process repeats. In continuous conduction mode (`CCM`), the coil current never drops to zero. At light loads, the current may fall to zero before the next cycle starts (*discontinuous conduction mode*, `DCM`). Both are normal ways for a converter to operate.

The output capacitor `COUT` absorbs the difference between the changing inductor current and the current required by the load. It helps smooth the output voltage, which would otherwise have considerably more ripple.

> A *Buck* converter works almost as if you'd repeatedly borrow energy from the input and temporarily store it in a tiny, very fast-charging battery. When the input is switched off, the stored energy helps keep the load running. In a *Buck* converter, the coil and its magnetic field take on this role.

### Regulating The Output Voltage: Duty Cycle

The effective output voltage produced by a *Buck* is determined by the fraction of time the switch is on. This is also called *duty cycle*. For an ideal converter in continuous conduction mode:

`VOUT = VIN × duty cycle`

With a 12 V input and a 5 V output, the ideal duty cycle is approximately 42%. The switch is on for 42% of each cycle and off for the remaining 58%.

<img src="images/buck_waveforms.png" width="100%" height="100%" />

The actual controller continually adjusts the switching pattern to compensate for changes in input voltage, load, and losses. At light loads it may also skip entire switching cycles.

### Switching Frequency And Component Size

The higher the switching frequency, the shorter the individual on and off phases. This often allows smaller inductors and capacitors to be used while keeping current and voltage ripple within acceptable limits.

At the same time, each switching transition consumes some energy. Higher switching frequencies can therefore decrease efficiency. The best frequency is a compromise between component size, efficiency, ripple, and electrical noise.

## Different Topologies

In DIY electronics, two basic *Buck* converter implementations dominate: **asynchronous** (one controlled switch and one diode) and **synchronous** (two controlled switches). Both produce a positive output voltage and normally share a common ground with their input.

| Topology | MOSFETs | Diodes | Inductors | Control Complexity |
| --- | --- | --- | --- | --- |
| Asynchronous | 1 | 1 | 1 | Low |
| Synchronous | 2 | 0* | 1 | Medium |

*\* No separate freewheeling diode is required; the MOSFETs have intrinsic body diodes. Older asynchronous designs may use a bipolar transistor rather than a MOSFET.*

| Topology | Size | Cost | Efficiency | Controllers | Switching Frequency | DIY Relevance |
| --- | --- | --- | --- | --- | --- | --- |
| **Asynchronous** | ⭐ - ⭐⭐⭐ | ⭐⭐⭐ | ⭐ - ⭐⭐ | `LM2596`, `XL4015`, `MP1584` | ⭐ - ⭐⭐⭐ | ⭐⭐⭐ |
| **Synchronous** | ⭐⭐⭐ | ⭐⭐ - ⭐⭐⭐ | ⭐⭐ - ⭐⭐⭐ | `MP2315`, `LMR51430`, `TPS62160` | ⭐⭐ - ⭐⭐⭐ | ⭐⭐⭐ |

This is what the stars mean:

* **Size:** ⭐ Bulky – ⭐⭐⭐ Compact
* **Cost:** ⭐ Expensive – ⭐⭐⭐ Inexpensive
* **Efficiency:** ⭐ Low – ⭐⭐⭐ High
* **Switching Frequency:** ⭐ Low (<200 kHz), ⭐⭐ Medium (200 kHz–1 MHz), ⭐⭐⭐ High (>1 MHz)
* **DIY:** ⭐ Rare – ⭐⭐⭐ Common

> Switching frequency depends on the individual controller rather than on the topology alone.

### Risks At Very Low Load Currents

Since the controller cannot arbitrarily shorten its switching pulses, each pulse may transfer more energy than the load actually consumes. 

Unless the controller can **skip switching cycles** or otherwise compensate, excess energy accumulates in the output capacitor, causing the output voltage to **rise above the configured voltage (*overvoltage*)**. 

Voltage overshoot can also occur when the load suddenly decreases: Imagine you are using a *Buck* converter to power your microcontroller from 12 V car voltage. When a microcontroller enters sleep mode and its current decreases, an **unsuitable buck converter** may produce a voltage overshoot, killing the microcontroller.

#### Careful with Super Cheap Asynchronous Converters
Voltage overshoot at low loads is particularly relevant to **simpler asynchronous converters**: their rectifier diode prevents reverse current flow, so they cannot actively remove excess energy from the output. 

Synchronous converters can typically overcome this limitation if their controller permits reverse inductor current. However, neither topology is inherently immune to voltage overshoot.

* Before connecting sensitive electronics, verify that the converter maintains a stable output voltage both with no load and during sudden load changes, preferably using an oscilloscope.    
* If the converter requires a minimum load, an additional resistor (*dummy load*) across its output can help maintain regulation, albeit at the expense of permanently wasting some energy.

## Asynchronous = Simple And Inexpensive

When you look again at the basic *Buck* circuit discussed above, it represents a simple *asynchronous* (or *non-synchronous*) converter: Only `S1` needs to be actively controlled. The freewheeling diode `D1` automatically conducts whenever the magnetic field collapses and current flows in the conductive direction of the diode.

There are many inexpensive regulators for this kind of topology, such as the `LM2596` (150 kHz) or `XL4015` (180 kHz). More modern and compact high-frequency asynchronous designs exist, too, such as the `MP1584`.

The general drawback in this design is the freewheeling diode: A Schottky diode with a forward voltage of 0.4 V dissipates 0.8 W while conducting 2 A. It conducts during the off phase, so the lower the duty cycle, the longer the diode conducts. This can be particularly inefficient when converting a high input voltage to a low output voltage.



## Synchronous = Small And More Efficient

Modern *synchronous* converters replace the freewheeling diode with a **second MOSFET** (`S2`):

<img src="images/buck_synchronous.png" width="100%" height="100%" />

This is called **synchronous rectification** because the MOSFET that replaces the diode is actively switched on and off in synchrony with the main switching MOSFET `S1`.

The controller must precisely coordinate both switches and insert a short *dead time* to prevent them from conducting simultaneously (which would short the input to ground, a condition called *shoot-through*). The intrinsic body diode provides a temporary current path during dead time.

So a **synchronous** design requires a more sophisticated controller, but the reward is substantially lower conduction losses: At 2 A, a MOSFET with an on-resistance of 20 mΩ dissipates just 0.08 W while conducting, compared to 0.8 W for the diode in the previous example. 

This has a number of substantial advantages:

| Advantage | Description |
| --- | --- |
| Higher Efficiency | Low MOSFET conduction losses, particularly at high currents and low output voltages. |
| Less Heat | Lower losses reduce cooling requirements. |
| Higher Power Density | More output power can fit onto a smaller board. |
| Compact Components | Many modern controller ICs integrate both MOSFETs and support high switching frequencies. |
| Battery Life | Modern regulators often combine synchronous rectification with low-power operating modes. |

On the contrary, the simpler asynchronous designs may be a bit cheaper, and synchronous switching introduces additional gate-drive and switching losses, so for very light loads, look at the controller's actual **low-power behavior** rather than choosing a converter solely because it is synchronous.



## Multiphase Converters And Power Modules

Multiphase *Buck* converters combine multiple synchronized switching stages, each with its own inductor, to share high load currents and reduce ripple. These are commonly used to power CPUs and other high-current electronics, but are less relevant for ordinary DIY power supplies.

A *power module*, in contrast, is a packaging concept rather than a separate topology. Some regulators already integrate the coil along with the controller and MOSFETs. They simplify circuit design and can be very compact, but usually cost more than an equivalent discrete design.

## Optimizing Efficiency


Even a switching converter is not lossless. The main sources of loss are:

* **Conduction Losses:** MOSFETs and coil windings have electrical resistance, and rectifier diodes introduce a forward voltage drop. Resistive losses rise with the square of the current.
* **Switching Losses:** each time a MOSFET changes state, energy is consumed by its gate drive and during switching transitions. Higher switching frequencies can increase these losses.
* **Magnetic Losses:** the magnetic core of the coil dissipates some energy through hysteresis and eddy currents.
* **Control Circuitry:** the regulator itself needs power, even if the attached device needs very little.

### Efficiency Is Not A Single Number

Manufacturers often advertise *up to 95% efficiency* (or more). This is a peak value measured under particular conditions and tells you little about how the converter behaves in your actual project.

Compare efficiency at the intended input voltage, output voltage and load. A converter that is very efficient at 1 A may be a poor choice for a microcontroller that spends most of its time in deep sleep.

For example, a 5 V device drawing 1 A receives 5 W:

| Efficiency | Input Power | Power Lost As Heat |
| --- | --- | --- |
| 95% | 5.26 W | 0.26 W |
| 90% | 5.56 W | 0.56 W |
| 80% | 6.25 W | 1.25 W |

On a tiny breakout board, a difference of even one watt can be quite significant.

## Choosing A Buck Converter

Ready-to-use converter boards can be deceptively similar. Two boards using the same regulator chip may behave very differently, depending on their coil, capacitors, thermal design, voltage configuration and how the manufacturer has wired the control pins.

### Input And Output Voltage Range

Always check the *operating* voltage range in the datasheet, not just the absolute maximum ratings or the voltage range printed on the seller's page.

* **Minimum Input Voltage:** the converter needs a certain input voltage to start and operate. In addition, the input must be sufficiently higher than the desired output voltage to maintain regulation.
* **Maximum Input Voltage:** allow margin for a fully charged battery, supply tolerances and transient voltage spikes. Check the ratings of the board's capacitors, too.
* **Output Voltage:** not every converter supports arbitrary output voltages. Many boards are fixed at 3.3 V or 5 V, while others use a feedback resistor network or potentiometer.
* **Undervoltage Lockout (`UVLO`):** protects the converter from operating below its specified range. Its threshold may be much too low to protect a Li-ion battery from over-discharge. Use appropriate battery protection or a dedicated low-voltage cutoff.

### Dropout And Maximum Duty Cycle

A *Buck* converter cannot necessarily produce 5 V from a 5.5 V input. It may require additional voltage headroom to compensate for losses and for its controller's maximum duty cycle.

For example, a converter limited to a duty cycle of 90% needs at least 5.56 V (ideally) to produce 5 V. Real losses increase the required voltage further.

Some modern synchronous converters support *100% duty cycle*: the high-side MOSFET remains on when the input approaches the desired output voltage. The output then follows the input, minus the voltage drop across the MOSFET and coil. This makes such regulators particularly useful for battery-powered devices, but they still cannot raise the voltage.

If the load needs an absolutely stable 3.3 V even after the battery voltage falls below it, a [*Buck-Boost* converter](../buck-boost) is the appropriate choice.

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

Unlike a *Boost* converter, a *Buck* converter typically draws less average current from the input than it supplies to the load. This is possible because energy is conserved, not current. The inductor, however, carries the output current on average in steady-state operation, and its peak current is higher due to ripple.

For example, assume you want to supply a 5 V load drawing 2 A and the converter is 90% efficient:

| Input Voltage | Output Power | Approx. Average Input Current |
| --- | --- | --- |
| 6 V | 10 W | 1.85 A |
| 12 V | 10 W | 0.93 A |
| 24 V | 10 W | 0.46 A |

The relationship is `I_IN = (V_OUT × I_OUT) / (V_IN × efficiency)`, where efficiency is expressed as a fraction (0.90 in this example).

Despite drawing less than 1 A from a 12 V source, the coil and switching components must still handle the 2 A output current plus appropriate margin for ripple. A 3 A current limit therefore does not necessarily mean that the board can continuously supply 3 A to the load.

Check the datasheet's current ratings at your actual input and output voltages. A breakout board's coil saturation current, PCB copper area, connectors and cooling may impose additional limits. Do not rely on the current printed in a product title.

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

<img src="images/buck_enable.png" width="100%" height="100%" />

A `GPIO` can directly control `EN` only if the voltage domains, leakage currents and logic thresholds are compatible. Otherwise use a suitable transistor or level-shifting circuit. And if the converter powers the microcontroller itself, a default-off arrangement needs a separate startup or latching mechanism.

> Before modifying an unknown board, disconnect all power sources, discharge the capacitors and identify the actual resistor connections with the datasheet and a multimeter. In-circuit resistance readings alone may be misleading.

### True Shutdown And Output Disconnect

A conventional *Buck* converter has a high-side switch between input and output, so disabling the converter normally interrupts the regular input-to-output current path. However, that does not necessarily mean that the output immediately drops to zero or that no reverse current can flow.

Also distinguish three separate features:

* **Load Disconnect:** prevents the input from continuing to supply the load while the regulator is disabled.
* **Output Discharge:** actively drains the output capacitor after shutdown, if supported. Otherwise the output may retain its voltage for a while.
* **Reverse-Current Blocking:** prevents an externally powered output from feeding energy back into the input. This is not automatically guaranteed by load disconnect; a high-side MOSFET's body diode may provide a reverse path.

If the powered device shares signal lines with another device, those signal lines may also back-feed its supply through protection diodes. Switching off the converter alone may not completely remove power.

### Using `EN` For `PWM` Dimming

In some cases, the `EN` pin can also be used for `PWM` dimming of LEDs by rapidly enabling and disabling the converter. This only works well if the converter supports sufficiently fast startup and shutdown, and preferably explicitly supports `PWM` dimming.

Many general-purpose converters implement a *soft start* to gradually raise the output voltage when enabled. In addition, the output capacitor may continue supplying the load after the converter is disabled. Both effects interfere with `PWM` dimming and can cause nonlinear brightness control, flickering, or a very limited dimming range.

Unless the datasheet explicitly supports `PWM` dimming via `EN`, it is generally better to leave the converter running and use a separate MOSFET to switch appropriately current-limited LEDs, or use a dedicated LED driver with a `DIM` input.

## Constant Voltage (`CV`) / Constant Current (`CC`)

Most small *Buck* boards are *constant voltage* regulators (CV). Their internal current limit is a protection mechanism, not necessarily a stable, user-adjustable constant-current output.

Some boards provide separate adjustments for output voltage and output current. They can operate in `CV` or `CC` mode and are useful for powering LEDs or certain charging applications.

Essentially, in CC mode, the converter **automatically sets the output voltage**:

* **Upper Boundary:**    
  The maximum voltage is determined by your *CV* setting
* **Effective Voltage:**    
  When the current starts to exceed the set *CC* threshold, the converter **automatically lowers the voltage** until the current stays at or slightly below the *CC* current that you have set.


### Short-Circuit Protection And Setting The Current Limit

Converters with adjustable `CC` can provide short-circuit protection by reducing the output voltage whenever the configured current limit is reached. However, not every converter can sustain a short circuit indefinitely. Some protect themselves by temporarily shutting down (*hiccup mode*) instead of delivering a continuous current.

While sellers often recommend shorting the output with an ammeter to adjust the current limit, this can destroy the converter if the current limit is initially set too high or if the board does not support sustained short circuits. The charged output capacitor can also discharge directly into the short circuit.

A much safer approach is to connect an electronic load (in constant-resistance mode) or a suitable power resistor:

* Set the desired output voltage with no load connected.
* Set the `CC` adjustment to its minimum current setting (verify the adjustment direction first).
* Connect a suitable load that would normally draw slightly more than the desired current. Make sure that the resistor or electronic load can safely dissipate the power involved.
* Slowly increase the current limit until the desired current flows. The output voltage drops below the configured `CV` voltage while the converter operates in `CC` mode.

Ideally, use a current-limited bench power supply as the input power source for additional protection during adjustment. Do not exceed the continuous current rating of the converter board.

Keep in mind that adjustable `CC` does not automatically imply short-circuit protection. Only short the output if the converter is explicitly designed to tolerate this.


### Battery Charging
A *Buck* converter with *constant current* setting (*CC/CV*) can be used to charge lithium batteries, **but it is no safe and full-featured** battery charger. Specifically, the converter falls short in a number of safety-relevant areas:

* No user input protection (you manually set *CC* and *CV*, and mistakes are not caught, so if you set the wrong parameters, the battery can cause severe damage)  
* No automatic precharge detection (deeply discharged lithium cells may require a substantially **reduced initial charging current** and would over-charge with the full configured *CC* current that healthy batteries require)
* No temperature control (overload detection in case of battery issues)
* No charge termination (converter does not end charging when current tapers off on *CV*)
* No reverse-current protection (battery may discharge through the converter when the converter is turned off but kept connected)  
* No voltage drop compensation (the voltage sensed by the converter may not be the voltage at the battery terminals, causing prolonged *CV* charging phases)

A *CV-only Buck* converter (no constant current limitation) may **never be used for battery charging.**

## Testing A Breakout Board

Before using an unfamiliar board in a project, a variable bench power supply and an electronic load can help determine what the converter actually delivers:

1. **Identify the regulator:** check the chip marking and datasheet, inspect the coil and capacitor ratings, and identify the `EN` and mode pin configuration.
2. **Set the output voltage:** use a current-limited power supply and a multimeter before connecting sensitive equipment.
3. **Sweep the input voltage:** slowly move through the entire expected input range, including the lowest input voltage and expected dropout region. Repeat at realistic loads.
4. **Increase the load:** determine the maximum *continuous* output current across the expected input voltage range and monitor board temperature. Stay within component ratings.
5. **Measure efficiency:** measure input and output voltage and current at the board terminals under steady load. Calculate `efficiency = (V_OUT × I_OUT) / (V_IN × I_IN) × 100%`. For strongly pulsed signals, use instruments capable of measuring actual average power.
6. **Check ripple and transients:** if you have an oscilloscope, observe output voltage during startup, changes in load, and operation near dropout. Use a short probe ground connection; a long ground clip can introduce misleading ringing.
7. **Check low-power states:** measure no-load and shutdown currents, verify that `EN` behaves as intended, and test for unwanted voltage or current at the disabled output using a safe representative load.

> If using an earth-referenced oscilloscope, connect the probe ground only to a node that can safely be tied to protective earth. Do not clip it to a switching node.

Pay particular attention to *startup*: a converter that can sustain a given load may still fail to start into that load, especially if the load has large capacitors or significant inrush current.

## Popular Buck Controllers

Here are some popular *Buck* controller ICs used in ready-to-use breakout boards, along with examples of modern devices worth considering for new designs. The links lead to manufacturer documentation where available.

| Regulator | Manufacturer | Type | Typical Application |
| --- | --- | --- | --- |
| [`LM2596`](https://www.ti.com/product/LM2596) | Texas Instruments | Asynchronous | Inexpensive adjustable modules, 150 kHz |
| [`XL4015`](../XL4015) | XLSEMI | Asynchronous | Larger adjustable `CV/CC` boards, 180 kHz |
| [`XL4005`](https://www.xlsemi.com/datasheet/XL4005-EN.pdf) | XLSEMI | Asynchronous | Adjustable higher-current modules, 300 kHz |
| [`LM2678`](https://www.ti.com/product/LM2678) | Texas Instruments | Asynchronous | Higher-current step-down supplies |
| [`MP1584`](https://www.monolithicpower.com/en/products/power-management/switching-converters-controllers/step-down-buck/converters/mp1584.html) | Monolithic Power Systems | Asynchronous | Compact, inexpensive high-frequency modules |
| [`MP2315`](https://www.monolithicpower.com/en/products/power-management/switching-converters-controllers/step-down-buck/converters/mp2315.html) | Monolithic Power Systems | Synchronous | Compact high-frequency modules |
| [`LMR51430`](https://www.ti.com/product/LMR51430) | Texas Instruments | Synchronous | Compact wide-input-range supplies, 500 kHz or 1.1 MHz |
| [`TPS62160`](https://www.ti.com/product/TPS62160) | Texas Instruments | Synchronous | Small low-voltage supplies with power saving and 100% duty cycle |
| [`TPS62840`](https://www.ti.com/product/TPS62840) | Texas Instruments | Synchronous | Ultra-low-power battery designs, typical quiescent current of 60 nA |

The [`XL4015` from XLSEMI](../XL4015) is a particularly common choice for DIY projects requiring adjustable voltage and current. Its nominal chip ratings do not guarantee the same continuous output current on every breakout board.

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

### Input Capacitors And Wiring

A *Buck* converter draws pulsating current at its input. The input capacitor provides much of this rapidly changing current locally, which reduces voltage fluctuations on the supply wires. Long leads and insufficient input capacitance can cause ringing and voltage spikes, especially when connecting a live power source.

Use the input capacitance recommended by the manufacturer, keep the power connections short, and allow adequate voltage margin. Adding arbitrarily large capacitors is not always the solution: inrush current, cable inductance and regulator stability can also matter.

### Electrical Noise And Sensitive Loads

The switching node `SW` carries fast voltage transitions, making it a potential source of electrical noise. Keep it away from antenna traces, analog inputs and sensor wiring. If you are designing your own board, follow the manufacturer's recommended layout, especially for the high-current switching loop and the feedback network.

An additional filter or a low-noise linear regulator after the converter can be useful for particularly sensitive analog circuitry. Check that the added circuitry remains stable and has sufficient voltage headroom.

## Further Reading

* [Texas Instruments: Choosing the Right Power Supply Topology](https://www.ti.com/document-viewer/lit/html/SLVAFJ4)
* [Texas Instruments: Buck, Boost and Buck-Boost Topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
* [Texas Instruments: `LM2596` product page and datasheet](https://www.ti.com/product/LM2596)
* [XLSEMI: `XL4015` datasheet](https://www.xlsemi.com/datasheet/XL4015-EN.pdf)
* [Texas Instruments: `TPS62840` ultra-low-power step-down converter](https://www.ti.com/product/TPS62840)
* [Related article: *Boost* Converters](../boost)
* [Related article: *Buck-Boost* Converters](../buck-boost)

> Tags: Buck, Voltage, Regulator, DC-DC, Step-Down, Synchronous, Constant Voltage, Constant Current, CV, CC, EN, True Shutdown, Quiescent Current

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/buck?517503120916263948) - created 2026-12-15 - last edited 2026-12-15
