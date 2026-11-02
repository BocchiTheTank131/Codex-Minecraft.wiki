# Generator versions and compatibility

The game release and terrain generator are separate version numbers. New worlds default to Generator V24. Loading an existing world retains its stored generator, including generation of unexplored chunks.

## Generator families

| Generator | World height | Sea level | Historical scope |
|---|---|---|---|
| V1–V8 | 0–255 | 48 | Early heightfield, cave and vegetation iterations |
| V9–V10 | 0–255 | 48 | Expanded biome/climate and geography selectors |
| V11 | -64–319 | 64 | Density terrain, deep strata and extended caves |
| V12–V17 | -64–319 | 64 | Entrance, vegetation, relief and climate refinements |
| V18 | -64–319 | 64 | Drainage rivers and geography/biome balance |
| V19–V21 | -64–319 | 64 | Underground structures, expanded layouts and density changes |
| V22 | -64–319 | 64 | Geographic diversity iteration |
| V23 | -64–319 | 64 | Terrain/biome diversity and wilderness landmarks |
| V24 | -64–319 | 64 | Exploration chambers and relic progression |

## Preservation and evidence

Historical algorithms and stable IDs are deliberately version-gated. Frozen fixtures compare exact generated outputs for recorded seeds/coordinates. The testing guide explains their scope; a finite fixture set cannot prove every possible chunk is defect-free. Versioning prevents intentionally substituting a new generator into an old save, but does not guarantee that all terrain is free of steep edges or historical artifacts.

Use the same seed **and generator version** for reproducible terrain comparisons. Player edits, saved loot and gameplay progression are additional state. Do not edit a world's generator number to upgrade it: begin a separate world to explore newer natural generation.

## Related pages

[World Generation](World-Generation) · [World Seeds](World-Seeds) · [Testing and Validation](Testing-and-Validation)

## Sources

[include/GeneratorVersion.h](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/include/GeneratorVersion.h) · [src/World.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/World.cpp) · [docs/GENERATOR_V23_VALIDATION.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/GENERATOR_V23_VALIDATION.md)
