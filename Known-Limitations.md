# Known Limitations & Deferred Work

> Verified technical limitations, architectural boundaries, and deferred systems.

## Technical Limitations & Scope Boundaries

To maintain software integrity and avoid fabricated claims, the following verified limitations are documented:

### 1. Large-Coordinate Floating Point Precision
* **Behavior**: At extreme distances near **±8,388,608 blocks** and beyond from the world origin, single-precision 32-bit floating point calculations lose sub-voxel precision. This manifests as jittery camera translation, jerky entity walking, and imprecise raycast targeting.
* **Status**: There is no guaranteed precision-safe boundary at ±100,000 blocks; precision degrades with distance. A coordinated migration to camera-relative double-precision coordinates remains deferred to avoid breaking existing chunk vertex formats.

### 2. Standalone Demo Statelessness
* **Behavior**: The standalone executable (`Windows-Standalone.exe`) operates strictly in volatile memory. It does not persist gameplay worlds or settings. Stateless gameplay does not imply zero disk output: diagnostics or explicit captures can still write files.
* **Status**: By design. Players wishing to retain persistent worlds must install the full game via `Windows-Setup.exe`.

### 3. Simulation Range & Offline Progression
* **Behavior**: Crops, redstone machinery, hoppers, and villager routines simulate only within active loaded chunks. Unloaded chunks freeze and experience zero background or offline progression.
* **Status**: Bounded by design to prevent unbounded background CPU utilization.

### 4. Villager Pathfinding Radius
* **Behavior**: Villagers utilize local A* pathfinding bounded to a **24-block radius** and 256 expanded nodes. Unusually steep historical terrain, player-constructed barricades, or multi-story traps can cause villagers to fail pathfinding. They will idle rather than cheat-teleport to their goals.
* **Status**: Documented architectural constraint.

### 5. Single-Player Architecture
* **Behavior**: Voxel Frontier is engineered as a single-player sandbox. Multiplayer networking, dedicated server hosting, and LAN discovery are not implemented.

## Related Pages

- [Version History](Version-History)
- [Performance & Optimization](Performance-and-Optimization)
- [Troubleshooting](Troubleshooting)

← [Version History](Version-History) • [Wiki Home](Home) • [Credits](Credits) →



## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
