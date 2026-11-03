# Asset Pipeline & Previews

> Offline thumbnail pipeline, 16x16 sprite atlases, and embedded audio.

## Asset Pipeline Overview

Windows standalone releases embed art/audio resources; development builds use configured filesystem assets. Embedded resources still need decoding/upload and runtime rendering.

## 365 Offline-Rendered 64×64 Item Previews

Every registered inventory item features a cached 64×64 pixel preview packed into a runtime atlas; `assets/inventory_previews.json` records mapping and input/output fingerprints:
* **Blocks**: Rendered in an orthographic isometric projection sampling true voxel materials, textures, and lighting.
* **Tools & Items**: Rendered with shaded pixel silhouettes and depth extrusion.
* **Offline generation**: `tools/generate_item_thumbnails.py` prepares images before packaging. Runtime UI still builds/draws textured geometry; it does not re-render each block model to generate every icon each frame. Packaging rejects missing/stale preview fingerprints.

## World & Sprite Atlases

* **World Block Textures**: 16×16 pixel art tiles packed into an embedded block atlas.
* **Item Sprites**: 16×16 pixel art sprites stored in `assets/inventory_atlas_16.png`.
* **Billboard Sprites**: Upright camera-facing PNG sprites for the four hostile entities.

## Audio Pipeline

* **Sound Effects**: Positional sound effects for mining, footsteps, combat, tools, and weather.
* **Streaming Music**: Background piano and atmospheric ambient music streamed continuously via **miniaudio** from `sounds/background/`.

## Related Pages

- [Rendering System](Rendering-System)
- [Developer Guide](Developer-Guide)
- [Blocks & Items](Blocks-and-Items)

← [Save System](Save-System) • [Wiki Home](Home) • [Testing and Validation](Testing-and-Validation) →

## Sources and scope

[README.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/README.md).
