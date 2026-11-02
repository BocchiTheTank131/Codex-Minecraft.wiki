# Contributing Guidelines

> Guidelines for contributing code, preserving invariants, and safety.

## Contribution Principles

Voxel Frontier welcomes community contributions that respect the core engineering and design constraints of the project.

## Strict Compatibility Invariants

When modifying or expanding the codebase, you must preserve these invariants:
1. **Preserve Generators V1–V24 Byte-for-Byte**: Existing worlds must generate identical terrain, caves, and structures down to the individual block. No new generator is implied by a gameplay task.
2. **Preserve Stable 16-Bit Block/Item IDs**: New items and blocks must be appended to registries; existing numeric IDs must never be reordered or removed.
3. **Preserve the Four Original Billboard Hostiles**: Do not alter the models, AI, or spawning rules of *Hitori Gotoh*, *Kita Ikuyo*, *Nijika Ijichi*, and *Ryo Yamada*.
4. **Preserve Coordinated Checkpoint Integrity**: Background saves must consume immutable snapshots. New persistent state must join the coordinated checkpoint (`AUT1`, `BDP1`, `ERL1`, `ENC1`, `VLG1`, `VIN1`); never create independent sidecar files.
5. **Preserve Demo Statelessness**: The standalone demo must remain strictly in-memory and stateless.

## Safe Testing Procedures

* Always use an isolated profile directory specified via `VOXEL_FRONTIER_DATA_DIR`.
* Include a `.voxel_test_sandbox` marker file in the test profile.
* Never run tests against real player saved worlds.
* Run the stability regression suite before submitting changes:
  ```powershell
  .\tools\run_stability_regressions.ps1 -IncludeDemo
  ```

## Related Pages

- [Developer Guide](Developer-Guide)
- [Testing & Validation](Testing-and-Validation)
- [Project Structure](Project-Structure)

← [Project Structure](Project-Structure) • [Wiki Home](Home) • [Version History](Version-History) →



## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
