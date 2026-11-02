# Biomes Directory

> Exhaustive encyclopedia of all 35 confirmed biomes selected by climate and geography.

## Overview

Voxel Frontier features **35 distinct biomes**, synthesized from temperature and humidity fields, elevation cooling, and continental masks.

![Diverse Biome Contact](https://raw.githubusercontent.com/BocchiTheTank131/Codex-Minecraft/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/images/generator-v23/mixed-forest.png)

*A mixed forest transition with varying canopy styles and ground foliage.*

## Master Biome Registry Table

All 35 registry entries are listed below. Descriptive groups are reading aids, not exclusive temperature bands. Spacing is a world-space tree-candidate denominator, not a probability; decoration settings are generation parameters, not guaranteed ground coverage. Dry/frozen flags are biome metadata; local climate and altitude also affect weather.

| ID | Biome Name | Descriptive group | Surface Block | Soil Block | Tree Style | Spacing | Decoration setting | Dry | Frozen | Hostiles |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | **PLAINS** | Temperate | Grass | Dirt | Oak | 211 | 18% | No | No | Yes |
| 1 | **FOREST** | Temperate | Grass | Dirt | Oak | 43 | 17% | No | No | Yes |
| 2 | **DESERT** | Hot | Sand | Sandstone | None | 0 | 5% | Yes | No | Yes |
| 3 | **MOUNTAINS** | Temperate | Stone | Stone | Spruce | 191 | 5% | No | No | Yes |
| 4 | **SNOWY PLAINS** | Frozen | Snow Block | Dirt | None | 0 | 2% | No | Yes | Yes |
| 5 | **MEADOW** | Temperate | Grass | Dirt | Oak | 307 | 38% | No | No | Yes |
| 6 | **SNOWY SLOPES** | Frozen | Snow Block | Stone | Spruce | 251 | 0% | No | Yes | Yes |
| 7 | **STONY PEAKS** | Temperate | Stone | Stone | None | 0 | 0% | No | No | Yes |
| 8 | **SNOWY PEAKS** | Frozen | Snow Block | Stone | None | 0 | 0% | No | Yes | Yes |
| 9 | **BIRCH FOREST** | Temperate | Grass | Dirt | Birch | 41 | 18% | No | No | Yes |
| 10 | **BEACH** | Aquatic/Special | Sand | Sand | None | 0 | 0% | No | No | Yes |
| 11 | **OCEAN** | Aquatic/Special | Sand | Gravel | None | 0 | 0% | No | No | Yes |
| 12 | **ICE SPIKES** | Frozen | Snow Block | Dirt | None | 0 | 0% | No | Yes | Yes |
| 13 | **SNOWY TAIGA** | Frozen | Snow Block | Dirt | Spruce | 37 | 4% | No | Yes | Yes |
| 14 | **FROZEN OCEAN** | Frozen | Gravel | Stone | None | 0 | 0% | No | Yes | Yes |
| 15 | **FROZEN RIVER** | Frozen | Gravel | Clay | None | 0 | 0% | No | Yes | Yes |
| 16 | **SNOWY BEACH** | Frozen | Snow Block | Sand | None | 0 | 0% | No | Yes | Yes |
| 17 | **TAIGA** | Cold | Grass | Dirt | Spruce | 37 | 27% | No | No | Yes |
| 18 | **OLD GROWTH TAIGA** | Cold | Podzol | Dirt | Giant Spruce | 83 | 32% | No | No | Yes |
| 19 | **COLD OCEAN** | Cold | Gravel | Stone | None | 0 | 0% | No | No | Yes |
| 20 | **STONY SHORE** | Cold | Stone | Gravel | None | 0 | 0% | No | No | Yes |
| 21 | **DARK FOREST** | Temperate | Grass | Dirt | Dark Oak | 53 | 24% | No | No | Yes |
| 22 | **FLOWER FOREST** | Temperate | Grass | Dirt | Oak | 73 | 55% | No | No | Yes |
| 23 | **WINDSWEPT HILLS** | Temperate | Coarse Dirt | Stone | Oak | 223 | 7% | No | No | Yes |
| 24 | **JUNGLE** | Warm | Grass | Dirt | Jungle | 73 | 48% | No | No | Yes |
| 25 | **SPARSE JUNGLE** | Warm | Grass | Dirt | Jungle | 157 | 26% | No | No | Yes |
| 26 | **SWAMP** | Warm | Mud | Clay | Oak | 97 | 32% | No | No | Yes |
| 27 | **SAVANNA** | Hot | Grass | Coarse Dirt | Acacia | 137 | 14% | Yes | No | Yes |
| 28 | **SAVANNA PLATEAU** | Hot | Coarse Dirt | Dirt | Acacia | 109 | 8% | Yes | No | Yes |
| 29 | **DESERT HILLS** | Hot | Sand | Sandstone | None | 0 | 3% | Yes | No | Yes |
| 30 | **BADLANDS** | Hot | Terracotta Orange | Terracotta | None | 0 | 4% | Yes | No | Yes |
| 31 | **WOODED BADLANDS** | Hot | Coarse Dirt | Terracotta | Oak | 127 | 5% | Yes | No | Yes |
| 32 | **MUSHROOM FIELDS** | Aquatic/Special | Mycelium | Dirt | Giant Mushroom | 67 | 30% | No | No | No |
| 33 | **WARM OCEAN** | Aquatic/Special | Sand | Sandstone | None | 0 | 0% | No | No | Yes |
| 34 | **RIVER** | Aquatic/Special | Clay | Gravel | None | 0 | 0% | No | No | Yes |

## Descriptive group Breakdowns

### 1. Frozen Zone
* **Snowy Plains**: Flat plains blanketed in snow layers with sparse vegetation. Water freezes into Ice.
* **Ice Spikes**: Dramatic Packed Ice spires ascending up to 30 blocks above the tundra.
* **Snowy Taiga**: Dense spruce woodland covered in snow layers; home to passive sheep and rabbits.
* **Frozen Ocean & River**: Ocean and river surfaces capped with thick Ice sheets and floating icebergs.
* **Snowy Beach & Slopes**: Sloping snow-covered gravel coastlines and sub-alpine mountain skirts.

### 2. Cold Zone
* **Taiga**: Evergreen Spruce forests with Ferns, Sweet Berry bushes, and rocky boulders.
* **Old Growth Taiga**: Giant 2x2 Spruce trees with thick Podzol forest floors.
* **Cold Ocean**: Deep dark waters with gravel ocean beds.
* **Stony Shore**: Rugged, cliffside coasts where stone directly abuts the ocean.

### 3. Temperate Zone
* **Plains**: Expansive grasslands ideal for settlement; primary site for village generation.
* **Forest & Birch Forest**: Traditional Oak and Birch woodlands providing abundant timber.
* **Dark Forest**: High-density Dark Oak canopies blocking sunlight, with giant red/brown mushrooms.
* **Flower Forest**: Vibrantly decorated landscapes featuring high densities of wild flowers.
* **Meadow**: Mountain meadows decorated with dandelions, wild roses, and lone oak trees.
* **Mountains & Windswept Hills**: Rugged stone peaks and cliff overhangs exposing iron and coal veins.

### 4. Warm Zone
* **Jungle & Sparse Jungle**: Giant Jungle trees with climbable Vines, Cocoa Pods, and Bamboo groves.
* **Swamp**: Shallow stagnant water pools, Lily Pads, Clay deposits, and dark murky water.
* **Savanna & Savanna Plateau**: Dry grassland with Acacia umbrella trees; does not receive rain.

### 5. Hot Zone
* **Desert & Desert Hills**: Rolling Sand dunes, Sandstone formations, Dead Bushes, and Cacti.
* **Badlands & Wooded Badlands**: Striated Terracotta canyons in red, orange, yellow, and white bands.

### 6. Special & Marine Biomes
* **Mushroom Fields**: Extremely rare offshore islands with Mycelium turf and giant mushrooms. **Natural hostile billboard mobs cannot spawn here**.
* **River & Ocean**: Downhill flowing drainage networks and vast oceanic basins.

## Related Pages

- [Climate System](Climate-System)
- [World Generation](World-Generation)
- [Structures](Structures)

← [World Seeds](World-Seeds) • [Wiki Home](Home) • [Climate System](Climate-System) →



## Sources and scope

[src/Biome.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Biome.cpp) · [src/WorldGeography.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldGeography.cpp) · [include/GeneratorVersion.h](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/include/GeneratorVersion.h).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
