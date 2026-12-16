<img src="/assets/images/processor.png" width="80%" height="80%" />

# Nordic Semiconductor

> Norwegian Chip Maker Specializing In Ultra-Low-Power Wireless Microcontrollers For Battery-Powered Devices

[Nordic Semiconductor](https://www.nordicsemi.com/) is a Norwegian semiconductor company founded in 1983 in Trondheim. It specializes in *ultra-low-power wireless communication*. In 2012, Nordic introduced its first *nRF51* series of ARM-based wireless microcontrollers with *Bluetooth Low Energy (BLE)* built-in.

While many other microcontrollers are primarily designed for general-purpose computing, Nordic places particular emphasis on *power efficiency*. This makes its microcontrollers especially attractive for wireless sensors, remote controls, computer peripherals, wearables, and other devices that need to run for months or even years on a small battery.

Nordic's most relevant microcontroller families for *DIY* projects are:

* [nRF51](https://www.nordicsemi.com/Products/nRF51822): The original generation of ARM Cortex-M0-based wireless microcontrollers, introduced in 2012. Primarily of historical interest today.
* [nRF52](nRF52): A widely used family of ARM Cortex-M4-based wireless microcontrollers, introduced in 2015. The popular *nRF52840* supports *Bluetooth LE*, *Thread*, *Zigbee*, and proprietary 2.4 GHz communication, and comes with native *USB* support.
* [nRF53](https://www.nordicsemi.com/Products/nRF5340): Dual-core ARM Cortex-M33-based microcontrollers with separate processor cores for the application and wireless communication.
* [nRF54](https://www.nordicsemi.com/Products/Wireless/Bluetooth-Low-Energy): A newer generation of wireless microcontrollers combining greater processing capabilities with further improvements in power efficiency. The *nRF54L* series succeeds the nRF52 series, while the *nRF54H* series targets more demanding applications.

Nordic also offers *WiFi* companion chips (*nRF70*), standalone *WiFi 6/6E* and *Bluetooth LE* microcontrollers (*nRF71*, announced in November 2026), [cellular IoT solutions](https://www.nordicsemi.com/Products/Wireless/Low-power-cellular-IoT) for communication via mobile networks, and [power management ICs](https://www.nordicsemi.com/Products/Power-Management-ICs) (*nPM*) that integrate functions such as battery charging, voltage regulation, and battery fuel gauging (depending on model).

> [!TIP]
> Nordic microcontrollers are used in many commercial products and are readily accessible to DIY enthusiasts, too. Popular development boards based on the *nRF52840* include the [Arduino Nano 33 BLE Rev2](https://docs.arduino.cc/hardware/nano-33-ble-rev2/), the [Seeed Studio XIAO nRF52840](https://wiki.seeedstudio.com/XIAO_BLE/), and inexpensive *nRF52840 SuperMini* boards.

## Development Resources

Nordic provides extensive technical documentation and free development resources:

* [Technical Documentation](https://docs.nordicsemi.com/): Product specifications, reference designs, application notes, and hardware errata.
* [nRF Connect SDK](https://www.nordicsemi.com/Products/Development-software/nrf-connect-sdk): Nordic's current official development framework, built primarily around the open-source *Zephyr* real-time operating system. Older nRF51 and nRF52 projects frequently use the earlier *nRF5 SDK* and *SoftDevice* Bluetooth protocol stacks.
* [Nordic Developer Academy](https://academy.nordicsemi.com/): Free online courses covering firmware development, wireless protocols, and low-power design, including practical exercises.
* [Nordic DevZone](https://devzone.nordicsemi.com/): A technical support forum where developers discuss hardware and software issues with Nordic engineers and other users.

For many popular third-party development boards, familiar development environments such as the *Arduino IDE* and *PlatformIO* are also available. Support depends on the individual board and microcontroller.

> Tags: Microcontroller, Nordic Semiconductor, nRF, nRF52, nRF52840, nRF53, nRF54, BLE, Low Power

[Visit Page on Website](https://done.land/components/microcontroller/families/nordic?903899121614261700) - created 2026-12-13 - last edited 2026-12-13
