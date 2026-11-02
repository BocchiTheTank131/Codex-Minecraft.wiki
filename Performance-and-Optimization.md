# Performance and optimization

Render distance, simulation distance and scene geometry affect different costs. More visible forest, water or detailed buildings can cost more than an equally large sparse scene. There is no fixed VRAM requirement per render-distance setting and no universal FPS target.

## Tune for your scene

Start from render distance 8 and simulation distance 8, the source defaults. Lower render distance to reduce retained terrain and GPU submissions. Lower simulation distance to reduce active gameplay work. Streaming quality controls worker activity, while LOD, occlusion and effect settings target different rendering costs. Weather Off bypasses precipitation work; a frame limit or VSync can reduce unnecessary rendering load.

Generation and mesh workers, cached density fields, compatible greedy meshing, packed/indexed terrain, shared GPU pages and deferred cleanup reduce repeated work. Their gains depend on scene and hardware. Soft budgets do not guarantee a strict maximum frame time: driver calls and indivisible operations can exceed them.

## Read measurements correctly

The engine optimization report records its hardware, versions, settings and workloads. Treat those results as historical evidence for the recorded builds, not fresh measurements of the current candidate. This documentation pass did not launch benchmarks or certify integrated-GPU performance.

When comparing changes, hold seed, camera, lighting, settings and resident geometry constant. Record warmup, movement, recovery and teleport phases; report frame-time percentiles, process memory and GPU resource accounting separately. Working-set RAM is not VRAM, and allocated buffer capacity differs from used vertex/index bytes. Retained caches can keep RAM high after travel without proving a leak.

Large-coordinate float precision remains a limitation. No arbitrary safe-coordinate guarantee or completed double-precision migration is claimed.

## Related pages

[Settings](Settings) · [Rendering System](Rendering-System) · [Chunk Streaming](Chunk-Streaming) · [Known Limitations](Known-Limitations)

## Sources

[docs/ENGINE_OPTIMIZATION_VALIDATION_v2.18.1.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/ENGINE_OPTIMIZATION_VALIDATION_v2.18.1.md) · [src/WorldStreaming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldStreaming.cpp) · [include/Settings.h](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/include/Settings.h)
