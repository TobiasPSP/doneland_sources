<img src="/assets/images/charging.png" width="100%" height="100%" />

# LIFC2-N 2-4S 18W LiIon/LiPo/LiFePo4 Charger 

> 2-4S LiIon/LiPo/LiFePo4 Buck-Boost Charger With USB-C Input

This small breakout board is a highly flexible charger for 2-4S lithium battery packs.

<img src="images/lifc2-n__usb_t.webp" width="50%" height="50%" />

It can be powered via USB-C port or via a fixed input voltage in the range of 5-20V. The board supports USB-PD, and when you power it via its USB-C input, it automatically negotiates the most efficient input voltage: 

* With capable USB power supplies, the module requests 20V.    
* When using USB-A cables, it requests 12V.     
* With non-USB PD power supplies, it uses 5V input.    

The charging voltage is set by four resistors on the board and can range from 3.6 V to 21.0 V. Boards are typically preconfigured for **LiIon/LiPo** chemistry, and there are versions for **2-4S**. 

Using the boards with **LiFePo4** or **LiHV** requires manually adjusting the resistor values.


> [!IMPORTANT]
> While the predecessor **LIFC1** board targeted *LiFePo4* cells, the **LIFC2** targets *LiIon/LiPo*. If you want to use *LiFePo4*, you need to manually adjust the voltage configuration resistors on the board.

## Overview

This board uses an unknown (and undocumented) power management chip. Considering its price (around €2.00) and its specs, it is an excellent value.


<img src="images/lifc2-n_back_t.webp" width="50%" height="50%" />



> [!NOTE]
> This is a **charger only**: the USB-C port is unidirectional and can be used for charging only. This board is **not a discharger**. If you want to built a power bank and supply USB power from your battery pack, look at [charger-discharger boards](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/).

| Item | Description |
| --- | --- |
| Voltage Input | *5V - 20V* (built-in USB PD Trigger) |
| Charger Voltage Range | *3.6V - 21V* |
| Battery Chemistry | all chemistries <br/>(preconfigured for LiIon/LiPo) |
| String Count | 2S - 4S |
| LEDs | 3 LEDs (red, green, and blue)<br/>*charging*, *quick charge*, and *fully charged* |
| Protections | Over-Temperature, Short-Circuit<br/>*(separate BMS required)* |

### LX-LIFC1 Predecessor
This board is the successor to the **LX-LIFC1** charger board:


<img src="images/lifc1_compare_t.webp" width="50%" height="50%" />

Here are the most important differences:

| Feature | LIFC1 | LIFC2 |
| --- | --- | --- |
| Input Voltage | 4.5-15V<br/>USB trigger: 9V, 12V | 4.5-20V<br/>USB trigger: up to 20V |
| USB Connector | USB-C and Micro-USB | USB-C |
| Power | 18W | 18W |
| Preconfigured | **LiFePo4**<br/>2-4S | **LiIon/LiPo**<br/>2-4S |
| Configurable | yes, via `R1` and `R2` | yes, via 4 unlabeled resistors |

The most notable differences are the target battery chemistries:

* **LIFC1** targets *LiFePo4* chemistries with lower charging voltages. Its USB trigger supports 9V and 12V.
* **LIFC2** targets *LiIon/LiPo* chemistries. Since charging voltages are higher compared to *LiFePo4*, its USB trigger voltages were raised to up to *20V*.

> [!NOTE]
> You can use **both boards** with **all lithium chemistries** if you are willing and capable of adjusting the voltage configuration resistors on the board.

## Reconfiguring Charging Voltage

Boards are sold preconfigured to a specific charger voltage. Typically, boards are preconfigured for **LiIon/LiPo** and available in versions for 2S, 3S, and 4S.

You can always change the charger voltage though by adjusting four (tiny) resistors on the board, and there are good reasons for it:

* you want to change the string count later
* you want to target LiFePo4 chemistry
* you want to target LiHV cells
* you want to support special use cases, i.e. build a charger that charges just to a 70% storage level

Four resistors determine the charger voltage. Unfortunately, they are not labeled. 

> [!NOTE]
> In a previous version of this article I accidentally missed the option to reconfigure the charging voltage. Big thanks to *Misha1tigr* and *sergii-brt* for calling this out!   


### Identifying Resistors
Below the main chip, you find a bank of four resistors, with the rightmost typically being absent (unpopulated).

Here are the three stock board versions preconfigured for 2-4S LiIon/LiPo, with the respective voltage resistors marked:

