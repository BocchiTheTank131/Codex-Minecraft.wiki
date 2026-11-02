# Building & Decoration

> Architectural shapes, corner stairs, furniture, lighting, and signs.

## Architectural Systems (v2.16.0)

Version 2.16.0 introduces over **142 architectural pieces and decorative materials**, enabling nuanced interior and exterior construction.

## Structural Elements

### 1. Corner Stairs & Slabs
* **Auto-Connecting Corner Stairs**: Placing stairs adjacent to perpendicular stairs dynamically connects them into interior or exterior corner stairs.
* **Slabs & Merging**: Slabs placed against the upper half of a block occupy top alignment; placing two matching slabs in the same block space merges them into a full solid block.

### 2. Connected Fences, Walls & Panes
* Fences (6 wood varieties), Stone Walls (Cobblestone, Stone Bricks, Sandstone, Deepslate), and Glass Panes procedurally connect to neighboring solid blocks, creating seamless posts and rails.

### 3. Six Wood Families
* Oak, Birch, Spruce, Jungle, Acacia, and Dark Oak each possess matching Doors, Trapdoors, Fences, Gates, Slabs, Stairs, Signs, and Furniture.

## Furniture & Interior Decoration

* **Tables, Chairs & Benches**: Functional wooden furniture for homes and meeting halls.
* **Storage Barrels**: 27-slot wooden container that opens freely even when a solid block is placed directly above it.
* **Beds**: Sleep to advance the 1,200s day/night cycle to morning and establish a personal validated respawn point.
* **Lighting**: Wall-mounted and hanging Lanterns, Chains, Candles, and Campfires.
* **Displays**: Wall Paintings (custom pixel artwork) and Item Frames (renders 3D items).
* **Scaffolding**: Fast climbing structure: hold `Space` to climb up, hold `Left Shift` to descend safely.
* **Multiline Signs**: Standing and wall signs with in-game text editing: 4 lines of text, caret movement, `Ctrl+V` clipboard paste, and `Ctrl+Enter` to save.

## Textured Placement Ghosts

When holding stairs, slabs, doors, or furniture, the engine renders a translucent placement ghost showing orientation, stair corners, and valid support footing before confirming placement.

## Related Pages

- [Blocks & Items](Blocks-and-Items)
- [Crafting Guide](Crafting)
- [Logic & Automation](Logic-and-Automation)

← [Tools and Equipment](Tools-and-Equipment) • [Wiki Home](Home) • [Logic and Automation](Logic-and-Automation) →



## Sources and scope

[src/Building.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Building.cpp) · [src/GameBuilding.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/GameBuilding.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
