# Terrain & Geography

> Mountains, valleys, downhill river drainage, and coastlines.

## Geographical Features

Voxel Frontier's geography is engineered to produce coherent, natural landforms suitable for exploration and construction.

![Coastline and Cliff Geography](https://raw.githubusercontent.com/BocchiTheTank131/Codex-Minecraft/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/images/generator-v23/coast.png)

*A natural coastal boundary with rock cliffs and ocean shelf in Generator V23.*

## Downhill River Drainage Networks

Introduced in **Generator V18** and refined in **V22/V23**:
* Rivers do not use simple flat mathematical slices; they form interconnected downhill drainage networks.
* **Headwaters & Tributaries**: Rivers begin as narrow brooks in highland valleys, expanding as tributaries join into wider main channels.
* **Sloping Water Surfaces**: River water elevations adapt to local terrain height, cascading gradually toward sea level (Y=64).
* **Lake Basins**: Rivers occasionally broaden into inland lakes and connect to open oceans.

## Mountain Systems & Relief

* **Connected Mountain Envelopes**: Alpine ranges form contiguous mountain chains rather than isolated floating lobes.
* **Foothills & Basins**: Steep jagged summits transition smoothly into rolling foothills, meadows, and river basins.
* **Canyon Bluffs & Overhangs**: 3D noise density creates dramatic cliff overhangs and cave entrances.

## Related Pages

- [World Generation](World-Generation)
- [Biomes Directory](Biomes)
- [Caves & Underground](Caves-and-Underground)

← [Climate System](Climate-System) • [Wiki Home](Home) • [Structures](Structures) →



## Sources and scope

[src/Biome.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Biome.cpp) · [src/WorldGeography.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldGeography.cpp) · [include/GeneratorVersion.h](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/include/GeneratorVersion.h).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
