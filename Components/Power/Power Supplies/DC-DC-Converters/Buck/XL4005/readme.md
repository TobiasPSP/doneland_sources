<img src="/assets/images/power.jpg" width="80%" height="80%" />

# XL4005 Buck Converter

> Check the board’s voltage controls and continuous current before use

A board built around the XL4005 can give your project a steady lower voltage. Check which adjustments are already fitted before choosing a board.

<img src="images/xl4005_example_w.png" width="70%" height="70%" />

> [!CAUTION]
> On the pictured board, the third adjustment set an indicator threshold. The tested board limited output at around 1 A. Check each adjustment with a meter and a rated test load before choosing this board for a project.

## Check the chip and board ratings

| Chip specification | Value |
| --- | --- |
| Input operating range | 5–32 V |
| Adjustable output range | 0.8–30 V, with enough input headroom |
| Switching frequency | 300 kHz |

XLSEMI rates the chip for a 5 A load under the datasheet’s conditions. Use the complete board’s rating and check its temperature under the load you plan to run.

Set and measure the output before connecting your project. If the board supports adjustable output current, use the [current-setting procedure with a rated test load](https://done.land/components/power/powersupplies/dc-dc-converters/#setting-the-current-limit). For battery charging, choose a [charger matched to the battery](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/).

[Data Sheet](materials/XL4005_datasheet.pdf)

> Tags: Buck, CC, CV, 32V, 5A

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/buck/xl4005?334106020426240854) - created 2024-02-27 - last edited 2026-12-19
