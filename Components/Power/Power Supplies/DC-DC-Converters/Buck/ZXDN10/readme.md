<img src="/assets/images/power.jpg" width="80%" height="80%" />


# ZXDN10

> Identify and test a salvaged ZXDN10 step-down module

The *ZXDN10* (often labeled *ZXDN10 S1205SAW*) is a non-isolated synchronous DC-DC buck power **module** (small PCB) originally manufactured by *ZTE* for use in telecom equipment like base stations and fiber optic systems.

<img src="images/zxdn10_20.webp" width="50%" height="50%" />

These are usually salvaged modules mounted on a second circuit board. Check the markings and the ratings for the exact assembly. A public manufacturer datasheet for this board was not available for this article.

## Overview

The example here uses a 12 V source and a 5 V output. Other sellers may use different carrier boards, so the input range, adjustment and cooling can vary. A higher-voltage capacitor alone does not establish a higher input rating for the module.

### Pros

- The tested module held a steady 5 V under load.
- Some versions come already mounted on a carrier with accessible power pads.

### Cons

- Power use at idle and heating at higher loads matter for battery projects.
- The carrier can be difficult to solder, and it may do little to cool the parts on the upright board.
- Used modules and different carrier boards may behave differently. Confirm the limits and protection of the one you have.

### Where to get
The ZXDN10 is sold on sites like AliExpress and Alibaba as **salvaged** (used) parts from ZTE gear, typically, ZXDN10 soldered as piggyback board (daughterboard) onto a primary PCB.

<img src="images/zxdn10_4.webp" width="30%" height="30%" />

## Efficiency

The table shows published measurements for one module at 12 V input and 5 V output. Use them to understand how efficiency changed with load in that test. Measure the temperature and output of your own assembly before relying on any continuous-current figure.

| Output Current | 1A | 2A | 3A | 4A | 5A | 6A | 7A | 8A | 9A | 10A | 11A |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Efficiency** | 92.2% | 94.8% | 94.3% | 93.96% | 93.58% | 93.29% | 92.80% | 92.24% | 91.60% | 91.00% | 90.20% |

