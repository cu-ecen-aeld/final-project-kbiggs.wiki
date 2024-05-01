# Overview
This page provides an overview of Madeleine Monfort's contributions to the AESD Final Project - the Pet Monitoring System. 

# Video Outline
See [video](https://photos.app.goo.gl/NcJe5Kkdwi2DqXNX6)

The video demonstrates:
* Setup of I2C aht20 sensor
* Show NGINX working with custom html page
* Setup of tornado server
* Connect html page to backend tornado server
* Show button press feature on HTML page and how server receives them
* Show sending data from tornado server on HTML page (refresh)
* Show Settings tab on HTML page and how it sends data to server
* Show how alerts turn values red if they are below acceptable levels

## Challenges
My most difficult challenges when implementing this project were:
* Using python tornado package.  It was easy to add the package, but once I ran my server test code, I found out I didn't have other necessary packages, like _ssl, so I had to find what package to add and then add all its dependencies by using menuconfig in buildroot.
* Debugging the I2C device.  I was pretty sure I'd connected the hardware right, but needed a way to test it before going through all the kernel driver device code was written.  Using the [i2c troubleshooting page](https://github.com/cu-ecen-aeld/final-project-modi-disha/wiki/i2c-troubleshooting) was a huge help to figuring out IF I had my device connected right, and then I used knowledge from [i2c-tools](https://www.abelectronics.co.uk/kb/article/1092/i2c-part-3-i2c-tools-in-linux) and the AHT20 sensor datasheet to test what registers I needed to read and write from in my custom driver to get the sensor reading to work cleanly.  

## Lessons Learned
The most important topics I learned from this project were:
* I should have watched the videos about buildroot before working on my project because the discussion on dependencies would have been helpful, as it was, I somewhat intuitively figured out what I needed to do to add python3_ssl to get the tornado server working. 
* How to host a single buildroot repo for 2 different target hardware platforms, Katie's rpi3b and my rpi4b.  We updated the shared.sh to use an input variable which determined which config files to use during the build.sh and save-config.sh scripts.  So when we called the build script, for rpi3b we just called it straight `./build.sh`, but for rpi4b it was `./build.sh 4`.
* How to add I2C devices and drivers to buildroot for rpi4b.  There was a helpful few wiki pages on the subject, and the [i2c troubleshooting page](https://github.com/cu-ecen-aeld/final-project-modi-disha/wiki/i2c-troubleshooting) was the most helpful while I was working to ensure my hardware connections were setup correctly.  After that, I learned how to use the base i2c code to make a custom i2c driver from [this wiki page](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Custom-I2C-Kernel-Driver-Overview).
* What NGINX is and how to set it up in buildroot. I was planning to use tornado server to host as my backend for the planned HTML page, but I decided to poke through the buildroot wiki pages and I noticed a [webhost page](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Adding-a-web-server-to-your-Buildroot-project) that showed me NGINX and I realized I would need to find a way to not only make a backend, but find a way to have the rpi automatically host the html page so it could be accessed remotely.  