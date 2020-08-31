[ROS](http://wiki.ros.org/), Robots Operating System provides libraries and tools to help developers create robot applications.

ROS is build of few different levels as can be described in this link: http://wiki.ros.org/ROS/Concepts

The main concepts of ROS one need to understand in order to write code are: 

*Nodes:* A node is an executable that uses ROS to communicate with other nodes.

*Messages:* ROS data type used when subscribing or publishing to a topic.

*Topics:* Nodes can publish messages to a topic as well as subscribe to a topic to receive messages.

*Master:* Name service for ROS (i.e. helps nodes find each other)

*rosout:* ROS equivalent of stdout/stderr

*roscore:* Master + rosout + parameter server (parameter server will be introduced later)


**_publisher and subsribcers_** 

roswiki explanation: http://wiki.ros.org/rospy/Overview/Publishers%20and%20Subscribers 

how to unsubsribe to a topic: https://answers.ros.org/question/239944/unsubscribing-from-ros-topic-python/

class Subscriber documentation: http://docs.ros.org/diamondback/api/rospy/html/rospy.topics.Subscriber-class.html



**_Launch File_**

launch file documentation https://wiki.ros.org/roslaunch/XML#Tag_Reference 

**_Create ros node (python)_**

create a new package in `~/catkin_ws/src` with the dependencies.

_for example:_ `catkin_create_pkg <pkg name> <depenecies 1> <depenecies 2> ... <depenecies k>`

in the package *src* directory put your node (python executable file).

make the file executable (`chmod +x <file name>`).

go back to `~/catkin_ws` and run `catkin_make` to build your package.

now you can run your node with the next command:

run command: `$ rosrun <package_name> <node_name>`

**_Python_**

rospy: http://wiki.ros.org/rospy

rospy tutorials: http://wiki.ros.org/rospy_tutorials

rospy overview: http://wiki.ros.org/rospy/Overview

style guide: http://wiki.ros.org/PyStyleGuide 

to bridge between openCV and ros we need to install the package *CvBridge*.

rospy functions:

rospy.init_node('my_node_name', anonymous=True)

As part of the init_node() call, you will pass in the default name of your node. When you run your code, this is the name that your node will appear as online unless it's overridden by remapping arguments. Names have important properties in ROS. Most importantly, they must be unique.

_initialization and shutdown:_ http://wiki.ros.org/rospy/Overview/Initialization%20and%20Shutdown

_gazebo msgs documentation:_ http://docs.ros.org/kinetic/api/gazebo_msgs/html/index-msg.html #delete service is not working 

**_OpenCV - Python library for image processing_**

official site: https://opencv.org/ 

package summary: http://wiki.ros.org/opencv3

git: https://github.com/ros-perception/vision_opencv/tree/kinetic

ros tutorial: http://wiki.ros.org/cv_bridge/Tutorials/ConvertingBetweenROSImagesAndOpenCVImagesPython 

baxter and openCV: 
https://web.ics.purdue.edu/~rvoyles/Classes/ROSprogramming/Using_Baxter_Cameras.pdf 

Mask function: https://docs.opencv.org/2.4/modules/core/doc/old_basic_structures.html 

Presenting images using cv2 format: https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_gui/py_image_display/py_image_display.html 

Center of mass: use the function `ndimage.measurements.center_of_mass` of the package *scipy*.