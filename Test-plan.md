**Introduction**

The primary deliverable is the working prototype of an autonomous surveillance robot for 
all terrain applications to monitor the behavior of given environment. The navigation of 
the robot is autonomous and hence SLAM is implemented on ROS platform to bring up standardization 
of all algorithms. The efficiency of software and hardware components are evaluated in each stage.
The V model is used as a reference for testing and the tests are carried out in 
3 levels: Component level, system integration level and system performance level.


**Test objectives**

|SL.No.|Components|Criteria|
|------|----------|--------|
|1.|Wheels|Suitable for multi terrain applications|
|2.|Fasteners & clamps|Hold the components together to form robust assembly|
|3.|Frame material|Expected load carrying capacity|
|4.|Raspberry Pi model B|Performance, speed and compatibility with various platforms and softwares|
|5.|Arduino|Compatibility and effectiveness in driving the motor as per the requirements|
|6.|Encoder|Desired inputs for odometry with minimum error in various working conditions|
|7.|Camera|Quality of the image produced and fit for wireless connections|
|8.|Range sensor|Confidence interval in range for efficient performance and compatibility with ROS platform|
|9.|Motors|Suitable torque to drive the robot in various conditions|
|10.|Motor drivers|Drive the motor effectively|
|11.|Battery|Provide power input to all the components as per the requirement|
|12.|PCB |Provide integration of all the electronic components with safety circuits|
|13.|IMU sensor|Provide proper orientation of the robot|
|14.|Universal Battery Elementary Circuit |Effective voltage step down as per power requirements.|

**Component level  test**

|SL.No.|Components|Tests|Pass|
|------|----------|-----|----|
|1.|Wheels|The parameters of the wheel: size, weight are tested and verified against theoretical calculations|Minimum radius: 4”, Minimum width: 2”|
|2.|Frame material|The material strength is calculated and the 3D model of the frame truss is built and analysed for static load in SolidWorks |Minimum load carrying capacity: 5kg|
|3.|Raspberry Pi model B|The processor is checked with simple software simulations to check compatibility and efficiency.|Compatible with ROS platform and other connected components.|
|4.|Arduino|The input and output ports are checked with simple hardware and software simulation.|Compatible with ROS platform and other connected components.|
|5.|Encoder|The encoder program is executed and checked in various conditions and the output is compared with desired output data set. The error is calculated and checked against the tolerance level.|The error should not affect the overall performance of the SLAM. |
|6.|Camera|The image is taken in various light conditions and the quality of the image is checked.|Resolution required to monitor the environment.|
|7.|Range sensor|It is tested by integrating with the processor and checked for effective flow of input and output and efficient mapping.|Minimum range: 100m|
|8.|Motors|The torque and speed requirements are verified against theoretical calculations and are simulated by simple arduino code. |Minimum torque: 30kgcm , Power supply: 12V|
|9.|Motor drivers|The current and output voltage is verified and is connected to motors and run to test the working.|Maximum current rating: 5A|
|10.|Battery|It is tested for its power output using multimeter|Power supply: 12V|
|11.|PCB |Continuity test|Track width should withstand 5A current and voltage of 12V|
|12.|IMU sensor|The output is checked against the expected result in different orientations.|The error in position and orientation should not affect the overall performance of the robot. |
|13.|Universal Battery Elementary Circuit (UBEC)|The stepped down voltage is checked using multimeter|Step down from 12V to 5V|

**System integration test:**

***Software integration***

1. The algorithms are built in various softwares and are integrated on ROS platform to standardise all the codes. The softwares are simulated with basic programs and are integrated to test the overall compatibility.

2. The 3D model built on Solidworks and are simulated in Gazebo on ROS platform to test the behaviour of the robot in different conditions. 

3. The navigation of the robot is autonomous and hence SLAM which includes integration of various subordinate algorithms like landmark extraction, extended kalman filtering are to be implemented. Such algorithms are tested individually and are integrated and executed step by step.

4. The surveillance includes the wireless transfer of visual data and has to be integrated with user interface in order to control the basic performance of the camera and this is tested separately.

5. The SLAM algorithm is integrated with surveillance system algorithm and is tested for proper interface.

***Hardware-software integration***

1. The data interface between the processor and connected components like Range sensor, IMU sensor are tested with simple hardware-software simulation.

2. The software interface with the components are tested by executing the code and the output is checked from the hardware components.

3. The major subsystems are integrated in required order and are tested on the hardware to obtain practical outputs.

4. The efficiency of software and hardware components are evaluated with step by step simulation in each stage and any error generated are minimised through suitable feedback algorithms. For example, the output from the encoder is provided to the odometry code which provides the localisation of the robot. The deviation of the overall position output from actual position is minimised using extended kalman filter (EKF).

***System hardware***

1. The robot body is assembled using suitable fasteners and fixtures and are tested to check its load carrying capacity.

2. The wheels and motors are connected using flange coupling and is tested for proper alignment.

3. The electronic components are tested for proper connections, spacing and continuity.

4. The camera and master computer are connected and tested by establishing wireless communication for the flow of visual data.

**System functionality test**

* The robot is tested in all terrain conditions to ensure that it can climb the curbs of 3in.
* It is loaded to test its load carrying capacity and it should not fail to carry minimum of 5kg weight.
* The robot is weighed and it should not be heavier than 35kg.
* The robot is moved in an inclined plane to ensure that it can climb 30 degree inclination.
* The robot is tested with obstacles to test its effectiveness in obstacle detection. It should detect the objects at least in 10 cm distance.
* The robot is allowed to send visual data to the master computer by establishing wireless communication and it should be able to send it with minimum delay.
