<img src="/assets/images/power.jpg" width="80%" height="80%" />


# XY-SK120X

> Set up an XY-SK120X as an adjustable bench output

Use an XY-SK120X when you want to set and read the voltage and current from a bench supply’s front panel. The module comes with a screen, buttons and a control knob. Check the limits of your version and the source that will power it.

<img src="images/powersupply_xy_sk120x_display1_t.png" width="60%" height="60%" />

## What to check before connecting a load

- **Slow Current Feedback:** The constant current feedback mechanism can be slow, resulting in temporary current spikes before regulation stabilizes. This may be unsuitable for very sensitive loads.

    <img src="images/powersupply_xy_sk120x_back_t.png" width="60%" height="60%" />

- **Thermal Management:** The integrated heat sink and fan are inadequate for prolonged operation at maximum ratings. For extended high-power use (e.g., battery charging), you will need to either upgrade cooling or reduce the load.

    <img src="images/powersupply_xy_sk120x_backside_t.png" width="60%" height="60%" />

## Setup

Keep the power disconnected while wiring. Check the labels on the back of your module before connecting its input or output.

| Terminal | Description |
| --- | --- |
| VIN+ | *6-36V* input |
| VIN- | *ground* |
| OUT- | *ground* |
| OUT+ | *0-36V* output |

<img src="images/powersupply_xy_sk120x_connectors_t.png" width="60%" height="60%" />

For a bench supply, connect a suitable DC source to **VIN+** and **VIN−**. Check the ratings for your module version and choose a source that can supply the needed power after allowing for conversion losses.

> [!TIP]
> Choose an input voltage that stays within the module’s range and gives you the output you need. Check the efficiency and cooling under that load before relying on a high-power setting.

Check the polarity at **OUT+** and **OUT−**. Set up and measure the output before connecting your project, and use terminals and wires rated for the current you need.

<img src="images/powersupply_xy_sk120x_wiring1_t.png" width="80%" height="80%" />

## Basic Operation

The steps below use **ON/OFF**, **V-SET** and **I-SET** on the version pictured. Check the startup setting on your firmware with your project disconnected.

<details><summary>What do the other button presses do?</summary><br/>

| Button  | Purpose |
| --- | --- |
| ON/OFF | *Off (pulsating red):* Short press wakes the unit.<br>*On (solid red):* Short press toggles power output (*on/off*).<br>Long press resets *Ah/Wh metering*.<br>*Off:* Long press sends the unit to sleep mode. |
| Rotary Encoder | Turn to adjust settings.<br>*Not in a setting:* Short press cycles displayed unit.<br>*In a setting:* Short press confirms input.<br>Long press toggles key lock. |
| SW | Short press toggles between input and output voltage.<br>Long press enters/exits system menu. |
| V-SET | *Not in system menu:* Short press enters/exits CV (voltage) settings.<br>*In system menu:* Advances to next setting.<br>Long press enters/exits data group menu. |
| I-SET | *Not in system menu:* Short press enters/exits CC (current) settings.<br>*In system menu:* Returns to previous setting.<br>Long press enters/exits data group menu. |

</details>

### Waking the Module

On the version shown, a pulsing red light means the module is asleep. Press **ON/OFF** to wake it.

> [!TIP]
> The system settings allow you to configure whether the unit powers on or remains off after receiving input power.

When activated, the button's light changes to *solid red*, and the screen powers on. The power output remains off until explicitly enabled. The display shows the current settings for *voltage* and *current* (*CV* and *CC*).

<img src="images/xy-sk120x-output-states.svg" width="100%" height="100%" />

### Setting Voltage and Current

With the output off, press **V-SET** to set the voltage or **I-SET** to set the current limit. Turn the knob to change the value and press the knob to move between digits. Press the same setting button again to confirm.

Check the output with a meter before connecting your project, and verify the current setting with a rated test load if the limit matters to the device.

### Turning Output Power On or Off

Press **ON/OFF** to enable the output using the displayed settings. The button turns green. Press **ON/OFF** again to disable the output, and the button turns steady red.

On the version shown, hold **ON/OFF** for more than five seconds to put the module to sleep. The screen goes dark and the button pulses red.

## Overview

Check the exact model and firmware before buying. The XY-SK120X shown here comes with backlit buttons, a rotary control and a 1.8-inch display.

### Key Features

The pictured module is sold as 120 W and 6 A. Check its continuous ratings for your setup.

Some versions support serial control and offer optional Wi-Fi or infrared accessories. Consult the manual for your version before relying on an external sensor, serial commands or solar features.

### Accuracy

The display shows hundredths of a volt. Use a meter when you need to verify its reading.

<img src="images/powersupply_xy_sk120x_accuracy_t.png" width="60%" height="60%" />

Both voltage and current can be calibrated through the system menu for improved accuracy.

> [!IMPORTANT]
> High-latency control circuits for *constant voltage* and *constant current* modes may cause temporary overshoots, affecting sensitive loads.

