# Trading and barter

Exchange resources for finite profession stock.

## Released v2.20.0 offers

Costs below are before reputation adjustments. Row five requires the Community Stall.

### Farmer

| Row | Pay | Receive | Starting purchases |
|---|---|---|---|
| 1 | 20 Wheat | 4 Bread | 4 |
| 2 | 16 Carrot | 8 Potato | 4 |
| 3 | 8 Egg | 4 Seeds | 4 |
| 4 | 2 Iron Ingot | 5 Cooked Beef | 4 |
| 5 | 1 Gold Ingot | 4 Pumpkin Seeds | 2 |

### Blacksmith

| Row | Pay | Receive | Starting purchases |
|---|---|---|---|
| 1 | 6 Iron Ingot | 1 Iron Pickaxe | 4 |
| 2 | 16 Coal | 2 Iron Ingot | 4 |
| 3 | 4 Iron Ingot | 1 Iron Shovel | 4 |
| 4 | 12 Copper Ingot | 2 Iron Ingot | 4 |
| 5 | 6 Gold Ingot | 1 Diamond | 2 |

### Librarian

| Row | Pay | Receive | Starting purchases |
|---|---|---|---|
| 1 | 24 Paper | 2 Book | 4 |
| 2 | 4 Book | 1 Empty Map | 4 |
| 3 | 3 Gold Ingot | 1 Surveyor Token | 4 |
| 4 | 32 Paper | 8 Torch | 4 |
| 5 | 4 Gold Ingot | 1 Cavern Shard | 2 |

### Merchant

| Row | Pay | Receive | Starting purchases |
|---|---|---|---|
| 1 | 48 Cobblestone | 8 Log | 4 |
| 2 | 16 Log | 4 Cooked Beef | 4 |
| 3 | 2 Iron Ingot | 4 Coal | 4 |
| 4 | 3 Iron Ingot | 1 Oak Boat | 4 |
| 5 | 2 Gold Ingot | 1 Empty Map | 2 |

The Farmer variant changes the **output** of row two to **6 Beetroot**; its input remains **16 Carrot**.

## Unpublished v2.20.1 candidate

Only changed Merchant rows are listed; these are not the published v2.20.0 prices.

| Row | Candidate payment | Candidate output |
|---|---|---|
| 1 | 24 Cobblestone | 8 Log |
| 2 | 12 Log | 4 Cooked Beef |
| 3 | 1 Iron Ingot | 6 Coal |
| 4 | 2 Iron Ingot | 24 Torch |


## Availability, stock and supplies

Trade during work/meeting routines; resting, sheltering or fleeing villagers refuse trade. Each NPC has independent stock, initially 4/4/4/4/2 and capped at six per row. Each NPC attempts restocking after 300 active village seconds: **four shared village supplies** buys one additional purchase in each row, subject to the cap. The four-supply cost is per restock attempt, not per row or trade. Independent travelers have finite stock and no village restocking.

Village supplies begin at 16 and cap at 256. A trade adds two, a request eight and a completed project sixteen. The center must be loaded and inside simulation range for the village clock to advance. Waiting offline does not replenish stock.

Transactions use unlocked inventory slots. A missing payment or insufficient output capacity rejects the exchange without consuming payment or stock. Reputation modifies qualifying costs; see [Village Reputation](Village-Reputation).


## Related pages

[Villages](Villages) · [Villager Professions](Villager-Professions) · [Village Reputation](Village-Reputation) · [Village Requests and Projects](Village-Requests-and-Projects)


## Sources and scope

[src/Villages.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Villages.cpp) · [src/VillageBehavior.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/VillageBehavior.cpp) · [src/GameVillages.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/GameVillages.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
