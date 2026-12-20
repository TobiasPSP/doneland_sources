<img src="/assets/images/power.jpg" width="80%" height="80%" />

# LM5116 Buck Converter

> Choose and test a board built around the LM5116 step-down controller

The LM5116 is a buck controller. On boards that use it, separate power transistors and other parts do the work of supplying current to your project. Check the ratings for the complete board before buying or wiring it.

<img src="images/LM5116_all_w.png" width="90%" height="90%" />

## Set up the board you have

The pictured board comes with a small input-side switch and separate **CV** and **CC** adjustments. Verify the controls and their direction on your board before relying on them. Use a meter to set the voltage without your project connected.

For adjustable current regulation, use the [current-setting procedure with a rated test load](https://done.land/components/power/powersupplies/dc-dc-converters/#setting-the-current-limit). Use current-measuring equipment rated for the circuit, such as a suitable DC clamp meter. Confirm the result at the output instead of relying on the indicator LED alone.

## Check power and cooling

The controller’s datasheet gives a 6–100 V input range for the IC under its stated conditions. A finished board can have a lower limit. Its capacitors, switches, inductor, terminals and cooling determine its usable ratings, even when a listing says 20 A.

A load drawing 10 A at 12 V needs 120 W. A 24 V source would have to deliver 5 A even with no losses, so the real input current is higher. If the output starts to drop, measure the input voltage at the board and check the source’s current limit before changing the board’s setting.

[Data Sheet](materials/LM5116_datasheet.pdf)

> Tags: Buck, CC, CV, 20A, 36V

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/buck/lm5116?325130020426240854) - created 2024-02-27 - last edited 2026-12-19
