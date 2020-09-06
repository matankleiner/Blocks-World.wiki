MoveIt is the main tool available to make movements planning for robots, including Baxter. 

## Install

First install this: `$git clone https://github.com/RethinkRobotics/baxter_common.git`

Then, install moveit package: `$ git clone https://github.com/ros-planning/moveit_robots.git`

Getting started tutorial: http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/getting_started/getting_started.html

## Run MoveIt:

In a new terminal: 

* `$ ./baxter.sh sim`

* `$ roslaunch baxter_gazebo baxter_world.launch`

* open a new terminal and run: 

> `$ rosrun baxter_tools enable_robot.py -e`

> `$ rosrun baxter_interface joint_trajectory_action_server.py`

* open another terminal and run: 

> `$ roslaunch baxter_moveit_config baxter_grippers.launch`

## Documentation:

Documentation of some useful packages and classes: 

Package baxter_interface - http://docs.ros.org/hydro/api/baxter_interface/html/baxter_interface-module.html

moveit_commander.move_group.MoveGroupCommander Class Reference - http://docs.ros.org/jade/api/moveit_commander/html/classmoveit__commander_1_1move__group_1_1MoveGroupCommander.html

moveit_python.planning_scene_interface.PlanningSceneInterface Class Reference -
http://docs.ros.org/jade/api/moveit_python/html/classmoveit__python_1_1planning__scene__interface_1_1PlanningSceneInterface.html

std_msgs Msg/Srv Documentation - http://docs.ros.org/melodic/api/std_msgs/html/index-msg.htm

## Plugins: 

Plugins interface: https://moveit.ros.org/documentation/plugins/
