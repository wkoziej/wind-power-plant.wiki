ROS service for retrieving information about gondola direction
>    rosrun wind_power_plant gondola_direction.py
    rosservice call /wind_power_plant/gondola_direction 

TODO: transform quaternion into radians  

ROS service for turning gondola 

>    rosrun wind_power_plant turn_gondola_server.py  &
    rosservice call /wind_power_plant/turn_gondola "{yawInRadians: 11.0}" 

TODO: calibrate simulation: radians to effort? 