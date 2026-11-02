# Controls Reference

> Authoritative keyboard, mouse, and interaction bindings.

## Standard Keybindings

Listed action bindings can be customized by opening **Pause Menu (`Esc`) → Settings → Controls**.

### Movement & Locomotion
| Key | Action | In-Game Description |
|---|---|---|
| `W` | Forward | Moves the player forward in facing direction. |
| `S` | Backward | Moves the player backward. |
| `A` | Left | Strafes the player to the left. |
| `D` | Right | Strafes the player to the right. |
| `Space` | Jump / Ascend | Jumps over blocks; swims upward in water; ascends ladders and scaffolding. In Creative mode, double-tap `Space` to toggle Flight. |
| `Left Ctrl` | Sprint | Engages sprinting and accelerates applicable movement modes. |
| `Left Shift` | Sneak / Descend | Prevents walking off ledges; swims downward; descends scaffolding; bypasses block/NPC interaction. |

### Combat, Mining & Interaction
| Input | Action | In-Game Description |
|---|---|---|
| `Left Mouse Button` | Attack / Mine | Strikes targeted mob or damages/breaks targeted voxel. |
| `Right Mouse Button` | Use / Place / Interact | Places held item; opens chests, furnaces, doors; interacts with villagers. With a Shield in the offhand and a sword or empty main hand, hold RMB to raise and block. |
| `Shift + Right Mouse` | Force Place | Places held block against interactive containers/blocks (doors, chests, furnaces) without opening their UI. |
| `F` | Swap Offhand | Swaps selected hotbar stack with the offhand equipment slot. |
| `Middle Mouse` / `R` | Pick Block | Samples targeted block from player inventory into the active hotbar slot. |
| `Q` | Drop Item | Drops a single item from the active hotbar slot. |
| `Ctrl + Q` | Drop Full Stack | Drops the entire item stack from the active hotbar slot. |

### UI & Navigation Overlays
| Key | Action | In-Game Description |
|---|---|---|
| `E` | Inventory | Toggles the 36-slot player inventory and Recipe Book. |
| `U` | Recipes Using Item | Hover any inventory item and press `U` to open the Recipe Book filtered to recipes that consume it. |
| `J` | Adventure Journal | Opens the per-world Adventure Journal tracking biomes, relics, and milestones. |
| `M` | Cartography Map | Toggles full-screen survey map viewer when holding a filled map. |
| `N` | Waypoint Manager | Opens the 64-slot custom waypoint and beacon navigation interface. |
| `F6` | Refresh Map | Refreshes map pixels from loaded terrain columns while map is open. |
| `/` | Console Command | Opens the chat and command console with `/` pre-populated. |
| `Esc` | Pause / Close UI | Pauses gameplay and opens menu; closes any active UI window. |
| `G` | Toggle Fullbright | Toggles full ambient light override (independent of brightness setting). |
| Hold `C` + `Scroll` | Cinematic Zoom | Smooth FOV zoom lens (adjust magnification with mouse scroll wheel). |
| `F2` | Screenshot | Captures an uncompressed BMP screenshot to `%LOCALAPPDATA%\VoxelFrontier\screenshots\`. |
| `F3` | Debug Overlay | Displays coordinates, biome, chunk, FPS, draw calls, VRAM, and worker metrics. |
| `F4` | Worldgen Debug | Displays multi-noise climate, continentalness, erosion, and height fields. |

## Inventory & Mouse Distribution Shortcuts

* **Quick Transfer (`Shift + Left-Click`)**: Moves clicked item stack immediately between player inventory and container storage or armor slots.
* **Even Distribution (`Left-Click + Drag`)**: Dragging an item stack across multiple empty crafting or inventory slots distributes the items evenly across all dragged cells.
* **Single Drop (`Right-Click + Drag`)**: Dragging an item stack deposits exactly one item into each dragged slot.
* **Hotbar Lock (`Alt + Left-Click`)**: Toggles a protective gold lock on the clicked hotbar slot. Locked slots are completely ignored by auto-sorting and bulk container transfers.
* **Creative Favorite (`Alt + Right-Click`)**: Toggles item favorite status in the Creative Catalog.

## Related Pages

- [Settings](Settings)
- [Inventory & QoL](Inventory-and-QoL)
- [Console Commands](Console-Commands)

← [Your First Day](Your-First-Day) • [Wiki Home](Home) • [Settings](Settings) →



## Sources and scope

[src/InputManager.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/InputManager.cpp) · [src/Game.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Game.cpp) · [src/GameNavigation.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/GameNavigation.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
