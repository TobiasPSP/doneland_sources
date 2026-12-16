<img src="/assets/images/processor.png" width="80%" height="80%" />

# Programming

> Developing and Uploading Firmware to the nRF52840 Pro Micro

The [TENSTAR nRF52840 Pro Micro](../) supports several familiar development environments and can be programmed via USB or directly via its hardware debug interface.

## Development Environments

If you are already developing firmware for ESP32 or other popular microcontrollers, there is no need to change your development environment. The *nRF52840* is supported by many of the familiar tools used throughout the DIY community, including *Arduino IDE*, *PlatformIO*, and *Visual Studio Code*.

Nordic also provides its own professional development ecosystem, which becomes particularly interesting when you want to take full advantage of the MCU's low-power capabilities and advanced wireless features.

The main complication with inexpensive *nRF52840 Pro Micro* clones is finding the appropriate board definition. Selecting an arbitrary board that uses the same *nRF52840* MCU may result in incorrect GPIO assignments, inappropriate power management settings, or an incompatible memory layout.

### Arduino IDE

The easiest way to get started with [Arduino IDE](https://www.arduino.cc/en/software/) is to use the community-maintained [nRFMicro Arduino Core](https://github.com/pdcook/nRFMicro-Arduino-Core).

It is based on the well-established [Adafruit nRF52 Arduino Core](https://github.com/adafruit/Adafruit_nRF52_Arduino) and provides dedicated board definitions for `nRFMicro`, `nice!nano v2`, and `SuperMini nRF52840` (the board definition for these nRF52840 Pro Micro clones).

#### Installing Board Support

1. Open *Arduino IDE*.
2. Open `File` - `Preferences`.
3. Add the following URL to `Additional Boards Manager URLs`:

   ```
   https://raw.githubusercontent.com/pdcook/nRFMicro-Arduino-Core/main/package_nRFMicro_index.json
   ```

4. Restart *Arduino IDE*.
5. Open `Boards Manager` and install `nRFMicro Boards`.
6. Select the appropriate board via `Tools` - `Board` - `nRFMicro-like-Boards` - `SuperMini nRF52840`.
7. Connect the board via USB and select its serial port.

You can now use familiar Arduino functions such as `digitalWrite()`, `analogRead()`, and `Serial.println()`, as well as many of the existing Arduino libraries.

For Bluetooth LE communication, the core includes Adafruit's [Bluefruit nRF52 library](https://learn.adafruit.com/bluefruit-nrf52-feather-learning-guide/bluefruit-nrf52-library).

> [!NOTE]
> Since this is a community-maintained board support package, installation may occasionally fail due to changes in third-party dependencies. See the [reported installation issues and workarounds](https://github.com/pdcook/nRFMicro-Arduino-Core/issues/1) if you encounter problems.

### PlatformIO

[PlatformIO](https://platformio.org/) provides support for Nordic MCUs through its [nordicnrf52 platform](https://docs.platformio.org/en/latest/platforms/nordicnrf52.html).

Just like with ESP32, you can continue to use the Arduino framework, manage external libraries through `lib_deps`, and define your entire development configuration in `platformio.ini`.

Unfortunately, dedicated support for inexpensive *nRF52840 Pro Micro* clones requires additional community-provided board definitions.

#### Installing Board Support

A community project called [Nicenano NRF52 Supermini PlatformIO Support](https://github.com/ICantMakeThings/Nicenano-NRF52-Supermini-PlatformIO-Support) specifically supports the *TENSTAR nRF52840 Pro Micro* and compatible boards.

1. Install the *PlatformIO* extension in *Visual Studio Code* if you haven't already.
2. Install the `nordicnrf52` platform (for example, by creating and building a temporary project targeting an Adafruit nRF52840 board).
3. Download the community board support package from the GitHub repository.
4. Follow its installation instructions to add the `nicenano` board definition and Arduino variant to your local PlatformIO installation.

The project also provides automated installation scripts. Review these scripts before executing them, or use the documented manual installation procedure.

#### `platformio.ini`

Once the additional board support is installed, use this configuration:

```ini
[env:nicenano]
platform = nordicnrf52
board = nicenano
framework = arduino

lib_deps =
    https://github.com/adafruit/Adafruit_nRF52_Arduino
```

This configuration is taken from the community project's documentation. It has not yet been tested on the two TENSTAR boards examined in this article.

> [!TIP]
> Community board definitions that modify the local PlatformIO installation may need to be reapplied after platform or framework updates. Once you have established a working configuration, consider pinning the versions of the platform and libraries used in your project to make future builds reproducible.

### Other Development Environments and Frameworks

While the Arduino framework provides a familiar and convenient entry point, other development environments and frameworks can offer more granular control over the MCU, particularly when optimizing energy consumption.

| Environment / Framework | Strengths | Limitations |
| --- | --- | --- |
| [Arduino IDE](https://www.arduino.cc/en/software/) | Easy to use, familiar programming model, many libraries | Less granular control over hardware and power management |
| [PlatformIO](https://platformio.org/) | Reproducible project configurations, dependency management, supports different frameworks | Community board support required for these boards |
| [nRF Connect SDK](https://www.nordicsemi.com/Products/Development-software/nrf-connect-sdk) | Official Nordic SDK, comprehensive hardware support, modern wireless protocols, advanced power management | Steeper learning curve, more complex project configuration |
| [Zephyr](https://www.zephyrproject.org/) | Modern open-source RTOS, dedicated nRF52840 Pro Micro board definition, excellent low-power capabilities | Requires familiarity with device trees, Kconfig, and its build system |
| [nRF5 SDK](https://www.nordicsemi.com/Products/Development-software/nRF5-SDK) | Mature Nordic SDK, extensive examples, low-level hardware access, useful for existing SoftDevice-based projects | Legacy SDK, no longer Nordic's primary development platform |
| [CircuitPython](https://circuitpython.org/board/supermini_nrf52840/) | Dedicated firmware for these boards, interactive Python programming, rapid prototyping | Higher memory overhead, less suitable for time-critical and ultra-low-power applications |
| [ZMK](https://zmk.dev/) | Highly optimized open-source firmware for wireless keyboards and similar input devices | Specialized firmware rather than a general-purpose development framework |

#### Nordic's Official Development Environment

Nordic provides the [nRF Connect for VS Code Extension Pack](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-VS-Code), which integrates its official development tools into *Visual Studio Code*.

Unlike the Arduino framework, which tries to abstract away hardware-specific details, Nordic's SDK provides extensive control over the MCU's peripherals, radio, clock sources, and power management.

This becomes particularly useful when the primary goal of a project is to minimize energy consumption or implement more sophisticated wireless communication.

Nordic also provides excellent free online training through its [Nordic Developer Academy](https://academy.nordicsemi.com/), including courses on the SDK, Bluetooth LE, and low-power application design.

#### Zephyr

The open-source *Zephyr* RTOS is particularly interesting because it already provides a dedicated [Pro Micro nRF52840 board definition](https://docs.zephyrproject.org/latest/boards/others/promicro_nrf52840/doc/index.html), including support for the UF2 bootloader commonly found on these boards.

With a compatible Zephyr development environment installed, the following command builds the LED blink example from the Zephyr workspace root:

```shell
west build -b promicro_nrf52840/nrf52840/uf2 zephyr/samples/basic/blinky
```

The resulting `zephyr.uf2` firmware file can be copied to the virtual USB drive exposed by a compatible UF2 bootloader.

As Nordic's current *nRF Connect SDK* is itself based on Zephyr, becoming familiar with Zephyr is also a useful investment when planning to work with other Nordic MCUs.

### Understanding GPIO Numbering

Regardless of the development environment you choose, make sure you understand how it addresses GPIOs.

Unlike ESP32, which typically uses a single range of GPIO numbers, the *nRF52840* organizes its GPIOs into two ports:

| Port | GPIOs | Raw Linear GPIO Numbers |
| --- | --- | --- |
| `P0` | `P0.00` - `P0.31` | 0 - 31 |
| `P1` | `P1.00` - `P1.15` | 32 - 47 |

The numbers printed on the *TENSTAR* boards identify the actual physical GPIOs of the MCU. They are not necessarily the pin numbers expected by Arduino functions.

| Board Label | Nordic GPIO | Raw Linear GPIO Number | Conventional Pro Micro Alias |
| --- | --- | --- | --- |
| `006` | `P0.06` | 6 | `D1` (`TX`) |
| `008` | `P0.08` | 8 | `D0` (`RX`) |
| `017` | `P0.17` | 17 | `D2` (`SDA`) |
| `020` | `P0.20` | 20 | `D3` (`SCL`) |
| `100` | `P1.00` | 32 | `D6` |
| `104` | `P1.04` | 36 | `D8` |
| `115` | `P1.15` | 47 | `D18` |

The conventional Pro Micro aliases are provided for reference only. See [GPIO](../GPIO/) for the complete board pinout. The actual Arduino pin assignments depend on the selected board definition.

Nordic's SDK provides a convenient macro to translate port and pin numbers into raw linear GPIO numbers:

```cpp
NRF_GPIO_PIN_MAP(1, 4)
```

This identifies `P1.04` (raw GPIO number 36).

When using Arduino functions such as `digitalWrite()` or `pinMode()`, however, the supplied pin number may be translated again through the board definition.

Some community board definitions conveniently provide constants that directly correspond to the labels printed on the board. The PlatformIO board definition introduced above, for example, allows you to use:

```cpp
digitalWrite(PIN_104, HIGH);
```

> [!IMPORTANT]
> Always check the pin mapping of the board definition you are actually using. In particular, do not assume that `digitalWrite(6, HIGH)` addresses the pin labeled `006`, or that different board support packages use identical default pins for hardware interfaces such as SPI and I2C.

## Programming

Unlike ESP32 microcontrollers, which have a ROM-based serial download mechanism, the *nRF52840* has no factory ROM bootloader for uploading new firmware via USB.

You can *still* upload new firmware conveniently over USB, but this requires an **optional** USB bootloader which, if present, resides in ordinary flash memory. It can therefore be overwritten or erased, or may not be present in the first place.

This means that an inappropriate firmware image or a failed bootloader update can render the board unresponsive (often referred to as *bricking*). A faulty application normally leaves the bootloader intact, though, so the board can still be recovered via USB.

If your board has no working bootloader, you can still upload firmware (or install a new bootloader) directly via the MCU's `SWD` interface, which is accessible on the backside of the board. This requires an external programmer.

<img src="images/tenstar_programming_methods.svg" width="100%" height="100%" />

### USB Bootloader (UF2)

The TENSTAR boards are normally shipped with a *nice!nano*-compatible bootloader derived from the [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader). This is why you can get started without purchasing an external programmer.

#### Overview

When the bootloader is activated (see below for details), it creates a virtual USB drive which appears in *Windows Explorer* (or your operating system's file manager) and contains three files:

* `INDEX.HTM`: links to additional information about the [original nice!nano](https://nicekeyboards.com/docs/nice-nano/) board.
* `CURRENT.UF2`: an application flash image exposed by the bootloader. You can **save** this file before uploading new firmware if you want to keep a **backup** of the old firmware, so it can easily be restored later. This is not a complete backup of the MCU, though.
* `INFO_UF2.TXT`: a text file with information about the installed bootloader, for example:

    ```
    UF2 Bootloader 0.6.0 lib/nrfx (v2.0.0) lib/tinyusb (0.10.1-41-gdf0cda2d) lib/uf2 (remotes/origin/configupdate-9-gadbb8c7)
    Model: nice!nano
    Board-ID: nRF52840-nicenano
    SoftDevice: S140 version 6.1.1
    Date: Jun 19 2021
    ```

To **upload new firmware**, simply copy a compatible firmware file in *UF2* format to this drive. The bootloader extracts the firmware data from the file and writes it to the appropriate locations in flash memory.

*UF2* was developed by Microsoft specifically to simplify firmware installation ([UF2 specification](https://github.com/microsoft/uf2)). No dedicated upload utility or browser-based installer is required for a working UF2 mass-storage bootloader.

#### Enabling Bootloader Mode

To enable the bootloader and create the virtual USB drive, do this:

1. Connect the board to your PC using a USB **data** cable. A charge-only cable will not work.
2. Briefly connect the `RST` pin to `GND`, release it, then repeat within roughly 500 ms (a *double reset*). Use a short jumper wire or a momentary push button connected between `RST` and `GND`.

   **Never connect `RST` to `VCC`** (which is right on the *other* side of `RST` and can easily be confused with `GND`).
3. A new drive (typically called `NICENANO`, although the name can vary) appears in your file manager.
4. Open `INFO_UF2.TXT` on this drive. It identifies the installed bootloader, `Board-ID` and, on common versions, the installed *SoftDevice* (Nordic's wireless protocol stack). Save a copy of this file for future reference.

<img src="images/tenstar_uf2_workflow.svg" width="100%" height="100%" />

#### Choosing Compatible Firmware

Not every `.uf2` file is suitable for your board. *UF2* is merely a standardized file format for distributing firmware across many different types of microcontrollers.

The TENSTAR boards examined in this article come with the original *nice!nano* bootloader configuration, so you can generally use firmware specifically made for the *nice!nano v2* - unless you have replaced the factory-installed bootloader with an incompatible version or the firmware requires different board hardware.

If in doubt, check the `INFO_UF2.TXT` file found inside the virtual USB drive. With the factory-installed configuration found on both boards examined in this article, it should contain these two lines:

* `Board-ID: nRF52840-nicenano`
* `SoftDevice: S140 version 6.1.1`

<img src="images/tenstar_uf2_flash_layout.svg" width="100%" height="100%" />

<sup>Illustrative flash layouts for the two SoftDevice versions. A compatible application must be built for the corresponding flash layout.</sup>

#### Simple Test Firmware

To test-drive the firmware upload, here is a simple UF2 firmware file for the *TENSTAR nRF52840 Pro Micro*. It requires no additional hardware and blinks the programmable onboard LED (`P0.15`) at a continuously changing frequency:

* Over five seconds, the blink frequency increases from 1 Hz to 10 Hz.
* Over the next five seconds, the blink frequency decreases from 10 Hz back to 1 Hz.
* The ten-second sequence repeats indefinitely.

<img src="images/tenstar_led_test_ramp.svg" width="80%" height="80%" />

[Download LED Test Firmware](materials/tenstar-led-test-s140v6.uf2)

This application-only firmware was built for the factory-installed bootloader configuration (`S140 version 6.1.1`) found on both the red and black TENSTAR boards examined in this article. The binaries have been checked for their UF2 layout; actual execution on these boards still needs to be verified.

> [!NOTE]
> If your board has an alternative bootloader configuration using `S140 version 7.x`, use [this alternative test firmware](materials/tenstar-led-test-s140v7.uf2) instead.

The [source code](materials/tenstar-led-test-sources.zip) is also available as a ZIP file.

#### Uploading Test Firmware

With the virtual USB drive still open:

1. Copy the `.uf2` file that you want to upload onto the virtual drive. The name of the new `.uf2` file does not matter, and you do not need to delete or overwrite `CURRENT.UF2` inside the virtual USB drive, either.
2. Wait until the transfer is complete. **Do not interrupt the transfer or remove power while it is in progress.** Once completed, the board resets automatically and the virtual drive disappears.
3. On our TENSTAR samples, the **red** programmable LED should now blink with increasing, then decreasing frequency. The **blue** charging LED is not controlled by the test firmware and may behave differently depending on whether a battery is connected.

#### Restarting After Firmware Upload

It is a good idea to reset the board once more after uploading new firmware, or temporarily **disconnect all power sources** (USB and battery), then freshly supply power.

There is a particular reason for doing this on these boards:

Some users have reported that after a firmware upload, the power consumption of red TENSTAR boards remains at around 7 mA indefinitely, even when the firmware attempts to enter a low-power mode.

This appears to be related to the firmware upload process, although the exact cause has not yet been established. A subsequent reset or a complete power cycle restores normal power consumption.

> [!TIP]
> Especially when developing and testing low-power firmware, make it a habit to reset the board or power-cycle it **after every new firmware upload**. Otherwise, you may end up trying to fix a power consumption problem in your firmware that has nothing to do with your code.

Simply disconnecting the USB cable is not sufficient when a battery continues to power the board. In this case, briefly connect `RST` to `GND` once, or disconnect both power sources.

See the [original community report](https://github.com/joric/nrfmicro/issues/87) for details.

#### Troubleshooting

| Symptom | Possible Cause / Solution |
| --- | --- |
| No virtual USB drive appears | Use a known-good data cable, check the USB port, and repeat the double reset with two short contacts less than 500 ms apart. |
| Drive appears but upload does not work | Check `Board-ID`, SoftDevice version and firmware format. A UF2 file for a different nRF52840 board or memory layout may not be compatible. |
| Drive disappears after upload | Expected: the MCU has started the new application. This test firmware does not implement its own USB interface. |
| No COM port appears after upload | Expected with this test firmware: it does not implement a USB serial interface. Use a double reset to enter bootloader mode again. |
| LED does not blink as expected | Check firmware compatibility and whether the programmable LED on your board is connected to `P0.15`. Try double reset again to re-enter bootloader mode and upload compatible firmware. |
| Excessive power consumption after upload | Reset the board once, or disconnect both USB and battery power, then restart. |
| USB bootloader remains inaccessible | If the cable, power and reset circuitry are working, the bootloader may be missing or damaged. Use SWD to investigate or reinstall it. |

For technical background on the memory layout and the UF2 family ID, see the [Adafruit bootloader documentation](https://github.com/adafruit/Adafruit_nRF52_Bootloader#making-your-own-uf2). The [Pro Micro nRF52840 board documentation](https://docs.zephyrproject.org/latest/boards/others/promicro_nrf52840/doc/index.html) and the [nice!nano guide](https://tinygo.org/docs/reference/microcontrollers/boards/nicenano/) provide additional board-specific information.

### Direct Programming (SWD)

The MCU provides a hardware programming and debugging interface called *Serial Wire Debug* (SWD). It can access the MCU directly and does not require any bootloader. This is the fallback when the USB bootloader no longer works, or when you start with a blank flash memory.

On the reverse of both TENSTAR boards are four solder pads for connecting an external programmer (i.e. a compatible J-Link or CMSIS-DAP probe):

| Board Pad | Programmer Connection | Purpose |
| --- | --- | --- |
| `DIO` | `SWDIO` | Bidirectional data |
| `CLK` | `SWDCLK` | Clock |
| `GND` | `GND` | Common ground |
| `VDD` | `VTref`<br/>(if provided by probe) | MCU logic voltage reference |

The programmer must support the actual target voltage. Power the board normally and follow the programmer's wiring instructions. Do not feed USB 5 V into the `VDD` pad.

> [!NOTE]
> A software-bricked *nRF52840* can normally be recovered via `SWD`, even when debug access protection is enabled. In this case, recovery requires a complete flash erase, including the bootloader and configuration. This cannot repair physically damaged hardware. See [Nordic's debug interface documentation](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/dif.html).

Once a compatible bootloader (and any required supporting software) is installed again, subsequent firmware updates can be performed via USB, which is much more convenient for daily use.

> Tags: Nordic, nRF52840, Pro Micro, TENSTAR, Arduino, PlatformIO, Zephyr, UF2, SWD, Firmware

[Visit Page on Website](https://done.land/components/microcontroller/families/nordic/nrf52840/developmentboards/promicroclone/programming?077184121614261800) - created 2026-12-13 - last edited 2026-12-13
