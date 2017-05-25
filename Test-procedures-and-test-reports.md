### GY 87

METHOD:
- MPU6050, i2cdevlib, and HMC5883L libraries are added to arduino.

- Connections are made as shown

![gy87](https://cloud.githubusercontent.com/assets/22270285/23054693/70d2d390-f507-11e6-8c01-f6f042db60d5.png)


 
RESULT:
-   3-axis gyroscope, 3-axis accelerometer and magnetometer readings are checked.

### Ultrasonic sensor

METHOD:
- HSCR 04 is connected to Raspberry PI as shown in the figure

![uss](https://cloud.githubusercontent.com/assets/22270285/23054599/e53d13c2-f506-11e6-993d-f2c4f17fae75.png)

  
- Import the Python GPIO library, import our time library (so we make our Pi wait between steps )
- Python script is executed

RESULT:
- The sensor will settle for  few seconds, and the distance is measured.

### Raspberry pi camera module

![rpcam2](https://cloud.githubusercontent.com/assets/22270285/24079069/64e349e2-0ca5-11e7-8536-4c80f3b0fc2d.png)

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



## Live video streaming from camera module to web browser

The raspberry pi camera module is capable of streaming the live video to another computer. The method is as follows,

1. Initially, the **raspivid** utility is used to encode H.264 video from the pi camera.

2. The video stream is piped to the **nc** utility. It is then pushed to the network through the Raspberry pi IP address.

3. **nc** receives the stream and plays it on the computer.

**Streaming protocol**: MJPG-streamer is a open source streaming server which can easily be compiled on raspberry pi.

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


