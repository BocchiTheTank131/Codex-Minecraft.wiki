# Village Requests & Projects

> Community tasks, rewards, paved road construction, and market stalls.

## Village Requests Board

Interacting with villagers provides access to the **Requests Tab**. Each village generates three rotating community tasks drawn from four procedural archetypes:

| Request Archetype | Required Contribution | Reward Granted | Progression Impact |
|---|---|---|---|
| **Item Delivery** | 12 Bread | 2 Iron Ingots | +8 Reputation, +4 XP, +8 Village Supplies |
| **Seed Supply** | 24 Seeds | 4 Bread | +8 Reputation, +4 XP, +8 Village Supplies |
| **Road Repair** | Complete the funded Village Repairs project, then claim | 8 Torches | +8 Reputation, +4 XP, +8 Village Supplies |
| **Local Assistance** | Witness / defend settlement | 4 Cooked Beef | +8 Reputation, +4 XP, +8 Village Supplies |

* **Managing Requests**: Press `Enter` to accept or claim; press `Backspace` to abandon an active request.
* **Request Rotation**: Press `R` to rotate in fresh requests after completing active tasks and allowing 600 active seconds to elapse.

## Community Public Works Projects

Players can directly fund and construct permanent village upgrades:

### 1. Paved Public Roads
* **Material Cost**: 16 Cobblestone + 4 Oak Logs.
* **Construction**: Upgrades four eligible road cells to Stone Bricks; blocked or unloaded sites reject construction and retain funding.
* **Benefit**: Completes the repairs objective; +12 Reputation, +6 XP, +16 Supplies.

### 2. Community Market Stall
* **Material Cost**: 8 Logs + 4 Iron Ingots.
* **Construction**: Erects a wooden pavilion stall with a canopy and a 27-slot community barrel.
* **Crucial Unlock**: **Unlocks Tier 5 Barter Offers** (Diamond, Cavern Shard, Pumpkin Seeds, Maps) for all four professions!

### Escrow & Construction Confirmation
* **Funding**: Press `Enter` to deposit materials into project escrow.
* **Refunds**: Press `Backspace` to withdraw unspent materials if you change your mind.
* **Confirmation**: Projects require explicit confirmation (`Sneak + Enter`). Construction never proceeds automatically, ensuring player control.

## Related Pages

- [Trading Economy](Trading)
- [Village Reputation](Village-Reputation)
- [Villages](Villages)

← [Village Reputation](Village-Reputation) • [Wiki Home](Home) • [Blocks and Items](Blocks-and-Items) →



## Sources and scope

[src/Villages.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Villages.cpp) · [src/VillageBehavior.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/VillageBehavior.cpp) · [src/GameVillages.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/GameVillages.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
