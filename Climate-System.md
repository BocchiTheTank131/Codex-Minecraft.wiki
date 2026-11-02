# Climate system

Temperature, humidity and altitude shape regional biomes and their appearance.


## Selection and altitude

Macrotemperature and macrohumidity vary continuously. Geography, elevation, erosion, river/ocean masks and versioned habitat rules choose a biome. A biome cannot always be assigned one exclusive temperature band. The shared `climateRegion` helper uses thresholds 0.17, 0.34, 0.60 and 0.80 for Freezing, Cold, Temperate, Warm and Hot; **Hot is not synonymous with dry**.

The shared altitude helper computes `clamp(t - max(0, height - 86) * 0.0033, 0, 1)` for its supplied height argument. Callers and generator versions determine that argument; do not substitute a universal sea-level cooling rule across every generator.

## Weather and color

Precipitation combines local climate, biome metadata and roof exposure. Humid hot locations can receive rain while dry biomes do not. Snow and ice eligibility is not inferred from the name of a broad climate category alone.

Climate also supplies grass, foliage and water tint. Terrain caches chunk-corner colors and blends them in the mesh path. This is separate from changing stored block types or rerolling a world's generator.


## Related pages

[Biomes](Biomes) · [World Generation](World-Generation) · [Weather](Weather)


## Sources and scope

[src/Biome.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Biome.cpp) · [src/WorldGeography.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldGeography.cpp) · [include/GeneratorVersion.h](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/include/GeneratorVersion.h).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
