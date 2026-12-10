---
layout: default
title: CLOiSim - Unity 6 Multi-Robot Simulator for ROS 2
description: "CLOiSim: Unity 6 multi-robot simulator for ROS 2 with NVIDIA PhysX 5, SDFormat/SDF worlds, LiDAR, camera, depth, IMU, GPS sensors."
---

## CLOiSim

A high-performance, multi-robot simulator built on Unity 6. It parses [SDFormat (SDF)](http://sdformat.org/) files to automatically construct 3D environments and robots, and integrates with ROS 2 for simulation-based robot development.

- Repository: [lge-ros2/cloisim](https://github.com/lge-ros2/cloisim)
- Releases: [github.com/lge-ros2/cloisim/releases](https://github.com/lge-ros2/cloisim/releases) (latest release: 5.4.4)
- ROS 2 integration package: [lge-ros2/cloisim_ros](https://github.com/lge-ros2/cloisim_ros)
- Supported ROS 2 distributions: Humble, Jazzy (via cloisim_ros)

### Key Features

- SDF parsing with [sdformat-sharp](../sdformat-sharp/) ([repo](https://github.com/lge-ros2/sdformat-sharp)) and automatic mapping of SDF elements to Unity Visual/Collision/Physics (ArticulationBody) components
- Sensor support: 2D/3D LiDAR (Unified Ray Tracing, including pattern-based Livox), color/multi/segmentation camera, depth camera (Depth, RealSense IR, VCSEL; rasterization), IMU, GPS, sonar, IR, contact
- Physics: NVIDIA PhysX 5 as the default engine through [unity-physics-backends](../unity-physics-backends/) ([repo](https://github.com/lge-ros2/unity-physics-backends)) (PhysX 5.6.1), with Unity's built-in PhysX 4 selectable and the Temporal Gauss Seidel (TGS) solver. *On the `develop` branch; coming in the next release after 5.4.4.*
- Collision hulls: convex decomposition with V-HACD 4.1 via [unity-vhacd](../unity-vhacd/) ([repo](https://github.com/lge-ros2/unity-vhacd)) and a disk cache. *On the `develop` branch; coming in the next release after 5.4.4.*
- Plugin architecture (LaserPlugin, CameraPlugin, MicomPlugin, etc.)
- World elements such as actors, lights, heightmaps, and roads
- WebSocket control interface (port 8080 by default)
- Headless mode on Linux

### Requirements

- Ubuntu 24.04 LTS (required on Linux from 5.4.0) or Windows 10+
- Vulkan-capable GPU (NVIDIA RTX 20-series recommended)
- Building from source: Unity 6.6 editor (6000.6.12f1 on `develop`, 6000.6.5f1 for the 5.4.4 release)

### Getting Started

Download a release binary or build from source.

```bash
# Set environment variables
export CLOISIM_FILES_PATH=/path/to/sample_resources/media
export CLOISIM_MODEL_PATH=/path/to/sample_resources/models
export CLOISIM_WORLD_PATH=/path/to/sample_resources/worlds

# Run
./run.sh cloisim.world

# Headless mode (Linux only)
./run.sh --headless --world cloisim.world
```

See the [CLOiSim README](https://github.com/lge-ros2/cloisim#readme) and the [Build Guide](https://github.com/lge-ros2/cloisim/wiki/Build-Guide) for detailed installation and usage instructions.

### ROS 2 Integration

CLOiSim integrates with ROS 2 through the [cloisim_ros](https://github.com/lge-ros2/cloisim_ros) package.

```bash
git clone --recursive https://github.com/lge-ros2/cloisim_ros.git -b jazzy
rosdep install --from-paths src --ignore-src -r -y
colcon build
ros2 launch cloisim_ros_bringup bringup_launch.py
```

[← Back to home](../)
