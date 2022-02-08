02/07/22
Here are our FPS readings for both cameras:

Just the cameras
	USB fish camera: 4-5
	Jetson Camera: 40-50

With Object detection Model
USB fish camera: 4-5
	Jetson Camera: 10-13

We are still trying to figure out why the USB camera fps is very low without our model and also there was no effect after deploying our model. Ameek found out that USB cameras plugged into the Jetson automatically see a reduction of FPS compared to their factory settings of about 30fps. 

In order to maximize GPU performance, there is a script, jetson_clocks, that is downloaded with Jetpack. However, we were not able to find it in the any of the directories on the Jetson TX2. We believe this is due to the Jetpack version.

Currently having a huge drop in fps(apx 1-2fps reading) when our model detects stop sign and process our script for motor instruction.

We fixed the SPPF module issue in the YOLO code by going into googleutils.py and preventing the program to update to yolov6 weights.

Stop sign function is much more functional, after stop sign is detected, there is a delay for three seconds and the throttle moves straight again.

We also implemented a stop function when a person is detected

We are currently working on the servo, if there is an inanimate object then the car should go around the object. However, due to the FPS issue there are many delays