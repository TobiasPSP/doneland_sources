<img src="/assets/images/light.png" width="80%" height="80%" />
 
# WS2811

> An External Three-Channel Driver For Addressable LEDs

You may find several LEDs on a WS2811 strip that always change color together. They share one small driver chip, so they count as one pixel in the software.

The WS2811 is the chip next to the LEDs on those strips. You tell it one color, and it adjusts the red, green and blue light for the whole group.



## Check The Circuit Behind The Strip Rating

If you bought a finished strip, use the voltage marked for the strip as a whole. Some 5 V WS2811 strips control each LED separately, while some 12 V strips control them in groups.

To find out what one pixel means on your strip, change one pixel in the software and see which lights respond together. The cut marks give you another clue.

If you’re wiring the bare chip, follow the manufacturer’s drawing. The voltage that powers the chip and the voltage its LED outputs can handle are separate ratings.

For a controller profile, check the exact chip revision. The bundled sheet describes 400 and 800 kbit/s modes and a low reset interval over 50 µs.

The current Worldsemi product page describes a reset interval over 280 µs for the listed device. Verify which applies to your hardware.

* [Bundled Worldsemi WS2811 datasheet](materials/ws2811_datasheet.pdf)
* [Worldsemi WS2811 product page](https://www.world-semi.com/web/index.php?classid=288&id=175&lanstr=en&topclassid=16)

> Tags: WS2811, External RGB Driver, Grouped Pixels, WS2811 Timing

[Visit Page on Website](https://done.land/components/light/led/programmable/ws2811?443508031819245134) - created 2024-03-01 - last edited 2026-12-19
