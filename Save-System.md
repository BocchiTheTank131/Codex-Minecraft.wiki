# Save system and recovery

Coherent snapshots, coordinated checkpoint commits and verified previous-generation recovery.


## Checkpoint lifecycle

The main thread captures a coherent immutable snapshot. A background encoder owns that snapshot, validates/stages components and prepares their manifest. The commit path uses a writer lock, staged temporary files, a recovery journal and **per-file atomic replacement**, not a single atomic directory swap. The manifest identifies one complete generation and records each component's byte count and 64-bit FNV-1a-style signature (offset 14695981039346656037; prime 1099511628211).

The previous complete generation is retained using hard links where possible or copied backups. An interrupted commit is recovered through the journal; successful save status is reported only after the coordinated commit completes. Save failures apply backpressure and expose a reason rather than pretending progress was saved. These mechanisms do not guarantee recovery from arbitrary disk loss or corruption of both generations.

## Persistent records

| Signature | Responsibility |
|---|---|
| AUT1 | Automation state |
| BDP1 | Bounded deferred building drops |
| ERL1 | Exploration/journal/relic progression |
| ENC1 | Tagged encounter progress |
| VLG1 | Settlement state, reputation, supplies and project funding |
| VIN1 | NPC associations and related village state |

These records participate in the existing checkpoint components; they are not instructions to create independent sidecars. Terrain generators remain versioned per world. Registry IDs and metadata must survive inventory/container transfers and save reloads.

## Player recovery

The full game attempts autosave after its 12-second interval when saving is eligible; this is not a guaranteed write every 12 seconds under failure or backlog. Normal save/exit uses the same coordination. Keep a separate backup before troubleshooting a damaged world.

In world selection, the explicit recovery action requires a second R within five seconds. It verifies the previous checkpoint and creates a separate recovered world, preserving the source. If verification fails, do not manually mix component files from different generations. The standalone demo does not persist gameplay progress.


## Related pages

[Troubleshooting](Troubleshooting) · [Installation](Installation) · [Testing and Validation](Testing-and-Validation)


## Sources and scope

[src/SaveFile.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/SaveFile.cpp) · [src/SaveSnapshot.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/SaveSnapshot.cpp) · [src/Game.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Game.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
