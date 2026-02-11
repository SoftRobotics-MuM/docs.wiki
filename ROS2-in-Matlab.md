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
%% ROS 2 Subscriber for Teensy Hub
clear;
% Explicitly set the Domain ID
setenv("ROS_DOMAIN_ID", "72");

%% publisher
node_pub = ros2node("/teensy_hub/servo_pos");
servo_cmd_pub = ros2publisher(node_pub,"/teensy_hub/servo_pos","soro_msgs/ServoCommands");

%% subscriber
node_sub = ros2node("/matlab_servo_cmd_sub");
servo_cmd_sub = ros2subscriber(node_sub,"/teensy_hub/servo_pos",@servo_cmd_sub_callback);

%% publish
while true 
    servo_cmd_msg = ros2message(servo_cmd_pub);
    servo_cmd_msg.servo_micros = uint16(ones(12,1)*15000);
    send(servo_cmd_pub,servo_cmd_msg);

    pause(0.1);
end

function servo_cmd_sub_callback(message)
    % Process the received message (example: display the servo positions)
    disp("Servo micros: ");
    disp((message.servo_micros).');
end
```

