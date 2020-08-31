Troubleshooting for different problems we encountered during the project. The errors may be with ROS, Gazebo, MoveIt, python...

***
`$ sudo apt-get update`

**Error:** 

_** (appstreamcli:9788): CRITICAL ** : Error while moving old database out of the way.
AppStream cache update failed._

**Solution:**

`$ sudo touch /var/cache/app-info/xapian/default`

***
`$ rosrun <package> <node>` 

**Error:** 

_[rospack] Error: package <package> not found_

**Solution:** 
  
`$source ~/catkin_ws/devel/setup.bash`

***
`$ roslaunch baxter_gazebo baxter_world.launch`

**Error - not able to open Gazebo:**

_Unable to contact my own server at http://10.0.0.12:44665/._

_This usually means that the network is not configured properly._

_A common cause is that the machine cannot ping itself.  Please check
for errors by running:_

_ping ip adress_ 

_For more tips, please see_

_http://www.ros.org/wiki/ROS/NetworkSetup_
    
_ceback for the exception was written to the log file_

**Solution:**

enter the following command in succession:

`$ export ROS_HOSTNAME=localhost`

`$ export ROS_MASTER_URI=http://localhost:11311`

than run again `$ roslaunch baxter_gazebo baxter_world.launch`

***
`$ roslaunch [package name] [launch_file.launch]`

**Error:**

_[lanuch_file.launch] is neither a launch file in package [package name] nor is [package name] a launch file name
The traceback for the exception was written to the log file_

**Solution:**

`$ source ~/catkin_ws/devel/setup.bash`

***
`$ roslaunch [package name] [launch_file.launch]`

**Error:**

_[ERROR] [1589993738.272055402, 649.322000000]: Robot semantic description not found. Did you forget to define or remap 
[FATAL] [1589993738.927026282, 649.431000000]: Group 'left_arm' was not found._

**Solution:**

`$ roslaunch baxter_moveit_config baxter_grippers.launch` (run MoveIt!)

***

`move_group.get_current_joint_values()`

where `get_current_joint_values()` documentation is:

Get the current configuration of the group as a list (these are values published on /joint_states) 

**Error:**

_[ERROR] [1590585638.457751416, 584.904000000]: Failed to fetch current robot state_


**Solution:**

remap rostopic name 

```python 
from moveit_commander import MoveGroupCommander, roscpp_initialize

joint_state_topic = ['joint_states:=/robot/joint_states']
moveit_commander.roscpp_initialize(joint_state_topic)
rospy.init_node('foo', anonymous=True)
roscpp_initialize(sys.argv)
```

***
**Error:**

_moveit_commander.exception.MoveItCommanderException: Error setting joint target. Is the target within bounds?_

**Solution:**

change the position of the goal. 
description of range can be found in this link https://mfg.rethinkrobotics.com/wiki/Robot_Hardware

***
**Error:**

_rospkg.common.ResourceNotFound: <something_missing>_

**Solution:**

`$ sudo apt-get install <something_missing>`

***
**Error:**

_[ERROR] RRTConnect: Unable to sample any valid states for goal tree_

**Solution:**

check if the goal is reachable 

***
`$rosrun <package> <node>` 

**Error:**

_/usr/bin/env: python: No such file or directory_

**Solution:**

the file must be saved as Unix (LF) 
 