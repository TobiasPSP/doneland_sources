<img src="/assets/images/processor.png" width="80%" height="80%" />
 
# ESP32 Microprocessor Family

> High-Powered Single- And Dual-Core Microcontrollers With WiFi, Bluetooth, And Now Also Zigbee And Thread Support

ESP32 microcontrollers are very popular because they are cheap, provide an excellent feature set, have a rich community with a plethora of example code, and are readily available. What makes them especially interesting for DIY projects is their versatility: lots of memory, radio, ADC, DAC (with some models) and plenty of GPIOs.

On the down side, ESP32 do not excel in any area. So if you are focused on a specific feature, you may find other microcontrollers that outperform ESP32. For example:

* **Power:**    
  ESP32 are relatively power-hungry, and even deep sleep doesn't always work well with many boards. So for battery-operated projects, other microcontrollers are more efficient (i.e. the *Nordic nRF52* series such as the *nRF52840*).
* **Signal Analysis:**    
  If you need to analyze digital signals, i.e. to create I2C sniffers or protocol analyzers, even a cheap *RP2040* clone is better suited.    
* **ADC:**    
  When you need to measure analog signals, the built-in 12-bit ADCs do not provide the best precision, and they are not exactly linear either.   
* **Radio:**    
  While this is a strength of ESP32, many boards use poor antennas. If you need high sensitivity and work in areas with poor WiFi coverage, make sure you select a board with good antenna, or better yet choose one with an antenna jack for an external antenna.


## Overview

