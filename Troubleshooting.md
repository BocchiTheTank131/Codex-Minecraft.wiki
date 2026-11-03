# Troubleshooting

## Before changing anything

Record the exact release, full/demo build, seed, saved generator, settings and steps to reproduce. Keep the diagnostic log and back up the complete world with matching manifest/components. Do not delete a checkpoint or mix files from different generations to try to make it load.

## Startup or graphics failure

An OpenGL context/shader failure can involve driver support, the selected GPU or the launch environment. Use a driver supporting OpenGL 3.3 and inspect the actual log message. Development builds may also be missing configured assets or matching runtime libraries; official standalone packages embed assets/static runtime but still require a working OS/driver. A source-build configuration is not evidence of a tested Linux release.

## Lost progress or failed saves

The standalone demo intentionally discards gameplay progress. In the full game, Saved means the coordinated commit completed. If saving is blocked, preserve the error/log; subsequent writes can be held back to protect recovery data. In Select World, R twice within five seconds attempts verified previous-checkpoint recovery into a separate world. Recovery can fail if no valid previous generation remains.

## Frame time and memory

| Symptom | Useful first check |
|---|---|
| Hitches during travel | Compare stationary and moving scenes; inspect generation/mesh/upload queues and save activity |
| Slow dense scenes | Reduce render distance, particles/effects or MSAA one at a time |
| High RAM/VRAM | Distinguish process memory, used geometry and reserved GPU buffer capacity |
| Slow simulation | Check active simulation range and loaded entities/machines |

Streaming presets change scheduling; High is not automatically faster on every CPU. There is no certified fixed VRAM threshold per render distance. Reused allocations can keep memory resident after travel without proving a leak. See [Performance and Optimization](Performance-and-Optimization).

## Interaction problems

Recheck configured action keys and contextual shortcuts. Locked hotbar slots are excluded from bulk transfers/trading, and a full destination can reject an action without consuming payment or rewards. Village time/stock advances only while its center is loaded and simulated. On steep terrain, local navigation can fail without teleporting the NPC.

The default installed-game log is under `%LOCALAPPDATA%\VoxelFrontier\logs`. An explicit test data-root override changes that location. Include only relevant logs and avoid exposing personal paths or unrelated data in public issues.

## Related pages

[Save System](Save-System) · [Settings](Settings) · [Known Limitations](Known-Limitations)

## Sources

[src/UserData.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/UserData.cpp) · [src/SaveFile.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/SaveFile.cpp) · [src/WorldStreaming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldStreaming.cpp) · [src/QualityOfLife.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/QualityOfLife.cpp)
