<img src="/assets/images/light.png" width="80%" height="80%" />
 
# SK6812

> Choosing And Wiring the RGB And RGBW SK6812 Variants

If you want your strip to have a separate white light at each pixel, look for an SK6812 strip sold as RGBW. Once you know which version you have, choose the matching setting and color order in your software.

## RGB And RGBW Wiring

Connect the data wire to `DIN` on the first LED. `DOUT` carries the signal to the next one.

Check the voltage the strip needs, and make sure the data signal from your microcontroller is high enough. Use the documentation for your exact RGB or RGBW strip.

<details><summary>What does the bundled SK6812 datasheet cover?</summary><br/>

It describes a 24-bit **RGB** part and lists a typical input switching threshold of 3.4 V when powered at 5 V. That typical value gives no guarantee that a 3.3 V data signal will work.

For RGBW, use the matching part or board documentation to choose the wiring, any level shifter and the software settings.

</details>

Test red, green and blue separately, and test white too if your strip includes it. If colors go wrong farther down the strip, check the selected pixel format and measure the voltage along the lit strip before changing the color order.

* [LEDCOLOR SK6812 RGB datasheet](materials/sk6812_datasheet.pdf)

> Tags: SK6812, RGBW, White Channel, RGBW Pixel Format

[Visit Page on Website](https://done.land/components/light/led/programmable/sk6812?415038031819243633) - created 2024-03-06 - last edited 2026-12-19
