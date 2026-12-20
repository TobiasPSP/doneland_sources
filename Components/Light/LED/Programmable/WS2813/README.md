<img src="/assets/images/light.png" width="80%" height="80%" />
 
# WS2813

> An Addressable RGB LED With A Backup Data Path

If you’re putting a strip somewhere hard to reach, a WS2813 strip can help keep the lights farther along working after a single pixel fails. The strip does this by giving the color signal a backup path.

That only helps if the backup path is wired and still works. If the strip loses power or both data paths are interrupted, the lights after the break stop updating.

## Wiring The Backup Input

Check what the strip instructions say to do with the backup input at the first LED. Some strips give you a separate wire to connect. On others, the manufacturer already makes the connection on the board.

In the bundled Worldsemi drawing, `DIN` is the main input, `BIN` is the backup input, and the output passes data onward to the next pixel.

## Compare With WS2812B

If you use a WS2812-style library, check that it meets the WS2813 timing and that your board handles the backup connection as it should.

If your controller sends a 3.3 V signal, check whether it needs a level shifter. The bundled WS2813 sheet gives a high-input requirement of 0.7 × VDD, or 3.5 V on a 5 V strip under the stated conditions.

Shortening the wire can’t make a 3.3 V signal meet that requirement.

<details><summary>Which timing and current figures should I look up?</summary><br/>

The bundled datasheet specifies a reset pause held low for more than 280 µs. It also gives different LED currents for WS2813A/B and WS2813C/D, so check the suffix before working out how much current the strip needs.

</details>

* [Worldsemi WS2813 datasheet](materials/ws2813_datasheet.pdf)

> Tags: WS2813, Backup Data Input, Breakpoint Continuation, WS2813 Variants

[Visit Page on Website](https://done.land/components/light/led/programmable/ws2813?513508031819245134) - created 2024-03-04 - last edited 2026-12-19
