# Frequently Asked Questions

> Answers to common questions regarding gameplay and design.

## General Questions

### Q: Is Voxel Frontier a Minecraft mod, clone, or fork?
**A:** Voxel Frontier is **not** a mod, fork, or clone. It is an independent game built completely from scratch in modern **C++17** and **OpenGL 3.3 Core Profile**, using standard libraries like GLFW, GLAD, GLM, and miniaudio. It was authored cooperatively through ChatGPT Codex.

### Q: Why are the hostile mobs Bocchi the Rock! characters?
**A:** Voxel Frontier features four unique hostile mobs inspired by the characters of *Bocchi the Rock!* (Hitori Gotoh, Kita Ikuyo, Nijika Ijichi, and Ryo Yamada). They are rendered as camera-facing 1.75-block pixel-art billboard sprites with custom AI behaviors (explosive stalking, long-range melee pursuit, sniper arrow attacks, and cliff climbing).

### Q: Does Voxel Frontier support multiplayer?
**A:** No. Voxel Frontier is currently a single-player sandbox. Multiplayer networking is not implemented.

## Gameplay & World Generation

### Q: Why do older worlds look different from new worlds?
**A:** Voxel Frontier strictly preserves **Generators V1 through V24 byte-for-byte**. When you open a world created in an earlier version, the engine detects its saved generator version and uses that exact algorithm for all newly generated chunks. New features (such as Generator V24 puzzle chambers or V23 mountain ranges) generate only in worlds created under those generator versions.

### Q: Why did my world reset in the Standalone Demo?
**A:** The standalone demo (`Windows-Standalone.exe`) is designed to be completely **stateless**. It runs strictly in memory and does not write save files to disk. To keep your worlds, install the full game using `Windows-Setup.exe`.

### Q: How do I find underground chambers and ancient ruins?
**A:** Craft a **Surveyor Compass** using a Surveyor Token, copper, and iron. Using the tool reports a bounded planned target as a bearing/waypoint without forcing distant chunks to generate; it is not an ore scanner.

## Technical & Saves

### Q: What should I do if a save becomes corrupted after a crash?
**A:** Voxel Frontier includes a built-in checkpoint recovery tool. In the **Select World** menu, select the affected world and press **`R` twice within 5 seconds**. If a valid previous checkpoint exists, the engine will safely clone the backup into a new world named `world-<id>-recovered`.

### Q: Can I run Voxel Frontier on integrated graphics?
**A:** OpenGL 3.3 support is necessary but does not guarantee acceptable performance. Try a low render distance and MSAA Off, then adjust effects and streaming. Integrated-GPU performance is not certified by this documentation pass.

## Related Pages

- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
- [Save System](Save-System)

← [Settings](Settings) • [Wiki Home](Home) • [Troubleshooting](Troubleshooting) →



## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
