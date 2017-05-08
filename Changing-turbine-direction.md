There is many ways to change direction of turbine in our model. We'll choose the simplest. Acording to [this tutorial](http://gazebosim.org/tutorials?tut=ros_comm&cat=connect_ros) we can make this by command

`rosservice call /gazebo/apply_joint_effort "joint_name: 'gondola_hinge'
start_time:
  secs: 0
  nsecs: 0
duration:
  secs: 1
  nsecs: 0
effort: 1.3
"`