<img src="/assets/images/light.png" width="80%" height="80%" />
 
# SK6822

> A Dual-Data RGB Pixel With Its Own Wiring And Timing

An SK6822 pixel has two paths for the color signal. If you’re using it to replace another type, check how your strip connects the backup path and what timing the new part expects.

## Check Both Data Paths

Follow the wiring diagram for your SK6822 and choose a controller setting that matches it. If you’re replacing a different LED, check the pinout, timing and order of the colors before connecting it.

<details><summary>What does the SK6822 Rev. 01 sheet specify?</summary><br/>

It shows an input and output for each of the two data paths. Each bit takes about 1.7 µs, and the 24-bit color data starts with red.

</details>

If your microcontroller sends a 3.3 V signal, check whether the LED’s data input can read it reliably. Check the LED’s power voltage separately.

The LEDCOLOR sheet lists 3.3–7.5 V under **absolute maximum ratings**, while the electrical measurements use 4.5–5.5 V. The first range cannot tell you whether it will work at 3.3 V.

* [LEDCOLOR SK6822 datasheet](materials/sk6822_datasheet.pdf)
* [Worldsemi WS2813 datasheet for comparison](materials/ws2813_datasheet.pdf)

> Tags: SK6822, Dual Data Input, Pixel Timing, RGB Channel Order

[Visit Page on Website](https://done.land/components/light/led/programmable/sk6822?435041031819243633) - created 2024-03-09 - last edited 2026-12-19
