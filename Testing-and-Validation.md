# Testing & Validation Harness

> Automated regression tests, Catch2 stability harness, and historical hashes.

## Regression Harness Architecture

Voxel Frontier maintains an automated stability regression harness located in `tests/stability/`.

* **Production Object Linking**: The stability test driver links against production Release object files (excluding `main.obj`), testing actual release binaries rather than mocked test code.
* **Sandboxed Test Profiles**: Tests require an isolated profile set via `VOXEL_FRONTIER_DATA_DIR` containing a `.voxel_test_sandbox` marker file to prevent touching real player saves.

## Automated Validation Suites

```powershell
# 1. Run broad stability regressions (includes demo and persistent drivers)
.\tools\run_stability_regressions.ps1 -IncludeDemo

# 2. Run focused v2.20.0 village and living world validation
python tools/run_village_validation.py --phase focused --output build/agent-village-focused
python tools/validate_villages_v2200.py --phase functional --output build/agent-functional
```

## Historical Baselines

The validation suite verifies candidate builds against frozen archives in `tests/fixtures/`:
* **1,326 Historical Chunk Hashes**: Guarantees that chunk output across Generators V1 through V24 remains identical.
* **689 Automation Assertions**: Tests logic gate truth tables, piston block pushing, and hopper item routing.
* **Item Conservation Audits**: Validates that no items are duplicated or lost during inventory transfers, container sorting, or checkpoint reloads.

## Related Pages

- [Developer Guide](Developer-Guide)
- [Building from Source](Building-from-Source)
- [Performance & Optimization](Performance-and-Optimization)

← [Asset Pipeline](Asset-Pipeline) • [Wiki Home](Home) • [Performance and Optimization](Performance-and-Optimization) →



## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
