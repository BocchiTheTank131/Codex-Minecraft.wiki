# Installation

## Choose a download

Download from the [official releases](https://github.com/BocchiTheTank131/Codex-Minecraft/releases). The current published baseline is **v2.20.0**; local v2.20.1 changes are not an official release. Use the assets from the same release:

| File | Purpose |
|---|---|
| Windows-Setup.exe | Full installed game with persistent worlds/settings |
| Windows-Standalone.exe | Single-file demo with temporary gameplay sessions |
| SHA256SUMS.txt | Checksums for the two executables |

The distributed binaries target Windows x64 and require a functioning OpenGL 3.3 driver. Exact minimum RAM, CPU clock and VRAM requirements have not been established by this documentation review. Source-build instructions are separate from validated packaged platform support.

## Verify and install

Compare the downloaded file's hash with its named entry in SHA256SUMS.txt:

```powershell
Get-FileHash .\VoxelFrontier-v2.20.0-Windows-Setup.exe -Algorithm SHA256
```

Run the installer and follow its shortcut/install-location choices. Keep a backup of existing worlds before an upgrade. Program files and saved user data are separate; uninstalling program files is not a request to delete world data.

## User data

The default Windows data root is `%LOCALAPPDATA%\VoxelFrontier`. World selection manages separate world folders; logs and captures have their own locations. The coordinated checkpoint includes world, inventory, player, entities and navigation components plus their manifest. Automation, exploration and village records belong to their existing checkpoint components; do not create or expect independently invented voxel_villages or voxel_structures sidecars.

For backups, close the game and copy the whole world/profile, retaining the manifest and matching component files. To diagnose a failure, preserve logs and report the version, full/demo build and what happened. See [Save System](Save-System) before attempting recovery.

The demo discards gameplay progress on return/relaunch. It is not a promise of zero disk writes for logs or explicit captures.

## Related pages

[Getting Started](Getting-Started) · [Building from Source](Building-from-Source) · [Troubleshooting](Troubleshooting) · [Save System](Save-System)

## Sources

[src/UserData.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/UserData.cpp) · [src/WorldLibrary.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WorldLibrary.cpp) · [package_release.ps1](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/package_release.ps1) · [src/SaveFile.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/SaveFile.cpp)
