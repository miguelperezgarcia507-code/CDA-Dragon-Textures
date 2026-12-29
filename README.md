# CDA Dragon Textures

**Crónicas del Abismo — Dragon Texture Overhaul**

A low-overhead, high-contrast fantasy dragon texture pack for Minecraft 1.20.1 Forge.

## Target mods

- Ice and Fire 2.1.13-1.20.1-beta-5
- Dragon Variants 1.0.2
- Poison Dragons 0.5
- Water Dragons / InF Expansion 1.0.0

## v5.0 — EPIC texture redesign

This is a full replacement of all 1,024 selected PNG assets in the four installed dragon texture roots.

- Stronger, sculpted scale relief with visible raised plates and dark seams.
- Stronger cinematic elemental grading while preserving the original family palette.
- Wing membranes with directional ribbing and leathery grain.
- Separate material treatments for body, armor, skeleton, eyes, eggs, overlays and effects.
- All source dimensions, alpha channels, resource paths and UV layouts are preserved.
- No shaders, extra models, entities, AI, particles or animation systems.

The goal is more visible texture character without requiring higher-resolution atlases or extra rendering features. This should not increase texture resolution over the original mods. Actual FPS depends on the number of visible dragons and the rest of the modpack.

## Coverage

| Mod | PNGs |
|---|---:|
| Ice and Fire | 342 |
| Dragon Variants | 156 |
| Poison Dragons | 80 |
| Water Dragons / InF Expansion | 446 |
| **Total** | **1,024** |

## Validation and limitations

All 1,024 PNG files decode successfully, the ZIP integrity check passes, and source dimensions and resource paths are retained. The pack still requires in-game testing to verify renderer selection and how the UV atlas edits look on the actual 3D models.

The ZIP is delivered separately in the ChatGPT conversation and is not committed as a binary because it contains modified third-party mod art. Check individual mod asset permissions before distributing it beyond a private server.

See [the v5.0 report](docs/EPIC-REDESIGN-V5.0.md).

## Current branch

`release/v5.0-epic-texture-redesign`
