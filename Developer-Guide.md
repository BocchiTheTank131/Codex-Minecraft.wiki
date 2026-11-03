# Developer Guide

> Architecture overview, engineering philosophy, and codebase conventions.

## Architectural Philosophy

Voxel Frontier is engineered from scratch in modern **C++17** and **OpenGL 3.3 Core Profile**. It is designed around four technical tenets:

1. **Embedded release assets**: Windows standalone builds embed runtime art and audio and statically link the MSVC runtime. A compatible OS and OpenGL driver are still required; source-development builds use their configured asset paths.
2. **Versioned generation compatibility**: The engine preserves **Generators V1 through V24 byte-for-byte**. World versions are strictly isolated.
3. **Transactional Immutable Persistence**: Saves encode coherent immutable snapshots and commit staged component files through a journaled transaction with per-file atomic replacement and a manifest.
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
* `assets/`: Runtime art, atlases and thumbnail manifests; OGG audio is under `sounds/`.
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
