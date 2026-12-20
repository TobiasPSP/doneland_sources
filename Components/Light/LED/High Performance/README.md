<img src="/assets/images/light.png" width="80%" height="80%" />
 
# High Performance LED

> Selecting A Driver, Heatsink, And Optics For High-Power LEDs

When you want an LED to light an area, start with how much light you need and where it should go. Choose the LED, its driver, the lens and the heatsink together.

## What To Read In The Datasheet

* **Light output:** Compare the amount of light at the same current and temperature inside the LED. Allow for the lens or reflector when you compare finished lights.
* **Electrical limits:** Check the voltage the LED needs and the recommended current for steady or brief pulses. Make sure the driver can supply that current over the needed voltage range. The advertised wattage on a generic board does not establish its safe current.
* **Thermal limits:** Check the maximum junction temperature, the thermal resistance to the specified solder or case point, and the manufacturer's derating guidance.

<img src="images/led_generic_3w_angle_t-ff694e5a18-427w.webp" width="50%" height="50%" />

<img src="images/led_generic_3w_array_t-9a38aec670-427w.webp" width="50%" height="50%" />

## Driver And Heatsink

Start with a [driver that keeps the current steady](https://done.land/components/light/led/current/) and matches your LED’s rating.

If the LED already comes on a metal star board, the board helps spread the heat. Mount the board against a heatsink or chassis with a suitable layer between them to carry the heat across.

Check whether the pads or board need to be electrically insulated from the metal they’re mounted on.

<img src="images/led_cree_star_row_t-ddd15953e2-427w.webp" width="50%" height="50%" />

<img src="images/led-junction-thermal-path.svg" width="100%" height="100%" />

Let the light warm up and measure at the point named in its datasheet. Use that reading to check whether the LED itself will stay within its temperature limit.

A cooler board, or even running at one-third of the seller’s claimed power, doesn’t establish a safe limit for an unknown LED.

<details><summary>How do I estimate the temperature inside the LED?</summary><br/>

Measure at the solder point specified in the datasheet and use the listed junction-to-solder-point thermal resistance to estimate the junction temperature.

For a conservative heat estimate, you can count all the electrical power going into the LED as heat. Use the temperature reading once it has stopped rising.

</details>

<img src="images/heatsink_t-cc92684a0b-427w.webp" width="50%" height="50%" />

<img src="images/led_cree_star_side_t-2790ee58bb-427w.webp" width="50%" height="50%" />

## High-Power RGB And RGBW

Stay within each color’s current rating, and also check how hot the board gets when several colors are on. Even LEDs with separate pins can share the same path for heat.

Two colors can look very different in brightness at the same current or power. Adjust them by how they actually look in the finished light.

<img src="images/led_cree_star_rgb_single_angle_t-679c3dc3f0-427w.webp" width="50%" height="50%" />

<img src="images/led_cree_star_rgb_single_top_t-c76e3d2d67-427w.webp" width="50%" height="50%" />

For examples from second-hand equipment, see [Hänsch high-performance LEDs](https://done.land/components/light/led/highperformance/emergencylights/).

* [Cree LED: Thermal Management of XLamp LEDs](https://assets.cree-led.com/a/da/x/XLamp-Thermal-Management.pdf)
* [Cree LED: XLamp XP and XT families](https://www.cree-led.com/products/leds/xlamp/xp-xt/)

> Tags: High-Power LED, LED Thermal Design, Junction Temperature, Heatsink, LED Star Board, Constant Current Driver

[Visit Page on Website](https://done.land/components/light/led/highperformance?198478031411241041) - created 2024-03-19 - last edited 2026-12-19
