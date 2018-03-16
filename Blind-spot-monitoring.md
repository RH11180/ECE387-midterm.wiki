# Introduction
This project wants to complete a basic blind spot monitoring function for vehicles. The main components of
this project are two Arduino UNO boards as the microcontroller, two Xbee-XB24C wireless modules, two Xbee explorer regulated shields, HC-SR04 ultrasonic chip and Xbee USB adapter.   

# Purpose
Blind spot monitoring is a device that can improve driving safety. However, most of the blind spot sensor can only be installed in the factory when the vehicles were manufactured. What I want to do is a wireless blind spot sensor with the capability of detecting obstacles within two meters, and it should be easily added to any vehicles.

# Function
The LED will be illuminated when there is an object near the ultrasound module that is less than the set threshold. The lit signal will be transmitted by two Xbee wireless modules. When the vehicle is moving, if any object tries to approach the ultrasonic module, the LED will be lighted to alert the driver. Because of the wireless-based design, LED and ultrasonic modules can be placed anywhere on the car.

# How does it work

The Arduino will send a high signal to HC-SR04 module, one of the speaker on the module will send an ultrasound wave and another speaker receive the wave that reflected by the object to be measured. The distance of the ultrasonic module and the object can be calculated by the time difference between the wave transmitted and the received. When the distance smaller the threshold, Xbee module will send signal to Arduino board and board will turn the LED on. 

## Xbee connect to circuit
Using Xbee explorer regulated to connect the power, ground, serial input/output.
![](https://github.com/RH11180/ECE387-midterm/blob/master/explorer.jpg)
After welding stitches
![](https://github.com/RH11180/ECE387-midterm/blob/master/xbee%26explorer.jpg)

## Xbee connect to computer
Using the microusb of the Xbee USB adapter to read and write settings from computer. 
![](https://github.com/RH11180/ECE387-midterm/blob/master/usb.jpg)

## Xbee wireless setting
Use Xbee USB adapter to connect Xbee chip with computer and download software called XCTU. In the software, user should be able to see Xbee's settings. If you are implementing peer-to-peer communication, you only need to adjust two chip at the same channel and same pin ID. Then set master chip to "coordinator" and slave chip to "end device".
For example
![](https://github.com/RH11180/ECE387-midterm/blob/master/master.png)
![](https://github.com/RH11180/ECE387-midterm/blob/master/slave.png)

## The connection diagrams 
### Transmitter
![](https://github.com/RH11180/ECE387-midterm/blob/master/transmitter.png)
### Receiver
![](https://github.com/RH11180/ECE387-midterm/blob/master/receiver.png)

## Real connection
### Transmitter
![](https://github.com/RH11180/ECE387-midterm/blob/master/transmitter%20actual.jpg)
### Receiver
![](https://github.com/RH11180/ECE387-midterm/blob/master/receiver%20actual.jpg)



# Code
[Transmitter](https://github.com/RH11180/ECE387-midterm/blob/master/Transmiter.ino)

[Receiver](https://github.com/RH11180/ECE387-midterm/blob/master/receiver.ino)

# Demo
https://www.youtube.com/watch?v=xk54YBxvuvY

# Problems
## Problems encountered and solved 
Analogread of the arduino return the value form 0-1023 but the wireless I used is onlt 4 bits with means allow the value form 0-511. However, 0-1023 corresponds to the theoretical measurement range of the ultrasonic module, in fact it only returns a value between 5-250. This makes the transfer value after the map function  only lay on 2-250. Led has no significant brightness changes for this reason. After adding several mathematical calculations and adjusting the threshold. Led works as expected. 
## Problems still exist
* The ultrasonic module is inaccurate. Theoretically, its measurement range is 5cm to 450cm. However, as the distance increases, the influence of the surrounding environment on the sensor becomes more serious. It can not feed back the actual value. Ultrasound can only accurately respond to objects within 70cm so far. 
* There is a delay between Xbee wireless transmission modules, and it is not known whether there is any influence during driving.
* Ardunio UNO is too big for a car equipment. Not easy to find the right place to install.

# Possible future modifications
* Replace the HC-SR04 with a more accurate sensor to increase measurement range.
* Use arduino nano instead of uno to reduce device size.
* Xbee is a complex chip and I hope I can reduce latency by trying different modes and settings.

# Conclusion
The basic functions of blind spot monitoring have been completed. The next task is to ensure the stability and practicality of this system

# Reference
Arduino function "map":https://www.arduino.cc/reference/en/language/functions/math/map/
How  HC - SR04 work and how to calculate the distance, Ultrasonic Ranging Module HC - SR04:http://www.micropik.com/PDF/HCSR04.pdf
Exploring XBees and XCTU：https://learn.sparkfun.com/tutorials/exploring-xbees-and-xctu 
Transfer data through xbee：http://www.ardumotive.com/how-to-use-xbee-modules-as-transmitter--receiver-en.html
Picture of USB adapter:https://www.amazon.com/gp/product/B017KGBP6Y/ref=oh_aui_detailpage_o02_s00?ie=UTF8&psc=1
Piture of Xbee explorer regulated:https://www.amazon.com/gp/product/B008O9431G/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1
