<img src="/assets/images/light.png" width="80%" height="80%" />
 
# LED (Light Emitting Diodes)

> Choose an LED for your project and find out how to power it

An LED (*light-emitting diode*) lights up when current flows through it in the direction it was designed for. The table below points you to the LED types worth trying.

| What You Need | Start Here |
| --- | --- |
| A status light, such as a power-on indicator | A standard indicator, straw-hat or SuperFlux LED |
| Several states at one point | A two-color or RGB indicator |
| Individual colors along a strip or across a matrix | A programmable LED system |
| A numeric readout | A seven-segment display and matching driver |
| Illumination | A high-power emitter, COB or complete rated LED module |


> [!IMPORTANT]
> Keep high-power emitters out of direct view during testing. Use shielding and follow the optical safety guidance for the finished assembly.

## Forward Voltage And Current

When you want to power a low-current indicator LED, the easiest way is to add a series resistor. Choose its value for the voltage you have and the LED you’re using.

For the calculation and a worked example, see [series resistors and LED drivers](https://done.land/components/light/led/current/).

If you’re using a strip or board with its own current control, use the voltage marked in its instructions.

<details><summary>Why does an LED need a resistor or driver?</summary><br/>

Inside the LED, electrons and holes can recombine and release light. The semiconductor’s bandgap helps determine the color.

Current flows from anode to cathode when the LED is lit. **Forward voltage** is the voltage you measure across it at a given current and temperature.

That voltage varies by color and part. A small change in voltage can make a big difference to the current, which is why the resistor or driver matters.

</details>

<img src="images/led-forward-and-reverse.svg" width="100%" height="100%" />

## Identifying Anode and Cathode

On many LEDs with two legs, the longer leg is the **anode**, where current enters when the LED is lit. A flat edge often marks the **cathode**, where current leaves.

If the legs have been cut or the LED has several colors or a built-in driver, check the drawing for the part you have. A meter’s diode mode can help identify a bare LED if the meter has enough voltage to light it.

<details><summary>What do reverse voltage and breakdown mean?</summary><br/>

Very little current normally flows backwards through an LED at a voltage within its reverse rating. Above that rating, the LED can enter breakdown and be damaged.

Stay within the reverse-voltage rating when testing an LED. If you’re unsure which way round it goes, use the markings or a suitable diode test.

A laser diode has optical feedback and needs its own driver and optical precautions. Rectifier diodes are made for jobs such as steering current.

</details>

## LED Technologies

The material inside an LED helps determine what color it makes. A common way to make white light is to let some of a blue LED’s light pass through a coating that changes the color of the rest.

Organic LEDs emit light in the screen itself, while an LED-backlit LCD uses LEDs as a light source behind a separate liquid-crystal panel.

<details><summary>How did LED technology develop?</summary><br/>

[Nick Holonyak Jr. demonstrated a practical visible red LED at GE in 1962](https://www.ge.com/news/reports/led-nobel-illuminates-pioneering-ge-research). Early commercial LEDs were commonly used for red indicators and numeric readouts.

Efficient blue LEDs later made phosphor-converted white lighting and practical full-color displays possible. [The Nobel Prize background on blue LEDs](https://www.nobelprize.org/prizes/physics/2014/press-release/) explains that development.

</details>

## Choosing An LED Type

LEDs vary not just by color. Other important aspects include form factor, brightness, built-in circuits supporting changing colors or blink patterns, and much more:

### Standard Indicator LEDs

[Standard Indicator LEDs](https://done.land/components/light/led/classicindicatorled/). Choose a standard through-hole LED for a simple power or status indicator.

<img src="images/led_generic_group1_t-a77f3f0a18-427w.webp" width="50%" height="50%" />

### Straw-Hat LED

[Straw-Hat LED](https://done.land/components/light/led/strawhat/). Try a wide-angle lens when an indicator needs to be visible from the side.

<img src="images/led_strawhat_top_t-2503ee1e68-427w.webp" width="50%" height="50%" />

### Piranha / SuperFlux LED

A [Piranha / SuperFlux LED](https://done.land/components/light/led/piranhasuperflux/) has four legs that give it a stable footprint on a board. Check what each leg does before wiring it.

<img src="images/led_piranha_pile_top_t-475b3c67a2-427w.webp" width="427" height="50%" />

### Dual Color LED

A [dual-color LED](https://done.land/components/light/led/dualcolor/) puts two colors in one package. The two-leg and three-leg types need different wiring.

<img src="images/led_dual_overview_t-5ce92ddadc-427w.webp" width="427" height="50%" />

### RGB Color LED

[RGB LEDs](https://done.land/components/light/led/rgb/) combine three separately driven color channels. For status signals and wiring ideas, see [Signal LEDs](https://done.land/components/light/led/signalleds/).

### Programmable LED

Use [programmable LEDs](https://done.land/components/light/led/programmable/) when each light needs its own color or when you want to run an animation. Check which voltage and data signal they expect.

<img src="images/led_ws8212_single_back_t-de3a2e13e4-427w.webp" width="427" height="50%" />

### SMD LED

An [SMD LED](https://done.land/components/light/led/smd/) solders straight onto a board. Use the exact part number to check the pad layout, wiring and cooling it needs.

<img src="images/led_ws2812_5050_top_t-3f388ffe6e-176w.webp" width="176" height="50%" />

Technically, these are the same LED types you find on *LED Strips*.

### High-Performance LEDs

Choose [high-performance LEDs](https://done.land/components/light/led/highperformance/) when you want to light an area. Match the driver to the LED and give the heat a way out, usually through a heatsink.

### COB LED

A [COB LED](https://done.land/components/light/led/cob/) puts many small LEDs close together for a larger, more even light. Check whether it has its own current control before choosing how to power it.

<img src="images/led_panel_collection_angle_t-26f25cbc89-427w.webp" width="427" height="50%" />

<img src="images/led_panel_narrow_top_t-484a5567f3-427w.webp" width="427" height="50%" />

### 7-Segment Displays

Use a [7-segment display](https://done.land/components/light/led/7-segment/) when you want to show a number. Many ready-made boards already have a chip that lights the right bars for you.

<img src="images/led_7seg_overview_t-59275c46ea-427w.webp" width="427" height="50%" />

## Further Reading

* [Texas Instruments: Choosing a series resistor and checking logic output levels](https://www.ti.com/document-viewer/lit/html/SCPA075/GUID-54388542-A93D-4381-8730-0CFE0E9DB8FC)
* [Cree LED: Eye safety for high-power emitters](https://assets.cree-led.com/a/da/x/XLamp-Eye-Safety.pdf)
* [U.S. Department of Energy: LED technology primer](https://www.energy.gov/management/articles/practical-primer-led-technology)
* [LED current limiting and driver selection](https://done.land/components/light/led/current/)

> Tags: LED Selection, Forward Voltage, Reverse Voltage, LED Polarity, LED Current Limiting, LED Packages

[Visit Page on Website](https://done.land/components/light/led?198499031411241041) - created 2024-03-17 - last edited 2026-12-19
