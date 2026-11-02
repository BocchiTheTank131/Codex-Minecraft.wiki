# Settings

Use Settings from the main menu or pause menu. The installed game persists settings; the standalone demo keeps session changes without saving them as gameplay progress.

## Video and interface

| Setting | Source default | Range / choices |
|---|---|---|
| Render distance | 8 | 2–64 chunks |
| Simulation distance | 8 | 2–32 chunks |
| FOV | 74 | 55–105 degrees |
| Brightness | 50% | 0–100%; separate from Fullbright |
| Graphics preset | Custom | Low / Medium / High / Custom |
| Chunk streaming | Auto | Auto / Low / Balanced / High |
| MSAA | Off | Off / 2× / 4× |
| Frame limit | Uncapped | 0 / 30 / 60 / 120 |
| VSync | On | Off / On |
| UI scale | Auto | Auto / Small / Normal / Large |

FOV is supplied to the perspective projection; it should not be described as a separately measured horizontal angle. Presets adjust multiple quality settings. Lower settings can reduce optional shading, particles and streaming work but do not establish a specific FPS gain or prove that all mesh AO calculations stop.

LOD, occlusion, terrain memory budget, entity distance, particle density, effects, hints and placement previews provide additional tuning. Change one setting at a time when investigating performance.

## Audio, weather and controls

Master, music, SFX, passive-mob and hostile-mob categories are separately adjustable. Music playback scales by `Master × Music × 0.30`. Do not infer an additional Weather Volume slider from the existence of rain sounds.

Weather settings include cycle, snow accumulation, precipitation quality/density, wind, fog, lightning effects and flash intensity. Weather Off bypasses precipitation rendering work. Controls displays the configurable action bindings; contextual navigation keys are described in their relevant guide.

## Related pages

[Controls](Controls) · [Weather](Weather) · [Performance and Optimization](Performance-and-Optimization)

## Sources

[include/Settings.h](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/include/Settings.h) · [src/Settings.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Settings.cpp) · [src/Renderer.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Renderer.cpp) · [src/WeatherRenderer.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/WeatherRenderer.cpp)
