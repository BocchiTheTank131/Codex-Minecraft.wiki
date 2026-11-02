# Maps, Waypoints & Cartography

> Compasses, custom waypoint beacons, survey maps, and zoom expansion.

## Navigation Systems (v2.14.0)

![Cartography Map Viewer](https://raw.githubusercontent.com/BocchiTheTank131/Codex-Minecraft/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/images/transportation/map.png)

*Full-screen survey map viewer displaying terrain elevation and water channels.*

## Cartography & Survey Maps

* **Crafting**: Combine 4 Iron Ingots around 1 Copper Ingot to craft a **Compass**. Surround the Compass with 8 sheets of Paper to craft an **Empty Map**.
* **Initializing**: Right-click an Empty Map to initialize a 128×128 pixel local survey map centered on your position.
* **Progressive Surveying**: Holding the map in your main hand or offhand surveys surrounding terrain in real time. Chunks are surveyed as you explore; maps never force unloaded distant chunks to generate.
* **Full-Screen Viewer (`M`)**: Press **`M`** to open the large cartography viewer. Press **`F6`** to refresh surveyed pixels from loaded terrain columns.
* **Zoom Expansion**: Sneak + Right-Click with 8 sheets of Paper in your inventory expands map scale by one tier (1:1, 1:2, 1:4, 1:8, up to 1:16 coverage).

## Waypoint Beacon System (`N`)

Right-click a Compass or press **`N`** to open the per-world Waypoint Manager:
* Create up to **64 custom named waypoints** with exact coordinates.
* On-screen HUD beacons direct you toward active waypoints.
* Press `Home` in the menu to immediately target the original world spawn point.

## Related Pages

- [Transportation](Transportation)
- [Exploration & Relics](Exploration-and-Relics)
- [Controls](Controls)

← [Transportation](Transportation) • [Wiki Home](Home) • [Weather](Weather) →



## Sources and scope

[src/Navigation.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Navigation.cpp) · [src/GameNavigation.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/GameNavigation.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
