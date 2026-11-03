# Inventory & Quality of Life

> Container sorting, Quick Stack, hotbar locks, and recipe reverse lookup.

## Inventory Architecture (v2.16.2)

The player inventory features **36 storage slots** (including a 9-slot hotbar), **4 armor slots**, and **1 offhand slot**.

## Modern Convenience Shortcuts

### 1. Inventory & Container Sorting
* Click the **Sort** button in any inventory, chest, or barrel interface to sort items by category and internal ID.

### 2. Bulk Container Transfers
* **Quick Stack**: Automatically deposits items from your inventory into the open chest if matching items already exist in that chest.
* **Deposit All**: Moves eligible items from all unlocked player slots, including unlocked hotbar slots, into available container space.
* **Take All**: Moves as much as fits into unlocked player slots; excess remains in the container.

### 3. Hotbar Slot Locks (`Alt + Left-Click`)
* `Alt + Left-Click` any hotbar slot to place a golden lock icon on it.
* Locked slots are completely **immune to auto-sorting, Quick Stack, and Deposit All**, ensuring your essential tools, weapons, and food remain undisturbed.

### 4. Reverse Recipe Lookup (`U`)
* Hover your cursor over any item in any inventory or container and press **`U`** to immediately open the Recipe Book filtered to every recipe that consumes that item.

## Related Pages

- [Controls](Controls)
- [Crafting Guide](Crafting)
- [Blocks & Items](Blocks-and-Items)

← [Weather](Weather) • [Wiki Home](Home) • [Console Commands](Console-Commands) →

## Sources and scope

[src/QualityOfLife.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/QualityOfLife.cpp) · [src/InventoryUI.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/InventoryUI.cpp).
