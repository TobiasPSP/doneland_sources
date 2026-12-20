<img src="/assets/images/lightning.png" width="100%" height="100%" />

# DC-DC Converters

> Changing DC Voltage, Providing Fixed Output Voltage, and Limiting Current

Power sources like batteries, USB ports, solar panels, and AC power adapters may not match the voltage required by your project, or their voltage isn't stable.

There are a number of ways how you can lower or raise a DC voltage:


* **Resistor:**    
  Simplest; works as voltage divider according to Ohms law   
* **LDO:**   
  *Low Dropout Regulator*, can *adjust* its resistance to keep voltage fixed despite current fluctuations; other than that, a LDO works like a simple resistor and shares its limitations.   
* **Switching Converter:**    
  *Stores* rather than *dissipates* excess energy, so it can largely re-use this energy to lower or raise the voltage. Less heat is generated due to much higher conversion efficiency; suitable for higher currents and/or higher voltage differences.



## Overview


Here is a map that helps you identify the right strategy to get the voltage your project or device needs:

<img src="images/voltage_conversion_decision_tree_v2.png" width="100%" height="100%" />



### Resistor, LDO, and Switching Converter

Let's first assess what the pros and cons of the three available voltage regulation concepts are.

#### Resistor
If you need to *lower* a voltage, a simple resistor may be the easiest way. 

A resistor lowers voltage by dissipating (wasting) energy as heat. The basic principle follows *Ohms Law* which explains its limits:

* **Voltage Stability:** 
  The current flowing through a resistor directly affects the amount of voltage it drops. If you need a *fixed* voltage, a resistor requires the current to be predictably *constant*. 
  
  A resistor may be perfectly suitable for a LED that consumes constant energy. The same resistor may be grossly inappropriate for a microcontroller whose current changes dramatically between active and sleep modes.

* **Heat:**   

    A resistor eliminates excess voltage by converting it to heat. This is acceptable with *low currents* and *a low voltage difference between input and output*. 
    
    Simple resistors work fine for low-current indicator LEDs. They would produce prohibitive heat when trying to power a 3 W high-performance LED.


#### Linear Voltage Regulator
A linear regulator is a resistor "on steroids": it can *vary* the resistance, so it can balance out fluctuating currents and still maintain a fixed voltage. Other than that, a linear voltage regulator behaves just like an ordinary resistor.

Many microcontroller development boards work well with a linear voltage regulator because they need little current, and the input voltage is typically close to the desired output voltage. 

An `LDO` (***L**ow **D**rop **O**ut* regulator) is just a special type of linear regulator that can maintain regulation even when its input voltage is only slightly higher than its output voltage.

#### Switching Converter

Such a converter is actually a fairly complex electronic circuit that uses an inductor to *store* part of the input energy in a magnetic field and can later re-insert it into the output. 

Unlike resistor and linear regulator, this stored energy enables the regulator to also *raise* a voltage. Resistors and linear regulators can only *lower* it.

But there is another important advantage of *storing* rather than *wasting* energy: since the conversion is now much more efficient, it works well with higher currents and higher voltage differences where resistors or linear regulators would produce prohibitive amounts of heat.


### Real-World Examples

There is neither a "catch-all", nor are modern switching regulators always the best choice, so let's take a look at three real-world examples:

#### #1 USB Car Charger
*Goal:* Producing 5 V and 1 A (5 W) from a 12 V car battery:

| Converter | Input | Output | Efficiency | Losses (Heat) |
| --- | ---: | ---: | ---: | ---: |
| Resistor | 12 W | 5 W | 42% | 7 W |
| LDO / Linear Current Regulator | 12 W | 5 W | 42% | 7 W |
| Switching Converter (Buck) | **5.56 W** | 5 W | 90% | **0.56 W** |

*Assessment:* The switching converter produces **92% less heat** and needs **54% less power**. Resistors and linear regulators/LDOs would quickly overheat at 7 W losses.

*Solution:* **Switching Regulator**

#### #2 Powering ESP32 Microcontroller Board from USB
*Goal:* Producing 3.3V and 400 mA (1.32 W) from a 5 V USB input:

