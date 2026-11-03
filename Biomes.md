# Biomes Directory

> Exhaustive encyclopedia of all 35 confirmed biomes selected by climate and geography.

## Overview

Voxel Frontier features **35 distinct biomes**, synthesized from temperature and humidity fields, elevation cooling, and continental masks.

![Diverse Biome Contact](https://raw.githubusercontent.com/BocchiTheTank131/Codex-Minecraft/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/images/generator-v23/mixed-forest.png)

*A mixed forest transition with varying canopy styles and ground foliage.*

## Master Biome Registry Table

All 35 registry entries are listed below. Descriptive groups are reading aids, not exclusive temperature bands. Spacing is a world-space tree-candidate denominator, not a probability; decoration settings are generation parameters, not guaranteed ground coverage. Dry/frozen flags are biome metadata; local climate and altitude also affect weather.

### Surface and vegetation

| ID / biome | Surface | Soil | Trees / spacing | Decoration |
|---|---|---|---|---|
|  0 / **PLAINS** | Grass | Dirt | Oak / 211 | 18% |
|  1 / **FOREST** | Grass | Dirt | Oak / 43 | 17% |
|  2 / **DESERT** | Sand | Sandstone | None / 0 | 5% |
|  3 / **MOUNTAINS** | Stone | Stone | Spruce / 191 | 5% |
|  4 / **SNOWY PLAINS** | Snow Block | Dirt | None / 0 | 2% |
|  5 / **MEADOW** | Grass | Dirt | Oak / 307 | 38% |
|  6 / **SNOWY SLOPES** | Snow Block | Stone | Spruce / 251 | 0% |
|  7 / **STONY PEAKS** | Stone | Stone | None / 0 | 0% |
|  8 / **SNOWY PEAKS** | Snow Block | Stone | None / 0 | 0% |
|  9 / **BIRCH FOREST** | Grass | Dirt | Birch / 41 | 18% |
|  10 / **BEACH** | Sand | Sand | None / 0 | 0% |
|  11 / **OCEAN** | Sand | Gravel | None / 0 | 0% |
|  12 / **ICE SPIKES** | Snow Block | Dirt | None / 0 | 0% |
|  13 / **SNOWY TAIGA** | Snow Block | Dirt | Spruce / 37 | 4% |
|  14 / **FROZEN OCEAN** | Gravel | Stone | None / 0 | 0% |
|  15 / **FROZEN RIVER** | Gravel | Clay | None / 0 | 0% |
|  16 / **SNOWY BEACH** | Snow Block | Sand | None / 0 | 0% |
|  17 / **TAIGA** | Grass | Dirt | Spruce / 37 | 27% |
|  18 / **OLD GROWTH TAIGA** | Podzol | Dirt | Giant Spruce / 83 | 32% |
|  19 / **COLD OCEAN** | Gravel | Stone | None / 0 | 0% |
|  20 / **STONY SHORE** | Stone | Gravel | None / 0 | 0% |
|  21 / **DARK FOREST** | Grass | Dirt | Dark Oak / 53 | 24% |
|  22 / **FLOWER FOREST** | Grass | Dirt | Oak / 73 | 55% |
|  23 / **WINDSWEPT HILLS** | Coarse Dirt | Stone | Oak / 223 | 7% |
|  24 / **JUNGLE** | Grass | Dirt | Jungle / 73 | 48% |
|  25 / **SPARSE JUNGLE** | Grass | Dirt | Jungle / 157 | 26% |
|  26 / **SWAMP** | Mud | Clay | Oak / 97 | 32% |
|  27 / **SAVANNA** | Grass | Coarse Dirt | Acacia / 137 | 14% |
|  28 / **SAVANNA PLATEAU** | Coarse Dirt | Dirt | Acacia / 109 | 8% |
|  29 / **DESERT HILLS** | Sand | Sandstone | None / 0 | 3% |
|  30 / **BADLANDS** | Terracotta Orange | Terracotta | None / 0 | 4% |
|  31 / **WOODED BADLANDS** | Coarse Dirt | Terracotta | Oak / 127 | 5% |
|  32 / **MUSHROOM FIELDS** | Mycelium | Dirt | Giant Mushroom / 67 | 30% |
|  33 / **WARM OCEAN** | Sand | Sandstone | None / 0 | 0% |
|  34 / **RIVER** | Clay | Gravel | None / 0 | 0% |

### Climate and spawning flags

These are registry flags, not exhaustive rules for every weather or encounter source.

| ID / biome | Dry | Frozen | Natural hostiles |
|---|---|---|---|
|  0 / **PLAINS** | No | No | Yes  |
|  1 / **FOREST** | No | No | Yes  |
|  2 / **DESERT** | Yes | No | Yes  |
|  3 / **MOUNTAINS** | No | No | Yes  |
|  4 / **SNOWY PLAINS** | No | Yes | Yes  |
|  5 / **MEADOW** | No | No | Yes  |
|  6 / **SNOWY SLOPES** | No | Yes | Yes  |
|  7 / **STONY PEAKS** | No | No | Yes  |
|  8 / **SNOWY PEAKS** | No | Yes | Yes  |
|  9 / **BIRCH FOREST** | No | No | Yes  |
|  10 / **BEACH** | No | No | Yes  |
|  11 / **OCEAN** | No | No | Yes  |
|  12 / **ICE SPIKES** | No | Yes | Yes  |
|  13 / **SNOWY TAIGA** | No | Yes | Yes  |
|  14 / **FROZEN OCEAN** | No | Yes | Yes  |
|  15 / **FROZEN RIVER** | No | Yes | Yes  |
|  16 / **SNOWY BEACH** | No | Yes | Yes  |
|  17 / **TAIGA** | No | No | Yes  |
|  18 / **OLD GROWTH TAIGA** | No | No | Yes  |
|  19 / **COLD OCEAN** | No | No | Yes  |
|  20 / **STONY SHORE** | No | No | Yes  |
|  21 / **DARK FOREST** | No | No | Yes  |
|  22 / **FLOWER FOREST** | No | No | Yes  |
|  23 / **WINDSWEPT HILLS** | No | No | Yes  |
|  24 / **JUNGLE** | No | No | Yes  |
|  25 / **SPARSE JUNGLE** | No | No | Yes  |
|  26 / **SWAMP** | No | No | Yes  |
|  27 / **SAVANNA** | Yes | No | Yes  |
|  28 / **SAVANNA PLATEAU** | Yes | No | Yes  |
|  29 / **DESERT HILLS** | Yes | No | Yes  |
|  30 / **BADLANDS** | Yes | No | Yes  |
|  31 / **WOODED BADLANDS** | Yes | No | Yes  |
|  32 / **MUSHROOM FIELDS** | No | No | No  |
|  33 / **WARM OCEAN** | No | No | Yes  |
|  34 / **RIVER** | No | No | Yes  |

## Exploring biome families

Snowy plains, slopes, peaks and taiga provide frozen variants; altitude can make a cold mountain rise above warmer surroundings. Forest families use different tree styles, soils and decoration settings. Deserts and badlands emphasize sand/sandstone or terracotta, while jungles add bamboo and vines. Swamps and shores are selected with geography and elevation as well as climate.

Use the registry table for exact surface/soil and dry/frozen flags. Decoration settings are not exact vegetation coverage, and tree spacing is a candidate denominator. Neither implies a fixed probability of villages, ores or animal species. Rabbits and cocoa pods are not registered gameplay content in this build.

Mushroom Fields disable ordinary natural-hostile eligibility in their biome metadata. That is not a promise that no hostile can ever enter, be summoned or be created by a separately scripted encounter.

## Related Pages

- [Climate System](Climate-System)
- [World Generation](World-Generation)
- [Structures](Structures)

← [World Seeds](World-Seeds) • [Wiki Home](Home) • [Climate System](Climate-System) →

## Sources and scope

[src/Biome.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Biome.cpp) · [src/WorldGeography.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldGeography.cpp) · [include/GeneratorVersion.h](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/include/GeneratorVersion.h).
