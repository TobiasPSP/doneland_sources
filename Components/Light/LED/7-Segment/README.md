<img src="/assets/images/light.png" width="80%" height="80%" />
 
# 7-Segment Display

> Display Numeric Data With 7-Segment LED Displays

A seven-segment digit has seven bars, called *segments*, each lit by an LED. The same seven bars can show all ten digits by lighting different combinations.

If the display has a decimal point, a separate LED lights it up.

<img src="images/led-seven-segment-numbers.svg" width="100%" height="100%" />

On some clock boards, the colon is wired like one of the bars. Check the board’s instructions to see which setting lights the colon or decimal point.

<img src="images/led_7seg_overview_t-59275c46ea-427w.webp" width="50%" height="50%" />

## Multiplexing

These displays are especially easy to use when they have a built-in driver chip. You tell the display what to show, and the chip lights the right LEDs for you.

The chip lights all the bars needed for one digit, then moves to the next. It repeats so quickly that the whole number looks steady. This is called *multiplexing*.

Taking turns lets the chip use the same pins to light the bars on every digit. That saves pins on the chip and connections inside the module.

A short camera exposure can catch only part of the cycle. Digits that look steady in person can appear dim or missing in a photo.

<details><summary>How can four digits share the same pins?</summary><br/>

A four-digit display with a decimal point on each digit has 32 lights to control. The driver can do that with 12 pins by sharing eight connections for the bars and decimal point, then using one more pin to select each digit.

<img src="images/led-seven-segment-scan.svg" width="100%" height="100%" />

</details>

If you’re adding a driver yourself, check how much current the LEDs can take for the time each digit will be lit.

<details><summary>Why check the current while a bar is lit?</summary><br/>

Each digit is on for only part of the time. The current through a bar while it’s lit is higher than its average current over a whole cycle.

</details>

## Showing Letters

Seven bars can form a few letters, such as the ones in **HELP**. For more letters, look for a display made for both numbers and letters, called an *alphanumeric display*.

On a 16-segment display, four diagonal bars can form an **X**.

<img src="images/led-alphanumeric-segments.svg" width="100%" height="100%" />

## Choosing A Controller

If the display comes with a driver chip, find out which chip it uses before choosing a software library.

If the display comes without a driver chip, find out which side of the LEDs is joined together in each digit before choosing a driver.

If the positive sides are joined, the display is **common anode**. If the negative sides are joined, it’s **common cathode**.

| Controller | Control Wires | How Much It Can Drive | When It’s Handy |
| --- | --- | --- | --- |
| [TM1637](https://done.land/components/light/led/7-segment/tm1637/) | Clock and two-way data | Six common-anode digits, up to eight segments each | Readily available on four-digit clock boards |
| [MAX7219](https://done.land/components/light/led/7-segment/max7219/) | Data, clock and LOAD | Eight common-cathode digits or an 8 × 8 grid of LEDs | Connect displays in a chain, set the current through the bars, or let the chip turn numbers into patterns |
| [HT16K33](https://done.land/components/light/led/7-segment/ht16k33/) | I²C, a shared two-wire connection | Up to 128 LEDs in a 16 × 8 grid on the full-capacity HT16K33A chip | Display letters or read buttons on suitable boards |

On the MAX7219, the wire marked **LOAD** tells the chip to apply the data it just received.

<img src="images/led_matrix_tm1637_2_angle_t-680aee6f1c-427w.webp" width="50%" height="50%" />

<img src="images/led_matrix_ht16k33_angle_t-9a078c60b3-427w.webp" width="50%" height="50%" />

Before you wire the board, check its pin labels, the voltage it takes, and the signal levels it expects from your microcontroller.

Once the board is connected, use your program to light one bar at a time. This shows which setting controls each bar.

If the display is dim or some bars glow when they should be off, measure the voltage at the board while it’s running. Then check the brightness setting and how many digits the driver is set to cycle through.

> Tags: 7-Segment Display, Display Multiplexing, Common Anode, Common Cathode, LED Display Driver

[Visit Page on Website](https://done.land/components/light/led/7-segment?207284030026242123) - created 2024-03-28 - last edited 2026-12-19