| Converter | Input | Output | Efficiency | Losses (Heat) |
| --- | ---: | ---: | ---: | ---: |
| Resistor | 2 W | 1.32 W | 66% | 0.68 W |
| LDO / Linear Current Regulator | 2 W | 1.32 W | 66% | 0.68 W |
| Switching Converter (Buck) | **1.47 W** | 1.32 W | 90% | **0.15 W** |

*Assessment:* The switching converter produces **78% less heat** and needs **27% less power**, so the switching converter provides the most efficient conversion.

*Overall* though, an LDO wins: it is much smaller, cheaper, simpler, produces no voltage ripple, and can perfectly handle and dissipate the relatively marginal 0.68 W as heat.

*Solution:* **LDO**

#### #3 Small LED Powered by a Microcontroller GPIO
*Goal:* Producing 3.0 V at 15 mA (45 mW) from a 3.3 V GPIO pin:

| Converter | Input | Output | Efficiency | Losses (Heat) |
| --- | ---: | ---: | ---: | ---: |
| Resistor | 49.5 mW | 45 mW | 91% | 4.5 mW |
| LDO / Linear Current Regulator | 49.5 mW | 45 mW | 91% | 4.5 mW |
| Switching Converter (Buck) | 50 mW | 45 mW | 90% | 5 mW |

*Assessment:* Losses are minimal due to the small current, and the current is predictable and constant.

*Solution:* **Resistor**


## How Switching Converters Work

A simple switching converter contains a high-frequency switch (usually a MOSFET), a coil (inductor), a rectifier diode, and capacitors. This simple design is often called *One-Switch* or *Asynchronous* Converter.

A controller turns the switch on and off in rapid succession:
  * When the switch is *on*, a coil temporarily stores energy in its magnetic field.   
  * When the switch is *off*, it returns the energy through the diode as part of the switching cycle. 

Capacitors smooth the voltage at the input and output, and a feedback circuit continually adjusts the switching pattern (*duty cycle*) to maintain the desired voltage or current.

<img src="images/converter_principle.png" width="100%" height="100%" />

Depending on how the components are interconnected (the *topology* or *circuit design*), this technique can *lower* voltage, *raise* voltage, or *do both*. 

### Asynchronous And Synchronous Converters

In inexpensive simple converters like the one just outlined, a **diode** automatically conducts when the controller turns off the main switch. This is called *asynchronous* (or *non-synchronous*) operation:

* **Harvest:**   
  Switch is **on**, part of the input energy is stored in the inductors' magnetic field
* **Return:**   
  Switch is **off**, stored energy of collapsing magnetic field is returned into the circuit by the diode. 

Modern *synchronous* converters replace the diode with an actively controlled MOSFET, a *second switch*. Since the controller now switches the second MOSFET in synchrony with the first MOSFET, this concept is called *synchronous*.

Replacing the diode by another MOSFET makes this converter much more efficient: the additional MOSFET has a much lower voltage drop than the diode, particularly at high currents. 

### Switching Frequency And Size

The converter can switch at any frequency, however the lower the frequency, the more energy needs to be stored in the inductors' magnetic field. Likewise, the higher the frequency, the more switching cycles there are per second, and less energy needs to be stored *per cycle*. 

The most direct consequence of switching frequency is **size**: the higher the switching frequency, the **smaller** the capacitors and inductors need to be. Likewise, at the *same size*, a higher-frequency switching converter is more powerful.

There are also more subtle consequences:

* **Efficiency:**   
  Moving energy in and out of magnetic fields during a switching cycle causes inherent losses: higher switching frequencies can potentially hurt the overall converter efficiency.   
* **Coil Whine:**   
  Very **low frequencies** below roughly 25 kHz may cause an *audible high pitch sound*. This is a classic tradeoff: by allowing the converter to lower the switching frequency into audible ranges, it can be especially efficient at light loads.
