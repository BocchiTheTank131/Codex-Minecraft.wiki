# Combat and defense

Use a weapon, manage attack cooldowns and protect your front with a shield.


## Attacking

Left mouse attacks a targeted mob or mines a block. Swords deal 4/5/6/4/7 base HP for Wood/Stone/Iron/Gold/Diamond with a shared 0.625-second cooldown. Falling critical hits and knockback use the existing combat path. The [equipment reference](Tools-and-Equipment) lists exact tool damage and cooldowns; the [recipe reference](Crafting) gives ingredient layouts.

## Defending

Place armor in its matching slots and a shield in the offhand. Press F to swap the selected stack and offhand. Hold right mouse with an empty main hand or sword to block frontal physical attacks. A raised shield reduces movement speed by 35%; primary use actions can take priority. Keep the attacker in front of you: rear hits, falls, starvation and burning do not become harmless simply because a shield is equipped.

Armor uses a damage-dependent formula, not a flat percentage per displayed point. See [Tools and Equipment](Tools-and-Equipment) for the exact calculation, durability and wear. Physical defense handles melee, projectiles and explosions; other hazards use their own damage path.

## Practical preparation

Carry food, a usable weapon and replacement light before entering a chamber. Check durability before starting a trial; shields and armor break when exhausted. A narrow retreat route helps you keep enemies in front, but terrain can also block your escape. The journal and chamber pages contain optional puzzle spoilers.


## Related pages

[Tools and Equipment](Tools-and-Equipment) · [Mobs](Mobs) · [Survival Mechanics](Survival-Mechanics) · [Ancient Chambers](Ancient-Chambers)


## Sources and scope

[src/Definitions.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Definitions.cpp) · [src/Survival.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Survival.cpp) · [src/Farming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Farming.cpp) · [src/Equipment.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Equipment.cpp) · [src/Player.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Player.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
