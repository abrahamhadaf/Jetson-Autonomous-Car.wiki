Dec 15th - 4:30-6:30PM Abraham and Jared met to create project sudo code on this document, created git Repo, used openCV and tested the macbook camera to achieve future goals involving YOLO, next time we need to start on jetson OS and show remote access capabilities.

Dec 27th - Abraham and Ameek showed up and built a lab for the Jetson and RC car. In the process of creating the environment. Installed virtual machine Ubuntu to install Jetpack on the Nvidia Jetson 

Dec 29- Ameek and Sam Downloaded vagrant. Successfully enabled detection of Jetson. Increased the size of the VM to 200GB. Problem: losing connection of jetson while flashing.  
https://forums.developer.nvidia.com/t/how-do-i-fix-not-enough-disk-space-to-install-issue-for-sdk-manager-1-1-0-6343/120989/11

Dec 30 - Ameek, Abraham, and Sam successfully installed the environment and Jetpack on the Nvidia Jetson TX2. Installed python, vscode, and arduino IDE on the Jetson. Tested out webcam and was successful. SSH not successful

Dec 31 - Ameek, Abraham and Sam connected the pins from the motor to the pwm. Result was unsuccessful, diagnosis suggests the battery is faulty. 

01/03/22
TODO: 
- Invite everyone to GitHub
- Get a battery, Friday 2-5pm open lab hours in Kemper
- Incorporate Git issues, milestones, labels and teams
- Create milestones
- Literature survey and write about a topic on:
https://developer.nvidia.com/embedded/community/jetson-projects
https://jetbot.org/master/getting_started.html

01/07/22
- Tried multiple methods on getting the motor running
- Attended Kartik's office hours for information on the motor and was referred to jetson hacks as a source. Figured out that we need the RC controller to calibrate the motor control
- Researched different methodologies on how Arduino Pwm is connected with the Traxass ESC
- Researched on how to apply YOLO on Jetson

01/10/22
- Installed latest dependencies i.e Pythorch, YOLOv5: resource: https://qengineering.eu/install-pytorch-on-jetson-nano.html
- Implemented and run image detection
- Discovered camera running on Jetson TX2 platform instead of the USB Camera 
- Image detection of multiple images successful!
   - Reference: https://github.com/amirhosseinh77/JetsonYolo

01/12/22
- Lane 'Line detection code.py' created, currently located on Jetson

01/14/22
- Calibrated the RC Car with controller. Throttle is working only on the same channel
- Research JetsonHacks videos
- Started on Progress Report #1

01/17/22
- Successfully wired the PCA to the Nvidia Jetson. (PCA detected)
- Worked on lane line detection programming. Scipy needs to be upgraded to latest version but taking long to install
- Installed QT creator and followed necessary steps but encountered issue (resources indicate the JetPack version is not compatible with the JetsonHacks method)

01/21/22
- Debugged some code-error issues from Qt creator. Acknowledgment: Kartik
- Found PWM limits for throttle and servo
	- Issue: When finding limit for throttle, servo responded instead 

01/24/22
- Identified that the YOLOv5 is operating at 29.99 FPS. 
- Contacted Publisher for verification
- Removed Bounding boxes from the output, no change in FPS seen
- Tried removing Batch Normalization, no change in FPS seen
- Recommend using Tiny-YOLOv5 for faster FPS

01/28/22
- Connected controller to Jetson properly
- Servo works perfectly using JetsonHacks Servo Kit
- Struggling to get throttle working with PCA

01/31/22
- Solved problem with Servo for PCA
- kit.servo[0].angle = 100 is min for throttle
- 50 full left, 100 neutral, 150 full right
- Able to switch b/w on board Jetson camera and USB camera

02/07/22
Here are our FPS readings for both cameras:

Just the cameras
	USB fish camera: 4-5
	Jetson Camera: 40-50

With Object detection Model
USB fish camera: 4-5
	Jetson Camera: 10-13

- We are still trying to figure out why the USB camera fps is very low without our model and also there was no effect after deploying our model. Ameek found out that USB cameras plugged into the Jetson automatically see a reduction of FPS compared to their factory settings of about 30fps. 

- In order to maximize GPU performance, there is a script, jetson_clocks, that is downloaded with Jetpack. However, we were not able to find it in the any of the directories on the Jetson TX2. We believe this is due to the Jetpack version.

- Currently having a huge drop in fps(apx 1-2fps reading) when our model detects stop sign and process our script for motor instruction.

- We fixed the SPPF module issue in the YOLO code by going into googleutils.py and preventing the program to update to yolov6 weights.

- Stop sign function is much more functional, after stop sign is detected, there is a delay for three seconds and the throttle moves straight again.

- We also implemented a stop function when a person is detected

- We are currently working on the servo, if there is an inanimate object then the car should go around the object. However, due to the FPS issue there are many delays

- Figured out the reason why our throttle values were inconsistent, whenever we'd arm the esc it would change modes to sport mode, racing mode, or training mode which requires different values of throttle

- Added execution time to code and printed out values of bounding boxes to determine the distance needed to stop when a stop sign is detected

02/09/22
- Added Servo control using bounding box calculation
- If person is on the left then car steers right vice versa

02/14/22
- Tried to set up depth camera, installed realviewer for intellisense. Was successful
- Problems with depth camera with python, python modules are not compatible with our nvidia jetson arm processor

02/16/22
- Figured out that depth camera needs to be connected to usb 3.0 hub not 2.0 which is the current splitter we have
- Attempted to run the car on the ground, issues with PWM afterwards. Debugged and checked the battery which was dead

02/21/22
- Attempted to throttle the car
- ESC fried and not functional

02/23/22
- Got depth camera working! Can code through python module
- Implemented depth calculations to YOLO
- Integrated depth distance to bounding boxes

02/25/22
- Remote Desktop now working on Nvidia Jetson using No Machine

02/28/22
- Optimized code structure
- Worked on PowerPoint

03/02/22
- Added code for car avoidance for a person
- Fixed bug with stop sign distance
- Worked on presentation