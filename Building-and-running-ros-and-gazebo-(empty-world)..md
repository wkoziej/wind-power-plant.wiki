Download repository into catkin_ws directory, build it and make. Remember about [configuring env](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) and about setting environmental variable e.g.:

`export  GAZEBO_RESOURCE_PATH=/home/<user>/catkin_ws/src/wind-power-plant:/usr/share/gazebo-7`

Then run following commands

`cd catkin_ws`

`git clone https://github.com/wkoziej/wind-power-plant.git`

`catkin_make install`

`roslaunch wind_power_plant empty_world.launch`

You now should see empty world in gazebo simulator
