# Survival Mechanics & Nutrition

> Health, hunger, saturation, damage systems, and personal respawn.

## Health & Damage Systems

The player maintains a maximum of **20 Health Points (10 hearts)**.

```text
Health: [ ♥ ♥ ♥ ♥ ♥ ♥ ♥ ♥ ♥ ♥ ] (20 HP)
Hunger: [ 🍗 🍗 🍗 🍗 🍗 🍗 🍗 🍗 🍗 🍗 ] (20 Points) + Hidden Saturation Buffer
```

### Damage Types
* **Physical Combat**: Direct melee hits from hostiles or projectile arrow strikes. Mitigated by worn armor and blocked by shields.
* **Fall Damage**: Incurred when falling more than 3.0 blocks (`Damage = Fall Distance - 3.0`). Reduced or negated by landing in water.
* **Drowning**: Remaining submerged depletes air; when air runs out, the drowning damage path applies. Resurface before the air meter empties.
* **Suffocation**: Being encased inside solid blocks inflicts 1.0 damage per second.
* **Lava & Fire**: Submersion in lava applies a refreshable 5.0-second burn inflicting 1.0 damage per second. Water immediately extinguishes active burning.

## Hunger & Saturation

The hunger bar consists of **20 Hunger Points (10 drumsticks)** backed by an invisible **Saturation Buffer**.

### Exhaustion Mechanics
* Actions (sprinting, jumping, swimming, mining blocks, taking damage) generate exhaustion points.
* Every **4.0 exhaustion points** consumes 1.0 point of saturation.
* Once saturation reaches 0.0, exhaustion depletes visible hunger drumsticks.

### Healing & Starvation Rates
* **Rapid Healing (Hunger >= 18)**: When hunger is at 18 or higher, health regenerates by **1.0 HP every 4.0 seconds**, consuming 3.0 exhaustion points.
* **Starvation (Hunger = 0)**: When hunger reaches zero, the player takes **1.0 starvation damage every 4.0 seconds** through the starvation damage path; there is no documented Normal-difficulty one-HP floor.

## Nutrition & Food Reference Table

| Food | Hunger points | Saturation | Returned container |
|---|---|---|---|
| Bread | 5 | 6 | None |
| Raw Meat | 3 | 1.8 | None |
| Raw Beef | 3 | 1.8 | None |
| Raw Pork | 3 | 1.8 | None |
| Cooked Beef | 7 | 11.2 | None |
| Cooked Pork | 7 | 11.2 | None |
| Apple | 4 | 2.4 | None |
| Raw Mutton | 3 | 1.8 | None |
| Cooked Mutton | 7 | 9.6 | None |
| Carrot | 3 | 3.6 | None |
| Potato | 1 | 0.6 | None |
| Baked Potato | 5 | 6 | None |
| Beetroot | 1 | 1.2 | None |
| Melon Slice | 2 | 1.2 | None |
| Sweet Berries | 2 | 1 | None |
| Milk Bucket | 2 | 0 | Bucket |
| Raw Chicken | 2 | 1.2 | None |
| Cooked Chicken | 6 | 7.2 | None |
| Beetroot Soup | 6 | 7.2 | Bowl |
| Mushroom Stew | 6 | 7.2 | Bowl |
| Pumpkin Pie | 8 | 4.8 | None |
| Cookie | 2 | 0.4 | None |
| Vegetable Stew | 8 | 10 | Bowl |

Food does not directly restore HP; sufficient hunger enables regeneration.

## Sleeping & Respawn Points

* Right-clicking a placed **Bed** at night skips time directly to dawn (second 100 of the 1,200s cycle) and records your personal respawn coordinate.
* Upon death, the engine searches a 48-block radius around the bed for clear, solid footing. If the bed is destroyed or obstructed, the player respawns at the world origin.
* A **2.0-second spawn protection** prevents immediate combat deaths upon respawn.

## Related Pages

- [Farming & Agriculture](Farming)
- [Combat & Defense](Combat)
- [Mobs Encyclopedia](Mobs)

← [Adventure Journal](Adventure-Journal) • [Wiki Home](Home) • [Farming](Farming) →



## Sources and scope

[src/Definitions.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Definitions.cpp) · [src/Survival.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Survival.cpp) · [src/Farming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Farming.cpp) · [src/Equipment.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Equipment.cpp) · [src/Player.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Player.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