* **RMI (Radio Interference):**   
  Very **high frequencies** may cause unwanted radio emissions and may require appropriate filtering and shielding. That's why high frequency converters produced by untrusted sources with potentially flawed circuit designs may be more susceptible to RMI risks.


## Galvanic Isolation

Most inexpensive DIY switching converter modules are *non-isolated*: their input and output are electrically connected, often sharing `GND`. 

This is of **immense practical importance**, especially for beginners: you typically **cannot connect such converters in series**, and if you do, you may produce catastrophic short circuits.

Since the reason for this isn't obvious, a practical example may help understand the risks better:

### Catastophic Real-World Scenario

Assume you have a 3S LiIon battery with three cells connected in series. 

Charging it from a 5V USB source would normally require a relatively expensive specialized 3S charger module. So why not use **three inexpensive 1S `TP4056` charger modules** instead, and use one module per cell?

If you do, you run into the *isolation* issue and may cause a catastrophic short circuit:

Such charger boards are also switching converters - they lower the 5 V USB input voltage to the actual LiIon charging voltage. Since they are **not isolated**, they all **share `GND`**. 

Since your 3S battery connects its three cells **in series**, you would essentially connect the positive output of one charger module to `GND` of the next, and since that `GND` is electrically identical to the `GND` of the first module, you'd essentially connect both `+` and `-` of the first charger output. 

**You are short-circuiting module #1 through module #2.**

Isolation is the key: The concept *would* work if `GND` of your charger modules weren't shared but **isolated**:

* If you rip the battery apart and disconnect the three cells from one another, you could happily charge them individually with the three 1S charger modules
* If you powered each charger module from its own USB power supply, you could even charge the intact battery because now, the transformer in each of the separate USB power supplies would galvanically isolate.

So as long as each charger module is electrically isolated from the others, all works fine. If you want to *combine* multiple converters, like in the scenario here, the safest and most resilient way is to **make the converter itself *galvanically isolated*** because then it wouldn't matter *how* you power and connect it. 

An isolated DC-DC converter transfers energy across an isolation barrier, often using a transformer or coupled windings. Isolated *Flyback* converters are one common example. 

> [!NOTE]
> **Galvanically isolated** converters do not play an important role in DIY: they are more expensive, and for most DIY projects, a single converter is enough, so isolation isn't required. The opposite is true: occasionally DIY projects fail spectacularly when users try to combine multiple converters (i.e. chargers) in the same project, not considering that they are **not galvanically isolated**.

## Voltage, Current, And Power

Any voltage converter keeps the energy (power) constant: when voltage increases, current decreases - and vice versa.

<img src="images/voltage_current_power.png" width="100%" height="100%" />

This seems trivial, but it can have unexpected consequences with *Boost* converters. L


### Why it Matters

Since energy stays constant, the higher a voltage difference is that your converter bridges, the higher is the current difference. This can lead to unpleasant surprises with *Boost* converters as people tend to focus on the converter *output* - and ignoring what the *input* does.

Let's say your project needs 12 V at 3 A which is a manageable 36 W. If you decided to power this with a single LiIon battery and use a boost converter, the voltage difference would be fairly high: 3.0 - 4.2 V input to 12 V output.

Since energy stays constant, the LiIon cell would need to supply the same 36 W that the output side consumes - adding conversion losses, it may rise to roughly 40-45 W.

With a fully charged battery, 45 W at 4.2 V already require hefty **10.7 A**. And when the battery is almost discharged, and its voltage has dropped, currents rise even more: at 3.0 V, the battery needs to supply **15 A**.

The relationship is `I_IN = (V_OUT × I_OUT) / (V_IN × efficiency)`, using efficiency as a fraction (0.90 in this example).

The input current `I_IN` can often raise to significant levels that require thick cables, a fuse, and above all a LiIon cell that can actually *continuously* deliver this kind of current without catching fire.

## Efficiency - Not A Single Number

With switching converters, you often see sales pitches like *"Up to 95% converter efficiency"*, but efficiency is not a single number or percentage. Sales claims often refer to *peaks* or focus on best circumstances. 

