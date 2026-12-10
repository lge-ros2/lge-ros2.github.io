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

[← Back to home](../)
