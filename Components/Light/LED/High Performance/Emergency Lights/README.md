<img src="/assets/images/light.png" width="80%" height="80%" />

# Haensch High Performance LEDs 

> Identify and compare the LEDs in second-hand Hänsch warning lights


Second-hand Hänsch vehicle warning lights can give you a set of high-power LEDs with their original optics and mounting. This article shows what you may find inside and how to compare used lamps.

<img src="images/dbs4000_complete_color-625w.webp" width="100%" height="100%" />

The German company Hänsch has developed vehicle warning systems since 1984 and began using high-performance LEDs in the early 2000s. Older units sometimes turn up second-hand for DIY projects.

## Overview

I’m looking at older Hänsch lights that turn up second-hand. The table shows where you might find Cree’s `XR`, `XR-E`, `XP-E` and `XP-E2` LEDs.

Use the table as a starting point, then check the markings on your lamp and board. To compare brightness, look at the readings for the same color, output grade, current and temperature.

<img src="images/dbs975_extraflash-256w.webp" width="30%" height="30%" />


| Introduced | Cree LED         | Product          | 
| ----------------------------------- | ---------------------------------------- | --------------------------------------------------------------- | 
| 2006                            | `XR` | *Typ 43 LED*                                              |
| 2007/08                         | `XR-E`     | *Sputnik nano, MOVIA-D LED, DBS 975/2000/3000* |    
| 2009                            | `XP-E`                 | *COMET LED* and subsequent |            
| 2010–11                         | `XP-E`             | *DBS 4000, SATURN LED, MOVIA-SL LED*                         |  
| 2013                            | `XP-E2`          | *Sputnik SL*                                                  |   
| 2013 onward                     | `XP-E2`   | *Sputnik SL, COMET/DBS/INTEGRO generations*                       | 

### Why Bother Using Second-Hand Equipment?

A used Hänsch lamp can save you the work of mounting tiny LEDs and finding optics that fit. Check what the original unit includes before buying a replacement part.

<img src="images/dbs2000_main_lamp-256w.webp" width="30%" height="30%" />

* **Matched parts:** The original LEDs, optics and board were designed to work together. The exact output grade, or bin, may be hard to identify on a used board.
* **Optics:** The lamp already has a diffuser or lens to spread the light.
* **Board:** The LEDs are already soldered to the board. A bare replacement may need a board designed for it and reflow soldering.
* **Cooling:** The original mount gives you a starting point for getting heat out. Before running it continuously, check whether the lamp was designed to be on only in bursts.

<img src="images/dbs2000_upgradekit-427w.webp" width="50%" height="50%" />

## Aging and Lifespan

If you’re deciding whether a used beacon is worth keeping, the years on the label tell you only part of its story.

<img src="images/dbs4000_main_lamp-342w.webp" width="40%" height="40%" />

[View full-size image](images/dbs4000_main_lamp.png)


### Calendar Age And Operating Time

Inspect the optics, seals, connectors, driver and board separately. Calendar age alone cannot tell you the powered hours or the condition of a particular lamp.

The LED itself can gradually lose output or shift in color. Other parts of the assembly can fail abruptly.

**L70** is the time it takes for an LED to reach 70% of its initial light output under stated conditions. Check which LED, current and temperature Cree’s published LM-80 results refer to.

You need the condition and operating history of a used fixture to estimate how much life it has left.

Say a beacon ran for three hours a day for ten years and its LEDs were lit for 40% of each run. That works out to about 4,380 hours with the LEDs on. To estimate wear in a real unit, you’d also need its actual operating history and temperature.

<img src="images/comet_haensch_emergency_torch_t.webp" width="30%" height="30%" />

### What to Expect
To compare two used lights, run matching LEDs at the same documented current and at a similar temperature. Keep the fixture, diffuser and distance the same.

A comparison like this can show you which lamp is an outlier. You’d need original measurements to estimate how much light it has lost.

#### Blue LEDs
The blue Cree LEDs discussed here emit blue light directly. They avoid color changes from aging in a phosphor coating, which is an extra source of color shift in some other LED types.