### 3rd Generation

The *XY-SK120X* modules currently on the market use a third-generation motherboard with **gold plating** for improved reliability and performance. Build quality is generally good.

The similarly named *XY-SK120* uses an older board design.

<img src="images/powersupply_xy_sk120_front_t.png" width="60%" height="60%" />

The *XY-SK120* lacks backlit buttons and uses basic foil buttons instead.

<img src="images/powersupply_xy_sk120back_t.png" width="60%" height="60%" />

> [!TIP]
> Avoid the older *XY-SK120* model. Ensure you order the *XY-SK120X* variant for the updated features and better design.

### Dimensions

<details><summary>What size opening and space does the module need?</summary><br/>

Dimensions for the *XY-SK120X* module are as follows:

| Item                        | Description                  |
|-----------------------------|------------------------------|
| Front size                  | *86mm x 45mm*               |
| Recommended opening size    | *81.6mm x 40.6mm*           |
| Body dimensions             | *81mm x 40mm x 50mm*        |
| Rotary knob height          | *12mm*                      |
| Rotary knob diameter        | *13mm*                      |
| Weight                      | *118g*                      |
| Buzzer                      | Yes, configurable           |
| Fan                         | Yes, activates at *1A* load |

</details>

### Data Groups

<details><summary>How do I recall a saved setting?</summary><br/>

The module supports ten *data groups*, which allow you to store and quickly access different settings.

1. Long-press *V-SET* to enter the data group menu. The current group displays as *Cd0* through *Cd9*.  
2. Use the rotary encoder to select a data group. The settings for *voltage* and *current* appear on the screen.  
3. Press the rotary encoder to activate the selected group.

</details>

### Advanced Functions

#### Constant Power Mode

The module supports *Constant Voltage (CV)*, *Constant Current (CC)*, and *Constant Power (CP)* modes. While CV and CC modes are accessible via dedicated buttons, enabling *CP* requires navigating the system menu. 

> [!WARNING]
> *Constant Power* mode adjusts the output voltage automatically to maintain the specified power. This may result in unexpected voltage levels that could damage connected devices.

<details><summary>How do I enable constant-power mode on the pictured firmware?</summary><br/>

To enable *Constant Power* mode:

1. Long-press *SW* to enter the system menu.  
2. Navigate to *-CP-* using the rotary encoder.  
3. Change the setting to *ON* and press the rotary encoder to confirm.  
4. Exit the menu by long-pressing *SW*.  

When *CP* is active, a *CW* icon appears on the display. Adjust *constant power* settings by pressing *I-SET*.

</details>

### System Menu Settings

<details><summary>Where are the other firmware settings?</summary><br/>

| Setting | Description |
| --- | --- |
| bEP | Enable/disable buzzer. |
| b-L | Adjust LCD brightness. |
| C-F | Set temperature unit (°C or °F). |
| FET | Default rotary adjustment (voltage, current, off). |
| Add | Device address for serial interface. |
| bRE | Baud rate for serial interface. |
| PPT | MPPT mode for solar charging. |
| -CP- | Enable/disable *Constant Power* mode. |
| bCH | *New setting:* Battery Charging Mode |
| bTF | Charging cutoff current. |
| CLU | Calibrate output voltage. |
| CLA | Calibrate output current. |
| ZER0 | Current zero calibration. |
| CL0F | Turn off output during data group changes (recommended). |
| POFF | *New setting:* can turn on the device immediately when input power is connected |
| RET | Restore factory settings. |
| UER | Display firmware version. |

</details>

## Protections

The module supports the following protections, with user-configurable thresholds:

<details><summary>Which adjustable protection settings does the module list?</summary><br/>

| Protection | Supported |
| --- | --- |
| **Over-Current Protection (OCP)** | Yes |
| **Over-Power Protection (OPP)** | Yes | 
| **Under-Voltage Protection (LVP)** | Yes |
| **Over-Voltage Protection (OVP)** | Yes |
| **Over-Temperature Protection (OTP)** | Yes |
| **Over-Timeout Protection (OHP)** | Yes |
| **Over-Capacity Protection (OAP)** | Yes |
| **Over-Energy Protection (OPH)** | Yes |
| **Output Reverse Connection Protection** | No |

</details>

### Missing Output Reverse Connection Protection

The module lacks protection against a battery connected in reverse. Check polarity. For charging, use a [charger matched to the battery chemistry](https://done.land/components/power/powersupplies/battery/chargers/charge-discharge/).

### Latency

Certain protections have a significant latency, potentially causing temporary overshoots in current or voltage.

> Tags: Switching, Power Supply, Voltage, Current, Integrated, Module, Charging, Lab Bench

[Visit Page on Website](https://done.land/components/power/powersupplies/dc-dc-converters/plug&playconverters/xy-sk120x?104296011717254359) - created 2025-01-16 - last edited 2026-12-19
