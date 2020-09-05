## Baxter's cameras

Baxter have three different RGB cameras, head camera, left hand camera and right hand camera. 

Using the cameras: https://github.com/RethinkRobotics/sdk-docs/wiki/Using-the-Cameras 

#### Take a picture:

In order to take a picture, first you close all the cameras: (this step is not mandatory)

`$ rosrun baxter_tools camera_control.py -c left_hand_camera`

`$ rosrun baxtecdr_tools camera_control.py -c right_hand_camera`

`$ rosrun baxter_tools camera_control.py -c head_camera`

then, open the wanted camera (head, or left\right hand): 

`$ rosrun baxter_tools camera_control.py -o left_hand_camera -r 1280x800`

take a picture:

`$ rosrun image_view image_view image:=/cameras/<camera>/image`

the wanted camera stream will be displayed using the [image_view tool.](http://wiki.ros.org/image_view)

#### Some more explanation, including a python example:
https://web.ics.purdue.edu/~rvoyles/Classes/ROSprogramming/Using_Baxter_Cameras.pdf 

#### Useful links to rethink robotics website: 

Camera Control: https://sdk.rethinkrobotics.com/wiki/Camera_Control_Tool

Image View: https://sdk.rethinkrobotics.com/wiki/Image_view

Display: https://sdk.rethinkrobotics.com/wiki/Display_Image_Example

#### Camera calibration (needed only if you use real Baxter robot and not just a simulation):

Wit matlab: http://www.vision.caltech.edu/bouguetj/calib_doc/

Without matlab: https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html 


## OpenCV - Python package for image processing

OpencCV is an image processing package for python. In order to bridge between openCV and ROS we need to install the package [CvBridge](http://wiki.ros.org/cv_bridge).


Official site: https://opencv.org/ 

Presenting images using cv2 format:
 https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_gui/py_image_display/py_image_display.html 

About OpenCV for ROS: http://wiki.ros.org/opencv3

A ROS tutorial about converting an OpenCV image to ROS image and vice versa:
  http://wiki.ros.org/cv_bridge/Tutorials/ConvertingBetweenROSImagesAndOpenCVImagesPython 

