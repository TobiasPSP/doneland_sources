<img src="/assets/images/light.png" width="80%" height="80%" />
 
# MAX7219

> Control up to eight seven-segment digits or a grid of up to 64 LEDs

With a MAX7219, your program can tell the display what to show and get on with other work. The chip remembers the pattern and keeps lighting it. It can drive up to eight common-cathode digits or a grid of up to 64 LEDs.

<img src="images/led_matrix_max7219_angle_t-427w.webp" width="50%" height="50%" />

## Interface And Logic Levels

Wire data, clock and LOAD from the microcontroller, then connect a shared `GND` and power the module at its rated voltage. A typical MAX7219 board runs on 5 V.

To add another display, run `DOUT` to the next board’s data input.

If your microcontroller uses 3.3 V, check whether you need a level shifter. The MAX7219 requires at least 3.5 V to guarantee a high signal under the datasheet’s stated conditions.

<details><summary>Clock speed and related driver chips</summary><br/>

The MAX7219’s serial clock is rated up to 10 MHz. The MAX7221 supports SPI-compatible framing and slows the segment output edges to reduce electrical noise.

If you’re building around 3 V, check Analog Devices’ MAX6950 and MAX6951 and their separate requirements.

</details>

## Set Current And Brightness

On a ready-made board, check whether the resistor between `V+` and `ISET` is already fitted and what value it has. That resistor sets the current while a bar is lit. Use the chip’s brightness setting to change how long the bar stays on during its turn.

Before choosing the resistor, check how many digits you’ll scan, the LED’s pulsed current rating, and how much heat the driver can handle. The datasheet gives special limits when you scan only one to three digits.

Use the recommended operating ratings. An absolute maximum is a stress limit.

<details><summary>MAX7219 example ISET resistor values</summary><br/>

| Peak current (mA) | 1.5 V | 2.0 V | 2.5 V | 3.0 V | 3.5 V |
| --- | --- | --- | --- | --- | --- |
| 40 | 12.2k | 11.8k | 11k | 10.6k | 9.69k |
| 30 | 17.8k | 17.1k | 15.8k | 15k | 14k |
| 20 | 29.8k | 28k | 25.9k | 24.5k | 22.6k |
| 10 | 66.7k | 63.7k | 59.3k | 55.4k | 51.2k |

Values in the body are in kΩ. See the datasheet for the associated test conditions.

</details>

## Configure The Display

If you want to show numbers, use **Code B** mode and let the chip work out which bars to light. For a grid or a custom shape, use **no-decode** mode so your program can choose the individual lights.

Before sending the first pattern, set how many digits to scan and how bright they should be. Turn off display-test mode and bring the driver out of shutdown.

Check the board markings for power, data input and the output to the next board.

<img src="images/led_matrix_max7219_top_t-427w.webp" width="50%" height="50%" />

<img src="images/led_matrix_max7219_bottom_t-427w.webp" width="50%" height="50%" />

[View full-size image](images/led_matrix_max7219_bottom_t.png)

* [MAX7219/MAX7221 datasheet](materials/max7219_datasheet.pdf)
* [Analog Devices: Migrating to MAX6950/MAX6951](https://www.analog.com/en/resources/technical-articles/migrating-from-the-max7219-and-max7221-to-the-max6950-and-max6951-led-drivers.html)

> Tags: MAX7219, MAX7221, Common Cathode, Segment Current, Display Daisy Chain, 8x8 LED Matrix

[Visit Page on Website](https://done.land/components/light/led/7-segment/max7219?268130030026242123) - created 2024-03-28 - last edited 2026-12-19
