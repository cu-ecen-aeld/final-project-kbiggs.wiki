# Overview
Our final project will create a pet monitoring system, and will allow us to combine many of the concepts we've learned as a part of ECEN 5713. The pet monitoring system will let pet owners ensure their pets are comfortable and cared for while they aren't home. The system will connect a moisture sensor and pressure sensor to a Raspberry Pi (configured with Buildroot), which will provide data about the amount of water and food available for the pet. In this proof of concept, we will also use LEDS (controlled via GPIO) to indicate the actions that the system is taking, such as dispensing more water for the pet. To provide an additional mechanism for the pet owner to interact with the system, we will use python tornado and NGINX to host a simple website that lets the pet owner see real-time data of the system and configure different settings via a GUI.
 
## Goals
* Use buildroot to configure necessary modules for Raspberry Pi operation
* Connect pressure sensor & gather real-time readings
* Connect moisture sensor & gather real-time readings
* Connect LEDs via GPIO
* User-space software
  * Master program to gather sensor information and perform actions based upon the data
  * Host a simple website to allow user to interact with the system.

## Project Motivation
* Learn how to use buildroot to setup an embedded system for the Raspberry Pi
* Create an automated IoT-like system which combines hardware and software 

## Block Diagram
![Block Diagram](https://github.com/cu-ecen-aeld/final-project-kbiggs/blob/main/AESD_finalproj_bd.jpg)

# Target Build System
We will utilize Buildroot as the build system for this project.

# Hardware Platform
We plan to use Raspberry Pi boards for the project. Katie will use a Rasp Pi 3B and Madeleine will use a Rasp Pi 4B, that we've sourced ourselves.

# Open Source Projects Used
* To work with the pressure sensor, we will utilize the following references and tutorials for working with force sensitive resistors
  * [FSR Tutorial](https://learn.adafruit.com/force-sensitive-resistor-fsr/overview)
  * [MCP3008 Tutorial](https://learn.adafruit.com/reading-a-analog-in-and-controlling-audio-volume-with-the-raspberry-pi/connecting-the-cobbler-to-a-mcp3008)
  * [MCP3008 Example Project](https://eal-itt.gitlab.io/discover-iot/rpi/adc)
* The following Python libraries will be utilized
  * https://pypi.org/project/RPi.GPIO/
  * https://gpiozero.readthedocs.io/en/latest/
* To work with the temperature/humidity sensor (AHT20)
  * [AHT20 Datasheet](https://files.seeedstudio.com/wiki/Grove-AHT20_I2C_Industrial_Grade_Temperature_and_Humidity_Sensor/AHT20-datasheet-2020-4-16.pdf)
  * Used[Adafruit Code](https://learn.adafruit.com/adafruit-aht20/python-circuitpython) as a template in addition to the i2c wiki pages
* To host a local website
  * [Python Tornado](https://lists.buildroot.org/pipermail/buildroot/2022-November/654990.html)

# Previously Discussed Content
* Using Buildroot to customize and build kernel images (Assignments 4 and later)
* Systems programming concepts (Assignments 3 and later)

# New Content
* Loading a kernel image for a hardware device instead of emulated device
* Interface with hardware via SPI, ADC, GPIO, I2C
* Configure python packages in buildroot
* Set up Wi-Fi to enable SSH and webpage connections
* Utilize nginx and python tornado to host a simple HTML page

# Shared Material
The idea of the pet monitoring system is leveraged from the final project that Katie and Madeleine worked on for ECEN 5783 - Embedded Interface Design. To adapt this project for ECEN 5713 we will create our own kernel image for the Raspberry Pi instead of using the default Raspbian OS. We also plan to modify our master program code to work with the resources available to us as a part of ECEN 5713 (need to remove camera support, interactions with AWS, etc.). The master program will now focus more on gathering real-time sensor data and reacting to that data.

# Source Code Organization
* Buildroot Repository for RPi 3B and the RPi4B will be hosted at [RPi Buildroot Repo](https://github.com/cu-ecen-aeld/final-project-kbiggs)
* Pet Monitoring System application code will be hosted at [Monitor Repo](https://github.com/cu-ecen-aeld/final-project-mamo6538)

# Group Overview
* Katie Biggs - kabi1715@colorado.edu
  * Rasp Pi 3B bringup
  * Pressure sensor development
  * GPIO development
  * Pet Monitoring System application code development - sensor reading and responses
* Madeleine Monfort - mamo6538@colorado.edu
  * Rasp Pi 4B bringup
  * temp/humidity (for moisture) sensor development
  * Pet Monitoring System application code development - server and html
  * python tornado and NGINX development

# Schedule Page
The schedule page can be found at [Schedule](https://github.com/users/kbiggs/projects/1/views/1?groupedBy%5BcolumnId%5D=87406173)

# Student Video Demos
* Katie's Final Demo Video [Page](https://github.com/cu-ecen-aeld/final-project-kbiggs/wiki/Katie's-Final-Project-Video)
* Madeleine's Final Demo Video [Page](https://github.com/cu-ecen-aeld/final-project-kbiggs/wiki/Madeleine's-Final-Project-Video)