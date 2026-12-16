<img src="/assets/images/amplifier.png" width="80%" height="80%" />

# Siren Generator - German Fire Truck Air Horn

> I²S Siren Generator - Seamlessly Looping Short Audio Samples to Simulate a Fire Truck Air Horn


In this mini project, I am using a cheap [ESP32-S2 Mini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/s2mini/) and a `MAX98357A` I²S Amplifier to create a German Firetruck [compressor "Martin Horn"](https://powershell.one/S2-Mini-Basic-Siren-Engine/german-fire-truck-siren.wav) Player.

You can upload a pre-compiled firmware directly from your Chrome browser to the [ESP32-S2 Mini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/s2mini/). All source code is [available here](https://github.com/TobiasPSP/S2-Mini-Basic-Siren-Engine/blob/main/README.md) if you prefer to manually compile or make adjustments to the code.

<img src="images/sirengenerator_final.webp" width="80%" height="80%" />

Since all signal processing is done digitally, the microcontroller can seamlessly loop a short audio sample to create emergency sounds of arbitrary length.

> [!NOTE]
> The hardware picked in this example was for convenience only: by coincidence, the pins of the [ESP32-S2 Mini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/s2mini/) and the MAX98357A` I²S Amplifier overlap perfectly, so simple header pins are sufficient to mount the two PCBs back-to-back. You can of course use any I²S-capable MCU and combine it with any I²S amplifier board.

## Overview

When you play back music tracks, gap-less looping isn't important. It is perfectly ok to have gaps and short periods of silence between the tracks. That's why dedicated audio playback modules such as the popular [DFPlayer Mini](https://done.land/components/audio/playback/dfplayermini/) work extremely well for playing back music. 

### Gapless Looping
With emergency signal simulation, gapless looping becomes crucial though: you are providing just a short original audio recording of the horn and need the player to repeat it seamlessly.

### DFPlayer Mini and its Caveats
The **DFPlayer Mini** has a little-known [AutoPlay Loop Mode](https://done.land/components/audio/playback/dfplayermini/manualcontrol/#autoplay-loop-mode) which can do this for you. However, there are many different *DFPlayer Mini* hardware versions out there with subtle differences, and only very few are able to loop truly seamless. Most modules exhibit a short but audible gap.

### I²S and DMA to the Rescue

The ESP32 ecosystem of microcontrollers supports powerful DMA- and I²S techniques that can play audio in loops without any gap: the microcontroller simply "serves" the required audio information seamlessly via DMA to its I²S interface, and an I²S amplifier can pick it up from there.

If you'd like to instead serve the audio signal to a beefy analog amplifier, simply replace the I²S amplifier by an I²S DAC board that produces an analog signal that can be directly fed into a classic amplifier.


## Parts

Only a few parts are needed for this project:

### I²S-compatible MCU board

In this project, I am using an affordable [ESP32-S2 Mini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/s2mini/). You can use any I²S-compliant microcontroller, however the automatic firmware uploader expects an *ESP32-S2 Mini*, and if you use a different MCU, you'd have to adjust the firmware yourself.

<img src="images/sirengenerator_s2.webp" width="30%" height="30%" />


### I²S Amplifier 

I am using a low-cost `MAX98357A` breakout board. Any I²S amplifier board will do. This board takes the I²S input from the MCU and outputs a 3 W signal that can drive a 4-8 Ohms speaker.

<img src="images/sirengenerator_max98357a_standalone.webp" width="20%" height="20%" />

This amplifier can be operated from 3.3 V but **should be operated from 5 V** for maximum output volume. As long as you do not connect its control pins to the MCU, the different voltage domains are no issue.

For a louder siren experience, you *could* be intreagued to swap it out for a more powerful I²S amplifier. This is not cost efficient though: powerful I²S amplifiers are a niche market and therefore expensive. 

A much more cost effective approach is swapping out the `MAX98357A` for a I²S DAC like `PCM5102A` or `UDA1334A`. These use the very same I²S pins and produce an analog signal that then can be fed into any of the ubiquitously available inexpensive and beefy analog amplifier modules.

Before you power up the amplifier, though, first try and optimize the speaker. Replacing a classic speaker with a dedicated **horn speaker** of good quality can boost the audible output experience 3-8 fold without adding any more complexity and increasing power consumption.

### Push Button

Any simple push button will do. The push button turns the air horn on and off.

<img src="images/sirengenerator_button.webp" width="15%" height="15%" />


### Speaker

One speaker suitable for your I²S amplifier. Typically, the speaker needs to be 4-8 ohms. 4 ohm speakers produce more volume than 8 ohms speakers.

If you can get your hand on a real emergency vehicle air horn speaker, then this increases volume by about factor 5 which can make all the difference between a toy and a serious emergency sound generator. Such horns are available for cheap on second hand markets.

<img src="images/sirengenerator_airhorn.webp" width="40%" height="40%" />


> Very cheap "Chinese" horn speakers often do not provide any benefit: while they look like horn speakers, internally they do not provide a substantially better coupling and perform on the same level as conventional speakers.

## Wiring

Wiring is straight-forward, you just need some header pins and can mount MCU board and  I²S amplifier board back-to-back:

<img src="images/wiring.svg" width="100%" />


<img src="images/sirengenerator_i2c_piggy.webp" width="40%" />

Before you solder the `MAX98357A` to the `ESP32-S2` board, add the speaker wires.

<img src="images/sirengeneratorstep2.webp" width="50%" />

Use header pins to connect both boards. Do not connect pins `GAIN` and `SD`.

<img src="images/sirengeneratorstep3.webp" width="60%" />

### Add Push Button

To control the air horn, connect a push button to `39` and `3V3`:

<img src="images/sirengenerator_szep4.webp" width="40%" />

### Add Speaker

To complete the setup, add a speaker. 

<img src="images/sirengenerator_step5.webp" width="70%" />

When you add a regular speaker, the sound volume is on a toy level. When you add a professional horn speaker, sound volume is increased enormously due to the high acoustic efficiency, and the tiny 1-2 W I²S amplifier produces a warning sound so loud that it hurts the ears.

<img src="images/sirengenerator_final.webp" width="100%" />


## Installing Firmware

Connect the `S2 Mini` board to a USB port on your PC, then [use the installation wizard](https://powershell.one/S2-Mini-Basic-Siren-Engine/) to install the firmware, or click the button below:

[<img src="images/install-firmware.png" width="300">](https://powershell.one/S2-Mini-Basic-Siren-Engine/)

Follow the instructions precisely: the **S2 Mini** is somewhat special in that it exposes **two** USB connections. 

The connection shown by default cannot be used to upload firmware. 

When the wizard opens the dialog with the available USB connections, on the **S2 Mini** board, hold button `0` and press button `RST` shortly to switch the **S2 Mini** to bootloader mode. The USB connections available in the browser dialog change, and a new connection called *ESP32 S2* becomes visible visible. Select this one to upload the firmware.

### Test Drive

Once the firmware is uploaded, press the push button. You should now hear a German fire truck air horn. It tuns continuously until you press the button again.

Note that the air horn isn't turned off immediately. By German law, fire horns must play at least two cycles before they can be turned off.

## Source Code

The complete source code as well as technical documentation can be [found on github](https://github.com/TobiasPSP/S2-Mini-Basic-Siren-Engine).

[Visit Page on Website](https://done.land/components/audio/playback/i2sdigital/sirengenerator?418136121903265300) - created 2026-12-02 - last edited 2026-12-02
