# Overview:

* This page provides overview of work done by Ananth Deshpande in "**Indoor Ambience Parameters Sensing**" AESD Project

# Video Link:

* [project demo video link](https://drive.google.com/file/d/1UDhfK-ppmhd7TPCaCn8F1OPHINiOTkDy/view?usp=sharing)

# Video Outline:

* Raspberry Pi board boot-up via image generated using buildroot.
* I2C driver capability on buildroot developed as a fallback in case of yocto image failure.
* SSH capability on raspberry pi achieved via Buildroot.
* Development of server code.
* Server-Client communication between two raspberry pi's.
* Client code capability to read both sensor's data and transfer the same over socket to server.

# Challenges faced:
* Connecting raspberry pi to Wi-Fi and consequently logging via SSH.
* Simultaneous reading of both sensors over I2C in client code.
* Bricking of Rasberry pi board due to erratic shutdown during testing and failed recovery attempts.

# Lessons Learnt:
* Server-Client communication between two Raspberry pi's.
* The simplicity and power of I2C device drivers to handle function calls on two file descriptors i.e. two sensors.
* Parallels between buildroot and yocto build systems.
* The agile way of working where in small tasks are incrementally developed and demonstrated on weekly basis.