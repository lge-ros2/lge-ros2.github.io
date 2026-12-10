---
layout: default
title: sdformat-sharp - SDFormat (SDF) Parser for C# and Unity
description: "SDFormat-Sharp: pure C# port of libsdformat for parsing SDF robot and world files in Unity and .NET. No native dependencies. Used by CLOiSim."
---

## sdformat-sharp

A pure C# port of [libsdformat](https://github.com/gazebosim/sdformat), the SDF (Simulation Description Format) parser and DOM library used by [Gazebo](https://gazebosim.org). It lets Unity and .NET projects load, inspect, modify, and build SDF robot and world descriptions without native dependencies.

- Repository: [lge-ros2/sdformat-sharp](https://github.com/lge-ros2/sdformat-sharp)
- Tags: [github.com/lge-ros2/sdformat-sharp/tags](https://github.com/lge-ros2/sdformat-sharp/tags)
- Current version: 16.0.1 (package `com.lge-ros2.sdformat`, SDF 1.12 DOM)
- License: Apache-2.0

### Key Features

- Full SDF DOM: `Root`, `World`, `Model`, `Link`, `Joint`, `Visual`, `Collision`, `Sensor`, `Light`, `Frame`, `Actor`, and more
- Geometry types: `Box`, `Sphere`, `Cylinder`, `Capsule`, `Cone`, `Ellipsoid`, `Plane`, `Mesh`, `Heightmap`, `Polyline`
- Sensor types: Camera, IMU, Lidar, ForceTorque, GPS/NavSat, Altimeter, Air Pressure, Air Speed, Magnetometer, and more
- XML parsing with `System.Xml.Linq`; no native dependencies
- Self-contained math types: `Vector3d`, `Quaterniond`, `Pose3d`, `Color`, `Angle`, `Inertial`
- Round trip: load from file or string, modify the DOM, write back with `ToElement()`
- Structured errors (`SdfError`) with error code, message, file path, and line number
- Unity 2022.3 or newer; the repository also builds with .NET 8.0

### Install

Add to `Packages/manifest.json`:

```json
"com.lge-ros2.sdformat": "https://github.com/lge-ros2/sdformat-sharp.git?path=com.lge-ros2.sdformat"
```

The package includes two samples, `Parse World` and `Build Model`.

### Usage

```csharp
using SDFormat;

var root = new Root();
var errors = root.Load("my_robot.sdf");
foreach (var error in errors)
    Console.WriteLine(error);

for (int i = 0; i < root.WorldCount; i++)
{
    var world = root.WorldByIndex(i)!;
    for (int j = 0; j < world.ModelCount; j++)
    {
        var model = world.ModelByIndex(j)!;
        Console.WriteLine($"Model: {model.Name}, Links: {model.LinkCount}");
    }
}
```

A standalone model can be loaded with `root.LoadSdfString(...)` and read through `root.StandaloneModel`.

### Use in CLOiSim

[CLOiSim](../cloisim/) uses this package as its SDF parser: world and model files are parsed into this DOM and then converted into Unity components (visuals, colliders, joints, sensors, plugins). Colliders of dynamic models are decomposed with [unity-vhacd](../unity-vhacd/) and simulated on the [PhysX 5 backend](../unity-physics-backends/) (both on the `develop` branch, coming in the next release after 5.4.4).

[← Back to home](../)
