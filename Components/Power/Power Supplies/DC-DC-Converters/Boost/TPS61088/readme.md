<img src="/assets/images/power.jpg" width="80%" height="80%" />

# TPS61088

> Step up a low DC voltage with a TPS61088 board and check what it can supply under load

If you want a compact board that can raise a battery voltage, a [TPS61088](materials/tps61088_datasheet.pdf) module is one option. Check how much current it can supply at the lowest input voltage you expect, and look at the cooling the actual board provides.

<img src="images/tps61088_board_t.webp" width="60%" height="60%" />

## Overview

TI specifies 2.7–12 V input and 4.5–12.6 V output for the chip under its stated conditions. This is a boost chip so the selected output must be compatible with the input throughout its range.

The chip’s 10 A figure describes its switch, and the datasheet gives peak switch-current limits for particular settings and operating modes. Use the complete board’s rating and measured temperature to judge the current you can draw at the output.

## TPS61088 Breakout Board

The pictured compact board is sold in versions preset to 5 V, 9 V or 12 V. Verify the board markings and measure the output with your project disconnected.

<img src="images/tps61088_top_t.webp" width="70%" height="70%" />

### Output Voltage

On the board shown, a solder bridge selects the preset output. Match the pad markings and wiring to the board you have before changing anything. Set up and measure the output using a current-limited source before connecting your project.

<details><summary>How did the pictured board set its output voltage?</summary><br/>

The photographed version uses a resistor divider and has pads marked `5V`, `9V`, `12V` and `ADJ`. The notes for this board reported a 56 kΩ lower resistor and upper resistors of 182 kΩ, 360 kΩ and 504 kΩ at the presets. Treat these as board-specific observations and verify the actual divider and allowed output range before modifying another board.

For a verified 56 kΩ lower resistor, the nominal upper resistance is `(VOUT − VREF) × 56 kΩ / VREF`. At 6 V and 1.212 V reference this gives about 221 kΩ. The datasheet gives separate feedback reference values for pulse-skipping and forced PWM operation.

</details>

## Performance

Begin with the current you need at the output. Test with a rated load and measure what the board draws from the source. Check whether the board holds voltage as it warms up and when the load changes suddenly.

<details><summary>What did the comparison boards deliver on the bench?</summary><br/>

In the comparison reported here, the TPS61088 board supplied about 1.5 A at 12 V from 3.7 V. The [MT3608](materials/mt3608_datasheet.pdf) board supplied about 0.3 A at the same conversion. These measurements describe the boards tested and the conditions used.

<img src="images/mt3608_t.webp" width="30%" height="30%" />

A board designed for a higher continuous output may need more space for cooling.

<img src="images/boost_large_t.webp" width="70%" height="70%" />

The table below records earlier bench observations with cooling. It does not establish a safe continuous rating or guarantee that another board will achieve the same result. Some observations exceed the rating quoted for the board.

| Input Voltage | Output Voltage  | Observed Output Current  | Observed Output Power  | Ripple (typ, mVpp) |
| --- | --- | --- | --- | --- | 
| 3V | 5V  | 3.78A | 18.9W | 20-73  |
| 3V | 9V | 2.10A | 18.9W | 18-116 |
| 3V | 12V | 1.57A | 18.8W |
| 4V | 5V | 5.04A | 25.2W | 30-68  |
| 5V | 9V | 3.50A | 31.5W | 20-88 |
| 5V | 12V | 2.62A | 31.4W|
| 7V | 9V | 4.90A | 44.1W|
| 7V | 12V | 3.67A | 44.1W  |
| 9V | 12V | 4.72A | 56.6W |

</details>

## PWM vs. PFM Mode

For a lightly loaded battery project, letting the board switch less often can reduce losses. If switching noise matters, a fixed switching pattern makes the noise easier to characterize and filter.

<img src="images/tps61088_pfmpwm.webp" width="100%" height="100%" />

When `MODE` is left open, the TPS61088 can switch between light-load `PFM` operation and `PWM` as the load rises. Pulling `MODE` low forces PWM. Confirm how the pad on your specific board connects before modifying it.

> Tags: Boost, Voltage, Regulator, Constant Voltage, Constant Current, CV, CC, DC-DC, Whine, Coil Whine

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/boost/tps61088?385649111716250802) - created 2025-11-15 - last edited 2026-12-19
