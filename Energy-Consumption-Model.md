
----------------------------
## Introduction 
----------------------------

```sh
This document describes the theoretical and practical studies of the modules and 
sensors’ energy consumption.
Objective : Check the Hardwares Energy Consumption 
```

---------------------
## Table of Contents
---------------------
- Theoretical study
  - [CO2 Sensor](#co2-sensor)  
  - [Temperature sensor](#temperature-sensor)
  - [Lora module](#loRa-module)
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

