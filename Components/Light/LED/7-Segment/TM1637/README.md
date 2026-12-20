<img src="/assets/images/light.png" width="80%" height="80%" />
 
# TM1637
> A Driver Chip For Numeric LED Displays And Buttons On Some Boards

The TM1637 is the chip that lights the digits for you on many small clock displays. It can drive up to six common-anode digits, with up to eight segments per digit. You can choose from eight brightness levels, and some boards let the chip read buttons too.

<img src="images/led_matrix_tm1637_angle_t-427w.webp" width="50%" height="50%" />

<img src="images/led_matrix_tm1637_2_angle_t-680aee6f1c-427w.webp" width="50%" height="50%" />

## Serial Interface

A TM1637 board uses two signal wires marked `CLK` and `DIO`. Choose a library made for the TM1637 so your program can use the commands the chip expects.

<details><summary>Why does DIO go both ways?</summary><br/>

The microcontroller sends commands on `DIO`. It then lets go of the wire so the display driver can pull it low to acknowledge.

The library handles this along with the start, stop and acknowledgment timing specified by Titan Micro.

</details>

Check what voltage the board takes and what voltage its pull-up resistors put on the signal wires. If `DIO` can go to 5 V, make sure your microcontroller pin can accept 5 V or use a suitable level shifter.

When the board is running, try displaying the colon and each decimal point. Their wiring varies across modules.

## Breakout Boards

<img src="images/led_matrix_tm6137_top_t-427w.webp" width="50%" height="50%" />

<img src="images/led_matrix_tm1637_bottom_t-427w.webp" width="50%" height="50%" />

<img src="images/led_matrix_tm1637_2_bottom_t-427w.webp" width="50%" height="50%" />

Read the controller marking before wiring an unfamiliar matrix module. The pictured 8 × 8 board is included for comparison with the [MAX7219](https://done.land/components/light/led/7-segment/max7219/), which can directly scan an 8 × 8 matrix.

A TM1637 has connections to select six digit positions.

<img src="images/led_dotmatrix_8x8_tm1637_angle_t-427w.webp" width="50%" height="50%" />

<img src="images/led_dotmatrix_8x8_tm1637_overview_t-427w.webp" width="50%" height="50%" />

<img src="images/led_dotmatrix_8x8_tm1637_back_t-427w.webp" width="50%" height="50%" />

* [Titan Micro TM1637 datasheet](materials/tm1637_datasheet.pdf)

> Tags: TM1637, Common Anode, Two-Wire Display Interface, Clock Display, Key Scan

[Visit Page on Website](https://done.land/components/light/led/7-segment/tm1637?323971030026242123) - created 2024-03-28 - last edited 2026-12-19
