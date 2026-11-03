# World seeds and reproducibility

The world seed is an **unsigned 32-bit value** in the engine (`std::uint32_t`), not a 64-bit terrain seed. The world-creation UI and command-line parser validate their input separately; use a decimal value from 0 through 4,294,967,295 for portable records. `/seed` reports the active seed without requiring Cheats.

## Reproduce terrain

Record the seed, saved generator version, game build and coordinates. A seed alone does not identify terrain across generator versions. A saved world's player edits, chest contents, encounters and villages are additional state; seed determinism does not mean the whole live simulation follows one immutable PRNG sequence.

Existing worlds keep their generator. New worlds currently use Generator V24. Seeds such as `123456789`, `20260917` and `42` occur in validation reports; they are reproducible identifiers, not promises of a village or safe scenic spawn within walking distance in every generator.

## Developer previews

The game exposes explicit preview/audit flags in Game's argument parser. Some launch the actual engine and create captures or evidence; `--worldgen-test` is not an overhead-map exporter. Consult the matching runner before use, create a disposable marked profile and preserve `VOXEL_FRONTIER_DATA_DIR`. Use the test guide rather than launching an audit against real saves.

The seed and generator are serialized with the world metadata. Do not change the generator number in a save to obtain new terrain features: create a separate world instead.

## Related pages

[Generator Versions](Generator-Versions) · [Testing and Validation](Testing-and-Validation) · [World Generation](World-Generation)

## Sources

[include/World.h](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/include/World.h) · [src/Game.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Game.cpp) · [src/WorldLibrary.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldLibrary.cpp)
