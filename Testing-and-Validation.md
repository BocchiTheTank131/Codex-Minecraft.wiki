# Testing and validation

Documentation checks establish reference/link consistency; they do not replace game tests. Historical reports describe their own recorded builds and limitations.

## Production-linked stability driver

The native driver under `tests/stability/` links matching Release production objects except `main.obj`, plus its own test sources/resources. It is not a Catch2 test framework and not a test of an arbitrary previously packaged executable. Rebuild production after source edits, then rebuild the driver. Full and demo objects must match the selected configuration.

`BASE` selects the production build, `DEPENDENCIES` its dependency tree and `DEMO` the stateless variant. Check `tests/stability/CMakeLists.txt` and the runner before invoking them; paths and supported phases can vary by version.

## Isolated checks

```powershell
# Inspect the runner first; it creates disposable marked profiles.
.	ools
un_stability_regressions.ps1 -IncludeDemo
```

Tests must use an isolated `VOXEL_FRONTIER_DATA_DIR` with `.voxel_test_sandbox`, restoring the old environment value afterward. Never test against the installed game or real saves. Version-specific runners may refuse reused output directories or assume particular driver paths.

Historical evidence includes 1,326 chunk-hash records, 495 exact V23 fixtures per variant and 738 exact V24 fixtures per variant. These are finite sampled checks, not proofs covering every coordinate or generator state. Never regenerate frozen expectations from a candidate to conceal drift.

For gameplay edits, start with the affected ownership, inventory, farming, village, automation or checkpoint suite, then broaden verification. For visual edits, use real native captures and inspect them. Report hardware/settings, frame-time distributions and variation for performance changes. This Wiki audit did not build or run gameplay tests.

## Related pages

[Building from Source](Building-from-Source) · [Contributing](Contributing) · [Performance and Optimization](Performance-and-Optimization)

## Sources

[tests/stability/CMakeLists.txt](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/tests/stability/CMakeLists.txt) · [tools/run_stability_regressions.ps1](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/tools/run_stability_regressions.ps1) · [docs/STABILITY_VALIDATION.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/STABILITY_VALIDATION.md)
