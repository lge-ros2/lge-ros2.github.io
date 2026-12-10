---
layout: default
title: cloisim_ros - ROS 2 Device Packages for CLOiSim
description: "cloisim_ros: ROS 2 Jazzy and Humble packages that connect the CLOiSim simulator to ROS 2 with camera, LiDAR, IMU, GPS sensors and Docker."
---

## cloisim_ros

ROS 2 simulation device packages that connect the [CLOiSim](../cloisim/) simulator with ROS 2. They bridge sensor/actuator data from the simulation to ROS 2 topics.

- Repository: [lge-ros2/cloisim_ros](https://github.com/lge-ros2/cloisim_ros)
- Supported ROS 2 distributions: [Jazzy](https://github.com/lge-ros2/cloisim_ros/tree/jazzy) and [Humble](https://github.com/lge-ros2/cloisim_ros/tree/humble), one branch per distribution. Foxy and Dashing branches also exist.
- CLOiSim releases: [github.com/lge-ros2/cloisim/releases](https://github.com/lge-ros2/cloisim/releases)

### Key Features

- Support for camera, multi-camera, RealSense, LiDAR, IMU, GPS, contact, and range sensors, plus joint control, micom, and world plugins
- Multi-robot / single-robot modes (multi-robot mode is recommended)
- Docker container support
- DDS: CycloneDDS recommended, FastRTPS shared memory experimentally supported
- colcon-based test suite

### Getting Started

```bash
mkdir -p ~/cloisim_ws/src && cd ~/cloisim_ws/src
git clone --recursive https://github.com/lge-ros2/cloisim_ros.git -b jazzy
rosdep install -y -r -q --from-paths . --ignore-src --rosdistro jazzy
cd ~/cloisim_ws
colcon build --symlink-install --packages-up-to cloisim_ros_bringup

# Multi-robot mode
ros2 launch cloisim_ros_bringup bringup_launch.py

# Single-robot mode
ros2 launch cloisim_ros_bringup bringup_launch.py single_mode:=True
```

If the CLOiSim server is not on localhost, set `CLOISIM_BRIDGE_IP` (and `CLOISIM_SERVICE_PORT`, default 8080) first.

### Docker

```bash
docker build -t cloisim_ros .
docker run -it --rm --net=host -e ROS_DOMAIN_ID=$ROS_DOMAIN_ID cloisim_ros
```

See the [cloisim_ros README](https://github.com/lge-ros2/cloisim_ros#readme) for more details.

### RViz plugin

[cloisim_rviz_plugin](https://github.com/lge-ros2/cloisim_rviz_plugin) is a ROS 2 RViz plugin package for CLOiSim operator panels. It currently provides one panel, `cloisim_rviz_plugin::JogControlPanel`, a Qt5 joint command panel.

- Reads joint limits from `/robot_description` and current positions from `/joint_states`
- Sets target joint values with numeric fields or sliders and publishes one-shot `control_msgs/msg/JointJog` commands to `/joint_command`
- Can generate a simple time-based move sequence from the current state to the target state
- Shows an Interactive Marker drag handle per joint in the 3D viewport (ring for revolute/continuous, arrow for prismatic); add an `InteractiveMarkers` display with update topic `/jog_control_markers/update`

```bash
# In a ROS 2 workspace that contains the package
source /opt/ros/$ROS_DISTRO/setup.bash
colcon build --packages-select cloisim_rviz_plugin
source install/setup.bash
rviz2   # Panels menu -> add JogControlPanel from cloisim_rviz_plugin
```

- Repository: [lge-ros2/cloisim_rviz_plugin](https://github.com/lge-ros2/cloisim_rviz_plugin)

[← Back to home](../)
