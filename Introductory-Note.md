<p align="center">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/coollogo_com-29592102.png" width='500' />
</p>
The Introductory Note document define the first presentation done by the Client. 
In this part, SIOTE Team formalizes the perimeter of the project by indicating the Study deadline and the project deadline. 

-----------------------
### Table of Contents 
-----------------------

- [Initial Demand](#initial-demand)
- [Reformulated Demand](#reformulated-demand)
- [Lower Project Architecture](#lower-project-architecture)
- [Lower Project Components](#lower-project-components)
- [Agile Project Planning](#agile-project-planning)
- [Team Members Tasks](#team-members-tasks)
- [Important Date](#important-date)
- [Acronym Key and Glossary Terms](#acronym-key-and-glossary-terms)
- [Bugs and Feedback](#bugs-and-feedback)

--------------------
### Initial Demand
--------------------

The initial demand presented by Mr. RACHEDI is design a gateway capable of adapting to the mode of communication as well as to the level of residual energy.

- Deploy and Configure the LORA network (Gateway, nodes, server)
- Measure and monitor the consumption of the bridge and the nodes
- Define and implement various strategies to reduce consumption
    - Decrease in frequency
    - Standby
    - Disable some devices
    - Choice of communication protocol
- Evaluate and integrate battery-powered and wireless power technologies
- Making the nodes and gateway autonomous
- Condition certain tasks to the amount of energy on board

-------------------------
### Reformulated Demand
--------------------

A better understanding of the subject was intended by the first meeting with Mr. Badis. 
First of all we exchanged about the use case of the project : Real time pollution tracking.

The main idea is embedding public bikes (Velib) or buses by sensors to track the CO2 level in different places in the city. The case of bikes is more interesting in two ways:

first, the energy needed by the sensor to function can be transformed from kinetic energy of pedaling the bike. This mean of transport also encourage people to travel with no impact on the environment, which is highly valuated in this project, as we will not be using batteries nor any external power to power up our devices.
On another hand, people use bikes to travel to different places, hence we have cover different areas of the city. This is not the case for using buses, since the roadmap is already fixed.

This use case fit perfectly to the expectations of the first subject handed to the SIOTE Team. It covers the use of pollution sensors, which are embedded on Arduinos, and mounted on Velibs around the city. In order to send messages to the network server, gateways must be implemented on Velib Terminals at different stations. Once the bike is parked, it can interact over the air with the gateway. If a bike passes by a gateway on the road, it can send periodically the pollution indicator measured. If not it waits to be parket to send all the informations to the gateway.

Gateways are interconnected between them and to the network server by LoRa PHY.

One other aspect discussed is the technologies used in those communications. The physical layer of this scheme is going to be covered by Zigbee 802.15.4 paired to a gateway. In order to manage the MAC LAYER which handles the frame format, retransmissions and access to the medium as well as the integrity of the message checking, an effort must be deployed by the team to create a lightweight MAC layer that is controlling all the communications, but also takes into consideration the constraints of energy linked to this project model by reducing frame size, and turning OFF/ON devices or StandBy mode for less energy consumption.

A third pillar of this project, is to store into a specific database, cross-reference and evaluate the data retrieved based on the area where it was retrieved and the time of the measurement. After that, comes the part where a web portal or Android application must be deployed in order to connect and visualise the real-time measurement of CO2 levels across the city


--------------------------------
### Lower Project Architecture
--------------------

<p align="center">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/in.png" width='800' />
</p>
 
------------------------------------------
### Lower Project Components 
--------------------

SioTe Team believe that The lower IoT project should be a Set of Several Components : 

* Hardware (Arduino, Raspi)
* Software
 * Operating systems (Contiki, RIOT)
 * Programming Languages (C, C++ ...)
 * Frameworks (Apple HomeKit, Eclipse Smarthome, ....)
 * Middleware's (I1820, DreamFactory, ....)
* Libraries and Tools (Cylon.js, Node-RED, ....)
* Miscellaneous (Amazon Dash, Freeboard, ...)
* Protocols and Networks
 * Physical layer (IEEE, BLE, LoRa Alliance, Sigfox, WiFi)
 * Network / Transport layer (6LowPan, ZigBee Alliance, Z-Wave)
 * Application layer (HTTP, Websocket, MQTT)
* Technologies (NFC, OPC-UA, ....) 
* Standards and Alliances (LoRa Alliance, Wi-Fi Alliance, Zigbee Alliance) 

----------------------------
### Agile Project Planning 
--------------------

To manage Lower Project, we will use the Modern DevOps Development Life Cycle 

<img src="http://blogs.bmc.com/wp-content/uploads/2015/10/OOPA-LOOP.png" width='400' >

* Plan : Using a smart Technology Trello, we are planning the lower project based on SPRINT. 

Example 1 : Lower  Sprint 1 for DDODT 

<p align="center">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/lower%20sprint%201%20.png" width='800' />
</p>

Example 2 : Lower  Sprint 2 for The Introductory Note 

<p align="center">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/lower%20sprint%202.png" width='800' />
</p>


* Code : For coding we will use C or C++ for the Hardware like Arduino. For the application (End User) we will build and code an Hybride Application that can run on IOS & Android. 

* Build : For building, we divide the Project to Small Part, because Big Project means Big Risk. That's Why we will have a lot Of SPRINT. 

* Test :  We will Test our code in a different environment, Locally, in Test or Stage Environement and then in The production. 

* Release : When The SPRINT is closed means the new version of the project is Released.

* Deploy :  The release for Project or the different components build, we will Deploy to Production. 

* Monitor : For Monitoring, we are using GitHub Issues based on Test and Quality Feedback. 

Example of Issues Discussed for the last work 

<p align="center">
  <img src="https://raw.githubusercontent.com/m2ssio/lower/master/issues.png" width='800' />
</p>

------------------------
### Team Members Tasks
--------------------

| Name | Task & Role |
| --- | --- |
| Hamza 👦 | Software & Agile Solutions for the Lower Project, DevOps Engineer |
| Assia 👧 | Hardware Solutions for the Lower Project, IoT Engineer |
| Mouna 👩 | Network Solutions for the Lower Project, Network Searcher |

------------------------
### Important Date 
--------------------

| Task | Date |
| --- | --- |
| Studies Deadline :skull: | 01 Mars 2017
| Project Deadline :skull: | 20 Mars 2017

------------------------------------
### Acronym Key and Glossary Terms
--------------------

| Term | Description |
| --- | --- |
| BLE | Bluetooth Low Energy is a Power-conserving variant of Bluetooth personal area network (PAN) technology, designed for use by Internet-connected machines and appliances |
| Gateway | A gateway is a network node connecting two networks that use different protocols |
| LoRa Alliance | The LoRa Alliance is an open, non-profit organization dedicated to promoting the interoperability and standardization of low-power wide area network (LPWAN) technologies to drive implementation of the Internet of Things (IoT) |
| mesh network | A mesh network is a local area network (LAN), wireless local area network (WLAN) or virtual LAN (VLAN) that employs one of two decentralized connection arrangements: full mesh topology or partial mesh topolog |
| active sensor | An active sensor is a sensing device that requires an external source of power to operate; active sensors contrast with passive sensors, which simply detect and respond to some type of input from the physical environment |
| sensor analytics | Sensor analytics is the statistical analysis of data that is created by wired or wireless sensors |
| sensor data | Sensor data is the output of a device that detects and responds to some type of input from the physical environment. The output may be used to provide information or input to another system or to guide a process |
| sensor hub | A sensor hub is a connection point for multiple sensors that uses a multipoint control unit (MCU), coprocessor or digital signal processor (DSP) to compile and process data gathered from those sensors |
| smart sensor | A smart sensor is a device that takes input from the physical environment and uses built-in compute resources to perform predefined functions upon detection of specific input and then process data before passing it on |
| ZigBee | ZigBee is a mesh network specification for low-power wireless local area networks (WLANs) that cover a large area |
| Arduino | Arduino is an open-source computer hardware and software company, project and user community that designs and manufactures microcontroller-based kits for building digital devices and interactive objects that can sense and control objects in the physical world |
| Raspberry Pi | The Raspberry Pi is a series of credit card-sized single-board computers developed in the United Kingdom by the Raspberry Pi Foundation to promote the teaching of basic computer science in schools and in developing countries |

--------------------
### Bugs and Feedback
 * For bugs, questions and discussions please use the [Github Issues](https://github.com/m2ssio/lower/issues).
--------------------

-------------
### Contact us
 * at: <siote.inc@gmail.com>
--------------------