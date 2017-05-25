### Drive mechanism

**Traction drive**

* Complicated design to implement
* May cause slippage.
* High cost


**Rocker-bogie**

* Difficult to pick up speed on uneven ground
* Can’t be used for high speed wheels.
* Uneven suspension


**Standard four wheel drive**

* Easy to implement and affordable.
* Omni-directional drive- Complex and tricky to control
* Not suitable for our application


**Omni-directional drive**

* Complex and tricky to control
* Not suitable for our application


<div class="page-break"></div>

### Localization and mapping approach
ROS, Rvi 3, Gazebo (if point to point value is given)

### Error measurement and reduction algorithm

**Kalman filter**

This is generally used algorithm to keep track of the estimated state of
the system and uncertainty of the estimate.
This measures inaccuracies and generates unknown variables using
mathematical theorems.(Bayesian inference, joint probability distribution)
This can be implemented only if the system is linear.


**Extended Kalman filter**

This works similar to Kalman filter, but is extended to implement of
nonlinear systems also.This is the extended version of Kalman filter.


**Double exponential smoothing**

This is a competitive alternative to KF/EKF, and is 135 times faster as it
uses simple mathematical techniques.This is not as accurate as KF/EKF and hence
is not commonly used comparatively.



<div class="page-break"></div>

### Localization and Mapping sensor

**Laser Rangefinder**

* A laser Rangefinder operates on the time of flight principle by sending
a laser pulse in a narrow beam towards the object and measuring the time.
* Due to high speed of light this technique is not appropriate for high precision


**Depth Camera (Time of flight camera)**

* It is a range imaging camera and the subject for each point of the image.
* In this entire scene is captured with each laser or light pulse.(LIDAR)


**Wi-Fi based localization**

### Collecting visual data

**Box camera**

* Functions like any other camera and can be mounted for outdoor surveillance purpose.
* It offers customization of lens and also many lens options.
* It occupies larger space and can be used if aesthetics is not an issue.


**Dome security camera**

* It works like any other camera and is well suited for dusty environments.
* It is also available in vandal resistant housing.
* It is aesthetically pleasant.

**PTZ camera**

* It has pan, tilt and zoom features.
* Focuses on areas of interest and hence suitable for wide area.
* Auto track movement is another attractive feature.
* They can be used if the budget is not an issue or if it is the vital requirement.


**Day/ night security camera**

* IR filter that is lifted as lighting levels decrease.
* Handles both day and night time lighting situations.


**Thermal security camera**

* Uses heat sensing to distinguish objects and people.
* Detects people and objects in smoke, haze, light fog.
* Works in complete darkness.

**Wireless IP camera**

* Wi-Fi enabled for easy installation and setup.
* Tilting and swivel options to maximize viewing.
* Motion detection for instant alerts of intruders.


<div class="page-break"></div>

### Communication

**Radio transmission**

* They carry information wireless over a wide range and aside from just
transmitting signals,they make global positioning system, cell phones.
* They cannot carry a lot of data simultaneously as the frequency is too low.


**Microwave**

* Microwaves are widely used for point-to-point communication because their
small wavelength allows conveniently-sized antennas to direct them in narrow beams.
* Microwaves are limited to line of sight propagation; they cannot pass around
hills or mountains as lower radio waves can.


**Infrared**

* It is often used to connect laptops or Personal Digital Assistants (PDA)
to Peripherals (printers).
* IR does not penetrate through walls and so does not interfere with other adjoining rooms.

**Bluetooth**

* It is used to for fixed and mobile devices, and building personal area network(PANs)
* It can be used to transmit and receive data only over short distances(10 meters)


## Software development platform


**ROS: Robot operating system**

* Adds value to most of the robotics projects and applications.
* It fosters a large community of user-contributed packages.
* A common infrastructure to provide integration point that offers access
to hardware drivers, development tools, external libraries and many more.
* Inter-platform operability.
* Concurrent resource handling.
