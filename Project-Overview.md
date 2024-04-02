# Overview
Our final project will create a pet monitoring system, and will allow us to combine many of the concepts we've learned as part of ECEN 5713. The pet monitoring system will let pet owners ensure their pets are comfortable and cared for while they aren't home. The system will connect a moisture sensor and pressure sensor to a Raspberry Pi (configured with Buildroot), which will provide data about the amount of water and food available for the pet. In this proof of concept, we will also use LEDS (controlled via GPIO) to indicate the actions that the system is taking, such as dispensing more water for the pet. Time permitting we also aim to use NodeJS to host a simple website letting the pet owner interact with the system.
 
## Goals
* Use buildroot to configure necessary modules for Raspberry Pi operation
* Connect pressure sensor & gather real-time readings
* Connect moisture sensor & gather real-time readings
* Connect LEDs via GPIO
* User-space software
** Master program to gather sensor information and perform actions based upon the data
** Host a simple website to allow user to interact with the system.

## Project Motivation
* Learn how to use buildroot to setup an embedded system for the Raspberry Pi
* Create an automated, IoT like, system which combines hardware and software 

## Block Diagram
**TODO - block diagram including all hardware components and interactions.**

# Target Build System
We will utilize Buildroot as the build system for this project.

# Hardware Platform
We plan to use Raspberry Pi boards for the project. Katie will use a Rasp Pi 3B and Madeleine will use a Rasp Pi 4, that we've sourced ourselves.

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

# Team project members:
TBD: list members. List high level role in the project for each member

# Schedule Page
The schedule page can be found at [**TODO - insert link to schedule here**]