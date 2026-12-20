<img src="/assets/images/light.png" width="80%" height="80%" />
 
# SMD LED

> Identify a surface-mount LED before choosing how to connect it


An SMD LED is made to mount on the surface of a circuit board. If you want to try one on a breadboard, look for one already mounted on a small board with pins you can plug in.

<img src="images/led_ws2812_star_white_overview_t-427w.webp" width="50%" height="50%" />

On a strip or display, the flat contacts let the LEDs sit directly on the board.

<img src="images/led_ws2812_5050_top_t-3f388ffe6e-176w.webp" width="50%" height="50%" />


## Form Factors

Numbers such as 5050 and 2020 usually give you the size of the package. Check the exact part’s drawing before you design the pads on your board.

In these examples, **5050** is 5.0 × 5.0 mm, **3535** is 3.5 × 3.5 mm and **2020** is 2.0 × 2.0 mm. The drawings for the parts you buy show the exact sizes and where the contacts go.

<img src="images/led-smd-package-sizes.svg" width="100%" height="100%" />

<img src="images/led_matrix_overview_t-d16d5a9465-427w.webp" width="50%" height="50%" />



## Simple LED

A basic SMD LED works like the familiar LED with legs. You may find one already mounted on a breakout board, or several mounted together to light a fixed shape in a display.

<img src="images/led_special_stop_top_t-427w.webp" width="50%" height="50%" />

They are also used in **LED** lamp bulbs and lights:

<img src="images/led_stick_t-427w.webp" width="50%" height="50%" />




## LED Type

Two LEDs marked 5050 can be the same size and need different wiring. Use the exact part number to find out what’s inside, what each pad does, and whether it has a built-in controller.

The body can hold one LED or several. Some versions also have a driver chip inside the same body.

### Various Color Options

The LEDs inside one package can share a color for more light or use different colors. You may find warm and cool white together, or red, green and blue with an extra white LED.

> [!CAUTION]
> A size name such as **5050** tells you the package size. Use the exact part number to check the solder-pad layout, the pin mark, what each contact does, the allowable soldering profile and any exposed pad for heat.

<img src="images/led_ws2812_strip_black_angle_t-427w.webp" width="50%" height="50%" />

### Various Controller Options

Some packages integrate a driver, which makes the device [programmable](https://done.land/components/light/led/programmable/). Check the pinout before substituting a similar-looking package.

> [!NOTE]
> Some RGB strips share one controller across the strip, so the whole strip changes color together. When each pixel has a driver of its own, your program can change one pixel at a time to make moving patterns.

> Tags: SMD LED, 5050, 3535, 2020, LED Footprint, Addressable LED Packages

[Visit Page on Website](https://done.land/components/light/led/smd?892194032020245813) - created 2024-03-18 - last edited 2026-12-19
