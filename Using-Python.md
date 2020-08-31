In this project we decided to work with python and therefor with rospy: 

rospy package summary: http://wiki.ros.org/rospy

Overview: http://wiki.ros.org/rospy/Overview

Tutorials: http://wiki.ros.org/rospy_tutorials

Style guide: http://wiki.ros.org/PyStyleGuide 

#### initialization: 
 
`rospy.init_node('my_node_name', anonymous=True)` 

As part of the init_node() call, you will pass in the default name of your node. When you run your code, this is the name that your node will appear as online unless it's overridden by remapping arguments. Names have important properties in ROS. Most importantly, they must be unique.

http://wiki.ros.org/rospy/Overview/Initialization%20and%20Shutdown

#### Gazebo messages documentation: 
http://docs.ros.org/kinetic/api/gazebo_msgs/html/index-msg.html 

We found that [delete model](http://docs.ros.org/kinetic/api/gazebo_msgs/html/srv/DeleteModel.html) is not working. 