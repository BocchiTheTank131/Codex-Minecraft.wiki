# Getting Started

> Essential guide for embarking on your journey in Voxel Frontier.

## Introduction

Voxel Frontier drops you into an expansive, procedurally generated 3D voxel sandbox. Whether exploring subterranean ruins, managing a bustling farming estate, trading with villagers, or designing automated industrial machinery, this guide will orient you with the fundamentals.

## Choosing Your Game Edition

Voxel Frontier is distributed in two official Windows configurations:

### 1. Full Persistent Game (`Windows-Setup.exe`)
* **Recommended for normal gameplay.**
* Installs to `%LOCALAPPDATA%\Programs\Voxel Frontier\`.
* Stores persistent world saves, configuration, waypoints, and screenshots in `%LOCALAPPDATA%\VoxelFrontier\`.
* Features multi-world management, autosaving every 12 seconds, and full in-game console command support (when Cheats are enabled).
* Survives application upgrades and uninstall without deleting your worlds.

### 2. Stateless Standalone Demo (`Windows-Standalone.exe`)
* **Single-file temporary gameplay demo.**
* Operates strictly in memory; does not read from or write to disk saves.
* Every launch starts a temporary world; pressing "Return to Menu" discards the session.
* Privileged cheat commands are disabled.
* Ideal for quick testing, hardware evaluation, or demonstration without modifying local player profiles.

## Launching & Creating a World

1. Launch **VoxelFrontier.exe**. You will arrive at the main menu featuring a real-time panorama.
2. Select **PLAY** to open the **Select World** interface.
3. Choose **CREATE NEW WORLD**:
   * **World Name**: Give your world a descriptive name (duplicate names are safely handled via generated GUIDs).
   * **Game Mode**: Choose between **Survival** (resource gathering, health, hunger) or **Creative** (flight, unlimited resources).
   * **World Seed**: Enter an optional numeric seed, or leave blank to generate a pseudo-random seed.
   * **Cheats**: Toggle between **Off** (default) or **On** (enables `/gamemode`, `/give`, `/tp`, etc.).
4. Click **CREATE** to generate the world. The world starts simulating immediately upon entry.

## Core Interfaces at a Glance

* **HUD (Heads-Up Display)**: Displays health hearts (20 HP), hunger drumsticks (20 points), armor rating, hotbar (9 slots), and offhand indicator.
* **Player Inventory (`E`)**: Contains 36 storage slots, 4 armor slots, 1 offhand slot, a 2x2 crafting grid, and the integrated Recipe Book.
* **Debug Screen (`F3`)**: Displays real-time coordinates (X, Y, Z), chunk coordinates, active biome, facing direction, FPS, draw calls, terrain memory residency, and worker queue activity.
* **Adventure Journal (`J`)**: Tracks discovered biomes, relic chambers, completed village tasks, and achievements.
* **Pause Menu (`Esc`)**: Access Settings, Reset World, or Save & Return to Menu.

## Related Pages

- [Installation Guide](Installation)
- [Game Modes](Game-Modes)
- [Your First Day](Your-First-Day)
- [Controls](Controls)

← [Home](Home) • [Wiki Home](Home) • [Installation](Installation) →



## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
