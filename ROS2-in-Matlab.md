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
## Basic Matlab code for ROS2 interaction
```
clear;
setenv("ROS_DOMAIN_ID", "72"); % set domain id

% create node
node = ros2node("/name_of_the_node");
topicName = "/topic/name";

% subscribe
sub = ros2subscriber(node, topicName, "Reliability", "besteffort");
```

