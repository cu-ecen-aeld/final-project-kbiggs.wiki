# Overview
This page provides an overview of Katie's contribution to the AESD Final Project

# Video Outline
See [video](https://drive.google.com/file/d/1Pu8fhD58imZXHASkV6oTTEBGuM9n03W3/view?usp=sharing)

The video demonstrates:
* Describe functionality for RPi 3 & connected components (LEDs/GPIO & pressure sensor/SPI)
* Show SPI functionality enabled
* Show WiFi connected
* Run pet monitor system demo code and demonstrate pressure sensor values changing & automated actions of water/treats taking place
* Show pet monitor system master code interacting with HTML page, and demonstrate how user can see updated settings and actions reflected in the master code

# Challenges
Some of the challenges I faced when implementing this project were:
* Enabling python packages in buildroot (using make menuconfig vs custom packages) - I spent a lot of time trying to understand why python libraries would not build correctly when I had other custom packages added to my config. In the end, I realized that the libraries I was trying to use were also available via menuconfig but even then I still had to do some troubleshooting to ensure the packages weren't trying to install from two locations.
* Enabling specific hardware functionality on the RPi (SPI, WiFi, etc.) - Normally when using a Raspberry Pi the basic functionalities like WiFi and SPI are already enabled as part of the OS. Now I had to learn how to configure these manually in the kernel image and ensure they loaded at bootup.
* Combining sensor functionality for two different RPis into one master application - Since Maddie and I both had different sensors available to us, and were working off our own individual RPis, I had to figure out how to create one python application that could import the necessary libraries and read from the appropriate sensors. I ended up doing this via a command line parameter, and separating out the sensor specific functions into two separate files which could be imported based upon this command line parameter.

# Lessons Learned
Some of the key topics I learned about as a part of this project were:
* Enabling different packages and hardware interfaces within buildroot to properly setup the RPi 3 - Previously our work with buildroot mainly dealt with emulating an architecture and running C code/basic drivers. For this project we had to set up a much more custom configuration, including figuring out how to make Python and the libraries we needed available on the RPi.
* How to create an application that can be run on two different hardware setups (RPi 3 vs RPi 4) - Normally an application that we write for a class is all running on exactly the same setup across students. Here we had to figure out how to create a buildroot config and a python application that could have a similar source, but run on each of the different RPi configurations.