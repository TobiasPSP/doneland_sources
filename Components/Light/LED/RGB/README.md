<img src="/assets/images/light.png" width="80%" height="80%" />
 
# RGB LED

> Wiring And Mixing Colors With Conventional RGB LEDs

If you want one indicator to show several colors, an RGB LED gives you three little lights in one package. You choose the color you see by changing how brightly red, green and blue shine.

If you want the package to include a separate white LED as well, look for RGBW.

<img src="images/led-rgb-color-mixing.svg" width="100%" height="100%" />

<img src="images/rgbled_t-256w.webp" width="30%" height="30%" />

## Identify The Common Terminal

Look for the pin drawing before wiring the LED. Many RGB LEDs with legs have three color pins and one shared pin, while others give you two pins for each color.

A four-pin [programmable LED](https://done.land/components/light/led/programmable/) can look similar. Its pins carry power and data, so it needs different wiring.

## Drive And Balance The Channels

Give each color its own [resistor or driver channel](https://done.land/components/light/led/current/). Choose the resistor for the voltage that color needs and the current you want.

When the colors share a cathode, the circuit sends current into each color pin. When they share an anode, the circuit draws current out of each color pin.

Add up the current through every lit color when checking the shared pin’s limit.

To dim a color, you can switch it on and off so quickly it looks steady. This is called PWM. Changing how long the LED stays on during each pulse changes how bright it looks.

Keep the current within the LED’s rating while it’s on. For white, adjust the colors by eye with the diffuser fitted and in the light where you’ll use it.

<details><summary>Why can equal settings look tinted?</summary><br/>

The three LEDs don’t give the same visible brightness at equal settings. The eye is also more sensitive to some wavelengths than others, so equal on-time for red, green and blue rarely looks neutral.

</details>

* [Texas Instruments: RGB color mixing with PWM and separate current-limiting resistors](https://www.ti.com/lit/an/slaa979/slaa979.pdf)

> Tags: RGB LED, RGBW, PWM Dimming, Color Mixing, Common Anode, Common Cathode

[Visit Page on Website](https://done.land/components/light/led/rgb?698156031318243445) - created 2024-03-03 - last edited 2026-12-19
