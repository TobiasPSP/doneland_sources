<img src="/assets/images/light.png" width="80%" height="80%" />
 
# APA102

> An Addressable RGB LED With Separate Data And Clock

If your project needs to change the colors on a long strip quickly, APA102 or APA102C LEDs are worth a look. A separate clock wire lets your controller choose how fast it sends the colors, within the limits of the LEDs and wiring.

The faster updates can help when you move a strip to draw a picture with light. If your microcontroller has a suitable SPI interface, it can send the data and clock for you.

## Wire Data And Clock

Wire the microcontroller’s data and clock to the first pixel’s input pins. If you’re connecting individual pixels, run each pixel’s data and clock outputs to the next pixel’s inputs.

Connect the grounds together and check the signal levels in the datasheet. The bundled APA Electronic drawings show the 5 V power connections and both pairs of signal pins.

## Frame Rate And Dimming

Choose software that supports APA102 and sends the required clock pulses at the start, for each pixel’s data and at the end of the update. Test the first and last pixel at your chosen clock rate.

A long cable or strip can require a lower clock even when the controller can run faster. Check the internal PWM and global brightness behavior on your specific production run if camera banding or persistence-of-vision artifacts matter.

* [APA102 datasheet](materials/apa102_datasheet.pdf)
* [APA102C datasheet](materials/apa102c_datasheet.pdf)

> Tags: APA102, APA102C, Clocked LED Protocol, SPI-Style Data, Persistence Of Vision

[Visit Page on Website](https://done.land/components/light/led/programmable/apa102?405038031819243633) - created 2024-03-12 - last edited 2026-12-19
