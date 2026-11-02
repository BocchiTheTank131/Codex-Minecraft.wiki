# Farming & Agriculture

> Crops, farmland irrigation, growth rates, and composting.

## Agriculture Overview

Farming provides a renewable supply of food, seeds, and crafting materials. Voxel Frontier features **seven distinct crop varieties**.

## Tilling, Hydration & Growth Rules

### 1. Farmland Tilling
* Right-click Dirt or Grass with any Hoe to convert it to **Farmland**.
* Farmland remains dry unless hydrated by adjacent water.
* Farmland trampled by falling entities reverts to Dirt, uprooting any planted crop.

### 2. Hydration Mechanics
* Farmland is hydrated if water (source or flowing) exists within **4 blocks horizontally** on the same Y level or 1 block above.
* **Rainfall Hydration**: During rain, all sky-exposed farmland hydrates automatically!
* **Growth Speed Multiplier**: Wet hydrated farmland grants a **1.4× growth speed boost** (40% faster development compared to dry soil).

### 3. Light & Simulation Requirements
* Crops require a minimum block light or sky light level of **9 or higher** to grow.
* Crops grow through **4 stages (0, 1, 2, and 3)**. Stage 3 represents full maturity.
* Standard crop stage target time is **28 to 40 seconds** under active simulation.
* **Loaded Terrain Only**: Crops simulate only within active simulation distance. Unloaded chunks experience zero offline growth.

## Crop Varieties & Harvest Yields

| Crop | Seed / Planting Material | Mature Harvest Yield | Immature Drops | Special Characteristics |
|---|---|---|---|---|
| **Wheat** | Seeds | 1–2 Wheat + 2–3 Seeds | 1 Seed | Core ingredient for Bread; animal breeding. |
| **Carrot** | Carrot | 2–4 Carrots | 1 Carrot | High saturation vegetable; breeds pigs. |
| **Potato** | Potato | 2–4 Potatoes | 1 Potato | Smelts into high-value Baked Potatoes. |
| **Beetroot** | Beetroot Seeds | 1–2 Beetroot + 2 Seeds | 1 Beetroot Seed | Crafts Beetroot Soup. |
| **Pumpkin** | Pumpkin Seeds | 1 Pumpkin block (adjacent) | 1 Seed (stem) | Stem remains intact; pumpkin grows on adjacent dirt/grass. |
| **Melon** | Melon Seeds | 1 Melon block (adjacent) | 1 Seed (stem) | Breaking melon block yields 3–5 Melon Slices. |
| **Sweet Berries** | Sweet Berries | 2–3 Berries (ripe bush) | 1 Berry | Berry bushes slow movement and inflict minor thorns damage. |

## Composting & Bone Meal

* **Crafting Composter**: 7 Planks in a U-shape in the Crafting Table.
* **Composting Produce**: Right-click the composter with excess seeds, leaves, flowers, or crops to raise its internal compost level (5 visual stages).
* **Bone Meal**: Reaching the final stage produces **Bone Meal**. Right-clicking crops with Bone Meal instantly advances them by 1–2 growth stages.

## Related Pages

- [Survival Mechanics](Survival-Mechanics)
- [Animal Husbandry](Animal-Husbandry)
- [Logic & Automation](Logic-and-Automation)

← [Survival Mechanics](Survival-Mechanics) • [Wiki Home](Home) • [Animal Husbandry](Animal-Husbandry) →



## Sources and scope

[src/Definitions.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Definitions.cpp) · [src/Survival.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Survival.cpp) · [src/Farming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Farming.cpp) · [src/Equipment.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Equipment.cpp) · [src/Player.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Player.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
