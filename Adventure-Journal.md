# Adventure Journal

> Per-world discovery log, milestone experience, and challenge tracking.

## The Adventure Journal (`J`)

Press **`J`** (configurable in Controls) to open your personal, per-world Adventure Journal. The journal tracks your progress across four distinct categories.

## Journal Categories

```text
┌────────────────────────────────────────────────────────┐
│  ADVENTURE JOURNAL                               [J]   │
├──────────────┬──────────────┬──────────────┬───────────┤
│ [1] BIOMES   │ [2] RELICS   │ [3] CHAMBERS │ [4] MILES │
├──────────────┴──────────────┴──────────────┴───────────┤
│  DISCOVERED BIOMES: 14 / 35                            │
│  • Plains           [✓]      • Dark Forest       [✓]   │
│  • Forest           [✓]      • Badlands          [ ]   │
│  • Desert           [✓]      • Mushroom Fields   [ ]   │
│  • Mountains        [✓]      • Ice Spikes        [ ]   │
│                                                        │
│  NEXT MILESTONE: 15 Biomes Discovered (+6 XP)          │
└────────────────────────────────────────────────────────┘
```

### 1. Biomes Category
* Records every visited biome out of the 35 available.
* Grants one-time milestone experience awards:
  * **1 Biome**: +2 XP
  * **5 Biomes**: +4 XP
  * **15 Biomes**: +6 XP
  * **35 Biomes (Complete World Survey)**: +8 XP

### 2. Relics Category
* Tracks discovered Surveyor Tokens, Cavern Shards, and Ancient Seals.
* Records crafting of the Surveyor Compass, Echo Lantern, and Ancient Explorer Tool.

### 3. Chambers Category
* Records solved puzzle chambers: Three Bells, Divided Current, and Pulse Hall.
* Tracks unlocked Ancient Vaults and defeated Pillager ambushes.

### 4. Milestones & Challenges
* Records completed village assistance requests and funded public works projects.
* All journal progress is saved directly into the atomic checkpoint (`ERL1` record).

## Related Pages

- [Exploration & Relics](Exploration-and-Relics)
- [Ancient Chambers](Ancient-Chambers)
- [Biomes Directory](Biomes)

← [Exploration and Relics](Exploration-and-Relics) • [Wiki Home](Home) • [Survival Mechanics](Survival-Mechanics) →



## Sources and scope

[src/Adventure.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Adventure.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
