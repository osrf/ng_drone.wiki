This wiki offers a common entry point for multiple related projects that are improving open source software for use with small drones (aka UAVs).

* **ROS 2 integration with PX4**: We are integrating ROS 2 messages and transports more closely with PX4 for the purpose of enabling more flexible and abstract communications between autopilot and companion computer.
  * Resources:
    * [Message API for drones](http://www.ros.org/reps/rep-0147.html)
    * [ROS2 Serial Transport](https://github.com/osrf/ros2_serial_example)
* **SITL simulation**: We are improving the completeness and usability of Gazebo-based simulation of drones for the purpose of testing and training.
  * Resources:
    * [Try out the SITL simulation](https://github.com/osrf/px4sitl)
    * [Docker images](https://github.com/osrf/drone_demo)
    * [Worlds for testing](https://github.com/osrf/uav_testing)
      * Yosemite [Fly Through Video](https://youtu.be/FZIaZjFNcpk), [Drone Video](https://youtu.be/_fUMe5bQzVE)
      * McMillan [Fly Through Video](https://youtu.be/cSlXUe8Hvfs)
      * Sand Island [Fly Through Video](https://youtu.be/0Q9_3K4_wqw)
* **ArduPilot Lua Scripting**: We are adding support in ArduPilot for Lua scripts to be run on the flight controller. These scripts can be provided by the user without recompiling the firmware and allows for easy addition of new features and behavior.
  * Resources:
    * [Documentation on trying the scripting features.](https://github.com/ArduPilot/ardupilot/tree/master/libraries/AP_Scripting)
* **Universal Controller Vehicle Interface:**
This node will translate from the ROS-M (ROS 2.0) universal controller services messaging to/from MavLink.  Currently has basic teleoperation and status enabled.
  * Resources:
    * [Code]: )https://github.com/neyaMavlinkViS/mavlinkViS)