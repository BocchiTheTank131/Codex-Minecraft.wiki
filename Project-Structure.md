# Project Structure & Source Map

> Directory layout, subsystem mapping, and file responsibilities.

## Source Code Map

```text
Codex-Minecraft/
├── assets/                     # Runtime art, atlases and preview manifests
├── include/                    # Public C++ header declarations
│   ├── Adventure.h             # Relic chambers, puzzles, adventure journal
│   ├── Automation.h            # Digital logic, wires, repeaters, pistons, hoppers
│   ├── Biome.h                 # 35 biome definitions, climate curves, foliage colors
│   ├── Block.h                 # 32-bit block state definitions and properties
│   ├── Building.h              # Slabs, stairs, furniture, signs, and placement
│   ├── CommandSystem.h         # Console parser, tokenization, autocomplete
│   ├── Definitions.h           # Item and block registries, tools, fuel values
│   ├── GeneratorVersion.h      # Versioned generator declarations (V1-V24)
│   ├── InputManager.h          # GLFW input routing and custom keybindings
│   ├── Player.h                # First-person physics, collision, camera
│   ├── Renderer.h              # OpenGL 3.3 Core shader passes and buffer management
│   ├── SaveFile.h              # Atomic checkpoint serialization and recovery
│   ├── Settings.h              # Video, audio, controls, and weather configuration
│   ├── Survival.h              # Inventory, crafting recipes, health, hunger
│   ├── TerrainVertex.h         # Packed 28-byte vertex definitions
│   ├── Villages.h              # Village settlement state, barter, NPC routines
│   └── World.h                 # Chunk maps, voxel lighting, multi-noise generators
├── src/                        # C++ translation units
│   ├── main.cpp                # Program entry point and runtime flags
│   ├── Game.cpp                # Core application loop, frame timing, state machine
│   ├── World.cpp               # Terrain generation algorithms (V1-V24)
│   ├── Renderer.cpp            # Shaders, resource management and draw dispatch
│   └── ...                     # Subsystem implementations
├── tests/                      # Automated stability, regression, and benchmark suites
│   ├── fixtures/               # Frozen historical generator hash tables
│   └── stability/              # Native production-object-linked regression drivers
├── tools/                      # Offline asset generators and audit scripts
├── CMakeLists.txt              # Primary CMake build script
├── package_release.ps1         # Automated release packaging pipeline
└── README.md                   # Project documentation
```

## Related Pages

- [Developer Guide](Developer-Guide)
- [Engine Architecture](Engine-Architecture)
- [Contributing Guidelines](Contributing)

← [Performance and Optimization](Performance-and-Optimization) • [Wiki Home](Home) • [Contributing Guidelines](Contributing) →

## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).
