<img src="/assets/images/power.jpg" width="80%" height="80%" />

# HW-816 Programmable Buck Converter

> Set a lower output voltage with push buttons and read it on the built-in display

The HW-816 is an LM2596 buck board with a three-digit display and four buttons. If you want to change the voltage in small steps, the buttons let you do that without turning a trim screw.

> [!CAUTION]
> The board provides constant voltage only. Use a charger designed for the battery if you need to charge one.

## Adjusting Output Voltage

Keep the device you plan to power disconnected while setting the board. The output must be lower than the input. The board described here needed roughly 1–2 V of headroom.

Use the **+** and **−** buttons by the edge of the board. On this version each press changes the setting by 0.02 V below 10 V, or by 0.1 V at higher settings. Check the output at the terminals with a meter before connecting your project.

## Measuring Input/Output Voltage

**IN/OUT** selects which voltage appears on the display. The nearby **IN** or **OUT** light shows the selection.

A short press of **ON/OFF** toggles the display on the board described here. A long press toggles the output. With nothing connected, the output voltage can take a few seconds to fall after switching off, so verify it with a meter before touching the wiring.

> [!CAUTION]
> Check the ratings of the complete board you bought, including cooling. The LM2596’s 3 A chip rating alone cannot establish what this board can supply continuously.

> Tags: Buck, HW-816, Programmable, Display

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/buck/lm2596/hw-816?499126041911245144) - created 2024-04-11 - last edited 2026-12-19
