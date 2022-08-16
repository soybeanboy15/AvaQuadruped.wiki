# Overview
AVA is built upon ROS2 nodes across two systems communicating on the same ROS domain ID. The first system is a windows or linux machine (remote) which generally is going to be used to compute localization, path planning, for teleoperation and to display sensor and simulation information. The second system is the Jetson Nano onboard the AVA (local). This will be used as the main motion control, processing kinematics and gait cycles and interfacing motor drivers and sensors/lidar. The remote nodes are in the hq branch and the local nodes are within the main branch. Currently the nodes developed are only for kinematic motion and sensor visualization, additional features coming soon!



## Remote Machine Nodes
### **ava_teleop_joy:**
This node is used to interact with the robot with a joystick. It sends state commands to the robot such as 'Sleep', 'Gait', 'Start' and also velocity and transform commands. It subscribes to the joystick publisher from the joy ROS package which needs to also be running simultaenously.

Publishers
* ava_command

Subscribers
* joy

## Remote Machine Launch
### **hq_bringup:**
This launch file starts additional nodes from ros these include the robot_state_publisher for RVIZ implementation and the joy node for teleop control with a joystick. ava_teleop_joy needs to be launched in addition to this launch file. 

Nodes and launch files Launched
* joy-launch.py
* robot_state_publsiher
* rviz2

## Local Machine Nodes

### **ava_control:**
This node handles states of the robot and outputs the pose of the robot as well as the position of the four end points of the legs. The states for the robot are Sleep, Start, Gait and Kinematics. The node also includes the functions to create the trajectory for each leg as well as a gait controller for timing the trajectory of each leg.

Publishers
* ava_leg_position
* ava_pose
* ava_info

Subscribers
* ava_command

### **ava_motion:**
The ava_motion node computes the inverse kinematics from the pose and leg position to find the angles for each motor within the legs using the functions in the ava_kinematics folder. The angles are then published through the joint_states topic for use with rviz as well as the motor drives on the JetsonNano in AVA.

Publishers
* joint_states

Subscribers
* ava_leg_position
* ava_pose
* ava_info

### **ava_driver:**
The ava_driver node subscribes to the joint_states published from ava_motion and sends the angles to the servos through using the functions and implemention in the ava_servo.py file. The angles are sent to the drivers through a timer every 20ms.

Subscribers
* joint_states

## Local Machine Launch
### **ava_bringup:**
This launch file just starts the ava_control, ava_motion and ava_driver nodes.

