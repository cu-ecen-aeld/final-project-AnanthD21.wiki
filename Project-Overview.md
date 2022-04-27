# Overview
This project aims to obtain **indoor ambience parameters** utilizing temperature and humidity sensors.
The application of this project would be to obtain current temperature and humidity levels which can
be used in food storage units, homes, laboratories etc.
We shall employ server-client communication as fundamental means of data transfer. In order to display
temperature and humidity levels a 16x2 LCD shall be utilized on the server-side and the build system shall
be buildroot on server.
On the other hand, the sensors shall be interfaced on the client-side and the build system shall be yocto.
Both server and client shall run on Raspberry Pi hardware.

# Goals
* Build a custom linux image using build root for server.
* Build a custom linux image using yocto for client.
* Interface MLX90614 temperature sensor with Raspberry Pi using I2C.
* Interface HTU21D humidity sensor with Raspberry Pi using I2C.
* Interface 16x2 LCD to display sensor values.
* Establish client-server communication in order to transfer temperature and humidity sensor data.
* Enable NTP on client for timestamping sensor data.

# Motivation
* To implement buildroot concepts learnt in AESD class on Raspberry Pi.
* To implement Yocto concepts learnt in AESD class on Raspberry Pi.
* To configure I2C driver in Yocto build system.
* To configure GPIO driver in buildroot system.
* To configure NTP in Yocto build system.

# Block Diagram
<img width="568" alt="Block_Diagram_updated" src="https://user-images.githubusercontent.com/89742057/164958038-9d7ceb91-0e03-4337-a6bd-7b4b0a69ecb9.PNG">


# Target Build System
* Buildroot shall be utilised on server side.
* Yocto shall be utilised on client side.


# Hardware Platform
2 Raspberry Pi 4 boards shall be used.

# Open Source Projects Used
* [yocto](https://www.yoctoproject.org/)
* [buildroot](https://buildroot.org/)
* [WiringPi](https://github.com/WiringPi/WiringPi)


# Previously Discussed Content
* yocto implementation from assignment 6 shall be referenced for client board bring up.
* buildroot implementation from assignment 4 shall be referenced for server board bring up.


# New Content
* buildroot build system for Raspberry Pi.
* yocto build system for Raspberry Pi.
* I2C configuration in yocto.
* GPIO configuration in buildroot.
* Network Time Protocol configuration for real-time clock. 
* socket communication between Raspberry Pi boards.

# Shared Material
shall update whenever appropriate.

# Source Code Organization
TBD: Modify the content below:

* Buildroot Repository will be hosted at [github link](https://github.com/cu-ecen-aeld/final-project-AnanthD21)
* Yocto Repository will be hosted at [github link](https://github.com/cu-ecen-aeld/final-project-SuryawanshiAbhishek)
* Application code will be hosted at [shared link](https://github.com/cu-ecen-aeld/final-project-karthik-b-r)

# Group Overview
Ananth Deshpande:
* board bring up using buildroot.
* Wifi configuration on buildroot.
* I2C configuration for sensors in buildroot.
* Server code development.
* Client code modification to read both sensors.
* Server-client code integration and testing.

Abhishek Suryawanshi:
* board bring up using yocto.
* Wifi configuration on yocto.
* I2C configuration for sensors in yocto.
* I2C interfacing of HTU21D humidity sensor.
* NTP configuration and implementation.
* Wifi and NTP init scripts.

Karthik Baggaon Rajendra:
* I2C interfacing of temperature sensor MLX90614.
* 16x2 LCD interfacing.
* GPIO configuration for LCD in buildroot.
* client code development.

## Team project members:

* Ananth Deshpande (Embedded Software Developer)
* Abhishek Suryawanshi (Embedded Software Developer)
* Karthik baggaon rajendra (Embedded Software Developer)

# Schedule Page
[Schedule page link](https://github.com/cu-ecen-aeld/final-project-AnanthD21/wiki/Final-Project-Schedule-Page)