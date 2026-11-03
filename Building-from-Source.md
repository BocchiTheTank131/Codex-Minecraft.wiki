# Building from Source

> Compilation instructions for Windows (MSVC) and Linux (GCC/Clang).

## Prerequisites

* **CMake**: Version 3.20 or newer.
* **C++17 Compiler**: a compatible MSVC, GCC or Clang toolchain. The Windows release packaging uses MSVC; exact GCC/Clang minimum versions are not established here.
* **Git**: For source versioning and automatic FetchContent downloads.
* **OpenGL Driver**: Graphics hardware supporting OpenGL 3.3 Core Profile.

## Windows Build (Visual Studio / MSVC)

Check `cmake --version` and `cmake --help` first; choose an installed supported generator. The examples use Visual Studio 18 2026 x64, the current packaging default. Open PowerShell in the repository root:

```powershell
# 1. Configure CMake build directory
cmake -S . -B build -G "Visual Studio 18 2026" -A x64

# 2. Build Release executable (multi-threaded)
cmake --build build --config Release --parallel 4

# Launch from the repository root so development assets resolve
.\build\Release\VoxelFrontier.exe
```

For regression gameplay, use the isolated profile and marker procedure in [Testing and Validation](Testing-and-Validation). The ordinary launch above uses your normal development profile.

### Standalone Release Configurations
To build the single-file executables with embedded assets and static MSVC runtime:

```powershell
# Full persistent game installer binary
cmake -S . -B build/installed-release -G "Visual Studio 18 2026" -A x64 -DVOXEL_STANDALONE=ON -DVOXELFRONTIER_STANDALONE_DEMO=OFF
cmake --build build/installed-release --config Release --parallel 4

# Stateless standalone demo binary
cmake -S . -B build/standalone-demo-release -G "Visual Studio 18 2026" -A x64 -DVOXEL_STANDALONE=ON -DVOXELFRONTIER_STANDALONE_DEMO=ON
cmake --build build/standalone-demo-release --config Release --parallel 4
```

## Linux source-build example (not a verified packaged release)

```bash
# 1. Install development dependencies (Debian/Ubuntu)
sudo apt-get update
sudo apt-get install -y build-essential cmake git xorg-dev libglu1-mesa-dev

# 2. Configure and compile
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel $(nproc)

# 3. Run executable
./build/VoxelFrontier
```

## Official Packaging Script

To compile both Release configurations and build the Inno Setup installer:

```powershell
# Install Inno Setup 7 via winget (one-time setup)
winget install --id JRSoftware.InnoSetup.7 -e --scope user --silent

# Run automated packaging script
.\package_release.ps1 -BuildJobs 4
```
Compiled artifacts are output to `dist/`:
* `VoxelFrontier-vX.Y.Z-Windows-Setup.exe`
* `VoxelFrontier-vX.Y.Z-Windows-Standalone.exe`
* `SHA256SUMS.txt`

## Related Pages

- [Developer Guide](Developer-Guide)
- [Engine Architecture](Engine-Architecture)
- [Testing & Validation](Testing-and-Validation)

← [Developer Guide](Developer-Guide) • [Wiki Home](Home) • [Engine Architecture](Engine-Architecture) →

## Sources and scope

[CMakeLists.txt](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/CMakeLists.txt) · [package_release.ps1](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/package_release.ps1).
