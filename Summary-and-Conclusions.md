The report provides the detailed processes and methodologies followed to design, build and operate the Kinect based SLAM robot along with its software, hardware architectures and layouts to provide thorough understanding of various concepts used in the product. The project follows the modern industrial engineering design process which enhances the overall standard of the product providing for the analysis of the competitive hardware systems and algorithm and choosing the most reliable and suitable hypothesis and theories, as it helps to derive multiple concepts expanding the number of alternatives.  

The project successfully demonstrates the Kinect based mobile surveillance system implementing autonomous navigation using SLAM algorithm on Robot Operating System platform. The SLAM is based on the octamap 3D mapping algorithm which enables the 3D reconstruction from the Kinect sensor to obtain the pointcloud and uses the same for the localization and autonomous navigation. The visual data can be obtained by the master computer with the knowledge of robot’s IP address and the advanced visualizations can be enabled by using simple commands provided in the user manual.    

Hence, the product is a reliable choice and fulfills the demands and needs of the target audience satisfying all the target specifications.

## Corrections and future development:

The major challenge associated with the project is integrating the SLAM algorithm on hardware and operating it successfully as it faces number of odometry errors raised by the fluctuation of encoder values and other environmental factors. Hence, the system has to be maintained in the closed loop to reduce error factors. Any noise disturbing the feedback of the system and affecting the orientation or state of the system can be reduced by using Kalman filter or extended Kalman filter to enhance the system stability.

In this project, the Kinect pointcloud used as the only source of the map and the same is used for the obstacle detection which may fail in certain conditions as it is a IR based sensor and works efficiently only in dark environment. Hence, additional sensors may be required for the effective execution.

The SLAM in this project uses the 3D octamap mapping which can be replaced by more effective algorithm to make the robot more robust and accurate.

Since the end application is the surveillance system, one can provide more features to indicate the intruder interference by adding image processing algorithms for person or face detection. Also, the user can be provided with GUI to control the directions and speed of the robot instead of being transmitted mere visual data.
    
With the development of the concept, the horizon of the application can be drastically increased though it may violate current cost based target specifications.



