<img src="/assets/images/convert.jpg" width="80%" height="80%" />
 

# Bipolar Bicolor LED

> Use one two-leg LED to show two different output states

A two-leg bi-color LED can show two different colors through one hole in a panel. It has two LEDs inside, connected in opposite directions, so swapping which leg goes to the higher voltage changes the color.

The two-leg type is on the left in the photo. It can look just like a single-color LED.

<img src="images/bipolar_bicolor_overview2_top_t-171w.webp" width="20%" height="20%" />

The three-leg LED on the right gives each color its own connection and shares the third leg. That arrangement lets your circuit turn both colors on together and blend them.

The circuits below use the two-leg type, also called a **bipolar LED**. One color lights at a time.

### Reversing Polarity From One Supply

To change color, swap which lead is high and which is low. You can do that with two outputs on the same board.

When both ends are at the same voltage, the LED is off. You don’t need a negative voltage rail to light both colors.

## Testing Bi-Polar LED With Single-Supply

You can see both colors on a low-voltage test bench by reversing the two connections.

### Manual Powering

Start with one resistor in series with either leg so it limits current in both directions. I used 330 Ω as a conservative starting point for this 3.3 V test. Choose the value for the voltage you have and the ratings of the LED you’re testing.

<img src="images/bicolor_led_circuit1_manual-512w.webp" width="60%" height="60%" />

[View full-size image](images/bicolor_led_circuit1_manual.png)


You can assemble the LED and its resistor on a breadboard and swap the two power connections there.

<img src="images/bipolar_led_manual_test_setup-removebg-preview-854w.webp" width="100%" height="100%" />

One color lights when you power the circuit. Swap the two power connections and the other color lights.

### Fine Tuning
At 3.3 V with the 330 Ω resistor, the light was a bit dim. I measured 4.8 mA for red and 3.8 mA for green.

The vendor listed 1.8 V for red, 2.2 V for green and a maximum of 20 mA for either color. I used the red value in the calculator to see what resistance would give 20 mA at that voltage.

````
PS> Get-LedResistor -ForwardVoltage 1.8 -Current 20 -OperatingVoltage 3.3


Required Resistor (Ohm) : 75
Operating Voltage (V)   : 3.3
Led Current (mA)        : 20
Led Voltage (V)         : 1.8
Led Color               : yellow
````

I tried 75 Ω and measured 13.2 mA for green and 18.7 mA for red. The light was only a little brighter, so I went back to 330 Ω.

> [!TIP]
> Start with a higher resistance and measure the current in both directions. Check what both the LED and the pins driving it can safely handle.

The LED in this test was rated for 20 mA by its vendor. Use the rating for your own part.

If you can see the indicator clearly, leave it there. Doubling the current doesn’t necessarily make it look twice as bright.



## Using Two GPIOs
If you have two output pins to spare, your program can change the color without swapping wires. One output goes high and the other goes low, then they swap roles.

<img src="images/bicolor_led_circuit2_gpio-512w.webp" width="60%" height="60%" />

[View full-size image](images/bicolor_led_circuit2_gpio.png)



Here is how it works:

| GPIO1 | GPIO2 | LED | Remark |
| --- | --- | --- | --- |
| *high* | *low* | **green** | *GPIO1* sources current, *GPIO2* sinks current |
| *low* | *high* | **red** | *GPIO2* sources current, *GPIO1* sinks current |
| *high* | *high* | *off* | no voltage difference |
| *low* | *low* | *off* | no voltage difference |


### Proof Of Concept
I tested this on an ESP32-C3 board. Use the pin labels and current limits for your own board.

<img src="images/bipolar_led_test_two_gpio_t-584w.webp" width="100%" height="100%" />

The LED and its resistor go in series between the two pins. The way you turn the LED determines which pin settings produce red and green.

Here is the original Arduino demonstration. The pin numbers are example board labels.

Verify the available output pins and source/sink current limits for your board before using it. Which function shows red depends on the physical orientation of the LED.

<details><summary>How did the Arduino test switch the two colors?</summary><br/>

````c++
#include <Arduino.h>

// the output pins for the LED and resistor:
#define GPIO_A 20
#define GPIO_B 21

void Red()
{
  // polarity from GPIO_B to GPIO_A
  digitalWrite(GPIO_A, LOW); 
  digitalWrite(GPIO_B, HIGH); 
}

void Green()
{
  // polarity from GPIO_A to GPIO_B
  digitalWrite(GPIO_A, HIGH); 
  digitalWrite(GPIO_B, LOW); 
}


void Off_A()
{
  // one way to turn off the LED: no voltage difference
  digitalWrite(GPIO_A, LOW); 
  digitalWrite(GPIO_B, LOW); 
}

void Off_B()
{
  // another way to turn off the LED: no voltage difference
  digitalWrite(GPIO_A, HIGH); 
  digitalWrite(GPIO_B, HIGH); 
}


void setup() {
  pinMode(GPIO_A, OUTPUT);
  pinMode(GPIO_B, OUTPUT);
  Off_A();
}

void loop() {
  // let both colors light up for one second, then pause one second:
  Red();
  delay(1000);
  
  Green();
  delay(1000);
  
  Off_A();
  delay(1000);
  
  // let both colors light up in sequence ten times
  for (int i = 0; i < 10; i++) {
    Red();
    delay(200);
    Green();
    delay(200);
  }
  
  // turn off the LED using the alternate method
  Off_B();
  delay(1000);  
}
````

</details>

## Using Just One GPIO

If you only have one pin to spare, a logic inverter can give you a second signal that does the opposite. Connect the LED and resistor between the original signal and the inverted one.

Check that both outputs can handle the LED current in either direction at the voltages they actually reach. The circuit gives you two color states.

Add an enable control or use a different circuit if you also need an off state.

<img src="images/led-bipolar-complementary-drive.svg" width="100%" height="100%" />

<details><summary>Why was the earlier MCP6002 sketch replaced?</summary><br/>

The untested sketch fed the input into the non-inverting terminal and used negative feedback for positive gain, so it did not reverse the signal.

The op-amp’s short-circuit current rating also doesn’t say how close its output can get to either end of the voltage range while driving the LED. The [MCP6002 datasheet and product documentation](https://www.microchip.com/en-us/product/mcp6002) describe those limits.

</details>

> Tags: Bipolar Bi-Color LED, Anti-Parallel LEDs, Polarity Reversal, Complementary GPIO Drive

[Visit Page on Website](https://done.land/components/light/led/signalleds/bi-colorsignals/bipolarbicolorled?209989081026242401) - created 2024-08-25 - last edited 2026-12-19
