rospy: http://wiki.ros.org/rospy

rospy tutorials: http://wiki.ros.org/rospy_tutorials

rospy overview: http://wiki.ros.org/rospy/Overview

style guide: http://wiki.ros.org/PyStyleGuide 

** rospy functions: **

`rospy.init_node('my_node_name', anonymous=True)`

As part of the init_node() call, you will pass in the default name of your node. When you run your code, this is the name that your node will appear as online unless it's overridden by remapping arguments. Names have important properties in ROS. Most importantly, they must be unique.

_initialization and shutdown:_ http://wiki.ros.org/rospy/Overview/Initialization%20and%20Shutdown

_gazebo msgs documentation:_ http://docs.ros.org/kinetic/api/gazebo_msgs/html/index-msg.html #delete service is not working