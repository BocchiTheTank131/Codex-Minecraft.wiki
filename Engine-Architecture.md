# Engine Architecture

> Main loop, 120 Hz simulation clock, threading model, and subsystems.

## Application Lifecycle & Main Loop

Voxel Frontier's execution lifecycle is coordinated by `Game.cpp`:

```text
┌─────────────────────────────────────────────────────────────────┐
│                     MAIN THREAD (Render Loop)                   │
│                                                                 │
│  [1. Input Polling] ──► GLFW events, keyboard, mouse deltas     │
│  [2. Sim Clock]     ──► Fixed 120 Hz physics & player update    │
│  [3. Logic Engine]  ──► 10 Hz automation tick & village routines│
│  [4. Buffer Upload] ──► Frame-budgeted OpenGL VBO/EBO uploads   │
│  [5. Draw Dispatch] ──► Frustum culling, terrain passes, UI     │
│  [6. Commit Check]  ──► Background save snapshot coordination   │
└───────────────┬─────────────────────────────────┬───────────────┘
                │ Dispatches Generation Requests  │
                ▼                                 ▼
┌───────────────────────────────┐ ┌───────────────────────────────┐
│    GENERATION WORKER POOL     │ │     MESHING WORKER POOL       │
│  • Multi-noise evaluation     │ │  • Greedy quad merging        │
│  • 3D density cavern carving  │ │  • Baked voxel AO computation │
│  • Structure plan templates   │ │  • 28-byte vertex formatting  │
└───────────────────────────────┘ └───────────────────────────────┘
```

## Core Engine Subsystems

### 1. Simulation Clock (`SimulationClock.h`)
* Physics, player velocity, swept collision detection, and water buoyancy simulate at a **fixed 120 Hz step (8.33 ms)**.
* Frame interpolation ensures perfectly smooth camera motion across high-refresh displays.

### 2. Digital Logic & Automation Engine (`Automation.cpp`)
* Simulates redstone power circuits, logic gates, repeaters, hoppers, and pistons at a deterministic **10 Hz tick rate**.

### 3. Decoupled Threading Architecture
* **Main Thread**: Owns the OpenGL context, windowing, UI, player simulation, and sound mixer.
* **Generation Workers**: Multi-threaded pool generating chunk block data independently.
* **Meshing Workers**: Multi-threaded pool building vertex buffers for ready chunks.
* **OpenGL Upload Budget**: Main thread caps buffer uploads per frame using a soft millisecond budget to eliminate frame stutter during high-speed travel.

## Related Pages

- [Rendering System](Rendering-System)
- [Chunk Streaming](Chunk-Streaming)
- [Save System](Save-System)

← [Building from Source](Building-from-Source) • [Wiki Home](Home) • [Rendering System](Rendering-System) →



## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
