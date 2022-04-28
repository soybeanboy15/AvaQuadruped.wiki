# Overview
AVA is built upon ROS2 nodes across two systems communicating on the same ROS domain ID. The first system is a windows machine which generally is going to be used to compute kinematics, localization, gait cycles as well as display sensor and simulation information. The second system is the Jetson Nano onboard the AVA. For now this will be used just to interface motor drivers and gather sensor information, however if they're are advantages realized in running more robotic functions on the Jetson Nano, they can easily be implemented later on.

## Remote Machine Nodes

### **ava_control:**
This node handles states of the robot and outputs the pose of the robot as well as the position of the four end points of the legs. The states for the robot are Sleep, Start, Gait and Kinematics. The node also includes the functions to create the trajectory for each leg as well as a gait controller for timing the trajectory of each leg.

Publishers
* ava_leg_position
* ava_pose
* ava_info

Subscribers
* ava_command

### **ava_motion:**
The ava_motion node computes the inverse kinematics from the pose and leg position to find the angles for each motor within the legs. The angles are then published through the joint_states topic for use with rviz as well as the motor drives on the JetsonNano in AVA.

Publishers
* joint_states

Subscribers
* ava_leg_position
* ava_pose
* ava_info
