<img src="/assets/images/light.png" width="80%" height="80%" />
 
# WS2812

> A One-Wire RGB Pixel With Revision-Specific Electrical And Timing Limits

You can control the colors on a WS2812 or WS2812B strip from one microcontroller data pin. Each LED comes with a small driver inside that handles its own colors. The same setup works for a matrix or a chain of separate modules.

When setting up a new strip, check which version you bought. The settings that work with an older one may need adjusting.

<img src="images/led_matrix_overview_t-d16d5a9465-427w.webp" width="50%" height="50%" />

<img src="images/led_matrix_16x16_angle_t-427w.webp" width="50%" height="50%" />

## Compare WS2812B Revisions

| Specification | Earlier Bundled Sheet | Bundled V5 Sheet |
| --- | --- | --- |
| Minimum input high | 0.7 × VDD, or 3.5 V at VDD = 5 V | 2.7 V in the listed 5 V, 25 °C test conditions |
| Reset low | Over 50 µs | Over 280 µs |

Check the marking or ask the vendor which version you have before using the numbers in the table.

The current each pixel draws and how fast it dims internally can vary by version too. When choosing how to power the strip, use the current given for that version or measure the strip you have.

## Test A New Strip

Connect the data wire to the end marked `DIN` and connect the grounds together. Test with a short chain first, sending red, green and blue separately to make sure every pixel updates.

If pixels keep showing an old color, check the voltage of the data signal and the pause your software leaves after sending a full set of colors. If the first pixel works but colors go wrong farther down, also measure the voltage along the strip while it’s lit.

* [Earlier Worldsemi WS2812B datasheet](materials/ws2812b_datasheet_original.pdf)
* [Worldsemi WS2812B V5 datasheet](materials/ws2812b_datasheet_revised.pdf)

> Tags: WS2812, WS2812B, NeoPixel, WS2812B Revisions, Reset Timing, Logic Threshold

[Visit Page on Website](https://done.land/components/light/led/programmable/ws2812?238337031419241823) - created 2024-03-02 - last edited 2026-12-19
