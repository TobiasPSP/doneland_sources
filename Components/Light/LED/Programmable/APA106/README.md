<img src="/assets/images/light.png" width="80%" height="80%" />
 
# APA106

> An RGB Indicator LED With Its Own Driver Inside

If you want to tell a single status light what color to show, try an APA106. It looks like an LED with legs and already has a driver chip inside. The manufacturer drawings show 5 mm and 8 mm versions.

<img src="images/led_apa106_single_back_t-171w.webp" width="20%" height="20%" />

## Check The Package Before Wiring

Use the F5 or F8 drawing to find which way the LED faces. On those drawings, pin 1 is `DIN`, pin 2 is `VDD`, pin 3 is `GND` and pin 4 is `DOUT`.

Connect the microcontroller’s data wire to the first LED’s `DIN` pin. If you add another APA106, connect `DOUT` on the first LED to `DIN` on the next.

Choose a library setting for APA106 and test it on the LED you have.

<details><summary>Why check the timing on this part?</summary><br/>

The feature list and timing table in the bundled sheet suggest different bit rates. If you’re substituting this LED for another type, verify the signal on the actual part before relying on compatibility.

</details>

* [LEDCOLOR APA106 package and timing data](materials/apa106_datasheet.pdf)

> Tags: APA106, Through-Hole Addressable LED, APA106 Pinout, RGB Status Pixel

[Visit Page on Website](https://done.land/components/light/led/programmable/apa106?796124032028242312) - created 2024-03-15 - last edited 2026-12-19
