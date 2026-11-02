# Mobs

Livestock, village NPCs and the four original billboard hostiles.


## Billboard hostiles

The four *Bocchi the Rock!* inspired mobs use 1.75-block-tall camera-facing sprites. Each base definition has **20 HP, wander speed 1.5, chase speed 4.5, melee damage 2 and a one-second attack cooldown**. Detection is 16 blocks except Kita's 35. Behavior overrides such as arrows and lunges must be distinguished from these base fields.

| Mob | Role | What to watch for |
|---|---|---|
| HitoriGotoh | Explosive chase | Starts a 1.5-second fuse within three blocks with visibility; the fuse decays when retreating. Detonation is separate from ordinary death. |
| KitaIkuyo | Melee chase | Longer detection range and pursuit of remembered player positions. |
| NijikaIjichi | Ranged attack | Maintains distance and fires arrows; shared arrows deal three physical damage before defense. |
| RyoYamada | Wall-climb/lunge | Can climb and lunge; vertical terrain is not a reliable barrier. |

Natural billboard spawning checks effective sky/block light and a hostile cap of 18. Existing mobs do not simply burn away at sunrise. The livestock `releaseDrops` routine does **not** assign gunpowder, gold, bones or emeralds to these four characters; do not plan a resource farm around such drops.

## Other entities

Natural Cow/Pig/Sheep/Chicken health is 10/8/8/4. Villagers have 20 HP; ordinary Pillager setup uses 14. Summoned and special structure/encounter creation can use different initialization, so these values are not a universal promise for every spawned instance.

Villagers trade and follow loaded-area routines. Their v2.20.1 dedicated model and animation polish is an unpublished candidate, separate from the v2.20.0 release. See [Villages](Villages). Creature movement and decisions remain bounded by simulation and local navigation.


## Related pages

[Animal Husbandry](Animal-Husbandry) · [Combat](Combat) · [Villages](Villages)


## Sources and scope

[src/Definitions.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Definitions.cpp) · [src/Survival.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Survival.cpp) · [src/Farming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Farming.cpp) · [src/Equipment.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Equipment.cpp) · [src/Player.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Player.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
