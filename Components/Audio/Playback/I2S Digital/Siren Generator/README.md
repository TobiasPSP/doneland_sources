<img src="/assets/images/amplifier.png" width="80%" height="80%" />

# Siren Generator - German Fire Truck Air Horn

> I²S Siren Generator - Seamlessly Looping Short Audio Samples to Simulate a Fire Truck Air Horn


In this mini project, I am using a cheap [ESP32-S2 Mini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/s2mini/) and a `MAX98357A` I²S Amplifier to create a German Firtruck Air Horn Player.

<img src="images/sirengenerator_final.webp" width="80%" height="80%" />

Since all signal processing is done digitally, the microcontroller can seamlessly loop a short audio sample to create emergency sounds of arbitrary length.

> [!NOTE]
> The hardware picked in this example was for convenience only: by coincidence, the pins of the [ESP32-S2 Mini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/s2mini/) and the MAX98357A` I²S Amplifier overlap perfectly, so simple header pins are sufficient to mount the two PCBs back-to-back. You can of course use any I²S-capable MCU and combine it with any I²S amplifier board.

## Overview

When you play back music tracks, gap-less looping is no issue at all. That's why dedicated audio playback modules such as the popular [DFPlayer Mini](https://done.land/components/audio/playback/dfplayermini/) work extremely well for many scenarios. And even *if* you want to loop tracks, the **DFPlayer Mini** has a little-known [AutoPlay Loop Mode](https://done.land/components/audio/playback/dfplayermini/manualcontrol/#autoplay-loop-mode) so you can listen to your favorite music track all day long.

When it comes to emergency sirens, though, gap-less looping does become an issue. If you sample an audio signal like a siren or air horn, looping must work seamless. You can't have a short click noise or period of silence after each wail. So with **DFPlayer Mini** and similar approaches, your only choice is to sample the audio for as long as you want it to run. That's wasteful and awkward.

### I²S and DMA

With I²S, seamless looping is no problem: the MCU controls the audio data that is transferred to I²S devices, and ESP32 MCUs support fast DMA (direct memory access) so a short sample can be loaded into a memory buffer and served to I²S over and over again.

## Parts

Only a few parts are needed for this project:

### I²S-compatible MCU board

In this project, I am using an affordable [ESP32-S2 Mini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/s2mini/). You can use any I²S-compliant microcontroller, however the automatic firmware uploader expects an *ESP32-S2 Mini*, and if you use a different MCU, you'd have to adjust the firmware yourself.

<img src="images/sirengenerator_s2.webp" width="30%" height="30%" />


### I²S Amplifier 

I am using a low-cost `MAX98357A` breakout board. Any I²S amplifier board will do. This board takes the I²S input from the MCU and outputs a signal that can drive a 4-8 Ohms speaker.

<img src="images/sirengenerator_max98357a_standalone.webp" width="20%" height="20%" />

### Push Button

Any simple push button will do. The push button turns the air horn on and off.

<img src="images/sirengenerator_button.webp" width="15%" height="15%" />


### Speaker

One speaker suitable for your I²S amplifier. Typically, the speaker needs to be 4-8 ohms. 4 ohm speakers produce more volume than 8 ohms speaker.

If you can get your hand on a real emergency vehicle air horn speaker, then this increases volume by about factor 5 which can make all the difference between a toy and a serious emergency sound generator. Such horns are available for cheap on second hand markets.

<img src="images/sirengenerator_airhorn.webp" width="40%" height="40%" />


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
