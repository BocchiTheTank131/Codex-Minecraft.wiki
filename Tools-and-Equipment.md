# Tools and equipment

Tool tiers, durability and the physical-defense rules.

## Tool statistics

These are item-definition values. Harvest tier and tool kind determine suitable mining use; damage is before armor and other combat modifiers. Durability is a wear budget, not a guarantee of that many kills or blocks.

| Item | Kind | Tier | Durability | Damage | Cooldown (s) |
|---|---|---|---|---|---|
| Ancient Explorer Tool | Pickaxe | 3 | 1024 | 5 | 0.58 |
| Diamond Axe | Axe | 4 | 1561 | 12 | 0.85 |
| Diamond Hoe | Hoe | 5 | 1561 | 1 | 0.42 |
| Diamond Pickaxe | Pickaxe | 4 | 1561 | 7.5 | 0.58 |
| Diamond Shovel | Shovel | 4 | 1561 | 6 | 0.48 |
| Diamond Sword | Sword | 4 | 1561 | 7 | 0.625 |
| Gold Axe | Axe | 1 | 33 | 6 | 0.85 |
| Gold Hoe | Hoe | 4 | 33 | 1 | 0.42 |
| Gold Pickaxe | Pickaxe | 1 | 33 | 3.75 | 0.58 |
| Gold Shovel | Shovel | 1 | 33 | 3 | 0.48 |
| Gold Sword | Sword | 1 | 33 | 4 | 0.625 |
| Iron Axe | Axe | 3 | 251 | 10 | 0.85 |
| Iron Hoe | Hoe | 3 | 251 | 1 | 0.42 |
| Iron Pickaxe | Pickaxe | 3 | 251 | 6.25 | 0.58 |
| Iron Shovel | Shovel | 3 | 251 | 5 | 0.48 |
| Iron Sword | Sword | 3 | 251 | 6 | 0.625 |
| Shears | Shears | 0 | 238 | 1 | 0.42 |
| Stone Axe | Axe | 2 | 132 | 8 | 0.85 |
| Stone Hoe | Hoe | 2 | 132 | 1 | 0.42 |
| Stone Pickaxe | Pickaxe | 2 | 132 | 5 | 0.58 |
| Stone Shovel | Shovel | 2 | 132 | 4 | 0.48 |
| Stone Sword | Sword | 2 | 132 | 5 | 0.625 |
| Wood Axe | Axe | 1 | 60 | 6 | 0.85 |
| Wood Hoe | Hoe | 1 | 60 | 1 | 0.42 |
| Wood Pickaxe | Pickaxe | 1 | 60 | 3.75 | 0.58 |
| Wood Shovel | Shovel | 1 | 60 | 3 | 0.48 |
| Wood Sword | Sword | 1 | 60 | 4 | 0.625 |

## Armor and shields

Armor has damage-dependent effectiveness. For incoming physical damage `D` and armor points `A`:

```text
effective = clamp(max(0.2 * A, A - 0.5 * D), 0, 20)
remaining damage = D * (1 - 0.04 * effective)
wear per equipped armor piece = max(1, floor(D / 4))
```

Complete Leather/Gold/Iron/Diamond sets supply 7/11/15/20 points. Reduction is capped at 80%; these are not fixed 28/44/60/80-percent reductions for every hit. Environmental damage does not use this physical-defense path.

Equip a Shield in the offhand. Hold right mouse with a sword or an empty main hand to block qualifying frontal melee, arrows and explosions; primary item interactions retain priority. Blocking slows movement by 35%. Rear attacks and environmental damage bypass the shield. A blocked hit wears the shield by `max(1, ceil(D))`; exhausted equipment breaks. See [Combat](Combat).

| Armor or shield | Durability |
|---|---|
| Leather Helmet | 55 |
| Leather Chestplate | 80 |
| Leather Leggings | 75 |
| Leather Boots | 65 |
| Gold Helmet | 77 |
| Gold Chestplate | 112 |
| Gold Leggings | 105 |
| Gold Boots | 91 |
| Iron Helmet | 165 |
| Iron Chestplate | 240 |
| Iron Leggings | 225 |
| Iron Boots | 195 |
| Diamond Helmet | 363 |
| Diamond Chestplate | 528 |
| Diamond Leggings | 495 |
| Diamond Boots | 429 |
| Shield | 336 |


## Related pages

[Combat](Combat) · [Crafting](Crafting) · [Blocks and Items](Blocks-and-Items)


## Sources and scope

[src/Definitions.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Definitions.cpp) · [src/Survival.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Survival.cpp) · [src/Farming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Farming.cpp) · [src/Equipment.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Equipment.cpp) · [src/Player.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Player.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
