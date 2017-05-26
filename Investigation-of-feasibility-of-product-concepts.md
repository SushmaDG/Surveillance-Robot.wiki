## Conceptual design

![conceptual design](https://cloud.githubusercontent.com/assets/22175791/19853644/8de1f6f4-9f90-11e6-860a-07fa317258c5.png)

**Fig 5. : Conceptual design**

<div class="page-break"></div>

**Table 5: Conceptual design**

|       |Concept1|Concept2|Concept3|
|-------|--------|--------|--------|
|Power supply|Lithium ion battery|Lipo battery|Lead acid battery|
|State estimation|GPS|Wheel encoders|A monocular camera|
|Localization/Position sensor|Optical encoders|Rotary encoders|GPS and orientation sensor(AHRS)|
|Mapping sensor|GLM100C|Microsoft Xbox 360 Kinect sensor|Laser range sensor|
|Mapping algorithm|gmapping|octamap|gmapping|
|Processor|Cubieboard4|Raspberry pi 3|Beaglebone black|
|Microcontroller|ATmega328p|ATmega2560|ATmega1280|
|Actuators|Brushless motors|Geared dc motors|DC motors|
|Data communication|Bluetooth|Wi-Fi|Radio transmission|
|Visual sensor|PTZ camera|Raspberry pi 3 camera module|Circuit camera|
|Locomotion|Wheeled|Wheeled|Quad rotor with propelling wings|
|Drive mechanism|Rocker-bogie |Differential four wheel drive|Aerial propulsion|



