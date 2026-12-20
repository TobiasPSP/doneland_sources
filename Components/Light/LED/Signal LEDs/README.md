<img src="/assets/images/convert.jpg" width="80%" height="80%" />
 
# Signal LEDs

> Choose a status light people can read at a glance

A status LED can show power, charging, a network connection or a fault at a glance. Start with what the person looking at the device needs to tell apart. That helps you choose how many colors or blink patterns to use.

## Choosing An Indicator

| What You Need | Suitable Approach |
| --- | --- |
| Power present or one GPIO state | One indicator and a sized series resistor |
| Two mutually exclusive states | A two-lead anti-parallel LED, a three-lead dual-color LED, or two separate LEDs |
| Several colors or brightness patterns | An individually driven RGB LED or an addressable pixel |
| Many panel indicators | An LED driver, I/O expander with suitable drive stages, or addressable chain |

<img src="images/multicolor_led_overview_t-342w.webp" width="40%" height="50%" />

## GPIO And Package Choices

If a two-leg LED lights a different color when you reverse it, it’s an anti-parallel LED. With a three-leg dual-color LED, you can usually turn on each color separately through a shared anode or cathode.

Check the pin drawing for RGB LEDs too. Some use a shared pin, others give each color two pins, and some four-leg parts such as the [APA106](https://done.land/components/light/led/programmable/apa106/) have a chip that needs a digital signal.

<img src="images/smb_ws2812_single_overview_top_t-171w.webp" width="20%" height="20%" />

A chain of addressable LEDs can share one microcontroller pin for data. The chain still needs its own connections for power and ground.

A high-power RGB star board may let you drive each LED inside it separately. It usually needs more cooling and a different driver than a small status light.

<img src="images/cree_rgb_led_illustration_top_t-171w.webp" width="20%" height="20%" />

## Make States Easy To Recognize

For a fault or a success signal, add a label or use different blink patterns so color isn’t the only clue. A slow blink can show that the device is still doing something, such as connecting to Wi-Fi.

You can make an LED look dimmer by switching it off for part of each short cycle. This is called PWM. Choose a brightness that’s easy to see where the device will sit, and test the effect on camera if it will be filmed.

If you want to show the state of an existing output without spending a second GPIO, compare the [single-GPIO bi-color circuits](https://done.land/components/light/led/signalleds/bi-colorsignals/).

> Tags: Signal LED, Status Indicator, Bi-Color LED, GPIO Indicator, Blink Patterns

[Visit Page on Website](https://done.land/components/light/led/signalleds?384042080926244727) - created 2024-02-18 - last edited 2026-12-19
