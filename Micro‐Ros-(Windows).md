following https://github.com/micro-ROS/micro_ros_platformio
# Install
* install Platform-IO extension for VS-Code
* install docker following https://docs.docker.com/desktop/setup/install/windows-install/ (we recommend the default setting ("WSL 2 backend, x86_64"))

test docker setup
```
 sudo docker run hello-world
```

# run
* first start docker container with micro-ROS agent:
```
docker run -it --rm -p 8888:8888/udp microros/micro-ros-agent:jazzy udp4 --port 8888 -v6
```
* then connect the Teensy to your PC via ethernet
* In Windows settings -> network and internet -> Ethernet -> Select the network the Teensy is connected to. Change IP settings to manual:
** IP address: 192.168.1.113
** Subnet mask: 255.255.255.0

* ros commands for testing:
```
ros2 topic pub /teensy_hub/subscribe_topic std_msgs/msg/Int32 "{data: 10}"
```
```
ros2 topic echo /teensy_hub/servo_pos_set
```

* center position of servos
```
ros2 topic pub /teensy_hub/servo_pos soro_msgs/msg/ServoCommands "{servo_micros: [1500, 1500, 1500, 1500, 1500, 1500, 1500, 15000, 1500, 1500, 1500, 1500]}"
```

* some othher ervo valuues. Not intended for use with robot.
```
ros2 topic pub /teensy_hub/servo_pos soro_msgs/msg/ServoCommands "{servo_micros: [15100, 15200, 15300, 15400, 15500, 15600, 15700, 15800, 15900, 15100, 15110, 15120]}"
```

* simple circular-like trajectory
```
ros2 run traj_publisher_example servo_talker
```

### troubleshooting:
## Fix ERROR:colcon.colcon_cmake.task.cmake.build:Could not find a shell extension for the command environment Failed <<< ament_cmake_python [0.02s, exited with code 1]
* clean everything:
```
pio run --target clean
rm -rf .pio/libdeps/
rm -rf ~/.micro_ros_dev
```

* update extensions
```
sudo apt update
sudo apt install python3-colcon-common-extensions python3-pip
pip3 install -U setuptools
```

* Force-rebuild micro-ROS dev deps
```
cd .pio/libdeps/teensy41_eth/micro_ros_platformio
rm -rf build/ install/ log/
pio run
```