<img src="images/haensch4s_new2_t.webp" width="30%" height="30%" />

#### Amber
Some amber LEDs make amber light directly. Others use a blue LED with a coating that changes its light to amber. These are called **phosphor-converted amber**, or **PC Amber**.

Check the electrical and temperature ratings of the exact part, even if the two kinds of amber LED come on the same board layout.

<img src="images/comet_haensch_emergency_wireless_t.webp" width="30%" height="30%" />


Some PC Amber LEDs can shift toward a paler shade as they age. The direction of that shift depends on the coating in the LED.

Flux loss and chromaticity shift can occur at different rates. Record both where color matters.

## Testing LED Quality

For bench testing, find the pinout first and use a low-voltage bench power supply with a current limit. Keep the LED on its original heatsink or mount it on a suitable one.

Keep bright emitters out of direct view and do the testing indoors, away from public traffic.

Pick two matching lamps and compare them under the same conditions. Simple tools can help you spot a lamp that behaves differently from the others.

### Brightness
Brightness is a good first check on two matching lamps. Use the same diffuser, distance and angle for both readings. Run a lamp continuously only if it is rated for it.

A basic lux meter can show which lamp gives less light under those same conditions.

A small light sensor such as the BPW34 or TEMT6000 can let you compare individual LEDs in place. If you compare lamps of different designs, keep the sensor position and diffuser the same and use the readings to look for outliers.

> [!TIP]
> Use the same diffuser between the LED and sensor every time, such as opal acrylic, a PTFE sheet or frosted plastic. A simple white enclosure can help you get more consistent readings.

<img src="images/led-used-lamp-comparison.svg" width="100%" height="100%" />

### Color
Comparing hue is particularly useful for PC Amber lamps. It is often less revealing for the direct blue LEDs discussed here.

#### Human Eye
Place the two lamps side by side and run matching LEDs at the same documented current. Use the same diffuser and keep the bare emitters out of direct view. Look for:

* amber vs yellow
* saturated vs washed-out amber
* orange shift
* uneven hue

Turn both lamps on for the comparison so you can see the differences side by side.

#### Smart Phone

A phone camera can also work if you lock white balance, ISO, shutter speed, exposure and focus. Then photograph every LED through the same diffuser.

You can extract average RGB values, for example:
| LED     |   R |   G |  B | Ratio R/G |
| ------- | --: | --: | -: | --------: |
| Amber A | 241 | 118 | 15 |      2.04 |
| Amber B | 239 | 116 | 14 |      2.06 |
| Amber C | 224 | 137 | 22 |      1.64 |

Keep the camera settings fixed so you can compare the readings. In this example, lamp C has a noticeably lower red-to-green ratio, which makes it worth a closer look.

<img src="images/led-amber-camera-ratios.svg" width="100%" height="100%" />

#### Color Sensor
An `AS7341` color sensor reads several narrow bands of light. It can help you see which readings changed when a photo shows that two lamps differ in color.



### Thermal Behavior
A thermal camera can help you spot a part that warms up faster than the others. Compare matching lamps with the same current, mounting and run time. A warmer spot is a reason to check the LED and how it transfers heat to the board.

<img src="images/led-thermal-outlier.svg" width="100%" height="100%" />

### Forward Voltage
Compare the voltage across each LED at the same documented current and temperature. Start at a low current for identification, and confirm the emitter and cooling before increasing it.

Matching LEDs in one lamp often have similar forward voltages. If a lamp differs from another, check the board revision, LED binning, contacts and temperature before drawing conclusions.

Treat unusual readings as clues about what to inspect next.

* [Cree LED: XP-E ratings and thermal derating](https://downloads.cree-led.com/files/ds/x/XLamp-XPE.pdf)
* [Cree LED: LM-80 component test results](https://downloads.cree-led.com/files/da/x/LM-80_Results.pdf)

> Tags: Hänsch, Cree XP-E, Cree XP-E2, LED Lumen Maintenance, Phosphor-Converted Amber, Used LED Testing

[Visit Page on Website](https://done.land/components/light/led/highperformance/emergencylights?492176091123265739) - created 2026-09-22 - last edited 2026-12-19
