<!--
module_id: electronics
author:   David Croft
email:    david.croft@warwick.ac.uk
version: 0.0.2

language: en
narrator: UK English Female

mode: Textbook

title: Basics of Electronics and Arduino Programming
comment:  This module introduces electronics fundamentals (voltage, current, resistance, components), Arduino hardware capabilities, and embedded programming patterns for circuit control.
long_description: Covers voltage, current, and resistance; basic components (resistors, capacitors, diodes, LEDs); breadboard prototyping; digital and analog I/O.
estimated_time_in_minutes: -1

@learning_objectives  
- Understand fundamental electronic concepts (voltage, current, resistance, Ohm's Law)
- Identify and work with basic components (resistors, capacitors, diodes, LEDs)
- Recognize logic voltage levels and their compatibility (5V vs 3.3V)
- Prototype circuits safely on a breadboard
- Read and write digital signals with Arduino GPIO
- Sample analog inputs and generate PWM outputs
@end

@style
.flex-container {
    display: flex;
    flex-wrap: wrap; /* Allows the items to wrap as needed */
    align-items: stretch;
    gap: 20px; /* Adds both horizontal and vertical spacing between items */
}

.flex-child { 
    flex: 1;
    margin-right: 20px; /* Adds space between the columns */
}

@media (max-width: 600px) {
    .flex-child {
        flex: 100%; /* Makes the child divs take up the full width on slim devices */
        margin-right: 0; /* Removes the right margin */
    }
}
@end

@version_history 

Previous versions: 

@end

import: https://raw.githubusercontent.com/liaTemplates/AVR8js/main/README.md
import: ../assets/macros.md
-->

# Basics of Electronics and Arduino Programming

@overview

<div class="important">
@boxheader(Reminder)

You can shrink/hide/expand/show code blocks.
This may be useful when working on the examples.

```txt Example
Click on the + or - button at the top.
```
</div>

## Basic Circuit Components

<section class="flex-container">
<div class="flex-child" style="min-width: 40%">
Resistors
=======

Resistors are components that resist the flow of current. They are used to control current and voltage levels in circuits.
</div>

<div class="flex-child" style="min-width: 40%">
Capacitors
=======

Capacitors store electrical energy in an electric field. They are used for filtering, timing, and energy storage.
</div>

<div class="flex-child" style="min-width: 40%">
Diodes
=======

Diodes allow current to flow in only one direction. They are used for rectification, signal processing, and protection.
</div>

<div class="flex-child" style="min-width: 40%">
LEDs
=======

LEDs (Light Emitting Diodes) are a specific type of diode that emits light when current flows through it.
As with all diodes, current can only flow in one direction (from anode to cathode). The long lead is the anode (+) and the flat edge marks the cathode (-).
</div>

<div class="flex-child" style="min-width: 40%">
Switches
=======

Switches come in a wide variety of forms. 
For this module, you have been given SPST (Single Pole, Single Throw) push-button switches. 
This means each switch can only control one circuit, holding the button connects the contacts, and releasing it opens them again.
</div>

</section>

-------------------------

![Resistors](https://upload.wikimedia.org/wikipedia/commons/7/75/Electronic-Axial-Lead-Resistors-Array.jpg "Resistors<br>Evan-Amos, Public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Electronic-Axial-Lead-Resistors-Array.jpg)")
![Capacitors](https://upload.wikimedia.org/wikipedia/commons/b/b9/Capacitors_%287189597135%29.jpg "Capacitors<br>Eric Schrader from San Francisco, CA, United States, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0), via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Capacitors_%287189597135%29.jpg)")
![Diodes](https://upload.wikimedia.org/wikipedia/commons/c/c3/Schottky.jpg "Diodes<br>Steffen Maisch, Public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Schottky.jpg)")
![LEDs](https://upload.wikimedia.org/wikipedia/commons/9/9e/Verschiedene_LEDs.jpg "LEDs<br>Afrank99, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0), via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Verschiedene_LEDs.jpg)")
![SPST](../checklist/media/button.webp "Button SPST switches<br>David Croft, Public domain" )




### Prototyping: Breadboards
    
In your module kit you have been supplied with a 'breadboard'.

Breadboards are used for prototyping electronic circuits.
There are conductive tracks embedded under the pin holes.

You typically use the long outer traces for 5V and GND as they will generally be required across your circuit but you can use them for anything.

<section class="flex-container">
<div class="flex-child">
![Breadboard](https://thumb.wikimedia.org/wikipedia/commons/thumb/1/19/Electronics-White-Breadboard.jpg/960px-Electronics-White-Breadboard.jpg "Breadboard<br>Evan-Amos, Public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Electronics-White-Breadboard.jpg)")
</div>
<div class="flex-child">
```ascii Example breadboard connection traces
+---------------------------------------------------------------------------------------------+
|                                                                                             |
|      *-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*      |
|      *-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*      |
|                                                                                             |
|                                                                                             |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  | 
|  | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |  |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  |
|  | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |  |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  |
|  | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |  |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  |
|  | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |  |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  |
|  | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |  |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  |
|                                                                                             |
|                                                                                             |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  |
|  | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |  |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  |
|  | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |  |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  |
|  | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |  |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  |
|  | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |  |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  |
|  | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |  |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  |
|  | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |  |
|  * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *  |
|                                                                                             |
|      *-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*      |
|      *-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*---*-*-*-*-*      |
|                                                                                             |
+---------------------------------------------------------------------------------------------+
```
</div>
</section>

You will need to use the breadboard, jumper wires in your module kits to connect the components in to your Arduino board in order to complete the tasks.

<div class="learn-more">
@boxheader(Learn more)

Some Arduino boards and MCU development boards in general are designed to be plugged straight only a breadboard for easy circuit prototyping.

![Arduino Nano](https://thumb.wikimedia.org/wikipedia/commons/thumb/9/9b/Arduino_nano_isometr.jpg/960px-Arduino_nano_isometr.jpg "Arduino Nano<br>MakeMagazinDE, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0), via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Arduino_nano_isometr.jpg)")
![Arduino Nano on breadboard](https://docs.arduino.cc/static/b326a3f4c88ff971452c79e694103e5f/a6d36/digital-pins-1.png "Arduino Nano on breadboard<br>[ArduinoDocs](https://docs.arduino.cc/tutorials/nano-r4/user-manual/)")
</div>



## Voltage, Current & Resistance

<section class="flex-container">
<div class="flex-child">
Voltage
=======

Voltage is the electrical potential difference between two points in a circuit. It is measured in volts (V).

</div>

<div class="flex-child">
Current
=======

Current is the flow of electric charge through a conductor. It is measured in amperes (A).
</div>

<div class="flex-child">
Resistance
=======

Resistance is the opposition to the flow of current in a conductor. It is measured in ohms (Ω).
</div>
</section>

<div class="important">
@boxheader(Important)

Electronic component values can be very small or very large, so prefixes make them easier to express:

- **milli (m)** means one-thousandth: 1 mA = 0.001 A.
- **kilo (k)** means one thousand: 1 kΩ = 1,000 Ω.
- **mega (M)** means one million: 1 MΩ = 1,000,000 Ω.

For example, a 10 kΩ resistor has a resistance of 10,000 Ω, while 20 mA is 0.02 A. Convert values to compatible units before using them in a calculation.

I personally use the XKCD mnemonic for remembering the SI prefixes.

![XKCD mnemonics](media/mnemonics.webp "Cropped https://www.xkcd.com/992/")
</div>

### Ohm's Law

Ohm's Law states that the current through a conductor between two points is directly proportional to the voltage across the two points and inversely proportional to the resistance between them:

$$ I = \frac{V}{R} $$

or 

$$ V = I \cdot R $$

Where:
- $ I $ is the current in amperes (A)
- $ V $ is the voltage in volts (V)
- $ R $ is the resistance in ohms (Ω)

--------------------------------

One practical use for Ohm's law is choosing a resistor to limit the current through an LED. 
Many small LEDs have a forward voltage (how much the voltage drops from one side to the other) of about 2V and
a maximum current near 20 mA.

We do not connect LEDs straight between supply voltage and ground as this can put too much current through them and burn them out. 
Instead we put them in series with a current limiting resistor, it does not matter if the resistor is before or after the LED.

<!-- style="max-height:300px" -->
```ascii LEDs in series with current limiting resistors
VCC O---+--------------+
        |              | 
       .+.             █   
      (   ) LED        █  R
       '+'             █   
        |              |
        |              |
        |              | 
        █             .+.
        █  R         (   ) LED
        █             '+'
        |              |
⏚ O-----+--------------+
```
Assuming a 5V supply and using Ohm's Law we can calculate the size of resistor needed to keep the current manageable.

$$
R = \frac{V_s - V_f}{I} = \frac{5V - 2V}{0.020A} = 150Ω
$$

Or we can calculate if a given resistor will keep the current under the limit.

$$
I = \frac{5V - 2V}{470Ω} = 0.006A = 6mA
$$

<div class="warning">
@boxheader(Warning)

The forward voltage of an LED will change depending on colour, size and manufacturing. 
You will need to read the datasheet to be sure of the requirements.
</div>

<div class="adv-task">
@boxheader(Question)

**A red LED has a forward voltage of 2V and is connected in series with a 220 Ω resistor to a 5 V supply. Approximately how much current flows?**

[( )] 3 mA
[(X)] 14 mA
[( )] 23 mA
***
The resistor has about 3 V across it, so Ohm's law gives
`I = V / R = 3 V / 220 Ω`, which is approximately 0.014 A or 14 mA.
***
</div>


### Arduino voltage levels

- **5V logic**: Most Arduino boards operate at 5V (TTL) logic levels. A HIGH signal is 5V, and a LOW signal is 0V.
- **3.3V logic**: Some newer boards (like the Arduino Due) operate at 3.3V (CMOS) logic levels. A HIGH signal is 3.3V, and a LOW signal is 0V.
  - There are multiple popular micro-controllers that operate at 3.3V, e.g. the ESP8266 and ESP32 series from Espressif.

Do not just connect 5V signals directly to 3.3V inputs.

5V tolerant
===========

Some components operate at at 3.3V logic levels but are 5V tolerant.
This means the component can safely accept 5V signals on its inputs without damage, even if it operates at 3.3V internally. 
Outputs of these components are typically at 3.3V which may still be read by a 5V Arduino board without issue, or maybe not.

Always check the datasheet for your specific component to confirm voltage compatibility.

<div class="warning">
@boxheader(Warning)

The Uno R4 and similar Arduino boards work on 5V logic levels.
Other boards operate on different logic levels:

- **ESP8266 / ESP32**: 3.3V logic (NOT 5V tolerant)
- **Arduino Due**: 3.3V logic (NOT 5V tolerant)

Connecting a 5V signal to a 3.3V input can damage the board.
</div>

## Resistor values

Resistor values are indicated by the sequence of coloured bands on their side.

For example, a typical four-band 220Ω resistor has red, red, brown and gold bands.

The first two bands (red and red) represent the digits 2 and 2, respectively. The third band (brown) is the multiplier of 10, giving a resistance of 22 × 10 = 220Ω. The final band (gold) indicates a tolerance of ±5%.

A 2.2MΩ resistor would have red, red, green and gold bands. The first two bands represent 2 and 2, while the third band (green) is the multiplier of 100,000, giving 22 × 100,000 = 2,200,000Ω (2.2MΩ). The gold band again indicates a tolerance of ±5%.


![](https://thumb.wikimedia.org/wikipedia/commons/thumb/4/4b/Resistor_Color_Code.svg/960px-Resistor_Color_Code.svg.png "Knarfili, [CC0](https://creativecommons.org/publicdomain/zero/1.0/deed.en), via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Resistor_Color_Code.svg)" )<!-- style="max-height: 500px" -->

<div class="good-task">
@boxheader(Question)

**What is the value of the resistors in your module kit?**

<script input="submit" default="Hint">
"LIASCRIPT: The colours are yellow, violet, brown and gold."
</script>

[[   470    ]]Ω
******
They are 470Ω resistors.
******
</div>


### Voltage divider

If a component's input is not 5V tolerant, a 5V signal may damage it. Check the datasheet for its maximum input voltage; do not assume that a 3.3V-powered input can accept 5V. A dedicated level shifter is usually the more robust solution, and the right choice depends on the signal type and requirements.

For a simple, one-way signal going into a high-impedance input (an input that draws very little current), a simple voltage divider can be built using two resistors and may be sufficient. 

With R1 above R2 as shown, the resulting output is approximately:

$$ V_{out} = V_{in} \cdot \frac{R2}{R1 + R2} $$

For example, 10 kΩ for R1 and 20 kΩ for R2 reduce 5V to about 3.3V. Confirm that the maximum possible input voltage still produces a safe output, allowing for resistor tolerances. Choose resistor values that limit current without making the divider so high-impedance that input leakage, noise, or the receiving circuit significantly changes the output.

<div class="important">
@boxheader(Unsuitable)

A divider is not a universal level shifter. It may not work well when:

- The signal must travel in both directions, as with I²C or another bidirectional bus. Use a suitable bidirectional level shifter.
- The input is driven by a weak source, or the receiving input draws appreciable current. 
- The signal is fast. The divider can slow signal edges; use a level shifter designed for the required speed.
</div>

```ascii
VCC O---+
        | 
        █
        █  R1
        █
        |
        +----O Vout
        | 
        █
        █  R2
        █
        |
⏚ O-----+                          
```


# Digital I/O — GPIO

General Purpose Input/Output (GPIO) is the most fundamental interface.

!["UNO R4 Wifi pinout"](media/ABX00087-full-pinout.webp "[UNO R4 Wifi pinout](https://docs.arduino.cc/resources/pinouts/ABX00087-full-pinout.pdf)")


## Pin Modes

Before using a pin, configure it with `pinMode()`:

```cpp
pinMode(pin, INPUT);              // Input with high impedance
pinMode(pin, INPUT_PULLUP);       // Input with internal pull-up (~50kΩ)
pinMode(pin, OUTPUT);             // Output (can drive 5V or 0V)
```

**Key considerations:**

- **Source/sink current:** Max current per pin on Uno R4 is **8 mA** (down from 20 mA on older boards)
- **Total MCU current:** Maximum 60 mA from all pins combined


## Writing Digital Outputs (digitalWrite)

On the Uno R4, setting a pin HIGH or LOW produces a logic-level output near
5 V or 0 V, respectively. 
Other boards use their own logic voltage. 

A GPIO pin can supply or sink very limited current (only 8 mA per pin on the Uno R4), so treat
it as a control signal, not as a power supply. 
You may connect an LED through a current-limiting resistor if its current stays within the board's limits. 

You cannot for example drive motors or relay coils directly from an Arduino (or other MCU) pin.

```cpp
// Configure pin as output
pinMode(ledPin, OUTPUT);

// Drive HIGH
digitalWrite(ledPin, HIGH);  // Pin becomes 5V

// Drive LOW
digitalWrite(ledPin, LOW);   // Pin becomes 0V
```

**Common uses:**

- Control LEDs (HIGH = on, LOW = off).
- Control gates/enables on other circuits.

--------------------------------------------

<div id="out-example">
  <avr-chart signals="D2" window="10000ms" height="100px" title="Output voltage"></avr-chart>
</div>

```cpp Digital Write Example
const uint8_t outputPin {2};

void setup()
{
  Serial.begin(9600);

  // Configure pin as output
  pinMode(outputPin, OUTPUT);
}

void loop()
{
  digitalWrite(outputPin, HIGH);
  delay(1000);

  digitalWrite(outputPin, LOW);
  delay(1000);
}
```
@AVR8js.sketch(out-example)


## Reading Digital Inputs (digitalRead)

Read whether a pin is HIGH or LOW:

```cpp
// Configure pin as input
pinMode(buttonPin, INPUT);

// Read and compare
if( digitalRead(buttonPin) == HIGH )
{}
```

**Common uses:**

- Read button press states.
- Read sensor digital outputs.
- Read switch positions.


---------------------------------

<section id="switch-example" class="flex-container">
  <wokwi-slide-switch pin="2" class="flex-child"></wokwi-slide-switch>
  <avr-chart class="flex-child" style="min-width:60%" signals="D2" window="10000ms" height="100px" title="Input voltage"></avr-chart>
</section>

```cpp Digital Read Example
const uint8_t buttonPin {2};

void setup()
{
  Serial.begin(9600);

  // Configure pin as input
  pinMode(buttonPin, INPUT);
}

void loop()
{
  // Read the state
  const bool state = digitalRead(buttonPin);

  if( state == HIGH ) 
  {
    Serial.println("HIGH");
  }
  else
  {
    Serial.println("LOW");
  }
   
  delay(1000);  
}
```
@AVR8js.sketch(switch-example)



## Reading pulses (pulseIn)

A digital input can communicate more than just `HIGH` or `LOW`: the length of time a signal stays `HIGH` or `LOW` can itself carry information. 
Arduino's `pulseIn(pin, value, timeout)` measures how long a pin remains at the requested
`HIGH` or `LOW` level and returns the duration in microseconds. 
If no matching pulse starts before the timeout, it returns `0`. 


This timing is useful for sensors that encode a measurement as a pulse length.
For example, many hobby Electronic Speed Controllers (ESCs) use the width of pulses (commonly around 1–2 ms) to represent the requested motor output.
This has several benefits, mainly that it is less susceptible to noise compared to measuring a voltage level.


<div class="warning">
@boxheader(Warning)

Because `pulseIn()` waits for the pulse, use a timeout so the program does not wait indefinitely.

If you don't supply a timeout your code would be **blocked** until a pulse is received. 
This is same as an infinite loop, which as we have already discussed is a bad idea.
Fortunately if you don't supply anything it defaults to 1 second but that can be a long time for an embedded application and you should probably choose a more appropriate value for your application.
</div>


### Ultrasonics HC-SR04 example

Your module kit includes an HC-SR04 ultrasonic distance sensor. It is an
inexpensive, straightforward module but fundamentally the same principle as the more robust, automotive-grade ultrasonic sensors used in many vehicles for their parking-assistance systems.

Wiring the HC-SR04 is simple. 
Look for the labels next to the pins on the module and connect to the Arduino using the breadboard and jumper wires:

- Connect the `vcc` pin to the board's 5V supply.
- `gnd` to GND.
- `trig` to a digital pin (D3 in the example below).
- `echo` to a digital pin (D2 in the example below).

Temporarily setting TRIG HIGH sends an ultrasonic pulse from the sensor. 
Immediately following this pulse, ECHO goes HIGH and stays HIGH until the pulse is reflected back.
Or alternatively, the sensor sees that the ultrasonic pulse has taken too long and probably isn't coming back (no object to measure the distance of) and gives up. 
Normally after about 38ms (or ~6.5 meters to object).

Assuming we do get the ultrasonic pulse back, we now know how long it took for the pulse to travel to the reflecting object and back again. 
Since sound in air travels at approximately 343 m/s and we know it had to travel there and back again; we can easily calculate the distance to the object.

$$
\text{distance} = \frac{\text{speed} \times \text{time}}{2}
$$

------------------------

<section class="flex-container">
<div id="sonar-example" class="flex-child">
  <wokwi-hc-sr04 id="sonar" pin-trig="3" pin-echo="2" distance="100"></wokwi-hc-sr04>
</div>
<div class="flex-child">
@AVR8js.control(sonar, Distance, 2, 400, 100)
</div>
</section>

```cpp Ultrasonic example
const uint8_t triggerPin {3};
const uint8_t echoPin {2};

void setup() 
{
  Serial.begin(9600);
  pinMode(triggerPin, OUTPUT);
  pinMode(echoPin, INPUT);
}

void loop() 
{
  // a pulse of 10µs starts the measurement
  digitalWrite(triggerPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(triggerPin, LOW);

  // wait for response
  const unsigned long duration = pulseIn(echoPin, HIGH);
  Serial.print("Duration: ");
  Serial.println(duration); // in µs
  
  delay(1000);
}
```
@AVR8js.sketch(sonar-example)

<div class="learn-more">
@boxheader(Learn more)

Notice that the pulse lengths are not perfectly stable.
When measure at the microsecond level, even the smallest of factors can affect the time recorded. 
Averaging multiple readings can help in recording more stable results.

In reality other noise factors are likely to have a much greater impact on the accuracy of your readings than timing errors.
For an ultrasonic sensor specifically, air temperature, pressure (height above sea level) and humidity all affect the speed of sound and so our initial 343m/s figure is almost certainly off by some amount.
</div>

<div class="good-task">
@boxheader(In the browser)

The current example outputs the raw time. 
Adjust the code so that the distance is also printed.

- Adjust the simulated distance (in cm) using the slider and confirm that you are outputting the correct value.

<script input="submit" default="Hint">
"LIASCRIPT: Make sure that your units are correct. Speed is 343 meters per second but `pulseIn` measure in microseconds, i.e. 1000000 us per s."
</script>

<script input="submit" default="Answer">
document.getElementById("answer").style.display = "block";
"Answer"
</script>

<div id="answer" style="display: none">

```cpp
//  speed * duration * microseconds conversion * halve it * centimeters conversion
const double distance = 343 * duration * 0.000001 * 0.5 * 100;

// or, less readable but shorter
// const double distance = duration * 0.01715;

Serial.print("Distance: ");
Serial.print(distance);
Serial.println("cm");
```
</div>
</div>

<div class="pass-task">
@boxheader(On the hardware)

Using your module kit, connect your real HC-SR04 sensor and use it to measure distance.

- Experiment with the sensor to see what it's field of view is and how far it can realistically see objects.
- Adjust your code to handle out of range detections.
</div>

<div class="adv-task">
@boxheader(On the hardware)

`pulseIn` is a blocking function.
That means that it prevents any other code from running whilst we wait for it to return.

- Can you adjust the example code to produce a non-blocking version?

<script input="submit" default="Hint">
"LIASCRIPT: Try using polling the ECHO pin using `micros()` to measure time."
</script>

<script id="button" input="submit" default="Answer">
document.getElementById("answer2").style.display = "block";
"Answer"
</script>

<div id="answer2" style="display: none">

```cpp
void loop()
{
  static unsigned long start = 0;

  // haven't sent the TRIG pulse yet
  if( start == 0 )
  {
    /* a pulse of 10µs starts the measurement
       ideally we would also avoid this delay
       as it is also blocking but one thing at a time */
    digitalWrite(triggerPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(triggerPin, LOW);

    // timeout after 100ms
    unsigned long waitTill = micros() + 100000;

    // wait to go high, avoid infinite loops
    while( digitalRead(echoPin) == LOW && micros() < waitTill );

    // did the pin go low?
    if( digitalRead(echoPin) == HIGH )
    {
      start = micros(); 
    }
    else // or did we timeout
    {
      start = 0;
    }
  }
  else
  {
    const unsigned long duration = micros() - start;

    // pulse has returned
    if( digitalRead(echoPin) == LOW )
    {
      Serial.print("Duration: ");
      Serial.println(duration); // in µs
      start = 0;
    }
    // timeout after 38ms
    else if( duration > 38000 )
    {
      start = 0;
    }
  }
}
```
</div>
</div>


# Analog I/O — Sampling and PWM

Many real-world signals are **continuous**, not digital.
Temperature, pressure, speed, force etc. 
Arduino microcontrollers have an Analog-to-Digital Converter (ADC) for reading analog values.




## Writing Analog Outputs (analogWrite - PWM)

The Uno R4 is fairly unusual for Arduino boards in that it has an actual **Digital-to-Analog Convertor (DAC)** built in.
Many MCUs (including most of the AVR Arduino board) don't have this option included and instead have to use **PWM (Pulse Width Modulation)** to simulate analog outputs:

```cpp
analogWrite(pin, value);  // value: 0-255
// 0 = always off, 255 = always on
// 128 = 50% duty cycle (on half the time)
```

-----------------------------

<section id="brightness-demo">
  <wokwi-led pin="5"></wokwi-led>
  <avr-chart signals="D5" window="50ms"></avr-chart>
</section>

```cpp PWM example
const uint8_t ledPin {5};  // Must be PWM-capable pin

void setup() 
{
  pinMode(ledPin, OUTPUT);
}

void loop() 
{
  // Gradually increase brightness
  for( int brightness=0; brightness<=255; brightness++ ) 
  {
    analogWrite(ledPin, brightness);
    delay(10);
  }
    
  // Gradually decrease brightness
  for( int brightness=255; brightness>=0; brightness-- ) 
  {
    analogWrite(ledPin, brightness);
    delay(10);
  }
}
```
@AVR8js.sketch(brightness-demo)

<div class="learn-more">
@boxheader(Learn more)

We will be covering PWM in depth during the motors materials.

[preview-lia](../motors/motors.md)
</div>

<div class="pass-task">
@boxheader(In the browser)

Run the example. See how the brightness of the LED changes and view the pin voltage in the chart.
</div>

<div class="good-task">
@boxheader(Question)

**What is happening to the output pin as the `analogWrite` changes.**

<script input="submit" default="Answer">
`LIASCRIPT: The output pin is rapidly being turned on and off. 

- At 0% output (0), the pin is always LOW.
- At 100% output (255), the pin is always HIGH.
- At 50% output (127), the pin spends equal amounts of time HIGH and LOW.

The average voltage of the pin changes based on how long it is on and off and this is enough to control the brightness of an LED. 
But in each instant, it is either 0 or 5V.
`
</script>
</div>


## Reading Analog Inputs (analogRead)

Reading an analog voltage is done using the `analogRead()` function.
This may only work on certain pins.

- Labelled "ANALOG IN" on the Uno R4.
  - Specifically A0 to A5.
- Individual analog pins can have additional capabilities.
  - E.g. A1 has a built in op amp meaning it can be configured to amplify low voltage signals.
- The Uno R4 has an up to 14-bit ADC on pins A0–A5:
  - 10-bit by default.

```cpp Example analogRead
int sensor_value = analogRead(A0);  // Read analog pin A0
// Returns 0-1023 (10-bit ADC)
// 0 = 0V, 1023 = 5V
```

<div class="learn-more">
@boxheader(Learn more)

We are not explicitly covering op amps on this module but they are well worth looking at. 
Especially if you are trying to read small signals.
They can also be used to filter noise, amplify weak signals, or condition sensor outputs before they reach the ADC. 

Since there are several built into your Uno R4 board they are available for experimentation.

[Arduino Uno R4 op amp tutorial](https://docs.arduino.cc/tutorials/uno-r4-wifi/opamp/)
</div>


Converting raw readings
=======================

`analogRead()` does not return a voltage reading, instead it provides a **raw ADC value** (e.g. 0–1023).
You have to convert the raw reading to a voltage or other meaningful units.
For example if you want to know the voltage, use the formula `voltage = raw * (5.0 / 1023.0)`, assuming 5V supply and default configuration.

<div id="adc-chart-example">
**Simulated linear potentiometer** 

<wokwi-slide-potentiometer pin="A0" travelLength="100"></wokwi-slide-potentiometer>
<avr-chart signals="ADC0" window="2000ms"></avr-chart>
</div>

```cpp Analog Read Example
void setup() 
{
  Serial.begin(9600);  // Initialize Serial for debugging
}

void loop() 
{
  const int raw = analogRead(A0);
  const float voltage = raw * (5.f / 1023.f);  // Convert to voltage
    
  Serial.print("Raw: ");
  Serial.print(raw);
  Serial.print(" | Voltage: ");
  Serial.println(voltage);
      
  delay(500);  // 2hz
}
```
@AVR8js.sketch(adc-chart-example)

<div class="pass-task">
@boxheader(In the browser)

Run the example above, you have a simulated linear potentiometer attached to the A0 pin.

- See how the voltage on the pin changes as you adjust the potentiometer position.
  - A chart will appear when you run the code.
- See how the `analogRead` reported value/s change.

</div>

<div class="good-task">
@boxheader(On the hardware)

Using the example code as a starting point and using voltage dividers to generate the required voltages, generate and read in the following:

- 2.5V.
- 1.7V.
- 3.3V.

*Approximately, don't worry if it's not exact.*

<script input="submit" default="Hint">
"LIASCRIPT: Remember the voltage divider content at the start of these materials."
</script>

<script input="submit" default="Answer">
`LIASCRIPT:
- 2.5V is the easiest, just put two resistors from your module kit in series between 0 and 5V and read from the center.
- 1.7V needs 3 resistors. Put them in series, 0V - R1 - R2 - R3 - 5V. 
    - Read from between R1 and R2. We are dividing 5V into thirds and 5/3=1.6666667.
- 3.3V is the same as before but read from between R2 and R3.
`
</script>
</div>


### Analog input resolution

The resolution of `analogRead()` determines how many discrete values the ADC (Analog-to-Digital Converter) can distinguish between the minimum and maximum voltage.

- Most Arduino boards default to 10-bit resolution, giving 1024 possible values (0–1023)
- This maps a 5V input range to 1024 steps, with ~4.9 mV per step

If that is insufficient, then you can use the `analogReadResolution()` function to change the ADC resolution:

```cpp
analogReadResolution(bits);  // Set resolution in bits
```

Where `bits` is the desired resolution. 

<!-- data-type="none" data-title="Common resolutions" -->
| Bits | Values | Min | Max | Comment |
|---:|---:|----:|---:|:---|
|  8 |   256 | 0 |   255 | |
| 10 |  1024 | 0 |  1023 | Arduino Default |
| 12 |  4096 | 0 |  4095 | |
| 14 | 16384 | 0 | 16383 | Uno R4 maximum |
| 16 | 65536 | 0 | 65535 | |

- Higher resolution provides finer measurement precision, but it's not always necessary.
  - Consider your application's requirements before increasing resolution.
- If you're only converting the reading to a percentage or using it for simple decision-making. E.g. "is the sensor above or below a threshold?", an 8-bit resolution is probably more than adequate. 
  - For instance, mapping a potentiometer to a brightness level from 0–100% requires only distinguishing between ~100 different values, which 8-bit easily provides. 
- Not all boards support all resolution values; check your board's datasheet.
- Changing resolution affects all subsequent `analogRead()` calls.
- For high-resolution measurements that require precision, ensure your power supply and circuit design minimize noise.
  - Otherwise difference in readings may be caused by other factors and not an actual change in the input.

<div class="warning">
@boxheader(Warning)

Not all boards support changing the resolution at all.
For example the AVR Arduino boards are generally stuck at 10 bits.
</div>

<div style="display:none" comment="hide all this because we cant change resolution on the simulated board">
-------------------------------------------

```cpp Resolution Read Example
void setup() 
{
  Serial.begin(9600);  // Initialize Serial for debugging
}

void loop() 
{
  const int raw = analogRead(A0);
  const float voltage = raw * (5.f / 1023.f);  // Convert to voltage
    
  Serial.print("Raw: ");
  Serial.print(raw);
  Serial.print(" | Voltage: ");
  Serial.println(voltage);
      
  delay(500);  // 2hz
}
```
@AVR8js.sketch(adc-resolution-example)

<div id="adc-resolution-example">
**Simulated linear potentiometer** 

<wokwi-slide-potentiometer pin="A0" travelLength="100"></wokwi-slide-potentiometer>
</div>

<div class="good-task">
@boxheader(In the browser)

Starting from the code above, adjust the ADC resolution and formula to have a higher precision reading of the voltage.

- You may need to adjust how you print your results.

<script input="submit" default="Hint">
"LIASCRIPT: You need to use `analogReadResolution()`."
</script>

<script input="submit" default="Hint">
"LIASCRIPT: Use `Serial.println(voltage, 5);` to adjust the number of decimal places for floating point values."
</script>

<script id="button" input="submit" default="Answer">
document.getElementById("answer").style.display = "block";
"Answer"
</script>

<div id="answer" style="display: none">

```cpp
void setup() 
{
  Serial.begin(9600);  
  analogReadResolution(12); // increase the resolution
}

void loop() 
{
  const int raw = analogRead(A0);
  const float voltage = raw * (5.f / 16383.f);  // adjust the formula
    
  Serial.print("Raw: ");
  Serial.print(raw);
  Serial.print(" | Voltage: ");
  Serial.println(voltage, 5);  // print more decimal places
      
  delay(500);  // 2hz
}
```
</div>
</div>
</div>

# Buttons and switches

A button or switch can connect two parts of a circuit together. 
When its contacts touch, the switch is **closed** and current can flow if there is a complete circuit. 
When the contacts separate, the switch is **open** and breaks that path. 

- A momentary push button typically closes only while pressed.
- A latching switch stays in its selected position until moved again.


## Floating pins

If we connect a switch directly between an input pin and a known voltage, we can pull that pin to that voltage by closing the switch.
The issue is what voltage does the pin go to when the switch is open? 
If the switch is open and nothing else sets the pin's voltage, the pin is **floating** and its voltage is undefined.
The pin may appear stable or change unpredictably in response to electrical noise, including electromagnetic noise picked up by the wire.

We want a defined voltage for each switch position so that we can distinguish them reliably.
A pull-up or pull-down resistor, provides a defined resting level when the switch is open.


<!-- style="max-height: 300px" -->
```ascii
5V O----------------+------+
                    |      |  
                    o      o  
                     /     | 
                    o      o  
                    |      |  
Switch open, 0v O---+      +---O Switch closed, 5V  
                    |      |  
                    |      |  
                    █      █  
                    █      █  
                    █      █  
                    |      |  
0V O----------------+------+
```

We can read the switch state by connecting it to a digital input and using
`digitalRead(pin)`.
This reports the voltage as `HIGH` or `LOW` depending on switch state.

<div class="learn-more">
@boxheader(Learn more)

The exact threshold for HIGH and LOW depends on your specific Arduino board and architecture.
For the UNO R4 there are additional factors to consider but it's about:

- LOW ≤ 0.99V
- HIGH ≥ 2.31V

Anything in the 0.99-2.31V range can't be read reliably with `digitalRead` and could be HIGH or LOW.
</div>

------------------------------

For an external **pull-down**, connect the input pin to GND through a resistor and connect the button between the pin and the board's logic voltage. 
The released button reads `LOW`; pressing it connects the pin to the logic voltage and it reads `HIGH`.

For an external **pull-up**, connect the input pin to the board's logic voltage through a resistor, and connect the button between the pin and GND. 
The released button reads `HIGH`; pressing it connects the pin to GND and it reads `LOW`. 

<div class="pass-task">
@boxheader(On the hardware)

Wire a push button and an LED to your Arduino using an **external pull-down resistor**:

<!-- style="max-height: 300px" -->
```ascii
VCC O-------+         O D11
            |         |      
            o         |      
             /       .+.     
            o       ( X ) LED 
            |        '+'      
     D2 O---+         |       
            |         |       
            |         |       
            █         █       
            █  R1     █  R2  
            █         █       
            |         |       
⏚ O---------+---------+
```

- Connect digital pin 2 to one side of the button and to a resistor.
  - Connect the other side of the button to the board's logic voltage.
  - The other end of the resistor to GND.
- Connect digital pin 11 to the LED's anode.
  - Connect the LED's cathode to GND through a current-limiting resistor.

Turn the LED on while the button is pressed and off when it is released.

<script input="submit" default="Hint">
"LIASCRIPT: In your sketch, configure pin 2 as `INPUT` and pin 11 as `OUTPUT`."
</script>

<script id="button" input="submit" default="Answer">
document.getElementById("answer").style.display = "block";
"Answer"
</script>

<div id="answer" style="display: none">

```cpp
const uint8_t button {2};
const uint8_t led {11};

void setup() 
{
  pinMode(2, INPUT);
  pinMode(11, OUTPUT);
}

void loop() 
{
  if(digitalRead(button) == HIGH)
  {
    digitalWrite(led, HIGH);
  }
  else
  {
    digitalWrite(led, LOW);
  }

  /* or could have done it as a single line
  digitalWrite(led, digitalRead(button));
  */
}
```
</div>
</div>

<div class="good-task">
@boxheader(On the hardware)

Adjust your code from the previous task so that the button works as a toggle.

- The LED should toggle on/off whenever the button is momentarily pressed.

<script input="submit" default="Hint">
"LIASCRIPT: You will been some way of tracking the currect LED state, either a boolean or PinStatus variable. Alternatively you could read the current state using `digitalRead()`."
</script>

<script id="button" input="submit" default="Answer">
document.getElementById("answer2").style.display = "block";
"Answer"
</script>

<div id="answer2" style="display: none">

```cpp
const uint8_t button {2};
const uint8_t led {11};

void setup() 
{
  pinMode(button, INPUT);
  pinMode(led, OUTPUT);
  digitalWrite(led, LOW);
}

void loop() 
{
  // keep track of the state from last time through the loop.
  static bool previousButtonState = LOW;

  // what's the current state of the button?
  const bool buttonState = digitalRead(button);

  /* if the button is pressed now, but wasn't pressed before
    then the button has only just been pressed, so toggle
    the led */
  if( buttonState == HIGH && previousButtonState == LOW )
  {
    // set led to opposite of what it currently is
    digitalWrite( led, !digitalRead( led ) );
  }

  // make sure to update the previous state
  previousButtonState = buttonState;
}
```
</div>

</div>


## Using Built-In Pull Resistors

In the previous section we had you wire up the switches using **external** pull-down resistors.
They are called external because we were using a separate resistor on a breadboard.

But, Arduinos (and many MCUs in general) have **interal** resistors as well that can use used to achieve the same result without needing external components.
We configure these using the same `pinMode()` function that we have already been using.



`pinMode(pin, INPUT)` configures an input but does not enable a pull resistor.
Many Arduino boards provide an internal pull-up that can be enabled with
`pinMode(pin, INPUT_PULLUP)`. Wire the button between the input pin and GND;
no external pull-up resistor is needed. The input reads `HIGH` when released
and `LOW` when pressed, so the pressed condition is active-low:

```cpp
const uint8_t buttonPin = 2;

void setup()
{
  pinMode(buttonPin, INPUT_PULLUP);
}

void loop()
{
  /* equivalence (==) happens first and is true or false.
     then that result is assigned (=) as the value of pressed */
  const bool pressed = digitalRead(buttonPin) == LOW;

  // Use pressed to respond to the button.
}
```

<div class="important">
@boxheader(Important)

Some boards also support `INPUT_PULLDOWN` to enable an internal pull-down.
Check the board's documentation before using it; it is not available on every Arduino. 
</div>

<div class="pass-task">
@boxheader(Question)

**What can happen if a button input is left disconnected when the button is released?**

[[X]] It can float and produce unpredictable readings due to electrical noise.
[[ ]] It always reads `LOW` because the pin is an input.
[[ ]] It automatically enables the Arduino's internal pull-down resistor.
***
`INPUT` does not itself set a resting voltage. A pull-up or pull-down is needed
to keep the input at a defined level while the switch is open.
***
</div>

<div class="good-task">
@boxheader(Question)

**With an external pull-down resistor, how should a button be wired and what does the input read while the button is pressed?**

[[ ]] Button from pin to GND; the input reads `LOW`.
[[X]] Button from pin to logic voltage; the input reads `HIGH`.
[[ ]] Button from pin to logic voltage; the input reads `LOW`.
***
The pull-down holds the pin at GND while the button is released. Pressing the
button connects it to the board's logic voltage.
***
</div>

<div class="good-task">
@boxheader(Question)

**A button is connected between an Arduino input and GND, and the pin is configured as `INPUT_PULLUP`. What does `digitalRead()` return while pressed?**

[[ ]] `HIGH`, because pressing the button enables the pull-up.
[[X]] `LOW`, because the button connects the input to GND.
[[ ]] The pin floats, because no external resistor is used.
***
`INPUT_PULLUP` enables an internal resistor that holds the released input
`HIGH`. Pressing the button connects it to GND, so the logic is active-low.
***
</div>

<div class="good-task">
@boxheader(On the hardware)

Adjust the code (and circuit) from the LED toggle task to use INPUT_PULLUP instead of an external pull down resistor

<script input="submit" default="Hint">
"LIASCRIPT: Pin 2 goes straight to the switch and the other side of the switch goes straight to GND.""
</script>

<script input="submit" default="Hint">
"LIASCRIPT: You are going to need to flip your button pressed logic as it will now go LOW when pressed, not HIGH."
</script>

<script id="button" input="submit" default="Answer">
document.getElementById("answer").style.display = "block";
"Answer"
</script>

<div id="answer" style="display: none">

```cpp
const uint8_t button {2};
const uint8_t led {11};

void setup() 
{
  pinMode(button, INPUT_PULLUP);
  pinMode(led, OUTPUT);
  digitalWrite(led, LOW);
}

void loop() 
{
  // keep track of the state from last time through the loop.
  static bool previousButtonState = LOW;

  // what's the current state of the button?
  const bool buttonState = digitalRead(button);

  /* if the button is pressed now, but wasn't pressed before
    then the button has only just been pressed, so toggle
    the led */
  if( buttonState == LOW && previousButtonState == HIGH )
  {
    // set led to opposite of what it currently is
    digitalWrite( led, !digitalRead( led ) );
  }

  // make sure to update the previous state
  previousButtonState = buttonState;
}
```
</div>
</div>



## Debouncing Button Inputs

Mechanical switches "bounce" when pressed.
The physical contacts touch a separate several times in milliseconds, creating multiple readings if sampled too quickly.
You may have had this issue in the previous toggle tasks, wherein the LED changed state multiple times in response to a single button press.

!?[What is Switch Bounce and How to Debounce](https://www.youtube.com/watch?v=IvU8m_30iK0&end=84 "What is Switch Bounce and How to Debounce")

Solving this issue is called "debouncing" the switch and can be achieved in multiple ways:

- Solve in hardware.
  - An SR latch or Schmitt-trigger circuit to clean the switch transitions.
  - Dedicated debouncing circuits or switches provide more predictable switching and may suit larger loads or other switching circuits.
- Sample slower.
  - Read the pin state less frequently so that only a single reading is taken whilst the switch is bouncing.
  - Works fine for a person pressing a button. But can cause a lagging response.
- Debounce logic.
  - Wait for the signal to be stable before responding.
  - Or, stop responding for a period following a response.

**Example Time-Based Debouncing:**

<div id="debounce-demo">
  <wokwi-pushbutton pin="2"></wokwi-pushbutton>
</div>

```cpp Debounce demo
const uint8_t buttonPin {2};

/* milliseconds, set ridiculously high for the example */
const unsigned int debounceDelay {2000};  

void setup()
{
  Serial.begin(9600);
  pinMode(buttonPin, INPUT_PULLUP);
}

void loop()
{
  // keep track of when we next able to respond
  static unsigned long debounceTimer = 0;

  const unsigned long now = millis(); // get the current time

  /* if it's pressed AND we can respond....
     this example will respond every 2 seconds if the button
     is held */
  if( digitalRead(buttonPin) == LOW &&
      now >= debounceTimer )
  {
    Serial.println("Pressed!");

    // calculate when we can next respond
    debounceTimer = now + debounceDelay;
  }
}
```
@AVR8js.sketch(debounce-demo)

<div class="pass-task">
@boxheader(Question)

**What happens with the example if you repeatedly press the button in rapid succession?**

<script input="submit" default="Answer">
```LIASCRIPT: The code as written has a ridicuously high debounce delay of 2 seconds. 
This means that it can only respond to 1 button pressed every two seconds. 
This does solve the debounce issue but it probably too high. 20ms would be a more realistic value for a real system.
"""
</script>
</div>



### Using ETL Debounce

Debouncing is a sufficiently common task that there are multiple existing libraries and solutions. For example, the Embedded Template Library (ETL) provides a debounce class. 
Unlike time-based debouncing, `etl::debounce` requires stable readings across multiple samples before it responds.

```cpp
#include <Arduino.h>
#include <etl/debounce.h>

const uint8_t sampleRate {10};  // in Hz
const uint8_t buttonPin {2};

void setup() 
{
  Serial.begin(9600);
  pinMode(buttonPin, INPUT_PULLUP);
}

void loop() 
{
  static etl::debounce<10> bouncy;  // Requires 10 consistent readings

  // INPUT_PULLUP: HIGH when not pressed, LOW when pressed
  const bool pressed = !digitalRead(buttonPin);
    
  bouncy.add(pressed);  // Add this reading
    
  // Check if state changed and is stable
  if( bouncy.has_changed() && bouncy.is_set() ) 
  {
    Serial.println("Pressed!");
  }
    
  delay(1000 / sampleRate);
}
```

<div class="good-task">
@boxheader(On the hardware)

Upload the ETL debounce example to your Arduino and test it.
Monitor the serial data to see the pin readings and observe the response time.

**Why does it take so long to respond?**

At 2 Hz sampling with 5 required consistent readings:
- Response time = 1000ms / 10Hz × 10 samples = 1000 ms (1 second)

Adjust the sample rate and debounce count to find a faster response that still filters noise.

<script input="submit" default="Hint">
"LIASCRIPT: You will need to add the ETL library to your project as dicussed in the C++ containers session."
</script>
</div>




# Open and Closed-Loop Control

Reading sensor data is essential to closed-loop control: it lets the controller compare the actual result with its target and adjust its output.

A **control loop** uses inputs and outputs to influence a system. 
In an **open-loop** system, the controller does not measure the result of its action. 
In a **closed-loop** system, it measures the result and uses that feedback to adjust its action.

Open-loop control can be suitable when the process is predictable and precise adjustment is not needed.

When conditions or loads can change, closed-loop control is often more reliable because feedback lets it compensate for changes in the environment etc.


## Room temperature example

An open-loop room heater could run on a schedule, such as switching on for 15 minutes every hour. 
It does not check the room temperature, so it cannot respond if the room is already warm or gets colder because a window is open.

A closed-loop heater uses a temperature sensor as feedback. 
The controller compares the measured temperature with a target and switches the heater on when the room is too cold, then off when it is warm enough. 
The example below would be for a sensor such as the TMP36 and a 5V reference. 

In this example, a 1°C hysteresis helps prevent rapid switching (cycling) when the temperature is close to the threshold. 
This is generally desirable, as it reduces unnecessary switching, minimises wear on the heating system.
The heating switches on when the temperature falls below 19.5°C and switches off when it rises above 20.5°C.
Something similar to this will be present in a real system.

```cpp
const uint8_t tempPin {A0};
const uint8_t heaterControlPin {8};
const float targetTempC {20.f};
const float hysteresis  {1.f};

void setup()
{
  pinMode(heaterControlPin, OUTPUT);
  digitalWrite(heaterControlPin, LOW);  // Start with heating off
}

void loop()
{
  static bool heaterOn {false};

  const int raw = analogRead(tempPin);
  const float voltage = raw * (5.f / 1023.f);
  const float tempC = (voltage - 0.5f) * 100.f;  // conversion

  if( !heaterOn && tempC < targetTempC - hysteresis / 2.f )
  {
    heaterOn = true;
  }
  else if( heaterOn && tempC > targetTempC + hysteresis / 2.f )
  {
    heaterOn = false;
  }

  digitalWrite(heaterControlPin, heaterOn); 
  delay(1000);  // Check the temperature once per second
}
```

<div class="warning">
@boxheader(Warning)

The Arduino pin in this example is only a low-voltage control signal; it would never power a heater directly. 
A real heater needs a separate, sufficently rated driver between its power supply and the heater. 
Depending on the situation, that could be a relay module or MOSFET driver.

Mains-voltage circuits are hazardous and must only be handled by a qualified person. 
A real heating system also needs independent over-temperature protection; do not rely on this example sketch as a safety control.
</div>


## Other examples

- **Motor speed:** Setting a fixed PWM value without measuring speed is
  open-loop control; load or supply changes can alter the RPM. Measuring RPM
  with an encoder or tachometer and adjusting PWM to reach a target RPM is
  closed-loop control.

- **Motor position:** Running a motor for a fixed time or issuing a fixed
  number of step commands without checking its position is open-loop control.
  Measuring position with an encoder or potentiometer and correcting the
  motor's movement toward a target position is closed-loop control.

<div class="good-task">
@boxheader(Question)

**A room heater switches on for 15 minutes every hour, without measuring the
room temperature. What kind of control is this?**

[[X]] Open-loop control, because it follows a schedule without checking the result.
[[ ]] Closed-loop control, because the heater switches on and off.
[[ ]] Closed-loop control, because the schedule repeats.
***
Switching an output on and off does not make a system closed-loop. The
controller must measure the result and use that feedback.
***
</div>

<div class="good-task">
@boxheader(Question)

**A thermostat reads room temperature and switches heating on below its
target and off above it. What makes this closed-loop control?**

[[ ]] It uses an Arduino to switch the heater.
[[X]] It measures the room temperature and uses that feedback to control heating.
[[ ]] It checks the temperature on a regular schedule, but does not use the reading.
***
The sensor reading is fed back to the controller, which adjusts the heater
according to the difference between the measured temperature and the target.
***
</div>

<div class="good-task">
@boxheader(Question)

**Which motor-speed example uses closed-loop control?**

[[ ]] Applying a fixed power and assuming the motor will keep the same speed.
[[X]] Measuring RPM with an encoder and adjusting PWM to reach the target speed.
[[ ]] Running the motor for a fixed time without measuring its speed.
***
RPM feedback lets the controller compensate for changes such as load or
supply voltage.
***
</div>


# Recap

@recap
