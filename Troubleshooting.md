# Troubleshooting & Diagnostics

> Solutions for graphics, performance, crash, and save issues.

## Crash on Startup

### 1. "OpenGL 3.3 Core Profile Failed to Initialize"
* **Cause**: Your graphics card or installed display driver does not support OpenGL 3.3 Core Profile.
* **Resolution**:
  * Update your GPU drivers directly from NVIDIA, AMD, or Intel.
  * On laptops with dual GPUs (Intel + NVIDIA/AMD), ensure Voxel Frontier is configured in Windows Graphics Settings to use the "High Performance" dedicated GPU.

### 2. Missing MSVC Runtime Errors
* **Cause**: Running unbundled development builds without MSVC redistributables.
* **Resolution**: Official release packages (`Windows-Setup.exe` and `Windows-Standalone.exe`) statically link the MSVC runtime. If running a custom build from source, install the *Visual C++ 2015–2022 Redistributable (x64)*.

## Save Recovery & Data Integrity

### Recovering a Failed Checkpoint
If a world crashes during saving or experiences sudden power loss:
1. Launch Voxel Frontier and click **PLAY**.
2. In the **Select World** list, highlight the damaged world.
3. Press **`R` twice within 5 seconds**.
4. If a valid verified checkpoint exists, the engine will create an isolated recovery world (`world-<id>-recovered`) and leave the original files untouched.
5. Launch the recovered world to verify your progress.

## Performance & Stuttering

| Symptom | Primary Cause | Recommended Fix |
|---|---|---|
| **Periodic frame hitching while moving** | Render distance too high for CPU meshing workers | Lower Render Distance to 8–12 chunks; set Chunk Streaming to *Balanced* or *High*. |
| **Low average FPS in dense forests** | High foliage vertex counts and voxel AO sampling | Set Graphics Preset to *Low* (disables baked AO); set MSAA to *Off*. |
| **High GPU VRAM usage** | Render distance set to 32 or 64 chunks | Extreme render distances require 4GB+ dedicated VRAM. Keep render distance at 12–16 chunks on modest hardware. |

## Diagnostics & Engine Logs

When diagnosing engine issues, inspect the primary log file located at:
```text
%LOCALAPPDATA%\VoxelFrontier\logs\VoxelFrontier.log
```
The log records GPU vendor information, active OpenGL extensions, worker pool initialization, save checkpoint verification results, and any shader compilation errors.

## Related Pages

- [Settings](Settings)
- [Performance & Optimization](Performance-and-Optimization)
- [Save System](Save-System)

← [FAQ](FAQ) • [Wiki Home](Home) • [World Generation](World-Generation) →



## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
