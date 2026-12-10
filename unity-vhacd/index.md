---
layout: default
title: unity-vhacd - V-HACD 4.1 Convex Decomposition for Unity
description: "V-HACD 4.1 convex decomposition for Unity 6 as a UPM package: thread-safe API, convex mesh colliders, on-disk cache. Linux and Windows x86_64."
---

## unity-vhacd

Approximate convex decomposition for Unity with [V-HACD 4.1](https://github.com/kmammou/v-hacd), packaged as a UPM package. It splits a concave triangle mesh into convex hulls that can be used as convex mesh colliders for collision of dynamic bodies.

- Repository: [lge-ros2/unity-vhacd](https://github.com/lge-ros2/unity-vhacd)
- Releases: [github.com/lge-ros2/unity-vhacd/releases](https://github.com/lge-ros2/unity-vhacd/releases)
- Current version: 0.1.2 (package `com.lge-ros2.vhacd`)
- License: MIT (V-HACD is BSD-3-Clause)

### Key Features

- V-HACD 4.1 wrapped by a small C library (`lge_vhacd`) with a flat C ABI, called from C# through P/Invoke
- Does not touch `UnityEngine.Mesh`, so it can run on any thread
- `Vhacd.Decompose` returns the convex hulls of a mesh: thread safe, cancellable, never throws (empty array on failure)
- `Vhacd.TryGetConvexity` reports how close a mesh is to convex (mesh volume / convex hull volume), so already-convex meshes can skip decomposition
- `VhacdCache` stores results on disk; the cache key covers the mesh, the parameters, and the V-HACD version
- Linux and Windows x86_64, editor and Standalone player, Unity 6000.6 or newer
- The library is named `lge_vhacd` so it can coexist with `com.unity.robotics.vhacd` during a migration

### Install

Add to `Packages/manifest.json`:

```json
"com.lge-ros2.vhacd": "https://github.com/lge-ros2/unity-vhacd.git?path=/packages/com.lge-ros2.vhacd#upm/v0.1.2"
```

The prebuilt libraries are not committed to `main`. A `v*` tag makes CI build them and add them to a commit tagged `upm/v*`, which is what the URL above points to.

### Usage

```csharp
using Lge.Vhacd;

var p = VhacdParameters.Default;
if (Vhacd.TryGetConvexity(vertices, triangles, out var ratio)) {
    // near 1 means the mesh is already convex (skip decomposition)
}
HullData[] hulls = Vhacd.Decompose(vertices, triangles, p);   // thread safe, empty array on failure

var cache = new VhacdCache(cacheDirectory);
var key = VhacdCache.ComputeKey(vertices, triangles, p);
if (!cache.TryLoad(key, out hulls)) {
    hulls = Vhacd.Decompose(vertices, triangles, p);
    cache.Store(key, hulls);
}
```

Different decompositions can run in parallel. With `asyncACD` on, V-HACD starts 8 worker threads per call, so more than a few parallel calls oversubscribe the CPU.

### Use in CLOiSim

[CLOiSim](../cloisim/) builds the convex collision hulls of dynamic models with this package and keeps the decompositions in a disk cache. Behavior is tuned through environment variables: `CLOISIM_VHACD_JOBS` (concurrent decompositions), `CLOISIM_VHACD_RESOLUTION` (default `100000`), `CLOISIM_VHACD_MAX_HULLS` (default `32`), `CLOISIM_VHACD_CACHE` (set `0` to disable the cache), and `CLOISIM_VHACD_CACHE_DIR`. This is on the `develop` branch and comes in the next release after 5.4.4. The resulting colliders run on the [PhysX 5 backend](../unity-physics-backends/), and the models come from SDF files parsed by [sdformat-sharp](../sdformat-sharp/).

[← Back to home](../)