Actual efficiency depends on input voltage, output voltage, load, and operating mode. In some scenarios like low power demands, the converter's own current consumption may be much more relevant than its peak conversion efficiency. 

Look for:

* Low *quiescent current* (`Iq`)
* Suitable light-load operating modes (`PFM`, pulse skipping, or similar techniques). 

BTW, a permanently lit indicator LED on a breakout board can easily consume more current than a modern converter IC.

## Constant Voltage (CV) / Constant Current (CC)

Classic DC-DC converters are used to supply electronic devices with a *steady voltage* so they are *constant-voltage* (`CV`). 

Some converter circuits include feedback loops that can *automatically regulate* the voltage based on current: once the current exceeds a set threshold, the converter *reduces the voltage* to reduce the current and keep a *steady current*: the converter is in *constant-current* (`CC`) mode.


<img src="images/cv_cc.png" width="100%" height="100%" />

* **CV Mode:** The output remains at the configured voltage while current is below the configured limit.
* **CC Mode:** Once the load would draw more than the configured current, the converter lowers its output voltage to maintain that current.

A classic beginners' misconception is that *both* voltage *and* current are constant. That's technically not possible. When running in `CC` mode, the voltage is *capped* at the `CV` level but can also be much lower, depending on current.

### Setting The Current Limit

Not all switching converters support `CC`. Some are `CV` only. If a board supports `CV` and `CC`, it typically has two potentiometers, one to set the theshold for each mode.

While setting the `CV` threshold is easy - simply turn the potentiometer and look at a connected voltmeter - this is not necessarily the case for `CC`. 

**Do not** blindly **short the output** with an ammeter to set the `CC` threshold: Not every board tolerates a short circuit, and the charged output capacitor can discharge directly through the ammeter, regardless of the controller's current limit. You may also damage your ammeter which is often rated for only relatively short periods of high currents.

Here are the best practices:

