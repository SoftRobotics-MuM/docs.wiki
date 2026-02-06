## Install python 3.10
* ```py install 3.10```
## Get and set path of python executable
* ```py -3.10 -c "import sys; print(sys.executable)"```
* Set this path in the Matlab ROS Toolbox Preferences, then recreate python environment
## Build custom messages
In Matlab run
* ```ros2genmsg("C:\path\to\custom_ros_msgs\custom")```

assuming folder structure

custom

->soro_msgs

-->msg

--->ServoCommands.msg


