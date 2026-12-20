<img src="/assets/images/power.jpg" width="80%" height="80%" />

# LM2596 Buck Converter

> Step down a DC voltage with an LM2596 board

An LM2596 board can turn a higher DC voltage into a steady lower one, such as 5 V for a small project. Check whether the board comes with a fixed output or a screw for adjusting it.

Before connecting your project, measure the output at the board and check what the complete board can supply continuously. The chip is rated for 3 A under the manufacturer’s conditions. The board’s inductor, wiring and cooling can lower the usable current.

| LM2596 chip | What the datasheet specifies |
| --- | --- |
| Input voltage | 4.5–40 V for the adjustable version under the specified conditions |
| Output | Fixed 3.3 V, 5 V or 12 V versions, or an adjustable version covering 1.2–37 V with enough input headroom |
| Switching frequency | 150 kHz nominal |
| Current protection | Internal peak switch-current limiting and thermal shutdown |

A plain LM2596 regulates voltage. If the board claims to offer adjustable output current, verify that it has a separate circuit for that feature. Follow the [loaded current-setting procedure](https://done.land/components/power/powersupplies/dc-dc-converters/#setting-the-current-limit) for a board that supports it.

<details><summary>How does the chip’s ON/OFF pin work?</summary><br/>

A low level on `ON/OFF` turns the chip on. Check the datasheet’s guaranteed high and low levels before wiring this pin, and check whether your board exposes it. The datasheet lists about 80 µA typical shutdown current under its test conditions, measured for the chip.

</details>

[Data Sheet](materials/lm2596_datasheet.pdf)

> Tags: Buck, CC, CV, 3A, 40V, LM2596

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/buck/lm2596?489125041911245144) - created 2024-04-11 - last edited 2026-12-19
