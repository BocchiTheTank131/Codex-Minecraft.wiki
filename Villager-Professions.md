# Villager Professions

> Farmer, Blacksmith, Librarian, and Merchant roles, workplaces, and models.

## The Four Professions

Every villager in a settlement belongs to one of four persistent professions:

| Profession | Assigned Workplace | Economic Specialty | Key Barter Commodities |
|---|---|---|---|
| **Farmer** | Crop farm plots and composters | Agriculture & Food | Wheat, Carrots, Potatoes, Bread, Seeds, Beef |
| **Blacksmith** | Smithy with furnaces and stone | Metallurgy & Tools | Coal, Copper, Iron Ingots, Iron Pickaxes, Diamonds |
| **Librarian** | Library shelves and reading desks | Cartography & Lore | Paper, Books, Empty Maps, Torches, Relic Tokens |
| **Merchant** | Village central stall / thoroughfares | General Goods | Cobblestone, Logs, Torches, Coal, Boats |

## Visual Presentation: Released vs. Candidate

* **Released v2.20.0 Baseline**: Villagers utilize standard upright entity presentation and clothing textures.
* **Development Candidate v2.20.1 (Village Polish)**:
  * Features dedicated 3D upright villager models with custom profession clothing:
    * **Farmer**: Woven straw hat.
    * **Blacksmith**: Protective leather smithing apron.
    * **Librarian**: Held scholarly tome.
    * **Merchant**: Leather shoulder travel pouch.
  * Limb motion, footstep animations, conversational facing gestures, and breathing idle cycles.

## Related Pages

- [Trading Economy](Trading)
- [Villages](Villages)
- [Village Reputation](Village-Reputation)

← [Villages](Villages) • [Wiki Home](Home) • [Trading](Trading) →



## Sources and scope

[src/Villages.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Villages.cpp) · [src/VillageBehavior.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/VillageBehavior.cpp) · [src/GameVillages.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/GameVillages.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
