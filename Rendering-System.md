# Rendering system

OpenGL 3.3 rendering with packed terrain vertices, mesh reuse and baked voxel lighting.


## Vertex format

The GPU terrain vertex is 28 bytes, enforced by a static assertion:

```cpp
struct PackedTerrainVertex {
    glm::vec3 position;
    glm::vec2 uv;
    std::uint32_t material;
    std::uint32_t shade;
};
```

Position and UV retain their floating-point values. Material and shade pack finite material/tint, normal, sunlight, block-light and AO domains. This is a vertex-size reduction of about 41.7% from the historical 48-byte format; it is not a promise of the same reduction in total VRAM, which also holds indices, capacities and other resources.

## Mesh and visibility work

Hidden-face removal precedes eligible greedy face merging. Faces merge only when material, tint and lighting/AO compatibility allow it; custom and transparent shapes retain appropriate geometry. Quad indexing reduces repeated vertex data. Shared terrain pages and batched submissions reduce per-chunk resource and draw overhead. Distance, frustum, mesh bounds and configured occlusion/LOD paths limit submitted work.

AO is geometry-aware voxel corner shading baked by CPU mesh workers, **not SSAO**. The shaders still process its values per frame; it is not zero-cost rendering. Opaque and water/transparent work have different depth/blending requirements. Do not assume every glass-like block uses the same sorting path as water.

## Resource ownership

OpenGL upload, draw and cleanup calls stay on the graphics thread. Workers produce CPU geometry from immutable snapshots. Recycled buffers, deferred retirement and bounded queues reduce churn; individual driver calls can still exceed soft budgets. No universal polygon-reduction or FPS percentage is claimed.


## Related pages

[Chunk Streaming](Chunk-Streaming) · [Performance and Optimization](Performance-and-Optimization) · [Engine Architecture](Engine-Architecture)


## Sources and scope

[include/TerrainVertex.h](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/include/TerrainVertex.h) · [src/Renderer.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Renderer.cpp) · [src/WorldStreaming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldStreaming.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
