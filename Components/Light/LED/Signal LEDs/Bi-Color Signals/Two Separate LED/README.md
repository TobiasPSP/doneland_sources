<img src="/assets/images/convert.jpg" width="80%" height="80%" />
 

# Two Separate LEDs

> Show whether a microcontroller pin is high or low with two LEDs

Use two LEDs when you want to tell at a glance whether a microcontroller pin is high or low. In this build, one pin lights red when it is high and green when it is low.

## Schematics

Choose an output pin that actively drives high and low, called **push-pull**. The two LEDs each get their own resistor, and the circuit uses the same regulated low voltage as the pin.

<img src="images/led-two-die-gpio-status.svg" width="100%" height="100%" />

* **High:** the GPIO sources current through the lower LED to circuit GND.
* **Low:** the GPIO sinks current from the supply through the upper LED.
* **While the pin is floating** — both branches may carry a little current from power to ground. The LEDs can glow weakly or pull the pin voltage away from where you expect, depending on the voltage and LEDs you have.

  Check this while the board resets, even if both colors work as expected once it’s running.

Use the GPIO data sheet's guaranteed output levels at the load current. If the pin controls other hardware, check those loads and their input thresholds as well.

### Identifying Anode And Cathode
Here's a quick refresher on *LEDs* and where to find their *cathode* (**-**) and *anode* (**+**):

<img src="images/overview_led_4xsocket-37db07f4f0-512w.webp" width="60%" height="60%" />



### Adjustments

In my 3.3 V example, I used about 90 Ω for green and 130 Ω for red. Those values were for the LEDs in that build.

For your own LEDs, start with a higher resistance. The [LED current guide](https://done.land/components/light/led/current/) shows how to use the voltage needed by each color and the voltage the pin actually reaches to work out the two resistor values.

````powershell
PS> Get-LedResistor -Current 10 -OperatingVoltage 3.3 -Color red, green


Required Resistor (Ohm) : 130
Operating Voltage (V)   : 3.3
Led Current (mA)        : 10
Led Voltage (V)         : 2
Led Color               : red

Required Resistor (Ohm) : 90
Operating Voltage (V)   : 3.3
Led Current (mA)        : 10
Led Voltage (V)         : 2.4
Led Color               : green

WARNING: LED Forward Voltage was guessed from color and can be completely different. Use at own risk.
````

> [!TIP]
> To use the *PowerShell* cmdlet `Get-LedResistor`, install the *donelandtools* module from the [Microsoft PowerShell Gallery](https://www.powershellgallery.com/): `Install-Module -Name DoneLandTools -Scope CurrentUser -Force`.


Decide which color should mean high before soldering. The way you wire the two LEDs sets which one lights in each state.



### Testing
Test this circuit on an isolated, low-voltage breadboard first. For the 3.3 V example, connect 3.3 V and `GND` to the breadboard rails.

Connect the output you want to monitor to the green LED’s cathode and the red LED’s anode. GPIO4 is one example if your board and configuration use it as an output.



<img src="images/project_led_gpio_status_smartplug_ssr_red_t-3cba60a8f3-512w.webp" width="60%" height="60%" />

Connect the green LED’s anode to 3.3 V through its resistor. This build used 90 Ω.

Connect the red LED’s cathode to `GND` through its resistor. This build used 130 Ω.

If you control the pin from Home Assistant, switch it on and off in the dashboard and check that the LED changes color each time.

### Smart Signalling On Perf Board

For a permanent build on the isolated low-voltage side of a project such as the [Remote-Control Powerstrip](https://done.land/projects/esphome/switchesandcontrollingdevices/remotecontrolledpowerstrip), you may want to solder the circuitry to some perfboard.

Here is an example, placing two LED *pairs* (capable of signalling the state of *two* GPIOs) on one perfboard. 

#### Place LEDs In Opposite Direction
Make sure you place the *green* and the *red LED* in opposite orientation onto the perfboard:

<img src="images/project_led_gpio_status_smartplug_ssr_1_t-270926f533-171w.webp" width="20%" height="20%" />

Next, ensure that both LED align with the perfboard and are not tilted:

<img src="images/project_led_gpio_status_smartplug_ssr_2_t-20ea23efd2-512w.webp" width="60%" height="60%" />

Finally, bend the LED legs all the way to the sides so the LEDs are fixed and won't slide out when you solder them to the perfboard.

<img src="images/project_led_gpio_status_smartplug_ssr_5_t-cb03773e2c-342w.webp" width="40%" height="40%" />


#### Adding Resistors

Find the two legs that go to the pin. In this build they are the green LED’s cathode and the red LED’s anode. Confirm the polarity of your parts before cutting the legs.

On the *opposite* side of the *LEDs*, solder the *resistors* to the *LEDs*:


<img src="images/project_led_gpio_status_smartplug_ssr_6_t-e7f2451b12-342w.webp" width="40%" height="40%" />

Do this on both sides.

<img src="images/project_led_gpio_status_smartplug_ssr_7_t-034ccb7616-512w.webp" width="60%" height="60%" />

Then trim off the legs of the *LEDs*. Do **Not** trim off any part of the resistors.

#### Add Connections For GPIOs

For each pair, join the red LED’s anode to the green LED’s cathode. Solder one signal wire to that junction for the pin you want to monitor.

#### Add Connections For Power Supply

Join the free ends of the resistors from the red LEDs at one point on the perfboard. This is where the ground wire goes.

Join the free ends of the green LED resistors at a separate point. This is where the 3.3 V wire goes.

> [!IMPORTANT]
> Since the wires will cross over each other at some point, you may want to put the resistors that come from the *green LEDs* in red *heat shrink*. Note how one resistor is covered in heat shrink in the picture below:

<img src="images/project_led_gpio_status_smartplug_ssr_8_t-998f23ba7f-512w.webp" width="60%" height="60%" />

Solder the red 3.3 V wire to the junction of the two green LED resistors. Solder the black ground wire to the junction of the two red LED resistors.

<img src="images/project_led_gpio_status_smartplug_ssr_11_tlabel-3fb690ec89-512w.webp" width="60%" height="60%" />

[View full-size image](images/project_led_gpio_status_smartplug_ssr_11_tlabel.png)



#### Testing

Test the finished board before connecting it to a microcontroller pin. Connect the red and black wires to 3.3 V and `GND`.

Touch one of the signal wires to `GND`, then to 3.3 V. You should see a different LED light each time.

When that works, it's time to add the perfboard to your test setup: connect two wires to two of the GPIOs you use in this project (i.e. GPIO13 and GPIO14).

<img src="images/project_led_gpio_status_smartplug_ssr_13_t-b6f001a283-512w.webp" width="60%" height="60%" />

Connect the perfboard cables for *3.3V* and *GND* to your breadboard power rail, then connect the two *GPIO wires* to the two GPIOs.

Toggle each output in the test dashboard. Check that the corresponding pair lights one color at high and the other color at low.


> Tags: Single-GPIO Indicator, Two-LED Status Circuit, Push-Pull GPIO, Source And Sink Current, Perfboard

[Visit Page on Website](https://done.land/components/light/led/signalleds/bi-colorsignals/twoseparateled?006778081424241658) - created 2024-08-23 - last edited 2026-12-19