Espressif, the maker of ESP32 microcontrollers, became popular with their very affordable [ESP8266](https://done.land/components/microcontroller/families/esp/esp8266/). It was used in many commercial WiFi-enabled devices. Soon, the DIY community adopted this microcontroller which ended the *Arduino* dominance.

Then, in 2016, a much more powerful dual-core [ESP32S](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32s/) was released. This marked the begin of the ESP32 era and soon replaced the *ESP8266* in many projects. In the following years, Espressif released a number of additional microcontrollers.

From a classic ESP32 perspective, despite the many family members, this best describes the evolution:

**ESP32S -> ESP32-S3 -> ESP32-S31**

### Relevant ESP32 Models

From all the different ESP32 family members, these have gained traction in the DIY community:


| ESP32 Model | Description |
| --- | --- |
| ESP32-C3 | Replaces the *ESP8266* in smaller projects where radio is required. |
| ESP32-S2 | Replaces the *ESP8266* in smaller projects where **no radio** is required. Provides a large number of GPIOs |
| ESP32S | General-purpose microcontroller with good computational power. Oldest member of the ESP32 family |
| ESP32-S3 | Replaces the *ESP32S*: more computational power, modern design |
| ESP32-S31 | Replaces the *ESP32-S3*: much faster and much more capable |


The [Espressif Product Comparison](https://products.espressif.com/#/product-comparison) provides a complete list of models and specs.


### New Flagship: the ESP32-S31

Here is a quick overview illustrating relevant improvements in the latest ESP32 flagship:

* Faster dual-core RISC-V CPU (up to 320 instead of 240 MHz)
* dedicated low-power processor
* faster PSRAM with up to 32 MB
* simultaneous flash and PSRAM access
* Wi-Fi 6 instead of Wi-Fi 4
* Bluetooth 5.4 with LE Audio and synchronized multi-stream audio
* Bluetooth Classic support
* Zigbee and Thread support
* Gigabit Ethernet
* High-Speed USB (480 instead of 12 Mbit/s)
* improved hardware acceleration for audio and graphics
* more GPIOs (60 instead of 45)

Since *ESP32-S31* was released just recently as of this writing, development boards are still comparably pricey but this typically eases quickly.


### Specialized ESP32 Models

Some ESP family members focus primarily on new radio standards such as *Thread*, *Matter*, and *WiFi 5GHz*.

Unless this is important for you, you can safely ignore these MCUs:

| Microcontroller | Remark  | Key Radio Standards |
| --- | --- |  --- |
| **ESP32-C6** | Adds Wi-Fi 6, Thread, Zigbee |  Wi-Fi 6 (2.4 GHz), BLE 5.0, IEEE 802.15.4 (Thread, Zigbee) |
| **ESP32-H2** | Focus on Thread/Zigbee, no Wi-Fi |  IEEE 802.15.4 (Thread, Zigbee), BLE 5.2 |
| **ESP32-P4** | Focus on computational power and image processing |  No radio |

### How ESP32-S31 changes the picture

The **ESP32-S31** largely eliminates the need to choose between high processing power and modern wireless standards within the ESP32 family.

Previously, the S3 was the preferred choice for demanding applications, while the C6 and H2 were particularly attractive for modern wireless connectivity, Matter, Thread and Zigbee.

The S31 combines these capabilities in a single, considerably more powerful MCU.

| Feature | ESP32-S31 | ESP32-C6 | ESP32-H2 |
|---|---|---|---|
| CPU | **Dual-core RISC-V** | Single-core RISC-V | Single-core RISC-V |
| Maximum clock | **320 MHz** | 160 MHz | 96 MHz |
| Internal SRAM | 512 KB | 512 KB | 256 KB |
| Integrated PSRAM | **Up to 32 MB** | ❌ | ❌ |
| Wi-Fi 6 | ✅ | ✅ | ❌ |
| Bluetooth LE | **5.4** | 5.3 | 5.3 |
| Bluetooth Classic | ✅ | ❌ | ❌ |
| Bluetooth LE Audio | ✅ | ❌ | ❌ |
| IEEE 802.15.4 | ✅ | ✅ | ✅ |
| Zigbee | ✅ | ✅ | ✅ |
| Thread | ✅ | ✅ | ✅ |
| Matter | ✅ | ✅ | ✅ (via Thread) |
| Ethernet MAC | ✅ **1 Gbit/s** | ❌ | ❌ |
| USB Serial/JTAG | ✅ | ✅ | ✅ |
| High-Speed USB OTG | ✅ **480 Mbit/s** | ❌ | ❌ |
| JPEG acceleration | ✅ | ❌ | ❌ |
| Graphics acceleration | ✅ | ❌ | ❌ |
| Audio processing | **Advanced** | Basic | Basic |
| Power consumption | Higher | Low | **Low, optimized for wireless endpoints** |
| Hardware cost | Higher | **Low** | **Low** |
| Primary use case | Multimedia, gateways, complex IoT | Wi-Fi-enabled IoT devices | Battery-powered Thread/Zigbee devices |

When computational power is required, the P4 still has an edge over the S31:
| Feature | ESP32-S31 | ESP32-P4 |
|---|---|---|
| CPU | Dual-core RISC-V | Dual-core RISC-V |
| Maximum clock | 320 MHz | **400 MHz** |
| Internal SRAM | 512 KB | **768 KB** |
| Integrated PSRAM | Up to 32 MB | Up to 32 MB |
| Wi-Fi | ✅ **Wi-Fi 6** | ❌ |
| Bluetooth | ✅ **5.4 LE + Classic** | ❌ |
| Zigbee / Thread | ✅ | ❌ |
| Ethernet MAC | **1 Gbit/s** | 100 Mbit/s |
| High-Speed USB | 480 Mbit/s | 480 Mbit/s |
| GPIOs | **60** | 55 |
| JPEG acceleration | ✅ | ✅ |
| H.264 hardware encoder | ❌ | ✅ |
| MIPI-DSI display interface | ❌ | ✅ |
| MIPI-CSI camera interface | ❌ | ✅ |
| Audio processing | Very good | More powerful |

### UART and USB Support
To upload firmware via USB, the initial ESP models required a separate UART-to-USB chip (like *CH340*, *CP2102*, or *FTDI*). This sometimes required the installation of specific drivers on the PC, and for terminal outputs, it was crucial to set the correct baud rates.

All newer ESPs come with native USB hardware (*USB-OTG*), so no extra chip is needed, and there are no additional drivers required. There is also no need anymore to set a baud rate. The new native USB support always uses the highest available transfer speed. In addition, since no extra chip is needed anymore, native USB support enabled much smaller development boards.

Initially, this caused many compatibility issues with existing tools and development environments, but by now, on-board USB is well established and works very well.

#### Caveats

Native USB connections can be established using different techniques: *USB-OTG* (on-the-go) versus *USB Serial/JTAG* (USB CDC). Some development tools were initially not fully compatible to both, and some development board designs implemented two *different* virtual serial ports, one for terminal communication, and another one for flashing firmware. Again, some programming tools weren't initially prepared for this.

For example, [ESP32-S2 Mini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/s2mini/) boards were notorious for connection problems.

That's why board designs temporarily continued to use dedicated UARTs despite using an ESP model that could actually communicate natively with USB.

Meanwhile, most software hickups have been resolved, and native USB connections today work smoothly and reliably. 

> [!TIP]
> For native USB connections to flawlessly work, you must specify the correct USB connection method in your development environment, i.e. in *platform.io* (`platformio.ini`). Else, you may not be able to connect, or you may loose selected features (i.e. terminal output).


### Form Factor

Despite its many additional features, **ESP32** and its successors are not necessarily larger in size. The raw chip size did not significantly change compared to the initial *ESP8266*. The **ESP32 C3**-based board from **Seeed** for example is tiny:

<img src="images/esp32_c3_seed_top_front_t.webp" width="40%" height="40%" />

<sup>**ESP32** boards can be extremely small yet very powerful</sup>

If you do not need a *USB Connector*, you can further cut board size. The picture below shows an **ESP8266** on such a board. The same form factor is available for **ESP32**, effectively reducing the board size to the size of the actual microcontroller and a few supporting elements like a *ceramic WiFi antenna*:

<img src="images/esp8266_wo_USB_t.webp" width="40%" height="40%" />

<sup>Boards without USB connector and UART are even smaller but require an external programmer to transfer the firmware.</sup>

### Memory

ESP32 microcontrollers exist in many different configurations, and when you purchase, you should carefully look at the details.

* **Flash Memory:**    
  Flash memory is persistent memory used to store your code. It is not suited for rapidly changing data since flash memory has a fixed number of read and write operations before it fails. 
  
  The entry level is **4MB**. There are also versions with **8MB** and **16MB**. Obviously, you should always go for the maximum flash memory you can get. Do not compare apples and oranges when looking for a good price: saving a buck or two makes no sense if you then get a board with just a fraction of the flash memory.    
* **PSRAM:**    
  PSRam is volatile memory that can be used to work with data that changes frequently. You need PSRAM for example with displays (as screen buffer) and if you want to analyze larger data sets.

  Modern good ESP32 microcontrollers come with **8MB PSRAM**. Cheaper variants have no PSRAM at all. So this is an especially important aspect to look at when you are shopping for new ESP32 boards.

Often, you find designators like **N16R8** which translates to *16MB Flash, 8MB PSRAM*. Alternatively, you may come across labels like **ESP32-S3R8** which translates to *ESP32-S3 microcontroller with 8MB PSRAM*.

It can't be overstated how important it is to check especially the on-board PSRAM. For example, there are costly ESP32-S3 tablets that are an excellent base for prototyping as they contain almost all the hardware you need in most DIY projects. However, [some tablets](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s3/guitionjc3248w535/) use good ESP32-S3 microcontrollers with 8MB PSRAM, whereas others have no PSRAM at all.

Purchasing a tablet without PSRAM would be a mistake as this severely limits the range of applications you can run on this tablet.

## Identifying ESP32

I just outlined how important subtle differences like the amount of PSRAM are. Unfortunately, many vendors do not specify all specs, or they may be wrong.

When you get a new ESP32 MCU, you therefore should check it immediately, it is very simple. This tells you *exactly* what type of ESP32 you have, how the microcontroller is configured, and how much memory it has. It also ensures that the ESP32 you get is actually working.

The test is super simple and does not require any special tools:

1. Connect your ESP32 board to one of your USB ports.
2. Navigate to one of the diagnostic websites listed below.
3. Click its *Connect* or *Read chip info* button.
4. A popup lists all connected USB ports; select the one that your ESP32 is connected to.

> If your browser cannot connect to your microcontroller, make sure your browser is compatible with this connection technique. *Chrome* browsers are guaranteed to work. If you still cannot connect even with a *Chrome* browser, then reboot your PC to rule out any other issue before you declare the board as defective.

### ESPConnect

[ESPConnect](https://thelastoutpostworkshop.github.io/ESPConnect/?utm_source=chatgpt.com) is one of the most sophisticated browser-based tools.

<img src="images/espconnect1.webp" width="100%" height="100%" />

### ESPInspector

[ESPInspector](https://make.cs.umass.edu/uc/esp32-info.html?utm_source=chatgpt.com) is another capable browser-based tool.

<img src="images/espinspector1.webp" width="100%" height="100%" />

### When Information is Missing

The listed web-based tools are just as good as their underlying code. Occasionally, these tools do not identify all parameters for very new MCUs. Specifically, if you check a **ESP32-S31**, neither tool reports the **PSRAM** configuration (at the time of this writing).

#### Checking the ESP32-S31 PSRAM Size

The Python-based `esptool` often can identify properties missing in other tools, without requiring any firmware changes. 

````
PS> py -m esptool version
esptool v5.7.0
5.7.0
PS> py -m esptool --chip esp32s31 --port COM11 flash-id
esptool v5.7.0
Connected to ESP32-S31 on COM11:
Chip type:          ESP32-S31NRV16 (revision v0.0)
Features:           Wi-Fi 6, BT 5.4 (LE), IEEE802.15.4, Dual Core + LP Core, 300MHz, Embedded PSRAM 16MB (AP)
Crystal frequency:  40MHz
USB mode:           USB-Serial/JTAG
MAC:                1c:29:04:d3:7d:c4

Stub flasher running.

Flash Memory Information:
=========================
Manufacturer: 46
Device: 4018
Detected flash size: 16MB

Hard resetting via RTS pin...
````

This is what you do on a Windows PC to set up the command `esptool`:

1. Open PowerShell.
2. Check whether Python is installed: `py --version`
3. If Python is missing, install it using `winget install Python.Python.3.13`, then reopen PowerShell.
4. Install or update esptool: `py -m pip install --upgrade esptool`
5. Connect the ESP32-S31 board via USB and identify its COM port in Windows Device Manager.
6. Run the following command (replace COM11 with your actual COM port):

   ```powershell
   py -m esptool --chip esp32s31 --port COM11 flash-id
   ```

7. Check the output for the chip type, embedded PSRAM capacity, and detected flash size.

The chip type identifies the embedded PSRAM capacity:

| Chip type | Embedded PSRAM |
|---|---|
| ESP32-S31 | None |
| ESP32-S31NRV16 | 16 MB |
| ESP32-S31NRV32 | 32 MB |

This procedure is non-destructive and does not modify the installed firmware.


Alternatively, if you prefer not to install Python, standalone esptool executables are available from the [esptool GitHub releases page](https://github.com/espressif/esptool/releases).

#### Identifying Correct COM Port

For the commands above, you need to specify the correct **COM Port** that the ESP is connected to. Either open *Device Manager* and look up the port, or use this PowerShell snippet (which may take a few seconds to execute):

````powershell
Get-PnpDevice -Class Ports -PresentOnly |
    Select-Object FriendlyName
````

The result looks similar to this:

````
FriendlyName
------------
Serial USB-Device (COM11)
````

## History and Differences

To better understand how the ESP family of MCUs evolved, here is a comprehensive feature comparison:

| Feature | [ESP32](ESP32) | [S2](S2) | [S3](S3) | [C3](C3) | [C6](C6) | H2 | **P4** | [ESP8266](https://done.land/components/microcontroller/families/esp/esp8266/) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Launch | 2016 | 2019 | 2020 | 2020 | 2021 | 2021 | 2024 | 2014 |
| Core Type | LX6 | LX7 | LX7 | RISC-V | RISC-V | RISC-V | RISC-V | L106 |
| Cores | 2 | 1 | 2 | 1 | 1 | 1 | 2 | 1 |
| Frequency | 240 | 240 | 240 | 160 | 160 | 96 | 400 | 160 |
| Voltage | 2.3-3.6 | 3.0-3.6 | 3.0-3.6 | 3.0-3.6 | 3.0-3.6 | 3.3-3.6 | 3.0-3.6 | 2.5-3.6 |
| GPIOs | 34 | 43 | 45 | 22 | 30 | 19 | 50+ | 17 |
| SRAM KB | 520 | 320 | 512 | 400 | 320 | 256 | 768 | 160 |
| RTC/LP SRAM KB | 16 | 16 | 16 | 8 | 16 | 4 | 16 | 1 |
| int Flash MB | 0/2/4 | 0/2/4 | 0/8 | 0/4 | 0/4 | 2/4 | 0/4/8 | 4 |
| Cache KB | 64 | 8/16 | 16 | 16 | 16 | 16 | 32 | 32 |
| ROM KB | 448 | 128 | 384 | 384 | 320 | 128 | 384 | 0 |
| USB JTAG (native USB-to-PC connection, no UART) | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| USB OTG (native connection to USB peripherals) | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| ADC | 2x12bit 18ch | 2x13bit 20ch | 2x12bit 20ch | 1x12bit 6ch | 1x12bit 7ch | 1x12bit 5ch | 2x12bit 20ch | 1x10bit 1ch |
| DAC | 2x8bit | 2x8bit | ❌ | ❌ | ❌ | ❌ | 2x8bit | ❌ |
| Digital Video Interface | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Timers | 4x64bit | 4x64bit | 4x64bit | 2x54bit | 2x54bit | 2x54bit | 4x64bit | 2x23bit |
| Watchdog | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 1 |
| I2C | 2 | 2 | 2 | 1 | 2 | 2 | 4 | 1 |
| I2S | 2 | 1 | 2 | 1 | 1 | 1 | 2 | 1 |
| SPI | 4 | 4 | 4 | 3 | 2 | 3 | 4 | 2 |
| Digital Video Interface | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Ethernet | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| LCD Interface | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| MCU Temperature | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Touch | 10 | 14 | 14 | ❌ | ❌ | ❌ | 14 | ❌ |
| UART | 3 | 2 | 3 | 2 | 3 | 2 | 4 | 2 |
| Ethernet | 1 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| IR/RMT | 8 | 4 | 8 | 4 | 4 | 4 | 8 | 1 |
| Hall Sensor | 1 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| LED PWM | 16 | 8 | 8 | 6 | 6 | 6 | 16 | 5 |
| Motor PWM | 6 | ❌ | 2 | ❌ | ❌ | 1 | 6 | ❌ |
| Wifi | 4 | 4 | 4 | 4 | 4/6 | no | 4/5 | 4 |
| Wifi Mbps | 150 | 150 | 150 | 150 | 150 | ❌ | 150@2GHz<br/>433@5GHz | 72.2 |
| Wifi 5MHz | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| Bluetooth Classic | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Bluetooth BLE | BLE4.2 | ❌ | BLE5.0 | BLE5.0 | BLE5.3 | BLE5.3 | BLE5.2 | ❌ |
| Thread 1.3 | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| Zigbee 3.0 | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| Matter | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| HomeKit, MQTT, etc | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ |
| USB OTG | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| Camera Interface | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| TWAI (CAN 2.0) | ✅ | ✅ | ✅ | ✅ | ✅ (2) | ✅ | ✅ | ❌ |
| SD Host | ✅ | ❌ | ✅ (2) | ❌ | ❌ | ❌ | ✅ | ❌ |
| SD Slave | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ |
| JTAG | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| TOF | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| AI Acceleration Support | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| Deep Sleep | 10µA | 20µA | 7µA | 5µA | 7µA | 8µA | 10µA | 20µA |
| Size mm | 5x5/6x6 | 7x7 | 7x7 | 5x5 | 5x5 | 4x4 | 7x7 | 5x5 |

#### Notes
* What was previously referred to as *RTC memory* has been renamed to *LP memory* (*low power memory*). You might see both terms used interchangeably.
* *ESP32-P4* specs are based on Espressif’s preliminary datasheets (as of 2024). Some values (e.g., GPIOs, SRAM, BLE version, AI acceleration, LCD, SD Host, etc.) may be updated as more details are released.

## Quick Selection Guide

For *new projects*—regardless of whether you used *ESP8266* or *ESP32S* before—it makes sense to look at transitioning to the more modern variants:

* [ESP32-C3](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-c3/), [ESP32-S2](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/): most simple projects, very cost-efficient and small
* **ESP32-S3:** projects that would previously have used a [ESP32S](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32s/), i.e. use cases that require higher computational power such as camera projects.

Depending on your feature requirements, here is a more feature-based guidance:

| Category | You want to... | Recommendation |
| --- | --- | --- |
| I/O | control as many external devices as possible | *S2*, *S3* (>40 GPIOs) | 
| DAC | output analog voltages using a built-in DAC | *ESP32S*, *S2* |
| Touch | use touch sensors | *ESP32*, *S2*, *S3* |
| USB Support | use USB devices such as keyboards and mice, or turn your microcontroller into a USB memory stick | *S2* or *S3* (USB-OTG required) |
| Camera Support | connect a camera | *S3* |
| Motor Control | control motors | *ESP32*, *S3* |
| Low Voltage | work with the lowest-possible voltage (i.e. solar projects) | *ESP32* (>2.3V) |
| Low Energy | run on battery for a long time | *S3*, *C3* |
| Bluetooth Classic | work with legacy bluetooth devices | *ESP32S* |
| Bluetooth LE | power-efficient modern bluetooth | *C6* or *H2* |
| Native Support for Thread and Matter | build *matter*-compatible devices | *C6*, *H2* |
| Support for 5GHz WiFi | special use cases, fast data transfer | *P4* |

### ESP8266

There is virtually no good reason anymore to continue to purchase [ESP8266](https://done.land/components/microcontroller/families/esp/esp8266/). For the same price (or lower), you can get [ESP32-C3 SuperMini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-c3/c3supermini/) (extremely small form factor), and the [ESP32-S2 Mini](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/s2mini/) is even *pin-compatible* to the popular *ESP8266 D1 Mini*, so you can continue to use the identical shield boards.

Not only are the newer successor MCUs much more performant, they also typically come with much better-quality development boards.

A common issue with many *ESP8266* boards is the voltage regulator: often, it was capable of merely supplying the MCU, and once you added some external sensors or displays, the built-in voltage regulator collapsed and caused brown-outs and reboot loops.

## Wireless Communications

All ESP MCUs are designed with wireless communications built-in. 

### WiFi (2/5 GHz)
All ESP models (except *ESP32-H2*) support *2GHz WiFi*. 

The new *ESP32-P4* also supports *5GHz WiFi* for better throughput and to escape the typically crowded 2GHz frequency spectrum.

### Bluetooth (Classic/BLE)
Another wireless technology embraced by most ESP types is *Bluetooth BLE*, with two important exceptions: 

* [ESP32S](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32s/) is the only ESP that also supports the legacy *Bluetooth Classic*, which may be important for compatibility with older music players. And
* [ESP32-S2](https://done.land/components/microcontroller/families/esp/esp32/developmentboards/esp32-s2/) is the only ESP that **does not support Bluetooth at all** (same applies to the outdated *ESP8266*).

### Zigbee and Thread
Some of the latest ESPs target new wireless protocols and radio technologies.

To understand what this is, it is important to appreciate that neither classic *WiFI* (high speed, high overhead, high power consumption) nor *Bluetooth* (limited devices, limited range, no mesh) are ideal for modern IoT networks and home automation.

#### "WiFi" Networks for IoT
That's why new networks - specifically aimed at IoT devices with their relatively low data rates and need for energy efficiency - were created:

* **Thread:** **open-source** and **royalty-free**, IPv6-based.
* **Zigbee:** proprietary networking and application layers, **not IP-based**, manufacturers must **pay royalties**.


*Zigbee* and *Thread* are **competing approaches** for low-power, wireless IoT mesh networking in smart home and IoT applications. Both use the same IEEE 802.15.4 radio standard (typically at 2.4 GHz, 250 kbps maximum transfer rate) and target similar use cases (sensors, lights, automation devices).

*Thread* is increasingly favored for new *Matter*-based smart home devices due to its IP-native design, better interoperability, and lower cost (no royalties, open-source).

### Matter (Software)

*Matter* defines an open-source and royalty-free unified application layer protocol for smart home and IoT devices. It is a software, not a radio standard, and it can operate over any network, including but not limited to *WiFi*, *Zigbee*, and *Thread*.

It is basically a *consumer-oriented* [Home Assistant](https://done.land/tools/software/homeassistant/)-like concept built into smartphones and other consumer articles.

* As a DIY maker who is already operating a *Home Assistant*-like home automation infrastructure, *Matter* is completely irrelevant.
* As a consumer, however, *Matter*-compliant devices are highly attractive. Without the need for complex home automation setups like *Home Assistant*, smartphones can be turned into an entry-level home automation solution.

  *Matter*-compliant devices can be easily added to smart devices across different manufacturers, enabled by the open-source, royalty-free *Matter* smart home standard which was developed by the *Connectivity Standards Alliance* (*CSA*, formerly *Zigbee Alliance*).  


### Choosing ESP Models for Matter Devices
If you'd like to create *Matter*-compliant devices with ESP microcontrollers so that users can simply add them to their smartphones and use their smartphones to manage your device, you can use **any ESP microcontroller** since they all support wireless communication one way or another:

* **Matter over WiFi:** any *WiFi*-enabled *ESP* works.
* **Matter over Thread:** requires an ESP with native *Thread* support, i.e. *ESP-C6* or *ESP-H2* (*802.15.4*-compliant radio).

Use the official [Matter SDK (Connected Home over IP, CHIP)](https://github.com/project-chip/connectedhomeip). Espressif provides [ESP-Matter](https://github.com/espressif/esp-matter), an official port of the Matter SDK for ESP32 chips.

With the ESP-Matter APIs, define your device type (light, switch, sensor, etc.).
   - Implement device clusters, attributes, and commands as required by the Matter specification.
   - Handle device commissioning (pairing/setup) and secure communication.

To commission and control your *Matter*-compliant device, use any *Matter* controller app (*Home Assistant*, a smartphone app, or the official CHIP tool as part of the [Matter SDK repository](https://github.com/project-chip/connectedhomeip) under the `examples/chip-tool` directory).


* [ESP-Matter documentation](https://docs.espressif.com/projects/esp-matter/en/latest/)


> Tags: Microcontroller, ESP8266, ESP32, ESP32S, ESP32-S2, ESP32-S3, ESP32-C3, ESP32-C6, ESP32-H2, ESP32-P4, ESP32-S31, WiFi, Bluetooth, BLE, Zigbee, Thread, Matter, CAN, AI, Camera, USB, JTAG, OTG

[Visit Page on Website](https://done.land/components/microcontroller/families/esp/esp32?405392031823244200) - created 2024-03-23 - last edited 2026-12-02
