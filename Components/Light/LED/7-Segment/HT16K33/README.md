<img src="/assets/images/light.png" width="80%" height="80%" />
 
# HT16K33

> Control a numeric display or grid of LEDs over two shared wires

If you want to add a readout or a grid of LEDs, a board with an HT16K33 driver handles the lighting for you. Your program tells it what to show over a shared two-wire connection called I²C. Some boards also let the chip read buttons.

<img src="images/led_matrix_ht16k33_angle_t-9a078c60b3-427w.webp" width="50%" height="50%" />

## Display Capacity

When buying a ready-made board, check how many digits or dots it gives you. The full-size **HT16K33A** can control up to 128 lights in a 16 × 8 grid.

How many digits you can use depends on how the board connects them to the chip. A smaller chip package or breakout board may give you fewer connections.

Brightness uses 16 digital levels. The chip also supports hardware blink at 0.5 Hz, 1 Hz or 2 Hz.

For a bare chip, follow Holtek's display connection example and output-current limits, and check the LED ratings for the resulting scan duty.

## Connect A Breakout Board

<img src="images/led_matrix_ht16k33_top_t-427w.webp" width="50%" height="50%" />

If your microcontroller uses 3.3 V, check the breakout before wiring it. Find out which voltage the board pulls the I²C lines up to and whether it already converts between the two signal voltages.

<details><summary>Why can a 5 V HT16K33A need a level shifter?</summary><br/>

The HT16K33A is specified for 4.5–5.5 V operation. At 5 V, its inputs need at least 0.7 × VDD, or 3.5 V, to guarantee a high reading.

A breakout with built-in level shifting may work with a 3.3 V microcontroller. Check the breakout’s own instructions.

</details>

Check the board’s address jumpers and scan for the address it uses. If it responds and the screen stays dark, check that the chip’s timing circuit and display are enabled. Then turn on one light from your program to see where it appears.

* [Holtek HT16K33A datasheet](materials/ht16k33_datasheet.pdf)
* [Holtek application example](https://www.holtek.com/webapi/116745/an0363env110.pdf)

> Tags: HT16K33, I2C LED Driver, Display RAM, LED Key Scan, 14-Segment Display

[Visit Page on Website](https://done.land/components/light/led/7-segment/ht16k33?243188030026242123) - created 2024-03-28 - last edited 2026-12-19
