<img src="/assets/images/power.jpg" width="80%" height="80%" />


# Plug & Play DC-DC Converter Modules

> Ready-to-integrate DC-DC Converter Modules with Microcontroller, Screen, and User Interface

Integrated modules combine a DC-DC converter with a display, push buttons and often a rotary control. You can set and monitor a bench output without adding separate meters or controls.

<img src="images/powersupply_xy_sk120x_display1_t.png" width="60%" height="60%" />

## Overview

Choose the [converter topology][parent-overview] by comparing your input and output ranges. A *Buck* requires input headroom, a *Boost* steps up, and a *Buck-Boost* can cover both. Check the combined voltage, current and continuous power limits. A knob can let you select settings that your source or the module cannot sustain. The pictured [XY-SK120X](https://done.land/components/power/powersupplies/dc-dc-converters/plug&playconverters/xy-sk120x/) is one example.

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

Some modules provide a serial interface, Wi-Fi, Bluetooth, infrared control or data export. For solar use, verify whether the module regulates a fixed panel voltage or actively tracks the maximum power point. See [Solar Energy][parent-harvesting-solar-energy] for the distinction.

## Use Cases

* **Bench supply:** Set the voltage, check the [current limit with a test load][parent-setting-the-current-limit], then connect your project. Verify display readings independently if accuracy matters.
* **Power and energy monitoring:** Use the onboard readings or logging within their documented ranges. Power is measured in W and accumulated energy in Wh.
* **Battery capacity testing:** Use a module with a documented discharge load or a separate electronic load. Verify the cutoff voltage for the battery and use the measured charge or energy to report capacity.
* **Battery or solar charging:** Use a system with a [charger matched to the battery][parent-battery-charging]. A general-purpose `CV/CC` module with a timer or energy counter is useful for supervised bench work within the battery's specified limits.

Follow the [shared bench checks][parent-choosing-and-testing-a-breakout-board] before relying on an unfamiliar board.

[parent-overview]: ../#overview
[parent-harvesting-solar-energy]: ../#harvesting-solar-energy
[parent-setting-the-current-limit]: ../#setting-the-current-limit
[parent-battery-charging]: ../#battery-charging
[parent-choosing-and-testing-a-breakout-board]: ../#choosing-and-testing-a-breakout-board

> Tags: Integrated DC-DC Converter, Bench Power Supply, Converter Protection, Power Monitoring

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/plug&playconverters?067798011717254359) - created 2025-01-16 - last edited 2026-12-20
