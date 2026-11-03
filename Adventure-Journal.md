# Adventure journal

Press **J** (the configurable Journal action) to open or close the journal. Left/Right or Tab changes category; Up/Down changes page; Escape closes it. **Simulation continues while the journal is open**: find shelter before reading.

## Categories in display order

| Category | What it records |
|---|---|
| Biomes and sites | Visited biome names and discovered villages, outposts, pyramids, landmarks, underground sites and cave passages |
| Chambers | Discovered/solved puzzles, trial wins and opened vaults; includes mechanism hints |
| Relics | Three collectible relics, crafted tools and crafted relics |
| Achievements | Awarded biome exploration thresholds and Relic Collector |

Village requests, supply, reputation and projects are shown in the **village dialog**, not a journal category. Their persistent state belongs to VLG1; journal progress uses ERL1 in the coordinated world checkpoint.

## One-time progression

Biome thresholds 1/5/15/35 grant 2/4/6/8 XP when eligible; collecting all three relics grants six XP. Creative may record progress without receiving Survival rewards. A successful Survival vault opening has a separate eight-XP reward. Threshold flags prevent repeated awards from reopening the journal or revisiting the same biome.

The implementation caps site discoveries at 4,096 and puzzle records at 2,048. A record limit can prevent admitting another discovery; it does not create an endless reward loop. Chamber trials may require the surrounding loaded area, and reading the journal does not generate distant terrain.

## Related pages

[Ancient Chambers](Ancient-Chambers) · [Exploration and Relics](Exploration-and-Relics) · [Villages](Villages) · [Biomes](Biomes)

## Sources

[src/Adventure.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Adventure.cpp) · [src/GameAdventure.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/GameAdventure.cpp)
