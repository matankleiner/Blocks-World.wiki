Gazebo is a 3D dynamic simulator with the ability to accurately and efficiently simulate robots in complex environments.

## Working with Gazebo 

Create your world with gazebo: https://www.generationrobots.com/blog/en/robotic-simulation-scenarios-with-gazebo-and-ros/#create%20a%20Gazebo%20world

Edit your world using the GUI: http://gazebosim.org/tutorials?tut=build_world&cat=build_world 

Using roslaunch to launch a world: http://gazebosim.org/tutorials?tut=ros_roslaunch 

In order to save a `.world` file use `File->Save World As`, save it as `<name>.world`. 
To open it, use the command: `$ gazebo <name>.world` 

**urdf vs sdf:**

Gazebo can run only sdf models. In order to convert urdf to sdf use the command: 

`gz sdf -p <path>/<my_urdf.urdf> <path>/<my_sdf.sdf>`

**recording the gazebo:**

http://gazebosim.org/tutorials?cat=tools_utilities&tut=logging_playback

In order to replay a log file:

* open a terminal and enter `$ roscore`

* `$ gazebo -u -p 2020-05-27T18:54:43.186000/gzserver/state.log` where state is log file name 

You can use kazam as a screen recorder - https://itsfoss.com/kazam-screen-recorder/

## Baxter Simulation 

About the Baxter simulation: https://sdk.rethinkrobotics.com/wiki/Baxter_Simulator

In order to run the simulation go through the instruction in the following link: https://sdk.rethinkrobotics.com/wiki/Simulator_Installation

This is a summary of the main needed commands: 

In a new terminal:

`$ ./baxter.sh sim` after changing directory 

`$ roslaunch baxter_gazebo baxter_world.launch`

In order to open an empty world (without Baxter in it): `$ roslaunch gazebo_ros empty_world.launch`

If you wish to open Baxter in a world you created and saved on your computer, you can do it in the folder "baxter gazebo" which contains the launch and the world file.

You need to edit the launch file with the world file of your choosing.

## Baxter Commands 

after opening a simulation using `roslaunch baxter_gazebo baxter_world.launch` open a new terminal and enter the following commands:

`$ source ~/ros_ws/devel/setup.bash`

*to enable the robot:*

`$ rosrun baxter_tools enable_robot.py -e`

*to move the hands of the robot to natural pose:*

`$ rosrun baxter_examples joint_velocity_wobbler.py`

*control baxter’s hand with the keyboard:* 

`$ rosrun baxter_examples joint_position_keyboard.py` 