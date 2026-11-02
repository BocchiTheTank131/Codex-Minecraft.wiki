# Game Modes

> Comprehensive comparison of Survival, Creative, and Spectator simulation.

## Overview

Voxel Frontier supports three distinct game modes tailored for exploration, construction, and inspection. Worlds are created with a default game mode, but modes can be toggled in-game using the `/gamemode` console command when Cheats are enabled.

## Mode Comparison Matrix

| Feature / Mechanic | Survival Mode | Creative Mode | Spectator Mode |
|---|---|---|---|
| **Primary Focus** | Resource gathering, survival, progression | Architecture, testing, infinite building | Camera inspection, terrain exploration |
| **Health & Damage** | Active (20 HP). Vulnerable to mobs, falls, lava | Invulnerable (immune to all damage except `/kill`) | Invulnerable (immune to all damage except `/kill`) |
| **Hunger & Saturation** | Active (20 points). Drains via sprint, jumping | Infinite (never depletes) | Infinite (never depletes) |
| **Flight** | Disabled (standard jumping and swimming) | Enabled (double-tap `Space` to toggle flight) | Enabled (continuous 3D flight) |
| **Terrain Collision** | Solid body collision with blocks and water | Solid body collision (unless flying) | **Noclip** (passes through all solid voxels) |
| **Block Mining** | Tools determine break speed; proper tool drops | Instant block destruction (one click) | Disabled (cannot break blocks) |
| **Block Placement** | Consumes items from inventory stacks | Infinite placement without consuming items | Disabled (cannot place blocks) |
| **Inventory System** | 36 slots + 4 armor + 1 offhand; strict stacks | Full searchable catalog with 6 category tabs | Read-only inventory inspection |
| **Mob Reactions** | Hostile mobs actively target and attack player | Mobs are passive/indifferent to player | Mobs completely ignore player |
| **Village Interaction** | Full barter trade, requests, and project funding | Barter requires item exchange; can open chests | Non-interactive |

## Mode Details

### 1. Survival Mode
* Health regenerates naturally when hunger is at 18 or above (consuming saturation and hunger points).
* Dying drops inventory items at the death position and respawns the player at their validated bed respawn point (or world origin). A temporary 2.0-second spawn protection protects against immediate combat deaths.
* Tools degrade with use and break when durability reaches zero.

### 2. Creative Mode
* Double-tap `Space` in rapid succession to toggle flight mode.
* While flying:
  * Hold `Space` to ascend.
  * Hold `Left Shift` to descend.
  * Hold `Left Ctrl` to boost flight velocity.
* Opening inventory (`E`) displays the **Creative Catalog**:
  * 6 category tabs: Building, Decoration, Redstone/Logic, Transportation, Miscellaneous, and All.
  * Real-time search bar filtering items by display name.
  * `Alt + Right-Click` toggles an item as a Favorite.
* Left-clicking blocks breaks them instantly without dropping item entities.

### 3. Spectator Mode
* Completely eliminates terrain and entity collision, allowing the player to fly through mountains, dive deep underground, and inspect cave cavities.
* Hides the player body and crosshair interaction outlines.
* Ideal for inspecting underground structure generation, puzzle chambers, and circuit wiring.

## Changing Game Modes

If the world was created with Cheats enabled, press `/` to open the command console and run:
* `/gamemode survival` (or `/gamemode s`)
* `/gamemode creative` (or `/gamemode c`)
* `/gamemode spectator`

## Related Pages

- [Survival Mechanics](Survival-Mechanics)
- [Controls](Controls)
- [Console Commands](Console-Commands)

← [Installation](Installation) • [Wiki Home](Home) • [Your First Day](Your-First-Day) →



## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
