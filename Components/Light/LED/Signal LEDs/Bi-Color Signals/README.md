<img src="/assets/images/convert.jpg" width="80%" height="80%" />
 
# Single-GPIO Bi-Color Signals

> Designing A Bi-Color Signal Driven By A Single GPIO

If you want one indicator color when a pin is high and another when it’s low, start with the pin you already use. A pin that actively drives both states is called **push-pull**. The design below depends on how the lights are wired inside the LED you choose.

## Design Approaches

| Approach | Benefits | What To Check |
| --- | --- | --- |
| [Two separate LEDs on one GPIO](https://done.land/components/light/led/signalleds/bi-colorsignals/twoseparateled/) | Uses the same GPIO and separate current limits for the colors | Source and sink drive, reset and high-impedance state, and shared rail voltage |
| [Two-lead bipolar bi-color LED](https://done.land/components/light/led/signalleds/bi-colorsignals/bipolarbicolorled/) | One small lamp for both colors | Requires opposite polarity across the package, using two outputs or an external inverter |
| [Three-lead dual-color LED](https://done.land/components/light/led/dualcolor/) | Drive the two dies independently | Usually needs separate channel control and a current limiter per die |

Try the indicator while the microcontroller starts, sleeps and resets. At those times the pin may be floating or may only be able to pull to ground. Either can change which light you see.

If the same pin switches another device, make sure the LED circuit still leaves it with the voltage and current it needs. Keep the indicator on the low-voltage control side.

> Tags: Single-GPIO Indicator, Bi-Color LED, GPIO Source And Sink, Status At Reset

[Visit Page on Website](https://done.land/components/light/led/signalleds/bi-colorsignals?288563081521244352) - created 2024-08-11 - last edited 2026-12-19
