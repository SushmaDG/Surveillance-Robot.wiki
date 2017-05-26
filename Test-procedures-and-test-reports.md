**Introduction**

The primary deliverable is the working prototype of an autonomous surveillance robot for 
all terrain applications to monitor the behaviour of given environment. The navigation of 
the robot is autonomous and hence SLAM is implemented on ROS platform to bring up standardisation 
of all algorithms. The efficiency of software and hardware components are evaluated in each stage.
The V model is used as a reference for testing and the tests are carried out in 
3 levels: Component level, system integration level and system performance level.


**Test objectives**

***Table 25: Test objectives***

|SL.No.|Components|Criteria|
|------|----------|--------|
|1.|Wheels|Suitable for multi terrain applications|
|2.|Fasteners & clamps|Hold the components together to form robust assembly|
|3.|Frame material|Expected load carrying capacity|
|4.|Raspberry Pi model B|Performance, speed and compatibility with various platforms and software|
|5.|Arduino|Compatibility and effectiveness in driving the motor as per the requirements|
|6.|Encoder|Desired inputs for odometry with minimum error in various working conditions|
|7.|Camera|Quality of the image produced and fit for wireless connections|
|8.|Range sensor|Confidence interval in range for efficient performance and compatibility with ROS platform|
|9.|Motors|Suitable torque to drive the robot in various conditions|
|10.|Motor drivers|Drive the motor effectively|
|11.|Battery|Provide power input to all the components as per the requirement|
|12.|PCB |Provide integration of all the electronic components with safety circuits|
|13.|IMU sensor|Provide proper orientation of the robot|

**Component level  test**

***Table 25: Component level  test***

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


##Testing procedure

### GY 87

METHOD:
- MPU6050, i2cdevlib, and HMC5883L libraries are added to arduino.

- Connections are made as shown

![gy87](https://cloud.githubusercontent.com/assets/22270285/23054693/70d2d390-f507-11e6-8c01-f6f042db60d5.png)

**Fig 37: IMU GY-87 testing**
 
RESULT:
-   3-axis gyroscope, 3-axis accelerometer and magnetometer readings are checked.


### Raspberry pi camera module

![rpcam2](https://cloud.githubusercontent.com/assets/22270285/24079069/64e349e2-0ca5-11e7-8536-4c80f3b0fc2d.png)

**Fig 38: camera module testing**

Code:

For camera preview:

* *               from picamera import PiCamera
* *               from time import sleep
* *               camera = PiCamera()
* *               camera.start_preview()
* * 	          sleep(10)
* *    		  camera.stop_preview()

***

For image capture:

* *    		 camera.start_preview()
* *              sleep(5)
* *              camera.capture('/home/pi/Desktop/image.jpg')
* *   		 camera.stop_preview()

Loop to take 5 pictures:

* *   		  camera.start_preview()
* * 		  for i in range(5):
* *               sleep(5)
* * 	 	  camera.capture('/home/pi/Desktop/image%s.jpg' % i)
* *               camera.stop_preview()

To record video:

* *               camera.start_preview()
* *               camera.start_recording('/home/pi/video.h264')
* *               sleep(10)
* *               camera.stop_recording()
* *               camera.stop_preview()

To play the video:

* *               omxplayer video.h264



1. ## Live video streaming from camera module to web browser

The raspberry pi camera module is capable of streaming the live video to another computer. The method is as follows,

1. Initially, the **raspivid** utility is used to encode H.264 video from the pi camera.

2. The video stream is piped to the **nc** utility. It is then pushed to the network through the Raspberry pi IP address.

3. **nc** receives the stream and plays it on the computer.

**Streaming protocol**: MJPG-streamer is a open source streaming server which can easily be compiled on raspberry pi.odometry

Following instructions explains the steps to watch the live video streamed from raspberry pi camera on any web browser.

1. Install all the dependencies and libraries required by MJPG-streamer.

2. Build MJPG-streamer

3. Start the camera module:

* *        $ mkdir /tmp/stream
* *        $ raspistill --nopreview -w 640 -h 480 -q 5 -o /tmp/stream/pic.jpg -tl 100 -t 9999999 -th 0:0:0 &

4. Start MJPG-Streamer

* *        LD_LIBRARY_PATH=/usr/local/lib mjpg_streamer -i "input_file.so -f /tmp/stream -n pic.jpg" -o "output_http.so -w /usr/local/www"

5. Watching the video,

We can watch the live video on web browser. In order to watch the video on raspberry pi itself, type **http://localhost:8080** on browser's address bar. To watch the video from another computer, use 
**http://IP-address:8080**. It is the IP address of raspberry pi, which is **10.4.1.126** in this case.

## Raspberry pi 3

* The required connections for the board, that is keyboard, display monitor and mouse are connected externally.
* Instead of the raspbian operating system(the default OS), Ubuntu Mate is installed.
* Then ROS-kinetic is installed- full-desktop version along with rviz plugins.

## Geared DC motors

* Motor is first directly connected to 12V Lipo battery and checked if all the motors are running at their specified maximum speed.
* Then the motors are connected to motor drivers and the battery. Then basic arduino code is dumped to verify the working of motors as well as the drivers.

## Motor driver

* Initially the drivers are selected based on the maximum current rating of the motor. The driver sed in the project is dual channel and draws maximum of 13A current per channel. 
* Two motors for each driver is connected, followed by battery and arduino board connections.
* A basic motor code for arduino is dumped and tested.

## Microsoft Kinect Xbox 360

* Initially verify if the power adaptor is connected to kinect sensor.
* Then connect Xbox to laptop through its USB cable.
* Run the roscore in terminal.
* Run `roslaunch openni_launch openni.launch` in another terminal.
* Open another terminal and run rviz.
* In Rviz we can visualize the 3D construction of the surrounding.

## Rotary encoder

* Connect the three pin encoder to arduino.
* Run and test the example code of the encoder.

## Arduino shield testing

* Initially verify the connectivity of all the copper tracks using multimeter.
* Place the shield on arduino properly.
* Connect all the components(IMU, rotary encoders and motor drivers) and the battery.
* Run the arduino code and verify if all the peripherals are giving proper values.

## Encoder PCB

* Test the connectivity of the copper tracks on the PCB.
* Connect the encoder to arduino and test by dumping the arduino code.

## IMU PCB

* Test the connectivity of the copper tracks on the PCB.
* Connect the IMU sensor to arduino and test by dumping the arduino code.