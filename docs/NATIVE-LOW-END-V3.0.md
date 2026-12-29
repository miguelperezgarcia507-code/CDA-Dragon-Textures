# Native Low-End v3.0 — build report

## Build artifact

- File: `CDA_Dragon_Texture_Overhaul_v3.0_LOW-END_NATIVE-512x256.zip`
- Target: Minecraft 1.20.1 / Forge 47.x
- `pack.mcmeta`: pack format 15
- ZIP size: 21,721,091 bytes (20.71 MiB)
- Modified PNG overrides: 516

The ZIP is delivered separately in the current ChatGPT conversation. It is not stored as a binary in this repository because it contains modified third-party mod art.

## Coverage by mod

| Mod | Modified body atlases |
|---|---:|
| Ice and Fire | 142 |
| Dragon Variants | 108 |
| Poison Dragons | 45 |
| Water Dragons / InF Expansion | 221 |
| **Total** | **516** |

All four installed dragon mods are covered. The included body maps cover ordinary, sleeping and scarred states where those files exist.

## What is changed

- Body atlas surface treatment: clearer raised-scale shading, layered highlights and recessed scale seams.
- Wing UV regions: restrained leathery grain and membrane rib definition.
- Elemental colour grading: individual fire, ice, lightning, poison, water, abyssal, reaper and variant-family treatments.
- Existing texture identity: the original species and variant palette is preserved rather than replaced with a single recolour.

The changes are procedural texture edits constrained to the original opaque UV pixels. The alpha channel and resource paths are kept; models and geometry are not changed.

## What is deliberately left original

| Asset type | Count | Reason |
|---|---:|---|
| Eye maps | 143 | Preserve tiny highlights and alignment exactly. |
| Armor | 168 | Avoid applying body-scale material to metal/armor assets. |
| Skeletons | 36 | Keep mod-authored bone/death appearance. |
| Eggs | 35 | Preserve egg material and colours. |
| Breath/effects | 3 | Preserve authored transparency and effect colours. |
| Separate overlays | 123 | Avoid altering mouth, male and other overlay layers. |

These assets are not replaced by the pack; Minecraft continues to load the original files from the installed mod JARs.

## Resolution and performance

| Source atlas size | Output size | Count |
|---|---|---:|
| 512×256 | 512×256 | 507 |
| 64×32 | 64×32 | 4 |
| 128×64 | 128×64 | 3 |
| 64×64 | 64×64 | 2 |

The pack does not upscale any texture. The 512×256 body maps use the same dimensions already shipped by the mods, so the pack does not increase texture resolution or GPU allocation relative to the original assets. It also introduces no shader requirements, new models, animations, entities, AI or particle systems.

This does not guarantee a particular FPS: visible dragon count, model animation, render distance, other mods and graphics settings remain relevant.

## Automated validation performed

- ZIP integrity test passed.
- All 516 PNGs decoded and passed image verification.
- Every override path was collected from the actual installed JARs.
- All modified textures retain their original dimensions.
- Pack metadata uses format 15 for Minecraft 1.20.1.

## Not yet verified

- The pack has not yet been rendered in Minecraft with all four mods active.
- In-game screenshots are still needed to check the appearance on the actual 3D models and confirm that the resource paths are selected by each renderer.
- This build changes textures only; model geometry, animations, AI and dragon behaviour remain untouched.

## Rights note

This is a private-server working build. In particular, Poison Dragons' JAR metadata marks its assets All Rights Reserved. Do not publicly redistribute modified Poison Dragons textures unless the author permits it. Check the asset-level terms for each mod before sharing the pack outside your private server.