<img src="images/lifc2-n_2-4s_compare3_t.webp" width="100%" height="100%" />



The resistor bank is organized in *pairs*: the first two resistors are connected in parallel, and so are the latter two. This way, you can use one primary resistor, then use a second large value resistor to fine tune the total resistance of the pair.

The resistors are not labeled on the board, let's call the first two `R1` and `R1.1`, and the second two `R2` and `R2.1`.

### Setting Charging Voltage aka String Count

The total resistance of two resistors in parallel are calculated as follows:

<img src="images/lifc2_formula1.webp" width="40%" height="40%" />


The formula for setting the charging voltage is:

<img src="images/lifc2_formula2.webp" width="30%" height="30%" />


This assumes `R1.1` and `R2.1`being unpopulated. To calculate the voltage with all four resistors in place, use this:

<img src="images/lifc2_formula3.webp" width="50%" height="50%" />

### Example Calculation

Consider this configuration:

| Resistor | Value |
| --- | --- |
| `R1` | 18M |
| `R1.1`| 18.2K |
| `R2` | 180K |
| `R2.1` | *(unpopulated))* |

According to above formula, this would set the charging voltage to 10.9 V, suitable for 3S LiFePo4:

<img src="images/lifc2_formula4.webp" width="60%" height="60%" />


### Older Boards

On the older *LIFC1* board, the configuration resistors are clearly marked on the board and documented on the backside:

  <img src="images/lifc1_compare2_t.webp" width="50%" height="50%" />

*LIFC2* uses a blank backside and no marked resistors because here, the chip version internally determines the string count and battery chemistry.


  <img src="images/lifc2-n_back_top_t.webp" width="50%" height="50%" />


All board versions I tested cut charging power at exactly *18W* maximum (short of *1A* for a *4S* configuration).


### Heat Generation

LIFC2 is a very efficient *synchronous* converter board that can reach 96% efficiency. Excess heat generation is low under these circumstances.

This charger still *can* get quite hot (>70C) **if you force it to boost a large voltage gap**. So if you i.e. supply just 5V via a basic USB power supply, and charge a 4S battery pack, then this is much less efficient than supplying USB PD 20V. Make sure to add additional heat sinks.

The best way to keep the module temperature low is to use a modern USB PD power supply in which case the charger negotiates a higher voltage and can work with the best possible efficiency.

## Connections
Connect the battery to `B+` and `B-`. Make sure you are using a separate BMS board with balancing capabilities.

Input power can either be supplied via USB-C, or via the dedicated `VIN+` and `VIN-` pads (5-20V).

### Additional Solder Pads
On the back side, `B`, `G`, and `R`can be used to connect external LEDs.

On the front side, located between `B+` and `B-`, additional unmarked solder pads can be used to add a thermistor.

<img src="images/lifc2-n_bat_t.webp" width="50%" height="50%" />


Connecting a temperature probe is not enough, though. Using a temperature sensor requires changing the NTC voltage divider resistor on the board (unfortunately no documentation exists).

## Indicator LEDs

The board comes with three LEDs in different colors:


<img src="images/lifc2-n_top_t.webp" width="50%" height="50%" />


| LED | Description |
| --- | --- |
| green | **on:** quick charge/no battery connected<br/>**4Hz flash:** battery short circuit |
| red | **on:** charging |
| blue | **blinking:** negotiating fast charge<br/>**on:** fully charged |

The LEDs are labeled on the PCB backside (however in Chinese):


<img src="images/lifc2-n_chinese_label.jpg" width="20%" height="20%" />

On the backside of the board, three through-hole solder pads labeled `R`, `G`, and `B` exist that can be used to connect external LEDs (remove the onboard LEDs).


## Battery Chemistry and Strings

This breakout board is sold preconfigured for **LiIon/LiPo** chemistry and **2S**, **3S**, or **4S** configuration. 

According to many sellers, the power management chip is capable of supporting any battery cut-off voltage in the range of 3.6-21.0V using two resistors (`R1` and `R2`), using this formula:

V*cutoff* = 1.8V * (1 + (`R1`/`R2`))

This is not true anymore for *LIFC2* and false information. The board cannot be re-configured because the unmarked power management chip on the board now handles all the resistor networks that determine string count and chemistry.


> Tags: LIFC2-N, LIFC1, LX-LIFC1, 2S, 3S, 4S, LiIon, Charger, USB PD

[Visit Page on Website](https://done.land/components/power/powersupplies/battery/chargers/charge/buck-boost/lifc2-n?204605101913255914) - created 2025-10-12 - last edited 2026-11-27
