# Villages & Living World

> Settlement structure, daily villager schedules, pathfinding, and shelter.

## Overview (v2.20.0)

Villages generate naturally in **Plains** and **Desert** biomes. In **v2.20.0: Villages & Living World**, settlements are living communities with persistent identities, daily routines, barter economies, and public works.

## Daily Schedule & Routines

Villagers follow synchronized daily routines driven by the 1,200-second world cycle:

```text
  0s ────────────── 480s ────────────── 700s ───────────── 1200s
  │      WORK & LABOR    │   EVENING MEETING   │    NIGHT REST     │
  │ Villagers travel to  │ Villagers gather    │ Villagers return  │
  │ workplaces & farms   │ at central well     │ home to sleep     │
```

* **Work Phase (0s – 480s)**: Villagers navigate to their designated workplace (farms, anvils, reading desks, market stalls) and perform labor.
* **Evening Social Gathering (480s – 700s)**: Villagers gather around the central village well to converse.
* **Night Rest (700s – 1200s)**: Villagers return to their saved homes and sleep.
* **Shelter Override**: During rainfall or thunderstorms, villagers interrupt work and seek indoor shelter immediately.
* **Threat Reaction**: When hostile mobs approach within 12 blocks, villagers panic and flee toward nearest safe structures.

## Pathfinding & Door Interaction

* **Local A* Navigation**: Operates within a 24-block radius, evaluating up to 256 expanded nodes per search. NPCs never teleport to their destinations.
* **Door Interaction**: Villagers autonomously open and shut wooden doors with synchronized collision updates.
* **Hitbox & Presentation**: Villagers use a 0.6×1.6 block collision body.

## Related Pages

- [Villager Professions](Villager-Professions)
- [Trading Economy](Trading)
- [Village Reputation](Village-Reputation)

← [Mobs](Mobs) • [Wiki Home](Home) • [Villager Professions](Villager-Professions) →



## Sources and scope

[src/Villages.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Villages.cpp) · [src/VillageBehavior.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/VillageBehavior.cpp) · [src/GameVillages.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/GameVillages.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
