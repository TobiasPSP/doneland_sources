<img src="/assets/images/light.png" width="80%" height="80%" />
 
# Classic Indicator LED

> Identify the legs of an indicator LED and choose a series resistor

Inexpensive indicator LEDs work well as status lights, for example to show that a device is powered on. The most common sizes are 3 mm and 5 mm.

<img src="images/led_generic_size_t-c41e3dcb94-411w.webp" width="20%" height="20%" />


Choose a size that fits the hole or space you have in mind.


## Wiring: Anode and Cathode

Before you connect the LED, find the **anode**, the leg where current enters when the LED lights. On many new LEDs it’s the longer leg. The other leg is called the **cathode**.

<img src="images/led_generic_find_anode_t-0f4a5d084e-355w.webp" width="50%" height="50%" />


If the legs were trimmed, you may still be able to see the contacts through a clear case. On the LED in the photo, the larger cup is on the cathode side. Use the drawing or a low-current diode test to confirm the markings on your own LED.

<img src="images/edit_anode_cathode.png" width="50%" height="50%" />



## Calculating Series Resistor

When you want to power a low-current indicator LED, the easiest way is to add a series resistor. Choose its value for the voltage you have and the LED you’re using.

Start with enough current to make the light easy to see. The [current-limiting guide](https://done.land/components/light/led/current/) shows how to work out the resistor value, including what changes if you connect the LED to a microcontroller pin.

<details><summary>How can I calculate the resistor value in PowerShell?</summary><br/>

To use the *PowerShell Cmdlet* `Get-LedResistor`, install the [PowerShell Module DoneLandTools](https://done.land/tools/powershell#install-donelandtools).

You can look up one resistor value or pass in a range of voltages to make a table. Enter the LED’s own forward voltage if you know it. The estimate based on color may differ from the part you have.

````
PS> Get-LedResistor -OperatingVoltage 3.3 -Color red -Current 10


Required Resistor (Ohm) : 130
Operating Voltage (V)   : 3.3
Led Current (mA)        : 10
Led Voltage (V)         : 2
Led Color               : red

WARNING: LED Forward Voltage was guessed from color and can be completely different. Use at own risk.



PS> Get-LedResistor -OperatingVoltage 10 -Current 15 -ForwardVoltage 2.2


Required Resistor (Ohm) : 520
Operating Voltage (V)   : 10
Led Current (mA)        : 15
Led Voltage (V)         : 2.2
Led Color               : green




PS> 4..24 | Get-LedResistor -Current 15 -Color blue | Select-Object -Property required*, *operat*

WARNING: LED Forward Voltage was guessed from color and can be completely different. Use at own risk.
Required Resistor (Ohm) Operating Voltage (V)
----------------------- ---------------------
                     67                     4
                    133                     5
                    200                     6
                    267                     7
                    333                     8
                    400                     9
                    467                    10
                    533                    11
                    600                    12
                    667                    13
                    733                    14
                    800                    15
                    867                    16
                    933                    17
                   1000                    18
                   1067                    19
                   1133                    20
                   1200                    21
                   1267                    22
                   1333                    23
                   1400                    24
````

</details>

## Prewired LEDs
Some indicators come with leads already attached:

<img src="images/led_normal_back_t-24af3ec771-427w.webp" width="50%" height="50%" />

Red and black wires often indicate anode and cathode. Confirm the polarity for the part you bought.

> [!CAUTION]
> Some suppliers fit a series resistor inside the heat-shrink tubing before they sell the LED. Check whether your part already has one and look up its rated voltage before connecting it.

<details><summary>How do I choose an indicator that’s easy to see?</summary><br/>

Think about where people will view the finished panel and how bright the room or outdoor light will be.

| Type | When it helps | What to check |
| --- | --- | --- |
| Clear, narrow lens | The light is viewed mainly straight on. | It may look much dimmer from the side. |
| Diffused lens | You want a softer-looking light across several viewing angles. | Compare its brightness with a clear LED at the same current. |
| Wide-angle [straw-hat package](https://done.land/components/light/led/strawhat/) | The light needs to be visible from the side. | Check its viewing angle and brightness straight on. |

<img src="images/led_generic_group1_t-a77f3f0a18-427w.webp" width="30%" height="30%" />

When comparing datasheets, check the color, light intensity and viewing angle at the current you plan to use. Try the LED where it will actually sit. If it is easy to see, you can often run it at less current.

Round or square bodies give you different mounting options. Pick one that fits the opening you need.

<img src="images/led_square_many_top_t-7115fb41a7-427w.webp" width="50%" height="50%" />

</details>

> Tags: Indicator LED, Through-Hole LED, LED Polarity, Luminous Intensity, Prewired LED

[Visit Page on Website](https://done.land/components/light/led/classicindicatorled?276177032017241931) - created 2024-02-17 - last edited 2026-12-19
