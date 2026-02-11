# 🤖 Intro / Current State
The ros-hub repo is used for ros interfacing with the UR10e rigid robot (and eventually the soft robot as well).

The repo has the required libraries to run the real-time control, assuming the other steps for universal robot setup in this wiki have already been completed. It also contains the required packages to run the qualysis bridge to communicate with the motion capture data over ROS2. This is from HippoCampusRobotics (https://github.com/HippoCampusRobotics/qualisys_bridge) and any required dependencies for it should be included in the ros-hub repo.

The current functionality involves real-time control with MoveIt! servo, where one ROS2 node publishes a real-time trajectory (cartesian coordinates) and another ROS2 node subscribes to it and applies a velocity with a P-controller to move the UR10e end-effector to this position. As of writing this, it does a simple circular path motion.

# 📂 Clone Repo/Initial Setup
## Clone ros-hub repo
Create a workspace folder (e.g. 'ros2_ws') and clone the ros-hub repo:  
```bash
git clone https://github.com/SoftRobotics-MuM/ros-hub.git .
```

Install for managing/debugging controllers for rigid robot:  
```bash
sudo apt install ros-jazzy-ros2controlcli
```

# ✅ Running the System
After building your workspace with the ros-hub resources and sourcing as needed, follow these steps:  

## Start the physical robot or run URSim
Ensure firewall is turned off for now (required): 
```bash
sudo ufw disable 
```

### Run on physical robot:
1. Turn on teach pendant, wait for startup, turn on the robot and release brakes  
2. Run UR driver: 
```bash
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur10e robot_ip:=192.168.57.101 launch_rviz:=true  
```

### Run on URSim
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

# 🧩 How the Launch File Works
The launch file follows a well-defined sequence to move the robot, set up the required controllers, and switch to real-time control using MoveIt! Servo. The steps are as follows:

1. **Move the Robot to Home Position:**  
   The launch file begins by moving the robot to a predefined home position using a ROS2 node, **move_to_home.py**.

2. **Run the Qualisys Bridge:**  
   The Qualisys Bridge launch file is launched to facilitate motion capture data communication with ROS2. Be sure to configure the `qualysis_bridge/config/bridge.yaml` according to the instructions on https://github.com/HippoCampusRobotics/qualisys_bridge.

3. **Launch MoveIt! Servo:**  
   After the robot is at the home position, the launch file proceeds to launch MoveIt! Servo, which enables real-time control of the robot for Cartesian movement.

4. **Switch Controllers:**  
   The controller is switched from the `scaled_joint_trajectory_controller` to the `forward_position_controller`. This change is necessary for MoveIt! Servo to control the robot joints' velocity in real time.
   
   - **Note:** The **`scaled_joint_trajectory_controller`** is used initially to move the robot to the home position via the `"/scaled_joint_trajectory_controller/joint_trajectory"` topic.

5. **Switch Command Type:**  
   Once the controller switch is successful, the launch file updates the Servo command type to 1. This action tells the MoveIt! Servo node to interpret incoming control messages as TWIST commands (Cartesian jogging) instead of joint positioning commands.

6.  **Launch Controller and Publisher Nodes:**  
Finally, with the required setup complete, the following controller nodes are launched to handle real-time motion control:
* `real_time_control.py`
* `real_time_publisher.py`

# 🚩 Past Issues worth exploring
1. **MoveIt! Servo ignoring published movement commands**
When launching MoveIt! Servo and running commands with nodes, it was noticed that the robot would not always respond to commands and would remain stationary despite correct setup procedure being followed. Issue was determined to be that MoveIt! was waiting for an update on robot state before enabling Servo, posting the following message:
```bash
Waiting to receive robot state update.
```
A simple fix is to manually move the robot prior to switching it to remote, allowing MoveIt! to get a robot state update and enable Servo. This works well but is tedious, so it is worth exploring the following resource to see if a quicker and robust alternative is possible: https://github.com/moveit/moveit2/issues/3040