# Low-End Overhaul v1.2 — build report

## Build artifact

- File: `CDA_Dragon_Texture_Overhaul_v1.2_LOW-END_256x128.zip`
- Target: Minecraft 1.20.1 / Forge 47.x
- `pack.mcmeta`: pack format 15
- ZIP size: 7,135,986 bytes (about 6.8 MiB)
- Total PNG overrides: 1,024

The binary ZIP is attached separately in the ChatGPT conversation. It is not committed to this repository because it contains modified copies of third-party mod art.

## Exact coverage from the supplied JAR snapshot

| Mod | PNG overrides |
|---|---:|
| Ice and Fire 2.1.13-1.20.1-beta-5 | 342 |
| Dragon Variants 1.0.2 | 156 |
| Poison Dragons 0.5 | 80 |
| Water Dragons / InF Expansion 1.0.0 | 446 |
| **Total** | **1,024** |

The resource pack reproduces the exact namespace and relative path of each selected source PNG inside `assets/`.

## Resolution policy

| Source dimensions | Output dimensions | Count |
|---|---|---:|
| 512×256 | 256×128 | 978 |
| 64×32 | 64×32 | 38 |
| 64×64 | 64×64 | 3 |
| 128×64 | 128×64 | 4 |
| 160×160 | 160×160 | 1 |

The main 512×256 atlases use one quarter of their former pixel count. This reduces raw RGBA pixel payload for those atlases by 75% before mipmaps and GPU allocation. It is a texture-memory/loading optimization, not a promise of 75% more FPS.

## Art treatment

- Preserve each original namespace, file path and UV island placement.
- Reduce atlas resolution to 256×128 rather than upscaling.
- Add a compact, low-amplitude overlapping-scale relief to body and armor textures.
- Apply controlled shadow/highlight grading by elemental family while retaining each variant's base colours.
- Give large lower wing UV islands restrained membrane rib detail.
- Keep eye overlays, sleeping textures, skeletons, eggs, small effects and already-small textures at their appropriate low-cost treatment.
- No shaders, emissive layers, animation sheets, model changes, entity spawns or extra client mods.

## Automated validation performed

- ZIP integrity test passed.
- All 1,024 PNGs decoded and passed image verification.
- Every texture path was drawn from the actual installed JAR folder inventory.
- All 978 512×256 atlases were output at 256×128; 46 smaller images retained their source dimensions.
- `pack.mcmeta` contains pack format 15.

## Not yet verified

- The pack has **not** been tested inside Minecraft with all four mods active.
- A texture path can exist in the JAR but still be conditionally selected by a renderer; visual confirmation in-game remains necessary.
- The preview image shows UV atlases, not rendered dragon models. Model geometry and animations are unchanged.

## Rights note

This is a private-server working build. In particular, Poison Dragons' JAR metadata marks its assets All Rights Reserved. Do not publicly redistribute modified Poison Dragons textures unless the author permits it. Check the asset-level terms for each mod before publishing the pack publicly.
