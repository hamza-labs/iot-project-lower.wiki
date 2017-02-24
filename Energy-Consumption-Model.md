
----------------------------
## Introduction 
----------------------------

```sh
- This document describes the theoretical and practical studies of the modules
 and sensors’ energy consumption.
- Objective : Check the Hardwares Low Consumption
```

---------------------
## Table of Contents
---------------------
- Theoretical study
  - [CO2 Sensor](#co2-sensor)  
  - [Temperature sensor](#temperature-sensor)
  - [loRa module](#loRa-module)
  - [Arduino Power Consumption Normal and Sleep](#arduino-power-consumption-normal-and-sleep)
  - [How many sensors can be used on one Arduino](#how-many-sensors-can-be-used-on-one-arduino)


- Practical study
  - [Arduino Power Consumption Normal and Sleep](#arduino-power-consumption-normal-and-sleep)
  - [Arduino plus LORA Module](#arduino-plus-lora-module)
  - [Arduino plus LORA Module plus CO2 Sensor plus TMP Sensor](#arduino-plus-lora-module-plus-co2-sensor-plus-tmp-sensor)

-----------------------
## Theoretical study
-----------------------

#### CO2 Sensor 

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/co2%20sensor.png" width='300' />
</p>

- Model: 
```sh
CO2 Sensor (Arduino compatible) SKU:SEN0159  V 1.2
```
- Description: 

```sh
Easily measure carbon dioxide (CO2) levels with this Arduino-compatible sensor. 
Based on the MG811 sensor, the output voltage is inversely proportional to the amount of CO2 in the area.
We can use this sensor with any microcontroller that has an ADC range of 0~5V DC. 
The module features an onboard heater to ensure the sensor performs at the optimum level. 
```
- Specification:

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/spec-co2.png" width='700' />
</p>

- Connecting Diagram

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/co2-connecting.png" width='300' />
</p>

-------------------------

#### Temperature sensor

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/temp.jpg" width='300' />
</p>

- Sensor characteristics

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/temp-carac.png" width='500' />
</p>

- Power consumption features

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/temp-power.png" width='500' />
</p>

- Usage
```sh
  - Connecting GND to sensor GND.
  - Connecting 5V to sensor VCC.
  - Connecting a digital input to DATA.
```

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/temp-connec.png" width='300' />
</p>


----------------------------
#### LoRa Module

- Module characteristics

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/lora-module.png" width='300' />
</p>

- Power consumption features

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img /lora-power.png" width='500' />
</p>

- Usage

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/lora-usage.png" width='300' />
</p>

- References

http://www.libelium.com/downloads/documentation/waspmote_datasheet.pdf

--------------------------------------------------
#### How many sensors can be used on one Arduino

Arduino Uno has 14 digital and 6 analog I/O pins. To answer this question, two variables should be determined:

```sh
A.  The nature of the interface used by the sensor to connect to the arduino : I2C, analog, serial, SPI.

  - If your sensor has an analog interface, you will need an analog input pin for each sensor.
  - If your sensor has an I2C interface, you can have multiple devices sharing the same pins (a bus) provided that they have different I2C addresses (often configurable with jumpers on the device).
  - If your sensor has an SPI interface, you can have multiple devices using the same pins (a bus), except that each will need a chip select PIN connected to a digital I/O pin on your Arduino so that it can 'select' each device.
  - If your sensor has a serial interface, you can generally only have one device.
  - Expansion modules can be added to the Arduino that will give extra analog pins or other communication interfaces.
```

```sh
In this configuration, we will need:

Temperature sensor: using digital pin.
CO2 sensor: using analog output.
LoRa module: connected on one socket of the Multiprotocol Radio Shield.

Since the usage of a limited number of sensors is needed, this does not cause any problem.
```

```sh
B.  The programming space on the arduino: whether the arduino have enough space to store and execute the codes of each sensor.

There are three pools of memory in the microcontroller used on avr-based Arduino boards :
  - Flash memory (program space), is where the Arduino sketch is stored.
  - SRAM (static random access memory) is where the sketch creates and manipulates variables when it runs.
  - EEPROM is memory space that programmers can use to store long-term information.
```

-----------------------------------------------
#### Arduino Power Consumption Normal and Sleep

- Summary

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/arduino-summary.png" width='500' />
</p>

- The Board

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/arduino-board.png" width='400' />
</p>

- Power Characteristics

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/arduino-power.png" width='700' />
</p>

-----------------------
## Practical study
-----------------------

- Arduino Power Consumption Normal & Sleep

About consumption, We took the time and performed the test, and found out how much current the Arduino UNO R3.

  - Setup the Arduino Uno Board

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/Setup%20the%20Arduino%20Uno%20Board.png" width='450' />
</p>

In our setup we soldered a wire into the fuse down from the USB connector. we ran that wire to the meter. It’s a inexpensive CEN-TECH  Digital Multimeter. The other lead from the meter we connected to computers USB port, which is 5v. we had a breaker board that help as to do the connections.

  - Measuring Current Draw

And the current is… 46.5mA

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/Measuring%20Current%20Draw.jpg" width='450' />
</p>


Arduino UNO (at 16mhz, 5v)


  - Calculating the Arduino Power Consumption

Using the formula Power = Voltage x Current

Power = 5v * 46.5mA = 232.5mW

  - Let’s put Arduino  to SLEEP

Let’s take the same Arduino UNO and run the sleep code. The code I have wake up every few seconds upon Watchdog timer timeout and toggle the onboard “L” LED.

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/Let%E2%80%99s%20put%20Arduino%20put%20to%20SLEEP1.jpg" width='450' />
</p>

Arduino Uno running sleep code. Led is now on

Not bad 46.5mA to 34.4mA is a 26% reduction in current draw. That’s not too bad. Maybe your application can benefit from that reduction and have its battery life extended a bit.

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/Let%E2%80%99s%20put%20Arduino%20put%20to%20SLEEP2.jpg" width='450' />
</p>

Arduino Uno running sleep code. Led is now off

Notice now with the LED off current came down by 2.2mA. If need to squezze the current draw down, maybe you consider removing those two LEDs.

  - Custom Circuit board (codename OLGA)

Now, let’s compare Arduino Uno with my custom board that I’m working on for a next kickstarter project to be launched by year’s end. Codename for that board is OLGA. Sign up to the mailing list to receive exclusive updates about that upcoming project. This will be a big one!

This board is simply the Arduino chip running at 8MHz 3.3v, as opposed to Arduino UNO’s 5V 16MHz. It turns out there Arduino Pro runs at 8MHz 3.3V, so that may be the easy path for power draw reduction

1456! big number! But notice I change the multimeter scale from mA to uA. So current went from 32mA to 1.4mA! Wow!

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/Custom%20Circuit%20board%20(codename%20OLGA)1.jpg" width='450' />
</p>

Power consumption using sample sleep code in my custom OLGA board. 3.3v 8Mhz. Led on.

But wait. 1456uA was with one LED on – hard to see in the picture. Now with the LED off current is down to 495uA!

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/Custom%20Circuit%20board%20(codename%20OLGA)2.jpg" width='450' />
</p>

Power consumption using sample sleep code in my custom OLGA board. 3.3v 8Mhz. Led off.

  - Result Comparison

<p align="left">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/img/Result%20Comparison.png" width='450' />
</p>

In conclusion, an Arduino Uno R3 with no load draw 46.5mA and that maybe too high if you’re designing an battery powered application. Using the sleep code does give you a significant improvement. a 26% in battery consumption, but if you want to hit the jackpot you’ll need to take a different route: goto 3.3v and 8Mhz, as you see in my OLGA board. That route can yield to 97% improvement in current draw, which means better battery life.


  - Sleep Code

[To see source code that we use click here](https://github.com/m2ssio/lower/blob/master/src/arduino-Sleep-Code.c)


- Arduino + LORA RF CO2 Sensor

.............


- Temperature Sensor

....................


