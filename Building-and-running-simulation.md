Download repository into catkin_ws directory, build it and make. Remember about [configuring env](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) and about setting environmental variable e.g.:

`export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:~/catkin_ws/src/wind-power-plant/src/worlds/build`

`export  GAZEBO_RESOURCE_PATH=~/catkin_ws/src/wind-power-plant:/usr/share/gazebo-7`

Then run following commands

`cd catkin_ws`

`git clone https://github.com/wkoziej/wind-power-plant.git`

`catkin_make install`

Then you can build gazebo plugin model for wind simulation and visualization

`cd wind-power-plant/src/worlds/build`

`cmake ../`

`make`

And now you can run gazebo/ros and you should see the world which you pass as argument to roslaunch - see content of src/config direcoru (e.g. windy_world.launch)

`roslaunch wind_power_plant windy_world.launch`