1. Power the converter from a current-limited input power supply so in case settings are wrong or the converter cannot handle the load, no excessive currents flow.
2. Set the desired output voltage on the converter first, using its `CV`` potentiometer
3. Reduce the converter current limit to its minimum (verify the adjustment direction of the `CC` potentiometer).
4. Connect a load through an ammeter, ideally drawing only slightly more than the desired current at the configured voltage. 
    * a suitable power resistor.
   * an electronic load in constant-resistance (`CR`) mode.   
5. Adjust `CC` with the potentiometer on the converter until the ammeter shows the current you want

## Specialized Converters

Some switching converters contain additional circuitry targeting specific use cases. 


### [Battery Charging](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/)

Dedicated battery charger controllers combine DC-DC conversion with a charging algorithm matched to the battery chemistry. 

For conventional Li-ion batteries, they use *constant-current* (`CC`) charging until the battery reaches its configured charging voltage, then switch to *constant-voltage* (`CV`) operation and terminate charging once the current has fallen below a defined threshold.

A general-purpose lab bench power supply can *imitate* the basic `CC/CV` phases, but it does not inherently know when a battery is fully charged or when charging should stop or restart.

Dedicated chargers may also provide safety-relevant features such as:

* Reduced-current precharge for cells that are below their normal operating voltage but are safe to recharge.
* Charge termination, safety timers, and battery temperature monitoring.
* Reverse-current protection to prevent the battery from discharging through the converter when the input supply is disconnected.
* Power-path management to supply a connected device while charging the battery.

For series-connected lithium cells, suitable individual cell protection and, where required, balancing are also necessary. A charger does not automatically replace a battery management system (`BMS`), and a `BMS` does not automatically replace a charger.

For unattended or permanently installed battery charging, always use a **dedicated charger**. 

A generic `CV/CC` power supply is primarily useful for controlled tests by someone who knows the cell's charging limits and supervises the process. Do not attempt to recharge damaged cells or cells outside the manufacturer's permitted recovery limits.

### [Harvesting Solar Energy](https://done.land/components/power/powersupplies/solar/)

A solar panel is a voltage source that differs considerably from a a fixed-voltage power supply. Drawing more current can cause its voltage to drop sharply. The challenge is to draw just enough current that the combination of voltage and current delivers the most power (the *maximum power point*).

<img src="images/solar_input_regulation.png" width="100%" height="100%" />

A converter with input-voltage regulation can maximize the energy yield from a solar panel by automatically reducing the current drawn from a panel when its voltage falls below a configured threshold. Unlike ordinary output current regulation, it adjusts the load presented to the *input* source. This helps keep the panel near a useful operating point.

#### Maximum Power Point Tracking (MPPT)
Simple implementations use a *fixed* input-voltage target chosen to approximate the panel's maximum-power voltage. They are inexpensive and often sufficiently effective for small solar panels. They are frequently advertised as `MPPT` (*Maximum Power Point Tracking*) even though they do *not* actively track a changing maximum power point.

More advanced `MPPT` controllers actively search for the optimum operating point as sunlight, panel temperature, and other conditions change. One common technique is *Perturb & Observe* (`P&O`): the controller changes the operating point slightly and observes whether power increases or decreases, then adjusts its next step accordingly.

For very small panels, compare the actual additional energy harvested with the controller's own consumption. A sophisticated algorithm is only beneficial if it produces a net gain for your project. 

A solar battery charger also needs the correct charging algorithm for the battery.

### LED Drivers

High-power LEDs are typically best supplied with a controlled current rather than an arbitrary fixed voltage. A dedicated LED driver automatically adjusts its output voltage to maintain the selected LED current. Depending on the LED string and input voltage, it may use a *Buck*, *Boost*, or *Buck-Boost* topology.

#### Dimmable or Not?
Dimmable LED drivers often provide a `DIM` or `PWM` input that can rapidly turn the LED current on and off without repeatedly restarting the entire converter.

Do not confuse such an input with an ordinary `EN` (*Enable*) pin. An `EN` pin typically shuts down the entire regulator. Soft-start behavior and energy remaining in the output capacitor can make it unsuitable for fast dimming or flashing, unless the datasheet specifically supports that use.

### [Powerbanks](https://done.land/components/power/powersupplies/battery/chargers/)

Powerbank controllers integrate charging and discharging functions, often together with battery protection features, USB charging protocols, and battery level indicators.

For example, a simple `1S` powerbank uses a *Boost* converter to raise the battery voltage (nominally 3.7 V) to 5 V USB, and a *Buck* converter to lower an external 5 V USB supply to the charging voltage. [`IP5306`](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/ip5306/) is a good example of an integrated solution that can use a shared inductor for both tasks.

More advanced powerbank controllers support USB Power Delivery (`USB PD`) and may use a bidirectional *Buck-Boost* converter to accommodate charging and output voltages above or below the battery voltage. An example board is the [`IP2369`](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/ip2369/nouying45w/).

<img src="images/powerbank_power_paths.png" width="100%" height="100%" />

Depending on the implementation, two separate conversion stages can operate independently, or a shared converter stage alternates between charging the battery and supplying the load. A single shared stage cannot simultaneously transfer energy in both directions. Some implementations instead route external input power directly to the output while charging the battery.

This may look like an uninterruptible power supply (`UPS`), but switching between external power and battery operation can produce a brief voltage dip or power interruption that resets a connected microcontroller. The specific module may also switch off automatically when a load draws very little current.

If you need a genuine uninterrupted supply or an always-on powerbank for low-current electronics, explicitly test both behaviors. Bidirectional conversion, pass-through charging, and uninterrupted power are three different features.

## Features To Watch Out For

Two converter boards using the same controller IC may have very different features, depending on how their manufacturers have implemented the circuit and which pins are accessible.

| Feature | Why It Matters |
| --- | --- |
| `EN` (Enable) | Turn a converter on and off under microcontroller control. Check voltage compatibility and default state. |
| True Shutdown / Load Disconnect | Prevent input voltage from reaching the load while the converter is disabled. Particularly relevant for *Boost* converters. |
| Output Discharge | Remove energy remaining in the output capacitor after shutdown. |
| Reverse-Current Blocking | Prevent an external voltage at the output (e.g. a battery) from feeding energy backwards. |
| `CC` | Adjustable output current regulation for LEDs, experiments, and certain supervised tests. |
| Short-Circuit Protection | Protect the converter against accidental shorts; not automatically guaranteed by `CC`. |
| `UVLO` | Stop operating below a specified input voltage. A battery may need a separate, higher cutoff threshold. |
| `OVP` / `OTP` | Overvoltage / overtemperature protection. Check exactly what is protected and when it triggers. |
| Low-Power Mode | Improve efficiency when the load consumes very little current. |
| `DIM` / `PWM` | Rapidly switch LED current for dimming or flash patterns. |
| Input Regulation / `MPPT` | Adapt current drawn from a solar panel or other limited input source. |
| Bidirectional Operation | Transfer energy in either direction when the controller supports it. |
| Galvanic Isolation | Electrically separate input and output; requires a suitably designed and rated converter. |

A few of these features are easily confused. In particular, turning off a converter does not necessarily disconnect its output, and a disconnected output does not necessarily block reverse current. The detailed converter articles explain how the topology affects these behaviors.

## Choosing And Testing A Breakout Board

Before ordering a module, write down the requirements of your project. This is often more useful than comparing advertised maximum wattages.

* **Input Voltage Range:** Include the maximum voltage of a freshly charged battery, the minimum voltage at the intended discharge cutoff, voltage sag under load, and any relevant supply spikes.
* **Output Voltage And Current:** Consider both continuous and brief peak loads, such as radio transmission, motor startup, or LED flashes. Check that the selected topology can regulate throughout the full input range.
* **Power And Cooling:** The advertised switch current limit is not necessarily the continuous output current rating. Look at the actual board, its inductor, connectors, and available cooling.
* **Low-Power Behavior:** For sleeping microcontrollers, check quiescent current, minimum load requirements, and automatic shutdown behavior.
* **Control And Protection:** Determine whether you need `EN`, `CC`, reverse-current blocking, isolation, or other special features.

When a board arrives, identify its actual IC and check the datasheet. Set the output voltage with a multimeter before connecting sensitive equipment. Use a current-limited bench power supply and a suitable load to test the input range, continuous current, efficiency, and temperature. If possible, use an oscilloscope to check startup, low-load operation, and sudden changes in load. An ordinary multimeter may miss a brief voltage overshoot that can damage electronics.

Never connect the earth-referenced ground clip of an oscilloscope to a switching node or another point that cannot safely be tied to protective earth.

## Dive Into The Individual Converter Types

The following articles explain the operating principles, schematics, advantages and disadvantages, common controller ICs, and practical limitations of each converter type. They deliberately repeat some essential advice so that they can also be read independently.

| Article | What You Will Find There |
| --- | --- |
| [*Buck* Converters](./buck/) | Step-down regulation, comparison with LDOs, synchronous rectification, dropout, minimum on-time, and low-load overshoot |
| [*Boost* Converters](./boost/) | Step-up regulation, high input current, practical conversion ratios, shutdown current paths, and short-circuit limitations |
| [*Buck-Boost* Converters](./buck-boost/) | Step-up/down regulation, SEPIC, two-switch asynchronous and four-switch synchronous circuits, charge pumps, and other topologies |

## Further Reading

* [Texas Instruments: Choosing a Power Supply Topology](https://www.ti.com/document-viewer/lit/html/SLVAFJ4)
* [Texas Instruments: Buck, Boost and Buck-Boost Topologies](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)
* [Power Supplies And Voltage Regulators](../#voltage-regulators)
* [Battery Charging](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/)
* [Solar Energy](https://done.land/components/power/powersupplies/solar/)

> Tags: Switching, Power Supply, Voltage, Current, DC-DC Converter, Buck, Boost, Buck-Boost, LDO, Constant Current, Constant Voltage, Dimmable, LED Driver, MPPT, Perturb & Observe, P&O, Powerbank, Enable, Galvanic Isolation

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters?999486121116263818) - created 2026-12-15 - last edited 2026-12-15
