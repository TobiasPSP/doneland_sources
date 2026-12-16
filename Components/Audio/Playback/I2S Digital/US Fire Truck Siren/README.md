<img src="/assets/images/amplifier.png" width="80%" height="80%" />


# US Fire Truck Emergency Sound Generator

> Real-Time I²S Sound Synthesizer for Mechanical Sirens, Electronic Wails, and Air Horns

With just 3-5 bucks' worth of electronic components, you can build a fully interactive US fire truck emergency sound generator that simulates a powerful Federal Q2-style mechanical siren, an electronic wail, and a pneumatic air horn.

All three sounds can be controlled independently using push buttons and can play simultaneously.

[▶ Play the Fire Truck Siren audio demo (*recorded directly from the synthesizer*)](https://powershell.one/Fire-Truck-Siren/demo.html)


<img src="images/siren_usfiretruck_overview.webp" width="70%" height="70%" />


[<img src="images/install-firmware.png" width="300">](https://powershell.one/Fire-Truck-Siren/)

This project builds on the [German Fire Truck Compressor Martinshorn](https://done.land/components/audio/playback/i2sdigital/sirengenerator/), but takes things a significant step further: rather than playing back prerecorded audio, it synthesizes emergency sounds in real time.

This makes it possible to reproduce the physical behavior of a mechanical siren and control it interactively, just like the real thing.


## Overview

This project reproduces three characteristic emergency sounds found on heavy US fire trucks:

* **Mechanical Siren:**    
  A powerful, manually controlled mechanical siren modeled after the Federal Q2.
* **Electronic Wail:**    
  A continuously repeating, higher-frequency electronic siren.
* **Air Horn:**    
  A powerful pneumatic horn used to clear the street.

In addition, a simulated mechanical brake can bring the spinning siren to a stop, and an optional fifth push button can control external warning lights.

<img src="images/siren_usfiretruck_buttons_front.webp" width="50%" height="50%" />


### Technical Challenges

While this may seem like simply playing back different *content*, it is technically a whole new level:

* **Mechanical Siren:**    
  Mechanical sirens do not necessarily wail up and down in a predetermined pattern. The operator can power the motor at any time, and when power is released, the rotor coasts down naturally.

  To reproduce this behavior, the synthesizer uses mathematical models of motor acceleration, inertia, friction, and braking. The acceleration and deceleration are nonlinear, reflecting the characteristic behavior of a real mechanical siren.

  The instantaneous rotor speed determines not only the pitch but also the acoustic composition of the sound, including harmonics, sidebands, modulation, and mechanical noise.

* **Acoustic Authenticity:**    
  All three sounds are synthesized from mathematical models derived from recordings of real emergency sound systems. No prerecorded audio samples are required during operation.

  Extensive spectral analysis, frequency-band energy comparisons, and iterative listening tests help ensure that the synthesized sounds closely resemble their real-world counterparts.

* **Computation:**   
  Since all three sounds must be able to play simultaneously, the synthesizer needs particularly efficient algorithms tailored to the strengths of microcontrollers.

  Carefully designed lookup tables and fixed-point arithmetic replace computationally expensive per-sample calculations, enabling uninterrupted real-time audio generation even on an inexpensive ESP32-S2.

All firmware, acoustic models, and technical documentation [can be found here on GitHub](https://github.com/TobiasPSP/Fire-Truck-Siren/blob/main/README.md).


## Parts

Only a few parts are needed for this project. The basic setup consists of a microcontroller, an I²S amplifier, four push buttons, and a speaker.

Indicator LEDs, an OLED status display, and external warning lights are all optional.


### I²S-compatible MCU board

In this project, I am using an affordable [ESP32-S2 Mini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/s2mini/).

<img src="images/sirengenerator_s2.webp" width="30%" height="30%" />

You can use other I²S-compatible microcontrollers with sufficient computational resources. However, the automatic firmware uploader expects an *ESP32-S2 Mini*. If you use a different MCU, you may need to [adapt and compile the firmware](https://github.com/TobiasPSP/Fire-Truck-Siren) yourself.


> [!NOTE]
> The hardware chosen for this example was largely a matter of convenience: by coincidence, the relevant pins of the [ESP32-S2 Mini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/s2mini/) and the MAX98357A I²S amplifier line up perfectly, so simple header pins are sufficient to mount the two PCBs back-to-back.


### I²S Amplifier

I am using a low-cost `MAX98357A` breakout board. It converts the digital I²S audio signal from the MCU into an amplified signal that can directly drive a 4-8 ohm speaker.

<img src="images/sirengenerator_max98357a_standalone.webp" width="20%" height="20%" />

This amplifier can be operated from 3.3 V but **should be operated from 5 V** for maximum output power. At 5 V, it can deliver up to approximately 3 W into a suitable 4-ohm speaker, depending on the acceptable level of distortion.

Its digital I²S inputs are compatible with the 3.3 V logic levels of the ESP32-S2, even when the amplifier itself is powered from 5 V. Both boards must share a common ground.


#### Optional: More Output Power

For a louder siren experience, you *could* be tempted to swap out the `MAX98357A` for a more powerful I²S amplifier. This is very simple but not particularly cost-effective: more powerful I²S amplifier breakout boards are relatively uncommon and often expensive.

A much more cost-effective approach is to replace the `MAX98357A` with an I²S DAC like the `PCM5102A` or `UDA1334A`. These use the very same I²S signals, so they are a simple drop-in replacement, and produce an analog audio signal that can then be fed into one of the many inexpensive, high-powered analog-input amplifier modules available.

Before upgrading the amplifier, though, try optimizing the speaker first. A high-efficiency horn speaker can make a much greater difference than you might expect.


### Four Push Buttons

Any simple, normally open momentary push button will do.

<img src="images/sirengenerator_button.webp" width="15%" height="15%" />

Four push buttons are required to control the three emergency sounds and the mechanical siren brake.

Use a fifth push button if you also want to control a MOSFET to switch external warning lights or other loads. In my prototype, I soldered five push buttons onto a small board:

<img src="images/siren_usfiretruck_buttons_front.webp" width="40%" height="40%" />


### Speaker

You need a speaker suitable for your amplifier. For the `MAX98357A`, a 4-8 ohm speaker with an appropriate power rating will do.

With this amplifier, a 4-ohm speaker can draw more power than an 8-ohm speaker and produce a higher sound pressure level.

<img src="images/sirengenerator_airhorn.webp" width="40%" height="40%" />


#### Horn Speakers

If you can get your hands on a genuine emergency vehicle siren horn speaker, the increase in acoustic output can be enormous, making all the difference between a toy and a surprisingly powerful emergency sound generator.

Such speakers can often be found inexpensively on the second-hand market. When purchased new, they are prohibitively expensive.

Their advantage is acoustic efficiency: a good horn speaker converts electrical power into sound much more efficiently within its intended frequency range and concentrates the sound in a particular direction.


> Very inexpensive horn speakers often provide little or no benefit: while they may *look* like professional horn speakers, their internal construction may not provide significantly better acoustic coupling, and they may perform no better than conventional speakers.


### Optional: Status Indicators and Warning Lights

The firmware supports five individual status LEDs and an I²C SSD1306 OLED display.

The LEDs indicate the actual operating state of the emergency sound generator, not just whether a button is pressed. For example, the mechanical siren LED remains illuminated while the rotor is still coasting down.

An additional GPIO output can control a suitable logic-level MOSFET to switch external warning lights or other loads.


## Wiring

Thanks to the matching pin arrangement of the `ESP32-S2 Mini` and the `MAX98357A` breakout board used in this project, the two boards can be mounted back-to-back using simple header pins.


### Connect I²S Amplifier

<img src="images/wiring.svg" width="100%" />


<img src="images/sirengenerator_i2c_piggy.webp" width="40%" />

Before soldering the `MAX98357A` to the `ESP32-S2` board, attach the speaker wires.

<img src="images/sirengeneratorstep2.webp" width="50%" />

Use header pins to connect both boards. Leave pins `GAIN` and `SD` unconnected on the breakout board used in this project.

<img src="images/sirengeneratorstep3.webp" width="60%" />

The firmware uses the following I²S pin assignments:

| MAX98357A | ESP32-S2 Mini |
| --- | --- |
| DIN | GPIO 33 |
| BCLK | GPIO 35 |
| LRC | GPIO 37 |
| VIN | 5 V |
| GND | GND |


### Connect Push Buttons

The MCU starts up silently. To operate the emergency sound generator, connect the four push buttons.

On the back of my push button board, I connected one terminal of each button to a common rail that later connects to `3V3`:

<img src="images/siren_usfiretruck_buttons_back.webp" width="40%" height="40%" />

The other terminal of each button uses a dedicated wire that connects to its respective GPIO.

All push buttons are active `HIGH`, and the GPIOs use internal pull-down resistors. No external pull-down resistors are needed.

**IMPORTANT:** All buttons connect to **3.3 V**, not 5 V.


<img src="images/siren_usfiretruck_wirebutton.webp" width="100%" height="100%" />


### Optional: Connect LEDs

There is a dedicated status LED GPIO for each button function. You can use individual LEDs or push buttons with integrated LEDs, provided they are suitable for operation at 3.3 V.

Connect the anode of each LED to its respective GPIO through an appropriate series resistor, e.g. 470 Ω, and connect the cathode to `GND`. All LEDs can therefore share a common cathode connection.

For modern, high-efficiency indicator LEDs, 470 Ω is a good starting point. If you use older, less efficient LEDs or need more brightness, you can experiment with 220–330 Ω resistors. For more subdued indicators, try 1 kΩ instead.

The resistor values can be adjusted individually to compensate for differences in brightness and forward voltage between LED colors.


<img src="images/siren_usfiretruck_wireled.webp" width="100%" height="100%" />


### Button Functions and GPIO Assignments

| Function | Button GPIO | LED GPIO | Behavior |
| --- | ---: | ---: | --- |
| Mechanical siren | 39 | 6 | Hold to power motor; 6 Hz blink when powered, solid while coasting |
| Motor brake | 40 | 7 | Toggle brake; 2 Hz blink while engaged |
| Air horn | 2 | 8 | Hold for horn; LED solid while pressed |
| Electronic wail | 3 | 9 | Toggle wail; LED solid while enabled |
| External lights | 4 | 10 | Toggle MOSFET; LED solid while enabled |


### Optional: Connect External Warning Lights

If you also want to control external warning lights or other loads, connect a fifth push button to `GPIO 4`. This button toggles the output on `GPIO 5`, which can drive a suitable 3.3 V logic-level MOSFET.

For the external load controlled by the MOSFET, use an appropriate external power supply, and connect its ground to the MCU ground. **The GPIO itself must not supply the load current.**

<img src="images/siren_usfiretruck_wiring.webp" width="100%" height="100%" />


### Optional: Connect OLED Display

The firmware supports a 128x64 pixel I²C SSD1306 OLED display that visualizes the current operating state using four icons and a separate brake indicator.

| OLED | ESP32-S2 Mini |
| --- | --- |
| SCL | GPIO 13 |
| SDA | GPIO 14 |
| VCC | 3.3 V |
| GND | GND |

The display is detected automatically. If no display is connected, the emergency sound generator operates normally without it.


### Wiring Overview


![Wiring overview with all module connections](images/wiring-overview.svg)

The diagram shows logical connections, not the physical order of the pins on the board. Follow the GPIO numbers printed on your actual board.


### Connect Speaker

To complete the setup, connect a suitable speaker to the two speaker output terminals of the amplifier.

The `MAX98357A` uses a differential speaker output: neither speaker terminal should be connected to ground.


<img src="images/siren_usfiretruck_overview.webp" width="60%" height="60%" />


With a conventional small speaker, the output volume is more comparable to that of a toy. When you connect a professional horn speaker, the sound pressure level can increase enormously due to its high acoustic efficiency.

Even the tiny I²S amplifier can then produce a surprisingly powerful warning sound without any additional amplification.


> [!CAUTION]
> Professional horn speakers can produce sound pressure levels sufficient to damage your hearing, even when driven by a small amplifier. Keep a safe distance, use appropriate hearing protection, and do not operate the emergency sound generator in situations where it could be mistaken for an actual emergency vehicle.


## Installing Firmware

You can upload the precompiled firmware to an [ESP32-S2 Mini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/s2mini/) directly from your Chrome browser.

No additional software or development environment is required.

Connect the `S2 Mini` board to a USB port on your PC, then [use the installation wizard](https://powershell.one/Fire-Truck-Siren/) to install the firmware, or click the button below:

[<img src="images/install-firmware.png" width="300">](https://powershell.one/Fire-Truck-Siren/)

Follow the instructions carefully: the **S2 Mini** is somewhat special in that it presents different USB interfaces depending on its operating mode.

* The connection shown by default cannot be used to upload the firmware using this wizard.

* When the wizard opens the dialog listing the available USB connections, hold down button `0` on the **S2 Mini** board, briefly press and release button `RST`, then release the first button to enter bootloader mode.

* The USB connections available in the browser dialog change, and a new connection called *ESP32 S2* becomes visible. Select this one to upload the firmware.

Once the firmware has been installed, reset the board if necessary. The emergency sound generator is now ready to use.


## Operation

The emergency sound generator behaves much like the sound equipment installed in a real US fire truck.


### Mechanical Siren

Press and hold the mechanical siren button to power the virtual motor. The rotor accelerates naturally until it approaches its maximum speed.

When you release the button, the motor is no longer powered, but the rotor continues spinning and gradually coasts down. Pressing the button again accelerates the rotor from its current speed.

This makes it possible to reproduce the characteristic short bursts of a mechanical fire truck siren, as well as sustained operation at full speed.


### Motor Brake

Press the brake button to engage the mechanical brake. Press it again to release the brake.

The brake automatically disengages when the rotor comes to a complete stop. Pressing the motor button again also disengages the brake.

Braking time depends on the current rotor speed.


### Electronic Wail and Air Horn

Press the electronic wail button to toggle the electronic siren on or off.

The air horn operates for as long as you hold down its button. When you release the button, the horn sound decays naturally, reproducing the characteristic pressure-release behavior of a pneumatic horn.


### Simultaneous Operation

All three sound engines operate independently and can generate audio simultaneously.

An automatic priority mixer adjusts their relative output levels so that important acoustic characteristics remain audible when multiple sounds overlap.

For example, the electronic wail becomes less prominent as the mechanical siren builds up speed, while the air horn temporarily takes priority over both sirens.

These volume adjustments do not interrupt the underlying sound generation or affect the simulated rotor speed.


## Source Code

The complete source code, along with the mathematical acoustic models, model compilation tools, wiring diagrams, audio examples, and detailed technical documentation, can be [found on GitHub](https://github.com/TobiasPSP/Fire-Truck-Siren).

The project includes both the acoustic models and the highly optimized firmware that evaluates these models in real time on the ESP32-S2.

This separation makes it possible to further refine the acoustic characteristics, experiment with different types of emergency sound equipment, or adapt the synthesizer to other hardware platforms.

[Visit Page on Website](https://done.land/components/audio/playback/i2sdigital/usfiretrucksiren?223258121309260644) - created 2026-12-08 - last edited 2026-12-08