*(Input: 12V; Output: 5V; [Source](https://blog.iccfish.com/2021/08/02/%E7%9B%98%E4%B8%80%E4%B8%8B%E6%9C%80%E8%BF%91%E6%94%B6%E5%88%B0%E7%9A%84%E4%BA%8C%E6%89%8Bdc%E9%9D%9E%E9%9A%94%E7%A6%BB%E9%99%8D%E5%8E%8B%E6%A8%A1%E5%9D%97/))*

## Schematics

A contributor has [reverse-engineered](https://blog.iccfish.com/2021/08/02/%E7%9B%98%E4%B8%80%E4%B8%8B%E6%9C%80%E8%BF%91%E6%94%B6%E5%88%B0%E7%9A%84%E4%BA%8C%E6%89%8Bdc%E9%9D%9E%E9%9A%94%E7%A6%BB%E9%99%8D%E5%8E%8B%E6%A8%A1%E5%9D%97/) the module and drawn this schematic:

<img src="images/zxdn10_reverse_schem.webp" width="30%" height="30%" />


<details><summary>What connections did the reverse-engineering report identify?</summary><br/>

On the board in that report, the connections are listed below. Confirm the carrier and pin markings against documentation for your board before wiring it.

* **Enable:**     
  Turns output on and off
* **Input:**    
  Positive input (8.3-14V)   
* **GND**   
* **Output:**    
  Positive Output (0.6-5.5V)   
* **Voltage Adjust:**    
  Resistor connected to ground. `100Ω` produces 5.0V output.

</details>

## Use Cases

This module can be useful when you want 5 V from a documented 12 V source. Check the voltage at the converter while the load is running, especially if you’re using long leads or an older supply.

If you plan to use a battery, check the full charged-to-discharged voltage range. A pack that can exceed the board’s verified input rating needs a different converter.

With USB Power Delivery, use a trigger and source that give you a documented input voltage and enough power for the project. Verify that voltage before connecting the module.

### Caveats

On the salvaged assembly, the small converter board stands upright on an aluminum carrier. That carrier helps mount the board. The hot parts on the upright board may still need airflow directed at them.

The carrier also draws heat from your soldering iron. Keep the module’s temperature limits in mind if you use preheating.

<img src="images/zxdn10_3.webp" width="30%" height="30%" />


The aluminum carrier takes heat away from the soldering iron. Follow the limits for the carrier and its fitted parts if you use preheating to make soldering easier.


<img src="images/zxdn10_5.webp" width="20%" height="20%" />

## Example: Convert 12V to 5V 10A

For this bench example, identify the input and output pads first. Use wires and connectors rated for the current on each side, and protect the source with a suitable current limit.


<img src="images/zxdn10_9.webp" width="50%" height="50%" />

When you supply 12V to the input, on the motherboard a green LED lights up, indicating that the piggyback ZXDN10 is working.

<img src="images/zxdn10_11.webp" width="30%" height="30%" />

On the tested module, the output stayed at 5 V and the temperature settled around 60 °C near 5 A in this setup. Check the output and temperature on your own board under its expected load and airflow.


<img src="images/zxdn10_6.webp" width="60%" height="60%" />


### Drawing More Than 5A

In this test, the uncooled board kept getting hotter above 5 A. Stop a test if the temperature continues to rise or exceeds a documented limit, even if the voltage still looks steady.



<img src="images/zxdn10_7.webp" width="60%" height="60%" />


The test used a small 12 V fan aimed at the upright module to improve airflow. Match the fan to its rated voltage and check the result with your intended load.


<img src="images/zxdn10_10.webp" width="20%" height="20%" />


With that fan, the temperature in this setup stayed below 50 °C at the higher tested loads.

<img src="images/zxdn10_8.webp" width="30%" height="30%" />

<img src="images/zxdn10_16.webp" width="50%" height="50%" />   

## USB Strong 5V Output

If you’re using a USB PD supply, find out whether it actually offers 12 V and how much current it can deliver at that voltage. Then verify the trigger’s output before connecting the buck module.

> [!TIP]
> Check the ratings of the source, cable and trigger board. A higher wattage printed on the power bank does not tell you how much power it offers at 12 V.

### USB PD Trigger Board
I used this small board which is set to 12V by factory design:



<img src="images/zxdn10_1.webp" width="30%" height="30%" />

<img src="images/zxdn10_2.webp" width="30%" height="30%" />

There are plenty of other USB trigger boards to choose from. Some need solder bridges, some have DIP switches. 

> [!IMPORTANT]
> Verify the trigger is set for 12 V before connecting the pictured setup. Some trigger boards request a higher voltage by default. Choose a converter documented for a higher input if you need to use one.

### Connections
Connect the output from the USB trigger to the input of the *ZXDN10*. 

Then plug in the USB PD power source into the trigger board. 

<img src="images/zxdn10_17.webp" width="50%" height="50%" />

The current going to the converter passes through the trigger board and its connectors. Check that they stay within their ratings in your setup.

<img src="images/zxdn10_15.webp" width="50%" height="50%" />

### Maximum Currents
A source offering 12 V at 3 A supplies 36 W before converter losses. Even at perfect efficiency, that would be only 7.2 A at 5 V. Use the actual source rating and allow for losses before choosing an output current.

If the output drops or the USB source turns off, check the power available at the requested voltage and measure the input at the converter under load.

### Heat Dissipation
Check the temperature under the actual load. The example uses a fan aimed directly at the upright board.

<img src="images/zxdn10_13.webp" width="30%" height="30%" />


> Tags: Buck, Daughterboard, Synchronous, Step-Down, ZTE, Salvaged, ZXDN10 S1205SAW

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/buck/zxdn10?442270051811262146) - created 2026-05-10 - last edited 2026-12-19
