# World Seeds & Determinism

> Seed mechanics, mathematical determinism, and command-line flags.

## Seed Mechanics

Every world in Voxel Frontier is generated from a 64-bit numeric seed. The seed initializes all pseudo-random number generators (PRNG) responsible for:
* Continentalness, erosion, and height noise.
* Biome distribution maps.
* Cave, ravine, and aquifer carving.
* Structure placement (villages, outposts, mineshafts, ancient chambers).
* Loot chest contents and mob spawn positions.

### Default Baseline Seed
The official development and testing baseline seed is:
```text
20260917
```
This seed features a diverse temperate coastal start with nearby forest, plains, mountain approaches, and an accessible village within walking distance.

## Seed Configuration & Inspection

* **Setting a Seed**: When creating a world, enter any numeric integer into the **Seed** field. Leaving it blank generates a pseudo-random seed from the system clock.
* **Checking Current Seed**: In-game, open chat (`/`) and type `/seed`. The command outputs the active world seed even if Cheats are disabled.
* **Seed Storage**: The seed is recorded in plain text in `%LOCALAPPDATA%\VoxelFrontier\saves\world-<uuid>\world_seed.txt`.

## Command-Line Worldgen Testing

Developers and server administrators can automate terrain generation previews using command-line arguments:

```powershell
# Generate an overhead terrain map preview to disk and exit immediately
.\VoxelFrontier.exe --worldgen-test --seed=20260917 --preview-x=0 --preview-z=0

# Audit geographic diversity and spawn connectivity across seeds
.\VoxelFrontier.exe --diversity-audit=build/DiversityReport --generator=24
```

## Related Pages

- [World Generation](World-Generation)
- [Generator Versions](Generator-Versions)
- [Console Commands](Console-Commands)

← [Generator Versions](Generator-Versions) • [Wiki Home](Home) • [Biomes Directory](Biomes) →



## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
