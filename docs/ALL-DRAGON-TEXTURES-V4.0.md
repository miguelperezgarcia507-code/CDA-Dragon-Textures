# All Dragon Textures v4.0 — complete build report

## Build artifact

- File: `CDA_Dragon_Texture_Overhaul_v4.0_ALL-DRAGONS_NATIVE.zip`
- Target: Minecraft 1.20.1 / Forge 47.x
- `pack.mcmeta`: pack format 15
- ZIP size: 23,606,584 bytes (about 22.51 MiB)
- PNG overrides: 1,024

The ZIP is attached separately in the ChatGPT conversation. It is not stored as a binary in this repository because it contains modified third-party mod art.

## Full coverage by mod

| Installed mod | PNG files |
|---|---:|
| Ice and Fire 2.1.13-1.20.1-beta-5 | 342 |
| Dragon Variants 1.0.2 | 156 |
| Poison Dragons 0.5 | 80 |
| Water Dragons / InF Expansion 1.0.0 | 446 |
| **Total** | **1,024** |

These are all PNG assets inside the four selected dragon entity texture roots from the exact JARs in the supplied Mods 3.zip snapshot.

## Coverage by texture role

| Texture role | PNG files |
|---|---:|
| Dragon body atlases (including stages and sleeping/scarred states where present) | 516 |
| Eyes | 143 |
| Dragon armor/body armor atlases | 168 |
| Mouth, gender and other overlays | 123 |
| Skeletons | 36 |
| Eggs | 35 |
| Breath/entity effects | 3 |
| **Total** | **1,024** |

Every body colour/family and growth-stage texture present in those roots is included. This also covers the matching auxiliary files rather than only the adult body maps.

## Resolution and UV policy

| Source dimensions | Output dimensions | Count |
|---|---|---:|
| 512×256 | 512×256 | 978 |
| 64×32 | 64×32 | 38 |
| 64×64 | 64×64 | 3 |
| 128×64 | 128×64 | 4 |
| 160×160 | 160×160 | 1 |

All 1,024 outputs keep their source dimensions, alpha channel and resource path. The original UV island layout is unchanged. No texture is enlarged or reduced.

## Material-specific treatment

- **Body atlases:** controlled elemental colour grade, layered scale shading and restrained wing-membrane grain.
- **Armor atlases:** subtle forged/brushed material shading; no body-scale pattern painted across armor.
- **Eye maps:** small contrast/sharpness adjustment to retain pupil and highlight definition.
- **Skeleton maps:** restrained bone-toned shading.
- **Eggs:** mild contrast refinement while keeping their original palette.
- **Overlays:** conservative contrast treatment to preserve alignment and transparency.
- **Effects:** very restrained contrast change; no new animation or emissive rendering.

No shaders, model geometry, animation systems, entities, AI, particles or extra client mods are added.

## Automated validation performed

- All four JARs were read from the supplied Mods 3.zip.
- The complete target roots yielded exactly 1,024 PNG files.
- All 1,024 files were written to the resource pack with matching namespaces and relative paths.
- No duplicate resource-pack paths were found.
- ZIP CRC/integrity test passed.
- All 1,024 PNGs decoded and passed image verification.
- Every output retained its exact source dimensions.
- Pack metadata uses format 15 for Minecraft 1.20.1.

## Not yet verified

- The pack has not yet been rendered inside Minecraft with all four mods active.
- In-game screenshots are still needed to verify that each mod renderer selects the intended override and that all overlays align on the actual 3D models.
- This is a texture-only pack; dragon models, animations, AI and behaviour are unchanged.

## Distribution note

This is a private-server working build. In particular, Poison Dragons' JAR metadata marks its assets All Rights Reserved. Before distributing modified assets to other players or publishing the ZIP, check the permissions for each texture set with the relevant mod authors.
