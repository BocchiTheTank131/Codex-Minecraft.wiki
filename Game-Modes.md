# Game modes

Choose Survival or Creative when creating a world. With Cheats enabled, `/gamemode survival`, `/gamemode creative` or `/gamemode spectator` changes the active mode; `s` and `c` are accepted aliases. The standalone demo rejects privileged commands.

| Mechanic | Survival | Creative | Spectator |
|---|---|---|---|
| Health/hunger | Active | Damage/hunger costs bypassed | Damage/hunger costs bypassed |
| Movement | Walk, sprint, swim, climb | Walking plus toggled flight | Continuous noclip flight |
| Solid blocks | Collide | **Collide while walking and flying** | Pass through |
| Break/place | Time, tools and item costs | Instant mining; placement does not consume stock | Ordinary interactions disabled |

## Survival and respawn

There are 20 health and hunger points. Tools wear and food supports regeneration. On death, the player waits about two simulation seconds and respawns at a valid personal bed location or a safe origin-area fallback. **Inventory and equipped items are retained**; this is not an inventory-drop-on-death mode. Respawn restores health/hunger, clears burning/blocking/motion and provides two seconds of protection. See [Survival Mechanics](Survival-Mechanics).

## Creative and Spectator

Double-tap the Jump action to toggle Creative flight; Jump/Sneak ascend/descend. Creative flight does not enable noclip. The catalog supplies items, but owned-slot transfers and drops still obey ownership rules. Village barter consumes its payment even in Creative. Mob behavior should not be summarized as universally passive: the mode prevents player damage, while AI and world simulation have their own checks.

Spectator is useful for viewing caves and terrain; its movement branch bypasses normal solid collision. Ordinary mining, placement, pickup and village interaction are disabled. The privileged `/kill` command uses a direct death path, separate from normal damage immunity.

## Related pages

[Survival Mechanics](Survival-Mechanics) · [Controls](Controls) · [Console Commands](Console-Commands)

## Sources

[src/Player.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Player.cpp) · [src/Game.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Game.cpp) · [src/CommandSystem.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/CommandSystem.cpp) · [src/Villages.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Villages.cpp)
