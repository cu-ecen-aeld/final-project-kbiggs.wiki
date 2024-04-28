# Overview
This page provides an overview of Katie's contribution to the AESD Final Project

# Video Outline
See <TODO: insert link to video>

The video demonstrates:
* Describe functionality for RPi 3 & connected components (LEDs/GPIO & pressure sensor/SPI)
* Show SPI functionality enabled
* Show WiFi connected
* Run pet monitor system demo code and demonstrate pressure sensor values changing & automated actions of water/treats taking place
* Show pet monitor system master code interacting with HTML page, and demonstrate how user can see updated settings and actions reflected in the master code

# Challenges
My most difficult challenge when implementing this project were:
* Enabling python packages in buildroot (using make menuconfig vs custom packages)
* Enabling specific hardware functionality on the RPi (SPI, WiFi, etc.)
* Combining sensor functionality for two different RPis into one master application

# Lessons Learned
The most important topics I learned from this project were:
* Enabling different packages and hardware interfaces within buildroot to properly setup the RPi 3
* How to create a application that can be run on two different hardware setups (RPi 3 vs RPi 4)