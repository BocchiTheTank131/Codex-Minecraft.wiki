# Developer Guide

> Architecture overview, engineering philosophy, and codebase conventions.

## Architectural Philosophy

Voxel Frontier is engineered from scratch in modern **C++17** and **OpenGL 3.3 Core Profile**. It is designed around four technical tenets:

1. **Zero External Runtime Dependencies**: Standalone executables embed all runtime art, shaders, 64px item previews, and audio tracks directly into the binary.
2. **Byte-for-Byte Backward Compatibility**: The engine preserves **Generators V1 through V24 byte-for-byte**. World versions are strictly isolated.
3. **Transactional Immutable Persistence**: Saves are encoded from immutable background snapshots and committed atomically using staged directory renames.
4. **Thread-Safe Decoupling**: Heavy procedural generation and chunk meshing execute on background worker pools; the main thread remains responsive for input, physics, and frame-budgeted OpenGL uploads.

## Technical Stack & Dependencies

All dependencies are pinned and automatically fetched via CMake's `FetchContent`:
* **Language Standard**: C++17 (`set(CMAKE_CXX_STANDARD 17)`)
* **Graphics API**: OpenGL 3.3 Core Profile
* **Windowing & Input**: [GLFW 3.4](https://www.glfw.org/)
* **OpenGL Loader**: [GLAD 0.1.36](https://glad.dav1d.de/)
* **Mathematics**: [GLM 1.0.1](https://github.com/g-truc/glm)
* **Audio Engine**: [miniaudio 0.11.25](https://miniaud.io/)
* **Windows Packaging**: [Inno Setup 7](https://jrsoftware.org/isinfo.php)

## Directory Organization

* `include/`: Public C++ header files and interfaces.
* `src/`: C++ implementation translation units.
* `assets/`: Embedded 16×16 sprite atlases, thumbnail manifests, and OGG audio.
* `docs/`: Historical validation reports, measured benchmarks, and audit documentation.
* `tests/`: Automated regression harness and historical generator hash baselines.
* `tools/`: Offline Python utilities for thumbnail generation and validation scripts.

## Related Pages

- [Engine Architecture](Engine-Architecture)
- [Building from Source](Building-from-Source)
- [Project Structure](Project-Structure)

← [Console Commands](Console-Commands) • [Wiki Home](Home) • [Building from Source](Building-from-Source) →



## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
