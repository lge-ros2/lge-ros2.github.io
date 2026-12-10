---
layout: default
title: LGE-ROS2 - ROS 2 Robotics Simulation and Tools
description: "LGE-ROS2 open-source ROS 2 projects: CLOiSim Unity 6 multi-robot simulator with PhysX 5, cloisim_ros, cloud_bridge, SDFormat tools."
---

## Welcome to LGE-ROS2

`lge-ros2` is an open-source collection of ROS 2 robotics simulation and tooling projects, centered on the CLOiSim multi-robot simulator. You can browse all repositories on the [GitHub organization](https://github.com/lge-ros2).

### Projects

#### Simulation

**[CLOiSim](cloisim/)** — A high-performance, multi-robot simulator built on Unity 6. It parses SDFormat (SDF) files to automatically construct 3D environments and robots, and supports LiDAR, camera, depth camera, IMU, and GPS sensors. NVIDIA PhysX 5 is the default physics engine on the `develop` branch (coming in the next release).
- Repository: [lge-ros2/cloisim](https://github.com/lge-ros2/cloisim) ([releases](https://github.com/lge-ros2/cloisim/releases))

**[cloisim_ros](cloisim_ros/)** — A device package that connects the CLOiSim simulator with ROS 2. It supports camera, LiDAR, IMU, GPS, and contact/range sensors, along with multi-robot/single-robot modes and Docker execution. A companion [RViz plugin](cloisim_ros/#rviz-plugin) provides a joint jog control panel.
- Repository: [lge-ros2/cloisim_ros](https://github.com/lge-ros2/cloisim_ros)

**cloi_common_interfaces** — ROS 2 message and service definitions used by cloisim_ros: `perception_msgs` (ground truth) and `elevator_system_msgs` (elevator system). It is a submodule of cloisim_ros, and `cloisim_ros_ground_truth` and `cloisim_ros_elevator_system` depend on it.
- Repository: [lge-ros2/cloi_common_interfaces](https://github.com/lge-ros2/cloi_common_interfaces)

#### Unity packages for robotics

**[sdformat-sharp](sdformat-sharp/)** — A pure C# port of libsdformat (SDF parser and DOM), provided as a Unity package. CLOiSim uses it to parse SDF files.
- Repository: [lge-ros2/sdformat-sharp](https://github.com/lge-ros2/sdformat-sharp)

**[unity-physics-backends](unity-physics-backends/)** — Native physics backends for Unity's GameObject physics (Physics Backend Plugin API, Unity 6.6+). Provides the NVIDIA PhysX 5.6.1 backend used by CLOiSim.
- Repository: [lge-ros2/unity-physics-backends](https://github.com/lge-ros2/unity-physics-backends)

**[unity-vhacd](unity-vhacd/)** — Convex decomposition for Unity with V-HACD 4.1, packaged as a UPM package. CLOiSim uses it to build collision hulls of dynamic models.
- Repository: [lge-ros2/unity-vhacd](https://github.com/lge-ros2/unity-vhacd)

#### Networking

**[cloud_bridge](cloud_bridge/)** — A ZMQ-based bridge package that relays ROS 2 messages (topic/message/TF) between nodes on different networks. It supports remote robot communication with a `DDS(LAN) -> WAN -> DDS(LAN)` architecture.
- Repository: [lge-ros2/cloud_bridge](https://github.com/lge-ros2/cloud_bridge)

### Other repositories

| Repository | Description |
| --- | --- |
| [sample_resources](https://github.com/lge-ros2/sample_resources) | Sample SDF world/model files |
| [navigation2](https://github.com/lge-ros2/navigation2) | ROS 2 Navigation Framework and System (fork) |
| [ros2_robot_data_collector](https://github.com/lge-ros2/ros2_robot_data_collector) | A node that subscribes to robot topics and records synchronized observation data |
| [rslidar_sdk](https://github.com/lge-ros2/rslidar_sdk) | RoboSense LiDAR SDK (ROS/ROS 2) (fork) |

See the [GitHub organization page](https://github.com/lge-ros2?tab=repositories) for more repositories.

### Support or Contact

For issues or questions, please use GitHub Issues on the relevant repository.
