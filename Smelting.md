# Smelting and fuel

Exact furnace conversions and fuel values from the item registry.

## Furnace operation

A furnace has input, fuel and output slots. Each completed smelt takes five seconds of active processing. Processing pauses outside active simulation; output space and compatible fuel are required. Food restores hunger and saturation, not direct HP.

## Registered conversions

| Input | Output | Time (s) |
|---|---|---|
| Sand | Glass | 5 |
| Log | Charcoal | 5 |
| Coal Ore | Coal | 5 |
| Iron Ore | Iron Ingot | 5 |
| Gold Ore | Gold Ingot | 5 |
| Copper Ore | Copper Ingot | 5 |
| Raw Meat | Cooked Beef | 5 |
| Raw Beef | Cooked Beef | 5 |
| Raw Pork | Cooked Pork | 5 |
| Cobblestone | Stone | 5 |
| Clay | Terracotta | 5 |
| Birch Log | Charcoal | 5 |
| Raw Mutton | Cooked Mutton | 5 |
| Clay Ball | Brick | 5 |
| Spruce Log | Charcoal | 5 |
| Jungle Log | Charcoal | 5 |
| Acacia Log | Charcoal | 5 |
| Dark Oak Log | Charcoal | 5 |
| Deepslate Coal Ore | Coal | 5 |
| Deepslate Iron Ore | Iron Ingot | 5 |
| Deepslate Copper Ore | Copper Ingot | 5 |
| Deepslate Gold Ore | Gold Ingot | 5 |
| Deepslate Diamond Ore | Diamond | 5 |
| Potato | Baked Potato | 5 |
| Raw Chicken | Cooked Chicken | 5 |

## Registered fuels

Theoretical output assumes all burn time is used with continuous valid input.

| Fuel | Burn seconds | Theoretical smelts |
|---|---|---|
| Coal | 40 | 8 |
| Charcoal | 40 | 8 |
| Coal Block | 400 | 80 |
| Spruce Log | 6 | 1.2 |
| Spruce Planks | 6 | 1.2 |
| Jungle Log | 6 | 1.2 |
| Jungle Planks | 6 | 1.2 |
| Acacia Log | 6 | 1.2 |
| Acacia Planks | 6 | 1.2 |
| Dark Oak Log | 6 | 1.2 |
| Dark Oak Planks | 6 | 1.2 |


## Related pages

[Crafting](Crafting) · [Blocks and Items](Blocks-and-Items) · [Survival Mechanics](Survival-Mechanics)


## Sources and scope

[src/Definitions.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Definitions.cpp) · [src/Survival.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Survival.cpp) · [src/Farming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Farming.cpp) · [src/Equipment.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Equipment.cpp) · [src/Player.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Player.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
