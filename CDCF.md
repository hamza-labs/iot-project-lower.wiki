### CDCF and CDCT Document
--------------------------
This document define 



### Table of Contents 
---------------------



### A. Modèle de Consommation D'énergie
---------------------------------------

Objectif : Vérifier la Low Consumption

1.1 Etude Théorique: 

1.1.1. Arduino Power Consumption





1.2 Etude Pratique: 

1.2.1. Arduino Power Consumption Normal & Sleep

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

- Result Comparison


- Sleep Code

[To see source code that we use click here](https://github.com/m2ssio/lower/blob/master/src/arduino-Sleep-Code.c)


1.2.2. CO2 Sensor

1.2.3. Temperature 








### B. Modèle de Récupération d'énergie
---------------------------------------
