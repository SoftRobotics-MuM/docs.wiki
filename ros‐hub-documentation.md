# Intro
The ros-hub repo is used for ros interfacing with the UR10e rigid robot (and eventually the soft robot as well).

The current functionality involves real-time control with MoveIt! servo, where one ROS2 node publishes a real-time trajectory (cartesian coordinates) and another ROS2 node subscribes to it and applies a velocity with a P-controller to move the UR10e end-effector to this position. As of writing this, it simply does a circular path motion.

# Setup
## Clone ros-hub repo
The ros-hub repo has the currently required libraries to run the real-time control, assuming the other steps for universal robot setup in this wiki have already been completed. It also contains the required packages to run the qualysis bridge to communicate with the motion capture data over ROS2. This is from HippoCampusRobotics (https://github.com/HippoCampusRobotics/qualisys_bridge) and any required dependencies for it should be included in the ros-hub repo. See later in this page how to use qualysis bridge (same instructions found on their github)

Clone the ros-hub repo: 
`https://github.com/SoftRobotics-MuM/ros-hub.git`

Optional but very useful for managing/debugging controllers for rigid robot:
`sudo apt install ros-jazzy-ros2controlcli`
_*This lets you run commands like "ros2 control list_controllers' and more._

