# Introduction
This project wants to complete a basic blind spot monitoring function for vehicles. The main components of
this project are two Arduino UNO boards as the microcontroller, two Xbee-XB24C wireless modules, two Xbee explorer regulated shields, HC-SR04 ultrasonic chip and Xbee USB adapter.   

# Purpose
Blind spot monitoring is a device that can improve driving safety. However, most of the blind spot sensor can only be installed in the factory when the vehicles were manufactured. What I want to do is a wireless blind spot sensor with the capability of detecting obstacles within two meters, and it should be easily added to any vehicles.

# Function
The LED will be illuminated when there is an object near the ultrasound module that is less than the set threshold. The lit signal will be transmitted by two Xbee wireless modules. When the vehicle is moving, if any object tries to approach the ultrasonic module, the LED will be lighted to alert the driver. Because of the wireless-based design, LED and ultrasonic modules can be placed anywhere on the car.

# How does it work

The Arduino will send a high signal to HC-SR04 module, one of the speaker on the module will send an ultrasound wave and another speaker receive the wave that reflected by the object to be measured. The distance of the ultrasonic module and the object can be calculated by the time difference between the wave transmitted and the received. When the distance smaller the threshold, Xbee module will send signal to Arduino board and board will turn the LED on. 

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

# Demonstration

# Problems

# Possible future modifications
