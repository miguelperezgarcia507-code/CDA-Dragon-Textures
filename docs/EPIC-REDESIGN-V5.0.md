# CDA Dragon Texture Overhaul v5.0 — EPIC redesign

## Build artifact

- File: `CDA_Dragon_Texture_Overhaul_v5.0_EPIC_LOW-END.zip`
- Minecraft 1.20.1 / Forge 47.x
- Pack format 15
- ZIP size: 23,129,220 bytes (about 22.06 MiB)
- 1,024 PNG texture overrides

## Coverage

| Mod | Files |
|---|---:|
| Ice and Fire | 342 |
| Dragon Variants | 156 |
| Poison Dragons | 80 |
| Water Dragons / InF Expansion | 446 |
| **Total** | **1,024** |

| Asset type | Files |
|---|---:|
| Body atlases | 516 |
| Eyes | 143 |
| Armor | 168 |
| Overlays | 123 |
| Skeletons | 36 |
| Eggs | 35 |
| Effects | 3 |
| **Total** | **1,024** |

## Visual changes

- Body atlases: stronger scale domes, raised highlights and deeper scale grooves; low-amplitude grain prevents the surface from reading as a flat repeating grid.
- Wings: directional membrane ribs and leathery striation in the wing UV region.
- Armor: forged/hammered micro-facets and stronger bevel separation rather than applying a body scale pattern.
- Skeletons: material-specific bone shading and surface definition.
- Eyes: stronger iris/pupil contrast while retaining the original small texture dimensions.
- Eggs, overlays and effects: conservative material-specific contrast treatment.

Colour grades are applied by the source mod and family path (fire, ice, storm, poison, water, abyss, reaper and other supported palettes). Original hue identity is retained.

## Technical constraints

- Source image dimensions retained.
- Original UV positions and resource paths retained.
- Original alpha channel retained.
- No new geometry, models, shaders, entities, AI, particles or animations.
- No upscaling; texture resolution is unchanged from the source mods.

## Automated checks

- 1,024 PNG overrides created from the exact selected texture roots in the supplied Mods 3.zip.
- ZIP CRC check passed.
- All 1,024 PNGs decoded and passed image verification.
- No duplicate resource paths.
- Original dimensions and alpha channel preserved by the processing pipeline.

## Important limitation

The preview compares 2D UV atlases, not rendered dragons. The pack has not yet been validated inside Minecraft. In-game screenshots are required to judge the result on each model, check overlays, and identify UV islands that need hand-painted corrections. Procedural scale relief is a broad first-pass treatment; truly bespoke, cinematic results may require manual painting of key species and their wing/head regions.

Private-server working build. Confirm each mod's asset license before redistributing modified textures.
