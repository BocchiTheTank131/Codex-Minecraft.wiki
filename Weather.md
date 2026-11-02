# Dynamic Weather & Atmosphere

> Precipitation, storms, lightning rods, acoustics, and snow accumulation.

## Atmospheric Weather Cycles (v2.10.0)

Weather transitions naturally between three primary atmospheric states:
* **Clear**: Lasts 240 to 720 seconds (4 to 12 minutes).
* **Rain**: Lasts 120 to 300 seconds (2 to 5 minutes). Sky darkens; rain falls in temperate and cold biomes.
* **Thunderstorm**: Lasts 60 to 180 seconds (1 to 3 minutes). Dark skies allow hostile mob spawning in daytime; violent lightning strikes.

## Climate & Environmental Interaction

* **Biome Specificity**: Deserts, Savannas, and Badlands remain dry during storms; cold biomes experience snowfall.
* **Snow Accumulation**: In freezing biomes, snowfall accumulates physical snow layers up to **8 layers (1 full block)** high.
* **Farmland Hydration**: Rain automatically hydrates all sky-exposed farmland, boosting crop growth by **1.4×**.

## Lightning & Protection

* **Lightning Damage**: Unobstructed lightning strikes inflict 5.0 damage to nearby exposed entities and ignite temporary non-spreading fires.
* **Lightning Rod**: Crafted from 3 Copper Ingots vertically in a Crafting Table. Searches for an eligible rod within **32 blocks** when routing a strike; this is not a general promise of immunity to all storm hazards.
* **Acoustic Sound Delay**: Thunder audio propagates at real-world acoustic speed:
  $$\text{Delay (Seconds)} = \frac{\text{Distance (Blocks)}}{343}$$
  Strikes nearby produce crisp cracks; distant strikes produce rumbling delayed thunder.

## Related Pages

- [Climate System](Climate-System)
- [Farming & Agriculture](Farming)
- [Settings](Settings)

← [Maps and Waypoints](Maps-and-Waypoints) • [Wiki Home](Home) • [Inventory and QoL](Inventory-and-QoL) →



## Sources and scope

[src/Weather.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Weather.cpp) · [src/WeatherRenderer.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WeatherRenderer.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
