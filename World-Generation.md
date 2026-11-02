# World Generation & Dimensions

> Procedural terrain synthesis, multi-noise elevation, and height limits.

## Overview

Voxel Frontier's terrain is synthesized through a multi-octave procedural noise pipeline. Rather than generating simple 2D heightmaps, the engine calculates 3D density lattices combined with macro-continentalness, erosion, temperature, and humidity fields.

![Panorama of Generator V23 Landscape](https://raw.githubusercontent.com/BocchiTheTank131/Codex-Minecraft/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/images/generator-v23/123456789-panorama-v23.png)

*Historical Generator V23 desert gameplay capture; not a biome-distribution map.*

## World Height & Vertical Dimensions

The world vertical coordinate span encompasses **384 blocks**, configured as follows:

```text
       Y = 319 ── Maximum Player Construction Ceiling
                  ▲
                  │  Mountain Summits & High Ridges (Windswept Hills, Snowy Peaks)
                  │  Player building extends freely to this ceiling
                  ▼
       Y = 256 ── Natural World Generation Cap (Smooth Peak Compression)
                  ▲
                  │  Surface Forests, Plains, Deserts, and Hilltops
                  │  Natural vegetation and structures are bounded at Y=256
                  ▼
       Y = 64  ── Sea Level (Oceans, Beaches, Rivers, Swamps)
                  ▲
                  │  Upper Subterranean Stone: Granite, Diorite, Andesite, Iron, Coal
                  │  Surface ravines and natural cave entrances
                  ▼
       Y = 0   ── Deepslate Transition Zone
                  ▲
                  │  Deep Caves, Regional Aquifers, Lava Pools, Ancient Ruins
                  │  Deepslate ores (Deepslate Diamond and Gold)
                  ▼
       Y = -64 ── Bedrock Floor (Indestructible World Boundary)
```

## Multi-Noise Generation Pipeline

The procedural engine derives each column and voxel through layered mathematical stages:
1. **Continentalness**: Macro-scale noise determining broad continental landmasses, shelf shorelines, and connected ocean basins.
2. **Erosion**: Governs regional terrain roughness and relief, differentiating flat plains from jagged mountainous ridges.
3. **Peaks & Ridges**: Modulates mountain crests and valley floors, creating natural alpine passes without floating islands.
4. **3D Density Carving**: Samples 3D noise lattices to carve overhangs, cliff roofs, hollow bluffs, and connected cave passages.
5. **Aquifers**: Evaluates subterranean water tables. Caves below the aquifer level fill with water or deep lava, while upper caverns remain dry.
6. **Biome Synthesis**: Evaluates normalized temperature, humidity, and elevation cooling to place surface materials and flora.

## Related Pages

- [Generator Versions](Generator-Versions)
- [Biomes Directory](Biomes)
- [Caves & Underground](Caves-and-Underground)

← [Troubleshooting](Troubleshooting) • [Wiki Home](Home) • [Generator Versions](Generator-Versions) →



## Sources and scope

[src/Biome.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Biome.cpp) · [src/WorldGeography.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldGeography.cpp) · [include/GeneratorVersion.h](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/include/GeneratorVersion.h).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
