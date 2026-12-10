---
layout: default
title: unity-physics-backends - NVIDIA PhysX 5 Physics Backend for Unity 6
description: "PhysX 5 physics backend for Unity 6.6: replaces the built-in PhysX 4 under Rigidbody, ArticulationBody and Collider. UPM package for Linux and Windows."
---

## unity-physics-backends

Native physics backends for Unity's GameObject physics, built on the Physics Backend Plugin API (`IUnityPhysicsBackendSystem`, Unity 6.6+). `Rigidbody`, `ArticulationBody`, and `Collider` stay as they are; only the engine underneath changes. The included `PhysX 5` backend replaces Unity's built-in PhysX 4 with NVIDIA PhysX 5.6.1.

- Repository: [lge-ros2/unity-physics-backends](https://github.com/lge-ros2/unity-physics-backends)
- Releases: [github.com/lge-ros2/unity-physics-backends/releases](https://github.com/lge-ros2/unity-physics-backends/releases)
- Current version: 0.3.0 (package `com.lge-ros2.physics-backend.physx5`)
- License: MIT

### Key Features

- PhysX 5.6.1 (CPU) behind the standard Unity physics API: rigid bodies, colliders (primitives, convex/triangle meshes, heightfields), joints, articulations with drives, scene queries, and collision/trigger events
- Unity 6000.6.3f1 or newer; Linux and Windows x86_64, editor and Standalone player
- Editor installer that copies the native library into the project on first load
- `Tools/Physics Backend` menu to switch between `PhysX 4 (Built-in)` and `PhysX 5`, log backend info, reinstall the native plugin, and restart the editor
- Player builds follow the selection in `ProjectSettings/DynamicsManager.asset`; `-physicsBackend physx4|physx5` overrides it for a batch build
- Side channel (`PhysX5Native`) for PhysX features the Unity physics API does not forward: `FindObject`, `ShareCollisionGroup`, and solver residual queries
- Diagnostics through environment variables such as `PHYSX5_BACKEND_TRACE=1` and `PHYSX_BACKEND_THREADS`

### Install

Add to `Packages/manifest.json`:

```json
"com.lge-ros2.physics-backend.physx5": "https://github.com/lge-ros2/unity-physics-backends.git?path=/packages/com.lge-ros2.physics-backend.physx5#upm/v0.3.0"
```

On first load the editor installer copies the native libraries into `Assets/Plugins/PhysX5Backend/` (`linux/` and `windows/`) and logs a warning asking for an editor restart. Restart the editor once so the library is loaded; until then Unity falls back to the null backend and nothing is simulated. Add `Assets/Plugins/PhysX5Backend/` to your `.gitignore`.

A batch build on a fresh clone has no editor start before it, so run `-executeMethod Lge.PhysicsBackend.PhysX5.Editor.NativePluginInstaller.Reinstall` first.

### Usage

1. Select the backend with `Tools/Physics Backend/PhysX 5`, or in `Project Settings > Physics > GameObject SDK`.
2. Restart the editor; the backend is selected at startup.
3. Check at runtime whether PhysX 5 is running:

```csharp
using Lge.PhysicsBackend.PhysX5;

if (!PhysicsBackendInfo.IsActive) {
    Debug.LogWarning("PhysX 5 backend is not active");
}
// Physics.GetCurrentIntegrationInfo().isFallback is true when the selected backend failed to load.
```

To switch back to Unity's PhysX 4, choose `Tools/Physics Backend/PhysX 4 (Built-in)` and restart.

### Use in CLOiSim

[CLOiSim](../cloisim/) uses PhysX 5 through this package as its default physics engine, with Unity's built-in PhysX 4 still selectable. CLOiSim uses `PhysX5Native.ShareCollisionGroup` to keep separate articulation islands of one model from colliding with each other. This is on the `develop` branch and comes in the next release after 5.4.4. Convex collision hulls for CLOiSim's dynamic models come from [unity-vhacd](../unity-vhacd/), and SDF worlds are parsed by [sdformat-sharp](../sdformat-sharp/).

### Limitations

- Unity does not forward `Physics.IgnoreCollision` pairs to custom backends. Links of one articulation never collide with each other, and `PhysX5Native.ShareCollisionGroup` extends that to another articulation; `IgnoreCollision` between other colliders has no effect. The layer collision matrix works.
- Wheel-type joints (1-DOF `SphericalJoint`) report continuous positions that accumulate past ±π instead of wrapping.
- PhysX 5 has patch friction only and no adaptive force: other `frictionType` values and `enableAdaptiveForce` are ignored.
- The simulation thread pool is capped at 8 workers.
- Not implemented yet: accumulated force/torque getters, contact modification callbacks, mesh cooking parameters.
- The Windows library is built and released by CI but has not been run in a Windows editor yet.

[← Back to home](../)
