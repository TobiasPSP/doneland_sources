<img src="/assets/images/light.png" width="80%" height="80%" />
 
# Limiting Current And Picking Appropriate Series Resistors

> Choose a resistor or driver for the voltage you have and the LED you want to power

When you want to power a low-current indicator LED, the easiest way is to add a series resistor. Choose its value for the voltage you have, the voltage the LED needs and the current you want through it.

For a high-power LED, start with a driver that keeps the current steady. That’s also useful when the voltage you have will vary a lot or you need the light output to stay steady.

## Using Constant Voltage

When a strip or module comes with its own current-limiting circuit, use the voltage specified for the complete strip or module.

Bare LEDs still need a resistor or current driver. That applies even when the voltages printed for several LEDs add up to the voltage you have.

<img src="images/led-module-or-bare.svg" width="100%" height="100%" />

## Using A Series Resistor

The resistor takes up the voltage left over after the LED has what it needs. Make sure the voltage you have leaves some room for the resistor. The calculation below shows how to choose its resistance and power rating.

If you are letting a microcontroller pin power the LED, check how much current one pin can safely handle. Check the chip’s total limit for the pins you plan to use too.

<details><summary>How do I calculate the resistor value and wattage?</summary><br/>

Find the LED’s forward voltage at the current and temperature you expect. Subtract it from the voltage you have to get the voltage across the resistor.

* `R_ohms = (V_supply − V_F) / I_A`
* `P_resistor_W = (V_supply − V_F) × I_A = I_A² × R_ohms`

Convert milliamps to amps before using these formulas. For a GPIO-driven LED, use the guaranteed output high or low voltage at the chosen current and check the pin and aggregate current limits.

</details>

### Worked Example

Say you have 13.8 V and want to run a red LED at 10 mA. If the LED needs 1.8 V at that current, the resistor needs to drop the remaining 12 V.

That gives `(13.8 − 1.8) / 0.010 = 1,200 Ω`. The resistor gives off 0.12 W of heat at that operating point.

<img src="images/led-resistor-voltage-budget.svg" width="100%" height="100%" />

If your voltage can go higher, check the current again at the highest voltage you expect and the lowest forward voltage listed for the LED. Choose a larger resistor if the current would be too high.

Allow for the resistor’s tolerance and choose a wattage that can handle the heat at the temperature where you’ll use it. If this is going into a vehicle, account for voltage spikes as well as steady voltages.

<details><summary>What if the voltage rises to 14.4 V?</summary><br/>

At 14.4 V and a forward voltage of 1.6 V, the same nominal 1.2 kΩ resistor gives about 10.7 mA and dissipates about 0.137 W. Choose the next higher value if you need to stay below 10 mA.

</details>

### Identifying LED Specs by Testing

Start with the datasheet. If you have an unidentified LED, a meter’s diode mode can help you find which way round it goes and give you a rough idea of its forward voltage.

If the meter can’t light it, start with a low current limit on your bench power supply and a conservative series resistor. Measure the voltage right across the LED while you know how much current is flowing.

Only raise the current within a documented operating range. How bright or warm an unknown LED feels won’t tell you how much current it can safely take.

## Using Constant Current

When you want the LED current to stay steady, a constant-current driver adjusts its output voltage for you. Check that the driver’s output range covers the voltage your LED or string needs at that current.

For example, ten LEDs at 3.5 V each need about 35 V. A driver rated for 700 mA from 30–38 V could work if each LED can handle 700 mA at its operating temperature and the whole string stays between 30 and 38 V when hot or cold.

Check how the driver starts and what voltage it can reach when the LEDs are disconnected.

## Wiring Multiple LEDs

<img src="images/led-series-and-parallel.svg" width="100%" height="100%" />

* **Series:** The same current flows through every LED. Add their forward voltages, then allow headroom for the resistor or regulator.
* **Parallel:** Give each independent branch its own resistor or current-regulation channel. Small differences in forward voltage can cause one branch to draw substantially more current if the branches share a single limiter.

* [Texas Instruments: LED current limiting and logic output levels](https://www.ti.com/document-viewer/lit/html/SCPA075/GUID-54388542-A93D-4381-8730-0CFE0E9DB8FC)

> Tags: LED Current Limiting, Series Resistor, Constant Current Driver, Forward Voltage, Resistor Power Rating, Series And Parallel LEDs

[Visit Page on Website](https://done.land/components/light/led/current?958801030815241553) - created 2024-03-30 - last edited 2026-12-19
