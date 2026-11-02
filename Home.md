# Voxel Frontier Wiki

A player guide and developer reference for the C++17 / OpenGL 3.3 voxel sandbox, developed with ChatGPT Codex.


![Forest gameplay in Voxel Frontier](https://raw.githubusercontent.com/BocchiTheTank131/Codex-Minecraft/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/images/optimization-forest.png)

Explore forests and underground ruins, build a home, craft equipment, trade with villagers, and connect machines into working circuits.

## Start playing

1. [Install the full game or try the demo](Installation). The full game saves worlds; the standalone demo starts fresh.
2. [Learn the controls](Controls) and [survive your first day](Your-First-Day).
3. Use the [crafting reference](Crafting) to make tools, food and building materials.

## Find a guide

| Explore | Survive | Build and automate |
|---|---|---|
| [Biomes](Biomes) | [Survival mechanics](Survival-Mechanics) | [Items](Blocks-and-Items) and [block types](Block-Reference) |
| [Structures](Structures) | [Combat](Combat) | [Crafting](Crafting) and [smelting](Smelting) |
| [Relics](Exploration-and-Relics) and [chambers](Ancient-Chambers) | [Farming](Farming) and [animals](Animal-Husbandry) | [Building and decoration](Building-and-Decoration) |
| [Maps and waypoints](Maps-and-Waypoints) | [Villages](Villages) and [trading](Trading) | [Logic and automation](Logic-and-Automation) |
| [World generation](World-Generation) | [Weather](Weather) | [Transportation](Transportation) |

## Documentation scope

The published baseline is **v2.20.0: Villages & Living World**. The inspected local source declares **v2.20.1**; its village-model and merchant changes are labeled as an **unpublished candidate**. This Wiki publication does not release that game version. New worlds use **Generator V24**; saved worlds retain their generator.

Reference tables cover **365 items, 355 block base types, 279 recipe entries and 35 biomes**. Recipe entries are not a count of distinct craftable outputs. See [Version History](Version-History) and [Documentation Guide](Documentation-Guide) for provenance and update rules.

## For developers

Start with the [Developer Guide](Developer-Guide), [build instructions](Building-from-Source), [architecture](Engine-Architecture), [rendering](Rendering-System), and [checkpoint save system](Save-System). [Testing](Testing-and-Validation) explains historical fixtures and isolated profiles; [performance](Performance-and-Optimization) distinguishes measurements from expectations.

## Help and project links

[FAQ](FAQ) · [Troubleshooting](Troubleshooting) · [Known limitations](Known-Limitations) · [Controls](Controls) · [Settings](Settings) · [Commands](Console-Commands)

[Source repository](https://github.com/BocchiTheTank131/Codex-Minecraft) · [Downloads](https://github.com/BocchiTheTank131/Codex-Minecraft/releases) · [Report an issue](https://github.com/BocchiTheTank131/Codex-Minecraft/issues) · [Credits](Credits)


## Related pages

[Getting Started](Getting-Started) · [Villages](Villages) · [Developer Guide](Developer-Guide)


## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
