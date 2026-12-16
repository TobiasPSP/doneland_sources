<img src="/assets/images/lightning.png" width="100%" height="100%" />

# DC-DC Converters

> Changing DC Voltage, Providing Fixed Output Voltage, and Limiting Current

Batteries, USB ports, solar panels, and inexpensive power adapters often supply a voltage that may not match the voltage required by your project, or their voltage isn't stable.

Modern *switching* DC-DC converters are an [essential part of most power supplies](https://done.land/components/power/powersupplies/#voltage-regulators). They can lower or raise DC voltage with very little energy loss and can perform other useful tasks, such as limiting the current.


## Overview

There are three basic types of switching DC-DC converters that cover most DIY projects:

| Converter | What It Does | Typical Use Case |
| --- | --- | --- |
| [*Buck*](./buck/) | Lowers DC voltage | Produce 5 V from a 12 V power supply |
| [*Boost*](./boost/) | Raises DC voltage | Produce 5 V USB from a single Li-ion cell |
| [*Buck-Boost*](./buck-boost/) | Raises or lowers DC voltage | Produce a stable 3.3 V throughout the discharge of a Li-ion cell |

The important point is: all of these produce a fixed output voltage *regardless* of fluctuating input voltages.

Before you dive deeper into these converters: changing voltage **does not necessarily require the complexity of a switching converter**. There are also much simpler solutions that can be more effective.

### Choosing The Right Way To Change Voltage

Here is a "decision tree" that helps you identify the right strategy for your electronics projects:


<img src="images/voltage_conversion_decision_tree_v2.png" width="100%" height="100%" />


Do not automatically choose a more sophisticated converter simply because it can do more. Choose the *simplest circuit* that meets the actual requirements of your project.

## Resistor, LDO, Or Switching Converter?

Let's first discuss what *kind* of voltage regulation works best for you. There are three kinds available:

* **Resistor:**    
  Simplest; works as voltage divider according to Ohms law   
* **LDO:**   
  *Low Dropout Regulator*, can *adjust* its resistance to keep voltage fixed despite current fluctuations; other than that, a LDO works like a simple resistor and shares its limitations.   
* **Switching Converter:**    
  *Stores* rather than *dissipates* excess energy, so it can largely re-use this energy to lower or raise the voltage. Less heat is generated due to much higher conversion efficiency; suitable for higher currents and/or higher voltage differences.

### Resistor
A resistor is unarguably the simplest way of *lowering* a voltage (it cannot *raise* voltage). 

Voltage is lowered by dissipating (wasting) energy as heat. The basic principle follows *Ohms Law*. This also explains its fundamental disadvantages:

* **Voltage Stability:**    
  The amount of voltage a resistor drops depends on the current flowing through it. For a fixed voltage, a resistor requires the current to be predictably *constant*. 
  
  So a resistor may be perfectly suitable for a LED that consumes constant energy. At the same time, a resistor may be grossly inappropriate for a microcontroller whose current changes dramatically between active and sleep modes.

* **Heat:**   

    A resistor eliminates excess voltage by converting it to heat. This is acceptable as long as the *currents are low* and *the voltage difference is low*, else you run into heat dissipation issues.
    
    Simple resistors work fine for low-current indicator LEDs. They would produce prohibitive heat when trying to power a 3 W high-performance LED.


### Linear Voltage Regulator
A linear regulator are resistors "on steroids": they can *vary* their resistance to manage varying currents. Unlike resistors, linear regulators work perfectly fine with fluctuating currents. 

Microcontroller development boards are a good example where linear regulators are often used: the current demand is low enough for not causing excessive heat, and their fluctuating current demands are taken care of by the regulator.

An `LDO` (***L**ow **D**rop **O**ut* regulator) is a special type of linear regulator that can maintain regulation even when its input voltage is only slightly higher than its output voltage.

### Switching Converter
This is a complex electronic circuit that stores part of the input energy in a magnetic field and re-inserts it into the output, either to *lower* or *raise* the voltage.

Since energy isn't simply wasted as heat, this conversion is much more efficient. Even though it is not completely lossless, it continues to work well even for larger currents and/or larger voltage differences.

Unlike resistors and LDOs. switching converters are more complex, potentially costly and space-consuming.

### Quick Real World Comparisons

#### Switching Regulator for USB Car Charger
Producing 5 V and 1 A (5 W) from a 12 V car battery:

| Converter | Input | Output | Efficiency | Losses (Heat) |
| --- | ---: | ---: | ---: | ---: |
| Resistor | 12 W | 5 W | 42% | 7 W |
| LDO / Linear Current Regulator | 12 W | 5 W | 42% | 7 W |
| Switching Converter (Buck) | **5.56 W** | 5 W | 90% | **0.56 W** |

The switching converter produces **92% less heat** and needs **54% less power**. Resistors and linear regulators/LDOs would quickly overheat at 7 W losses.

#### LDO for ESP32 Microcontroller Board
Producing 3.3V and 400 mA (1.32 W) from a 5 V USB input:

| Converter | Input | Output | Efficiency | Losses (Heat) |
| --- | ---: | ---: | ---: | ---: |
| Resistor | 2 W | 1.32 W | 66% | 0.68 W |
| LDO / Linear Current Regulator | 2 W | 1.32 W | 66% | 0.68 W |
| Switching Converter (Buck) | **1.47 W** | 1.32 W | 90% | **0.15 W** |

The switching converter produces **78% less heat** and needs **27% less power**. 

When judged solely by efficiency, a switching converter would still be the best choice. However *overall*, an LDO wins: it is much smaller, cheaper, simpler, produces no voltage ripple, and can perfectly handle and dissipate the 0.68 W as heat.


#### Resistor for Indicator LED Powered by a Microcontroller GPIO
Producing 3.0 V at 15 mA (45 mW) from a 3.3 V GPIO pin:

| Converter | Input | Output | Efficiency | Losses (Heat) |
| --- | ---: | ---: | ---: | ---: |
| Resistor | 49.5 mW | 45 mW | 91% | 4.5 mW |
| LDO / Linear Current Regulator | 49.5 mW | 45 mW | 91% | 4.5 mW |
| Switching Converter (Buck) | 50 mW | 45 mW | 90% | 5 mW |

Here, a simple current-limiting resistor (20 Ohms) is much more efficient than an overkill switching converter. An LDO would add no extra value since the LED current is constant anyway.


## How Switching Converters Work

A simple switching converter contains a high-frequency switch (usually a MOSFET), a coil (inductor), a rectifier diode, and capacitors. This simple type is often called *One-Switch* or *Asynchronous* converter.

A controller turns the switch on and off in rapid succession. When the switch is *on*, a coil temporarily stores energy in its magnetic field. When the switch is *off*, it returns the energy through the diode as part of the switching cycle. 

Capacitors smooth the voltage at the input and output, and a feedback circuit continually adjusts the switching pattern (*duty cycle*) to maintain the desired voltage or current.

<img src="images/converter_principle.png" width="100%" height="100%" />

Depending on how the components are interconnected (the *topology* or *circuit design*), this technique can lower voltage, raise voltage, or do both. The detailed articles explain the actual circuits and their individual switching phases.

### Asynchronous And Synchronous Converters

In inexpensive and simple converters like the one just outlined, a **diode** automatically conducts when the controller turns off the main switch. This is called *asynchronous* (or *non-synchronous*) operation:

* **Harvest:**   
  Switch is **on**, part of the input energy is stored in the inductors' magnetic field
* **Return:**   
  Switch is **off**, energy of collapsing magnetic field is returned into the circuit by the diode. 

Modern *synchronous* converters replace the diode with an actively controlled MOSFET, a *second switch*. Since the controller now switches the second MOSFET in synchrony with the first MOSFET, this concept is called *synchronous*.

Replacing the diode by another MOSFET makes this converter much more efficient: the additional MOSFET has a much lower voltage drop than the diode, particularly at high currents. 

### Switching Frequency And Size

The switching frequency tells how often the converter performs the harvest/return cycle. It is typically in the range of tens of kilohertz to several megahertz. 

There are four practical implications with switching frequency:

* **Size:**     
  Higher switching frequencies result in physically smaller converters because capacitors and inductors can be smaller: since there are now more switching cycles per second, less energy needs to be transfered *per cycle*.
* **Efficiency:**   
  Each cycle produces inherent losses, so higher switching frequencies can potentially lower the overall converter efficiency.   
* **Coil Whine:**   
  If the frequency drops below roughly 25 kHz and enters *audible frequencies*, the converter can emit an undesireable high pitch sound. This is occasionally the case with variable-frequency converters under very light load.    
  
  Coil whine is a classic tradeoff: you further increase converter efficiency, especially under light load, by allowing it to lower the switching frequency into audible ranges, and in exchange it now may generate audible noise.    
* **RMI (Radio Interference):**   
  The higher the switching frequency, the more is the circuit susceptible to emitting unwanted radio emissions. So higher switching frequencies require appropriate filtering and shielding.   
  
  High frequency converters produced by untrusted sources with potentially flawed circuit designs can have elevated RMI risks.


### Galvanic Isolation

Most inexpensive DIY switching converter modules are *non-isolated*: their input and output are electrically connected, often sharing `GND`. 

This is of **immense practical importance**, especially for beginners: you typically **cannot connect such converters in series**, and if you do, you may produce catastrophic short circuits.

Since the reason for this isn't obvious, a practical example may help understand the risks better:

#### Catastophic Real-World Scenario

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

> [!INFO]
> **Galvanically isolated** converters do not play an important role in DIY: they are more expensive, and for most DIY projects, a single converter is enough, so isolation isn't required. The opposite is true: occasionally DIY projects fail spectacularly when users try to combine multiple converters (i.e. chargers) in the same project, not considering that they are **not galvanically isolated**.

## Voltage, Current, And Power

Any voltage converter keeps the energy constant: when voltage increases, current decreases - and vice versa.

<img src="images/voltage_current_power.png" width="100%" height="100%" />

This seems trivial, but it can have unexpected consequences with *Boost* converters. Let's look at numbers first:

Assume a converter supplies 10 W to its load and operates at 90% efficiency. It draws approximately 11.11 W from its input, and the remaining 1.11 W is dissipated as heat.

| Scenario | Input Voltage | Approx. Input Current | Output Voltage | Output Current |
| --- | --- | --- | --- | --- |
| *Buck* | 12 V | 0.93 A | 5 V | 2 A |
| *Boost* | 3.7 V | 3.00 A | 5 V | 2 A |
| *Boost* (battery almost empty) | 3.0 V | 3.70 A | 5 V | 2 A |

The relationship is `I_IN = (V_OUT × I_OUT) / (V_IN × efficiency)`, using efficiency as a fraction (0.90 in this example).

### Why it Matters

Since energy stays constant, the higher a voltage difference is that your converter bridges, the higher is the current difference. This can lead to unpleasant surprises with *Boost* converters as people tend to focus on the converter *output* - and ignoring what the *input* does.

Let's say your project needs 12 V at 3 A which is a manageable 36 W. If you decided to power this with a single LiIon battery and use a boost converter, the voltage difference would be fairly high: 3.0 - 4.2 V input to 12 V output.

Since energy stays constant, the LiIon cell would need to supply the same 36 W that the output side consumes - adding conversion losses, it may rise to roughly 40-45 W.

With a fully charged battery, 45 W at 4.2 V already require hefty **10.7 A**. And when the battery is almost discharged, and its voltage has dropped, currents rise even more: at 3.0 V, the battery needs to supply **15 A**.

These are serious currents that requires thick cables, a fuse, and above all a LiIon cell that can actually *continuously* deliver this kind of current without catching fire.

### Efficiency Is Not A Single Number

*"Up to 95% converter efficiency"* (or similar) is a common sales pitch but usually just a peak value. Actual efficiency depends on input voltage, output voltage, load, and operating mode.

For low power demands, like a battery-powered microcontroller, the converter's own current consumption may be more relevant than its peak efficiency. 

Look for:

* low *quiescent current* (`Iq`)
* suitable light-load operating modes (`PFM`, pulse skipping, or similar techniques). 

A permanently lit indicator LED on a breakout board can easily consume more current than a modern converter IC.

## Constant Voltage (`CV`) / Constant Current (`CC`)

Classic DC-DC converters are used to supply electronic devices with a steady voltage. They are typically *constant-voltage* (`CV`) regulators and can be found inside power adapters, notebook power supplies, and electronic devices.

In `CV` mode, the converter maintains its configured voltage while the load determines how much current flows. An output rated at 5 V / 3 A does not force 3 A into a device: 3 A is the maximum current it is designed to supply under specified conditions.

Some converter boards, like many lab bench power supplies, also support an adjustable *constant-current* (`CC`) mode. Two potentiometers typically let you set the maximum output voltage and the desired current limit independently.

<img src="images/cv_cc.png" width="100%" height="100%" />

* **CV Mode:** The output remains at the configured voltage while current is below the configured limit.
* **CC Mode:** Once the load would draw more than the configured current, the converter lowers its output voltage to maintain that current.

A converter's built-in overcurrent protection is not necessarily an adjustable `CC` function. It may simply shut down, restart repeatedly (*hiccup mode*), or limit peak switch current rather than output current.

### Setting The Current Limit

Do not blindly short the output with an ammeter to set `CC`. Not every board tolerates a short circuit, and the charged output capacitor can discharge directly through the ammeter, regardless of the controller's current limit.

Use a current-limited input power supply and a suitable power resistor or electronic load in constant-resistance mode. Set the desired output voltage first, reduce the current limit to its minimum (verify the adjustment direction), then connect a load that would draw slightly more than the desired current at the configured voltage. Gradually increase the current setting until the desired current flows. Make sure the board and load remain within their ratings.

> A conventional *Boost* converter may have a permanent current path from input to output through the inductor and rectifier. It cannot necessarily lower its output enough to limit current. With such a converter, do not use a load that would already draw excessive current at the input voltage; use a suitable protected converter instead if your application requires current regulation all the way down to a short circuit.

## Specialized Converters

The topology tells you what voltage conversion is possible. It does not tell you what the converter is designed to control. For some applications, a general-purpose `CV/CC` board is not the best solution, even if its voltage and current ratings match perfectly.

### [Battery Charging](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/)

Dedicated battery charger controllers combine DC-DC conversion with a charging algorithm matched to the battery chemistry. For conventional Li-ion batteries, they typically use *constant-current* (`CC`) charging until the battery reaches its configured charging voltage, then switch to *constant-voltage* (`CV`) operation and terminate charging once the current has fallen below a defined threshold.

A general-purpose lab bench power supply can imitate the basic `CC/CV` phases, but it does not inherently know when a battery is fully charged or when charging should stop or restart.

Dedicated chargers may also provide:

* Reduced-current precharge for cells that are below their normal operating voltage but are safe to recharge.
* Charge termination, safety timers, and battery temperature monitoring.
* Reverse-current protection to prevent the battery from discharging through the converter when the input supply is disconnected.
* Power-path management to supply a connected device while charging the battery.

For series-connected lithium cells, suitable individual cell protection and, where required, balancing are also necessary. A charger does not automatically replace a battery management system (`BMS`), and a `BMS` does not automatically replace a charger.

Use a dedicated charger for unattended or permanently installed battery charging. A generic `CV/CC` power supply is primarily useful for controlled tests by someone who knows the cell's charging limits and supervises the process. Do not attempt to recharge damaged cells or cells outside the manufacturer's permitted recovery limits.

### [Harvesting Solar Energy](https://done.land/components/power/powersupplies/solar/)

A solar panel is not a fixed-voltage power supply. Drawing more current can cause its voltage to drop sharply. The challenge is to draw just enough current that the combination of voltage and current delivers the most power (the *maximum power point*).

<img src="images/solar_input_regulation.png" width="100%" height="100%" />

A converter with input-voltage regulation can automatically reduce the current drawn from a panel when its voltage falls below a configured threshold. Unlike ordinary output current regulation, it adjusts the load presented to the *input* source. This helps keep the panel near a useful operating point.

Simple implementations use a fixed input-voltage target chosen to approximate the panel's maximum-power voltage. They are inexpensive and often sufficiently effective for small solar panels. They are frequently advertised as `MPPT` (*Maximum Power Point Tracking*) even though they do not actively track a changing maximum power point.

More advanced `MPPT` controllers actively search for the optimum operating point as sunlight, panel temperature, and other conditions change. One common technique is *Perturb & Observe* (`P&O`): the controller changes the operating point slightly and observes whether power increases or decreases, then adjusts its next step accordingly.

For very small panels, compare the actual additional energy harvested with the controller's own consumption. A sophisticated algorithm is only beneficial if it produces a net gain for your project. A solar battery charger also needs the correct charging algorithm for the battery.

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

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters?216637120916263948) - created 2026-12-15 - last edited 2026-12-15
