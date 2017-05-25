## RECOGNITION OF MAJOR SUBSYSTEMS AND INTERFACES


### Major subsystems

1. Path planning

2. Sensing

3. Kinematic modeling

4. Data association

5. Loop closure

6. Exploration

7. One way data connection to the master computer.


**Path planning**

This is the vital and initial process for simultaneous localization and mapping. The robot needs to plan
the start and goal configuration and an efficient path must be built with the help of suitable sensors,
to link both configurations. Hence, when start and end location is provided, the robot should be able
to self-drive to the destination.



**Sensing**

The SLAM robot possesses various sensors, and powers and limits of the sensors ultimately
affect the working of the algorithm and further, system as a whole. It is important for an autonomous
system to possess high level of perception to cope with the metric bias and noise measurements.
It includes various sensors to find the range, to plan its motion, to find its position in the
given field. Hence, selection of suitable sensors plays very important role.


**Kinematics modeling**

This includes information about action commands given to the robot. As a part of the model,
the kinematics of the robot is included, to improve estimates of sensing under conditions of
inherent and ambient noise. The dynamic model balances the contributions from various sensors,
various partial error models. This can be used to build the efficient and sharp map.




**Data association**

The SLAM consists of various parallel processes in loop. And every loop is filtered by the
feedback or filter system to detect and correct the outputs. Hence, all data has to be brought
together for efficient localization and mapping. The mapping and localization occur simultaneously
and act as continuous input to each other throughout. Hence, all data has to be fused and
implemented continuously.




**Loop closure**

Loop closure is the problem of recognizing a previously-visited location and updates the beliefs
accordingly. The algorithm is designed to update the previously-visited location, by recognizing
the similar data from the sensor. Hence, the database of the system is updated with respect to the
environment and becomes familiar.



<div class="page-break"></div>


**One way connection to the master computer**

The visual data collected by the robot has to be sent to the supervisor i.e to the master computer.
Hence, communication has to be built between the two systems. The data sent should be portable to the
receiver and must work as expected in the given range with minimum possible delay.



### Interfaces




**Data interface**


In complex system like simultaneous localisation and mapping, there is continuous flow of
data from one subsystem to other and each subsystem updates the other in order to achieve efficient
output. Hence, sharing of information is the basic requirement.

The path is built by the intelligent system with the help of suitable range sensor, and further
the data is used for its locomotion. While navigating, the map of its surrounding is built, allowing
the robot to localize itself in the given area. The position of the system is recognized using suitable
sensors and algorithms. If the system is once visited, the data has to be stored and should be recognized
if it visits the familiar environment.

The system collects and sends its visual data to the supervisor with efficient communication system.


**Hardware interface**

The microprocessor is connected to various input and output devices.
The range sensor is connected to the processor in order to set the boundary
in the given field and plan the path.

Once the robot scans its surrounding area to navigate, the position of the
robot has to be updated, which is carried on by the encoders connected to the motors.
The motors are driven by the motor drivers which are connected to the micro-controller.

The camera is connected to the processor and the visual data collected is
transmitted to the receiver on master computer by the transmitter.





**Software interface**

The algorithm flow is a little complex compared to other interfaces. The algorithms are run
on robot operating system (ROS) platform, which offers inbuilt slam algorithms. The system is coded
for all reactive behavior in various possible situations.

The program functions are executed when the system is triggered by the perception of sensor.  
Range sensor data is collected continuously and is processed to get a sharp map. Algorithms run the
motors and drive the system. In case of any interruption, the code is executed to change the direction
of the system. Encoder algorithms determine the position of the robot with respect to the environment.
