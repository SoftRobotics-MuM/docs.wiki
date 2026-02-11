# Intro / Current State
The ros-hub repo is used for ros interfacing with the UR10e rigid robot (and eventually the soft robot as well).

The repo has the required libraries to run the real-time control, assuming the other steps for universal robot setup in this wiki have already been completed. It also contains the required packages to run the qualysis bridge to communicate with the motion capture data over ROS2. This is from HippoCampusRobotics (https://github.com/HippoCampusRobotics/qualisys_bridge) and any required dependencies for it should be included in the ros-hub repo.

The current functionality involves real-time control with MoveIt! servo, where one ROS2 node publishes a real-time trajectory (cartesian coordinates) and another ROS2 node subscribes to it and applies a velocity with a P-controller to move the UR10e end-effector to this position. As of writing this, it does a simple circular path motion.

# Setup
## Clone ros-hub repo
Create a workspace folder (e.g. 'ros2_ws') and clone the ros-hub repo:  
```bash
git clone https://github.com/SoftRobotics-MuM/ros-hub.git .
```

Useful install for managing/debugging controllers for rigid robot, allowing you to see which controllers are active/inactive, etc.:  
```bash
sudo apt install ros-jazzy-ros2controlcli
```

# Run Real-Time Control
After building your workspace with the ros-hub resources and sourcing as needed, follow these steps:

## Start the physical robot or run URSim
Ensure firewall is turned off for now (required): 
```bash
sudo ufw disable
```  

### If running on physical robot:
1. Turn on teach pendant, wait for startup, turn on the robot and release brakes  
2. Run UR driver: 
```bash
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur10e robot_ip:=192.168.57.101 launch_rviz:=true
```  

### If running on URSim
1. Run URSim: 
```bash
ros2 run ur_client_library start_ursim.sh -m ur10e
```  
2. Run UR driver: 
```bash
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur10e robot_ip:=192.168.56.101 launch_rviz:=true
``` 
 

## Launch the System
* Ensure the robot is in remote operation mode.
* In your ROS2 workspace, run the following: 
```bash
ros2 launch system_bringup live_control.launch.py
```  

After some loading, the robot should be to a position similar to the home position, and eventually start moving.

* In order for the qualysis connection to work with this launch file, ensure that you follow the instructions in the readme on the qualysis bridge repo: https://github.com/HippoCampusRobotics/qualisys_bridge

### How the Launch File Works
The launch file initially moves the robot to a home position with a ROS2 node, and also runs the qualysis bridge. Following this, it launches MoveIt! servo, and switches from the default scaled_joint_trajectory_controller to forward_position_controller which is required for servo to control the velocity of the joints in real time (__note: scaled_joint_trajectory_controller is used to move the robot to the home position over the "/scaled_joint_trajectory_controller/joint_trajectory" topic__. After the  controller is successfully switched, the launch file switches the command type to type 1. This tells the MoveIt Servo node to change how it interprets incoming control messages as TWIST commands (cartesian jogging) rather than joint positioning. Finally, it launches the controller and publisher nodes needed to run the real time motion:
* real_time_control.py
* real_time_publisher.py


