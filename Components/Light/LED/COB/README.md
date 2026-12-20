<img src="/assets/images/light.png" width="80%" height="80%" />
 
# COB LED (Chip On Board)

> How COB LEDs Are Built, Driven, And Mounted

A *chip-on-board* LED puts several little LEDs together on one base. A coating or optical layer can make them look like one broad, even light.

Check whether the board came with a circuit that controls current. That tells you whether to look for a rated voltage or a separate LED driver.

<img src="images/led_panel_collection_angle_t-26f25cbc89-427w.webp" width="50%" height="50%" />

<img src="images/led_panel_narrow_top_t-484a5567f3-427w.webp" width="50%" height="50%" />

## Identify The Electrical Load

* **Bare COB emitter:** Look for a rated drive current and a forward-voltage range. Match both to a [constant-current driver](https://done.land/components/light/led/current/).
* **Constant-voltage module or strip:** Apply its rated voltage only after confirming that the module includes current-limiting components or an onboard driver.
* **Unknown or salvaged board:** Identify it before powering it. Look up which voltage it takes, what each connector pin does and whether the board is electrically isolated.

## Mounting And Heat

An aluminum base spreads heat across the board. The heatsink gives that heat a way to escape. Mount the LED to a suitable heatsink using the thermal interface specified for your part.

Check how the part should be fastened, where to measure its temperature, and how hot it can safely get. The [high-performance LEDs guide](https://done.land/components/light/led/highperformance/) shows what to look for.

> Tags: COB LED, Chip On Board, Constant Current Driver, Thermal Mounting

[Visit Page on Website](https://done.land/components/light/led/cob?508661031318243445) - created 2024-03-23 - last edited 2026-12-19
