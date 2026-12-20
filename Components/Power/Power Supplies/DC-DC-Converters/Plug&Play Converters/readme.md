<img src="/assets/images/power.jpg" width="80%" height="80%" />


# Plug & Play DC-DC Converter Modules

> Ready-to-integrate DC-DC Converter Modules with Microcontroller, Screen, and User Interface

If you want an adjustable bench output with a built-in display and controls, look for an integrated converter module. You set the output from the front panel and read it on the screen. Use a separate meter when you need to verify the reading.

<img src="images/powersupply_xy_sk120x_display1_t.png" width="60%" height="60%" />

## Overview

Start with the voltage you have and the range of voltages you want to set with the knob. Use the [converter guide][parent-overview] to pick a *Buck* for stepping down, a *Boost* for stepping up, or a *Buck-Boost* if you need both.

Then check the current and power the board can deliver continuously at those voltages. The knob can let you select settings that the board or the device powering it can’t sustain.

The pictured [XY-SK120X](https://done.land/components/power/powersupplies/dc-dc-converters/plug&playconverters/xy-sk120x/) is one example.

## Use Cases

* **Bench supply:** Set the voltage, check the [current limit with a test load][parent-setting-the-current-limit], then connect your project. Verify display readings independently if accuracy matters.
* **Power and energy monitoring:** Use the onboard readings or logging within their documented ranges. Power is measured in W and accumulated energy in Wh.
* **Battery capacity testing:** Use a module with a documented discharge load or a separate electronic load. Verify the cutoff voltage for the battery and use the measured charge or energy to report capacity.
* **Battery or solar charging:** Use a system with a [charger matched to the battery][parent-battery-charging]. A general-purpose `CV/CC` module with a timer or energy counter is useful for supervised bench work within the battery's specified limits.

Follow the [shared bench checks][parent-choosing-and-testing-a-breakout-board] before relying on an unfamiliar board.

<img src="images/converter-module-controls.svg" width="100%" height="100%" />

### Protections

Many integrated boards display adjustable limit settings. Consult the manual for the exact board and firmware to find out which quantity is measured, what the units are and whether the action is regulation, shutdown or a warning.

| Setting | What to Check |
| --- | --- |
| Overcurrent and overpower (`OCP`, `OPP`) | Input or output measurement, trigger, and response. These are separate from steady output `CC` and short-circuit protection. |
| Low voltage and overvoltage (`LVP`, `OVP`) | Which terminals are monitored and the trip and restart thresholds. For a battery input, verify cutoff under load and use suitable pack protection. |
| Overtemperature (`OTP`) | Sensor location, fan behavior and shutdown threshold. An internal sensor reports board temperature, which can differ substantially from battery or load temperature. |
| Time, charge and energy limits | Some models use `OHP`, `OAP` and `OPH` for these settings. Verify the labels and units for your firmware. Elapsed time is typically shown in hours or minutes, charge in Ah or mAh, and energy in Wh. |

<img src="images/powersupply_xy_sk120_front_t.png" width="60%" height="60%" />

> [!IMPORTANT]
> Check the module's documentation for reverse polarity, reverse-current blocking and short-circuit behavior. An output-off button can stop regulation while a current path remains.

### Special Features

If you want to log readings or control the board from elsewhere, check which connections it offers. Some have a serial port, Wi-Fi, Bluetooth, infrared control or a way to export data.

If you’ll use it with a solar panel, find out whether it holds one panel voltage or actively tracks the point that gives the most power. [Solar Energy][parent-harvesting-solar-energy] explains how to tell.

[parent-overview]: ../#overview
[parent-harvesting-solar-energy]: ../#harvesting-solar-energy
[parent-setting-the-current-limit]: ../#setting-the-current-limit
[parent-battery-charging]: ../#battery-charging
[parent-choosing-and-testing-a-breakout-board]: ../#choosing-and-testing-a-breakout-board

> Tags: Integrated DC-DC Converter, Bench Power Supply, Converter Protection, Power Monitoring

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/plug&playconverters?067798011717254359) - created 2025-01-16 - last edited 2026-12-19
