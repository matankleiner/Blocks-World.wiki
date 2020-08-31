[ROS](http://wiki.ros.org/), Robots Operating System provides libraries and tools to help developers create robot applications.

ROS is build of few different levels as can be described in this link: http://wiki.ros.org/ROS/Concepts

The main concepts of ROS one need to understand in order to write code are: 

**Nodes:** A node is an executable that uses ROS to communicate with other nodes.

**Messages:** ROS data type used when subscribing or publishing to a topic.

**Topics:** Nodes can publish messages to a topic as well as subscribe to a topic to receive messages.

**Master:** Name service for ROS (i.e. helps nodes find each other)

**rosout:** ROS equivalent of stdout/stderr

**roscore:** Master + rosout + parameter server (parameter server will be introduced later)


## Publisher and Subscribers

Publishers and subscribers are a way of communication between different nodes.  

ROSwiki explanation: http://wiki.ros.org/rospy/Overview/Publishers%20and%20Subscribers 

How to unsubscribe from a topic: https://answers.ros.org/question/239944/unsubscribing-from-ros-topic-python/

Class Subscriber documentation: http://docs.ros.org/diamondback/api/rospy/html/rospy.topics.Subscriber-class.html


## Launch File

Launch file is a way to launch a node using XML code. 

ROSwiki explanation: https://wiki.ros.org/roslaunch

Documentation https://wiki.ros.org/roslaunch/XML#Tag_Reference 


## Create ROS node for python

* create a new package in `$ ~/catkin_ws/src` with the needed dependencies.
> _for example:_ `$ catkin_create_pkg <pkg name> <depenecies 1> <depenecies 2> ... <depenecies k>`

* in the package *src* directory put your node (python executable file).

* make the file executable (`$ chmod +x <file name>`).

* go back to `$ ~/catkin_ws` and run `catkin_make` to build your package.

* now you can run your node with the command `$ rosrun <package_name> <node_name>`


