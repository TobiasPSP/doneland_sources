<img src="/assets/images/light.png" width="80%" height="80%" />
 
# Dual Color LED

> Show two states with one LED package

A dual-color LED can show two states from one panel opening. Red and green are common. Check the colors and the number of legs before choosing one for your panel.

<img src="images/led_dual_overview_t-5ce92ddadc-427w.webp" width="50%" height="50%" />

## Two Leads Or Three?

Count the legs and confirm the connections in the drawing for your LED. The two-leg type changes color when you reverse the voltage. The three-leg types let you control the two colors separately.

| Package | Internal Connections | How To Control The Colors |
| --- | --- | --- |
| Two-lead bipolar | Two LEDs in anti-parallel | Reverse the voltage across the two leads. Use a current limit in either direction. |
| Three-lead common cathode | Both cathodes share one lead | Connect the common to the return and drive each anode through its own resistor. |
| Three-lead common anode | Both anodes share one lead | Connect the common to the supply and sink each cathode's current through its own resistor. |

<img src="images/led-bicolor-connections.svg" width="100%" height="100%" />

Leg length and position can give you a clue about each connection. A low-current diode test can help confirm it if the part’s markings are unclear.

If your circuit drives the two colors separately, give each color its own resistor. Use the voltage available to that color, the voltage the LED needs and the current you want to choose its resistor.

Turning on both colors can give you a third color if the light blends. With a two-leg LED, the circuit can switch between the two colors so quickly that they appear to blend.

See [single-GPIO bi-color signals](https://done.land/components/light/led/signalleds/bi-colorsignals/) for the trade-offs between the available drive circuits.

> Tags: Bi-Color LED, Common Anode, Common Cathode, Anti-Parallel LEDs

[Visit Page on Website](https://done.land/components/light/led/dualcolor?558728031318243445) - created 2024-03-01 - last edited 2026-12-19
