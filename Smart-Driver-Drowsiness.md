## Introduction
The senses said the 20% of road accidents are occur due to driver drowsiness. Everyone prefer the late night long driving, since the road is empty as well as they feel relax while driving, but the problem is drowsiness. Drowsiness occurs because, at late night driver feel very calm then he automatically steering into drowsiness. This might causes to dangers accidents. 

The aim of the project is to prevent road side accident which cause by driver drowsy by monitoring the driver while he drive the vehicle and notify or alert him when he get into the drowsy hazard level. 


### Thechnologies
* Python as the core programming language
* Computer Vision is used to track eye movement and road-line detection
* Machine Learning Algorthims are used to find the driver drowsiness level using necessary data 


### Components 
* Raspberry pi 3 B
* Two Camera compatible with Raspberry pi
* Pulse Sensor
* Buzzer


## Functional requirements
* eye detection using image processing
* detect the closed eyes for a certain time period
* analyze the heart beat pulse pattern using the data given by the sensors
* detect the drowsy pattern from heart pulse.
* If detect both closed eyes and drowsy heart pulse pattern activate the alarm to notify the driver.
* set the camera in correct position
* give required voltages to all the equipment been used including camera, alarm, sensors and raspberry pi.

## Non-functional requirements
* Order Components 
* Test the components before Use

### Techniques  

1. Tracking the eye movement of the driver and check whether the eye is closed
2. Check the heartbeat rate
3. Check whether the vehicle follow the track by calculating the angle between the car movement line and the road line. 

These are few tips that we hope to get data from these ways.