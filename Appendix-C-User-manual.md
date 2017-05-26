# User-manual

## Running the system:

Steps for software setup:

1. Install ubuntu 16.04 in your computer on the following link and follow the steps.
(https://www.ubuntu.com/download/desktop/install-ubuntu-desktop)

2. Install robot operating system (kinetic version) using the following link.(www.ros.org)

3. Download the algorithm from github using following link.(https://github.com/SushmaDG/Surveillance-Robot.git)

Steps for hardware setup:

1. Charge the 12V battery for 2 hours (on full drain).

![image](https://cloud.githubusercontent.com/assets/22270285/26481048/ef30eba0-41fb-11e7-895d-9fb06e8640e6.png)

***Fig 42: Port configuration***

2. Connect the USB cables to the USB ports to connect raspberry pie and arduino.

3. Connect the Microsoft Kinect Xbox 360 to one of the USB ports.

4. Connect the Ethernet cable to the Gigabit Ethernet port.

5. Connect the battery to the system.

6. Verify the connections.

Steps to run the system:

1. Open the media player (VLC-recommended) in the master computer and select network stream under media and enter the network URL :  rtsp://10.42.0.199:8554/                                                                 
                                                 OR                                                        
   Open the browser and type http://IP-address:8080 where 10.42.0.199 replaces IP-address.

2. Turn on the switch of the system.

3. Play the video.

## Advanced visualizations (without hardware):

## Drive the SURVO:

Run the following commands on ubuntu terminal:

* *    	roslaunch  survo_temp_base  odom.launch
	
Use arrow keys for teleoperation. 

* *    	roslaunch  openni_launch  openni.launch

The Kinect sensor can be moved manually to observe the 3D reconstruction or can be used from on the robot to visualize 3D pointcloud.

**Note: For more advanced visualizations, follow the steps provided in the above mentioned github link.**

## System failures:

1.	If the system shows any unusual behavior, press the indicated emergency stop button to prevent any damage.

2.	The battery is provided with the sensor to continuously test the voltage level and it provides sound indication 
when it reaches specified value. The battery has to be disconnected and charged as soon as the indicator is ON.

3.	If the motor fails:

 * Check the battery voltage using voltage level sensor.
 * Check the power ON switch.
 * If there are no issues with battery and switch, the motor drivers have to be checked and have to be replaced if necessary.

4.	Functional failure- navigation: 

   * Re-install the packages from github.
   * Contact for technical support if necessary.

        Functional failure- video transmission: 

   * Check for the IP - address

## Precautionary measures for Lithium-polymer battery:

1.	NEVER leave the charging battery unattended.

2.	NEVER let the charger discharge below 3.0V.

3.	Safest charge rate -1C (Capacity of battery in Amperes)

4.	Be sure that correct polarity is observed when connecting battery packs to charger.

5.	NEVER charge inside the robot.

6.	NEVER charge it near flammable items.

7.	Keep the battery away from children and pets.

8.	Must be charged and stored in a fire safe container.



