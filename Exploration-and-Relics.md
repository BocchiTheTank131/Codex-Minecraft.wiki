# Exploration & Relic Tools

> Ancient artifacts, surveying compasses, echo lanterns, and explorer tools.

## Ancient Relic Artifacts

Discovered in subterranean vaults, ancient ruins, or crafted via expensive late-game recipes:

### 1. Surveyor Token
* **Source**: Rare loot from underground ruins and mineshafts, or traded by Librarians.
* **Recipe**: See the exact item layout in [Crafting](Crafting).
* **Usage**: Key crafting ingredient for the **Surveyor Compass**.

### 2. Cavern Shard
* **Source**: Deep dungeon chests, ancient vaults, or traded by high-tier Librarians.
* **Recipe**: See the exact item layout in [Crafting](Crafting).
* **Usage**: Core component for the **Echo Lantern** and **Resonant Core**.

### 3. Ancient Seal
* **Source**: Vault chambers in Generator V24 worlds, or ancient library ruins.
* **Recipe**: See the exact item layout in [Crafting](Crafting).
* **Usage**: Reusable key for unlocking Ancient Vaults; consumed when crafting the Ancient Explorer Tool.

## Powerful Exploration Tools

### Surveyor Compass
* **Recipe**: See the exact item layout in [Crafting](Crafting).
* **Durability**: 96 uses.
* **Mechanics**:
  * Reports a bearing/waypoint for an eligible planned target in a bounded **768-block** search. It is not an ore scanner or a guarantee of finding every nearby structure.
  * Evaluates existing generation plans without forcing unloaded chunks to generate.
  * Successful target detection has a 10-second cooldown; failed detection has a 2-second retry.

### Echo Lantern
* **Recipe**: See the exact item layout in [Crafting](Crafting).
* **Durability**: 64 uses.
* **Mechanics**:
  * Right-click places an ordinary supported Torch; this tool does not supply moving dynamic light.
  * `Sneak + Right-Click` emits a sonic echo sweep probing 12 cells in the four cardinal directions through loaded stone to reveal hidden cave openings.

### Ancient Explorer Tool
* **Recipe**: See the exact item layout in [Crafting](Crafting).
* **Durability**: **1,024 uses**.
* **Harvest Tier**: Iron Pickaxe (Tier 3).
* **Combat**: 5.0 attack damage, 0.58s attack cooldown.
* **Description**: A masterwork high-durability mining pickaxe built for prolonged deep underground expeditions.

## Related Pages

- [Ancient Chambers](Ancient-Chambers)
- [Adventure Journal](Adventure-Journal)
- [Crafting Guide](Crafting)

← [Ancient Chambers](Ancient-Chambers) • [Wiki Home](Home) • [Adventure Journal](Adventure-Journal) →



## Sources and scope

[src/Adventure.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Adventure.cpp) · [src/GameAdventure.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/GameAdventure.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
