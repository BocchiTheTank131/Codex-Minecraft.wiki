# Engine architecture

Game owns the window, input routing, player, world and coordinated subsystem updates. Production declarations are in `include/`; the CMake executable target determines which implementation files are active.

## Main thread and workers

```mermaid
flowchart TD
    Input[GLFW input and UI] --> Game[Main thread Game]
    Game --> Sim[Player and loaded world simulation]
    Game --> Gen[Generation worker queue]
    Gen --> Integrate[Main thread integration]
    Integrate --> Mesh[Immutable mesh snapshots and workers]
    Mesh --> Upload[Graphics thread upload and rendering]
    Game --> Snapshot[Coherent save snapshot]
    Snapshot --> Save[Background encoding and checkpoint commit]
    Save --> Status[Main thread save status]
```

Generation workers compute terrain data; mesh workers consume immutable block/light halos. Live-world mutation, integration, OpenGL uploads and rendering remain coordinated on the main/graphics thread. Audio playback is handled through miniaudio's engine, not a claim that the main thread performs all mixing.

## Simulation and overload

SimulationClock advances in 1/120-second steps with at most 32 steps per rendered frame. It retains up to two seconds of debt; sustained overload beyond that explicitly drops excess. This limits runaway catch-up but is not a guarantee of perfect smoothness or unlimited real-time simulation fidelity. Automation uses 0.1-second ticks; other systems have their own bounded update cadences.

Player motion resolves collision against actual block geometry. Spectator has a separate noclip branch. Streaming, gameplay and save state cross stages through explicit ownership and revision checks; a worker does not call OpenGL or encode mutable world pointers.

See [Save System](Save-System) for the journal, manifest and per-file replacement transaction. It does not atomically rename an entire world directory. Settings and profiling options alter work budgets, not the stored generator identity.

## Related pages

[Developer Guide](Developer-Guide) · [Chunk Streaming](Chunk-Streaming) · [Save System](Save-System) · [Rendering System](Rendering-System)

## Sources

[src/Game.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Game.cpp) · [include/SimulationClock.h](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/include/SimulationClock.h) · [src/WorldStreaming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldStreaming.cpp) · [src/SaveSnapshot.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/SaveSnapshot.cpp) · [src/SaveFile.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/SaveFile.cpp)
