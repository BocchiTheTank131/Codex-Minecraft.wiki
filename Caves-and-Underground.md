# Caves and underground resources

For V11+ worlds, buildable Y runs from -64 through 319 and sea level is 64. Caves can also open into hills above sea level. Earlier generators use their own 0–255 range and sea level 48.

![Historical underground capture](https://raw.githubusercontent.com/BocchiTheTank131/Codex-Minecraft/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/images/generator-v23/123456789-cavern.png)

## Rock, fluids and openings

Density fields create chambers, tunnels and pillars. Versioned surface/entrance planning provides selected cave connections; not every hillside guarantees an entrance. Deep rock transitions toward Deepslate and a bedrock floor. Aquifers and underground lakes are separate from a universal rule that every cavity below sea level fills with water. The density generation path places deep lava in eligible columns below -54; later versioned lake/structure rules also affect cavities.

## Ore distribution fields

These are the shared TerrainDensity ore curves, **not promised yields**. Terrain occupancy, vein masks, exposure and version-specific placement still apply. A curve extending above the natural terrain ceiling does not create blocks above that ceiling.

| Ore field | Y minimum / peak / maximum | Curve |
|---|---|---|
| Coal | 0 / 96 / 256 | Triangle |
| Iron, low | -64 / 16 / 72 | Triangle |
| Iron, high | 80 / 232 / 320 | Triangle |
| Copper | -16 / 48 / 112 | Triangle |
| Gold, broad | -64 / -16 / 32 | Triangle |
| Gold, deep | -64 / -64 / -48 | Uniform |
| Diamond | -64 / -64 / 16 | Increases with depth |

Use [Block Reference](Block-Reference) for hardness, harvest tools and default drops. There is no registered Redstone Ore or Raw Copper item. Mining/drop logic can differ from a furnace's allowed input: a registered smelting conversion does not grant a Silk Touch mechanic.

Bring light, food and a safe exit. Mineshafts, dungeons and ancient ruins have versioned layouts and loot; Generator V24 adds relic chamber progression. Water and lava can flow from supported sources, so opening a wall may change nearby fluid cells.

## Related pages

[Structures](Structures) · [Ancient Chambers](Ancient-Chambers) · [Block Reference](Block-Reference) · [Tools and Equipment](Tools-and-Equipment)

## Sources

[src/TerrainDensity.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/TerrainDensity.cpp) · [src/WorldDensity.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldDensity.cpp) · [src/WorldDiversity.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldDiversity.cpp) · [src/UndergroundStructures.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/UndergroundStructures.cpp)
