## Conceptual design

![conceptual design](https://cloud.githubusercontent.com/assets/22175791/19853644/8de1f6f4-9f90-11e6-860a-07fa317258c5.png)


<div class="page-break"></div>

|       |Concept1|Concept2|Concept3|
|-------|--------|--------|--------|
|Power supply|Lithium ion battery|Lipo battery|Lead acid battery|
|State estimation|GPS|Wheel encoders|A monocular camera|
|Localization/Position sensor|Incremental wheel encoders|Incremental wheel encoders|GPS and orientation sensor(AHRS)|
|Processor|Cubieboard4|Raspberry pi 3|Beaglebone black|
|Microcontroller|ATmega328p|ATmega328p|ATmega1280|
|Actuators|Brushless motors|Brushless dc motors|DC motors|
|Data communication|Bluetooth|Wifi|Radio transmission|
|Visual sensor|PTZ camera|Raspberry pi 3 camera module|Circuit camera|
|Locomotion|Wheeled|Wheeled|Quad rotor with propelling wings|
|Drive mechanism|Rocker-bogie |Differential four wheel drive|Aerial propulsion|
|Linearization algorithm|Kalman filter|Extended kalman filter|Extended kalman filter|


<div class="page-break"></div>

## Pugh matrix

Considering the concept 2 as the baseline, other concepts are compared.
The total obtained for baseline is 0. If the total obtained is negative for other concepts,
they are preferred over the baseline concept. In other words, concept with minimum total is
preferred the most.

|Sl.No.|Criteria|Baseline|Concept 1|Concept 3|
|------|--------|--------|---------|---------|
|1.    |Cost -2 |0       |+1       |+1       |
|2.    |Safety -5|0      |0        |0        |
|3.    |Ergonomics -3|0  | 0       |+1       |
|4.    |Maintenance -3|0 |+1       |+1       |
|5.    |Efficiency  -4|0 |-1       |+1       |
|6.    |Total         |0 |+1       |4        |




## Decision matrix

![decision matrix](https://cloud.githubusercontent.com/assets/22175791/20170400/0834cd8c-a752-11e6-837d-e80e480d90b6.PNG)

In both the matrices, the concepts are rated for all the vital requisite factors to decide the best among all the designs. In both the matrices, CONCEPT 2 has least total and hence is considered to be the best design, which though compromises a little in its performance, successfully satisfies all the constraints and objectives with respect to its cost, geometry, maintenance and reliability. The components are selected based on the cost and other requirements. Hence, concept 2 is selected as the final design.
