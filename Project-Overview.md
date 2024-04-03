# Overview
Our final project will create a pet monitoring system, and will allow us to combine many of the concepts we've learned as part of ECEN 5713. The pet monitoring system will let pet owners ensure their pets are comfortable and cared for while they aren't home. The system will connect a moisture sensor and pressure sensor to a Raspberry Pi (configured with Buildroot), which will provide data about the amount of water and food available for the pet. In this proof of concept, we will also use LEDS (controlled via GPIO) to indicate the actions that the system is taking, such as dispensing more water for the pet. Time permitting we also aim to use NodeJS to host a simple website letting the pet owner interact with the system.
 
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
**TODO - block diagram including all hardware components and interactions.**

# Target Build System
We will utilize Buildroot as the build system for this project.

# Hardware Platform
We plan to use Raspberry Pi boards for the project. Katie will use a Rasp Pi 3B and Madeleine will use a Rasp Pi 4B, that we've sourced ourselves.

# Open Source Projects Used
**TODO - I don't think we have plans for open source projects?? -- possibly the nodejs thing for buildroot, and the drivers for our sensors**

# Previously Discussed Content
* Using Buildroot to customize and build kernel images (Assignments 4 and later)
* Systems programming concepts (Assignments 3 and later)

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
The idea of the pet monitoring system is leveraged from the final project that Katie and Madeleine worked on for ECEN 5783 - Embedded Interface Design. To adapt this project for ECEN 5713 we will create our own kernel image for the Raspberry Pi instead of using the default Raspbian OS. We also plan to modify our master program code to work with the resources available to us as a part of ECEN 5713 (need to remove camera support, interactions with AWS, etc.). The master program will now focus more on gathering real-time sensor data and reacting to that data.

# Source Code Organization
* Buildroot Repository will be hosted at [Buildroot Repo](https://github.com/cu-ecen-aeld/final-project-kbiggs/wiki/Project-Overview)
* Pet Monitoring System application code will be hosted at [Monitor Repo](https://github.com/cu-ecen-aeld/final-project-mamo6538)

# Group Overview
* Katie Biggs - kabi1715@colorado.edu
  * Rasp Pi 3B bringup
  * Pressure sensor development
  * GPIO development
  * Pet Monitoring System application code development
* Madeleine Monfort - mamo6538@colorado.edu
  * Rasp Pi 4B bringup
  * Moisture sensor development
  * Pet Monitoring System application code development
  * NodeJS development

# Schedule Page
The schedule page can be found at [Schedule](https://github.com/users/kbiggs/projects/1/views/1?groupedBy%5BcolumnId%5D=87406173)