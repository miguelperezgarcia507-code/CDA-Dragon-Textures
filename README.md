# CDA Dragon Textures

**Crónicas del Abismo — Dragon Texture Overhaul**

A performance-conscious texture overhaul for the dragon creatures installed in Crónicas del Abismo 3.

> This is a resource-pack project, not a datapack. Entity textures are client assets. The intended delivery is one resource-pack ZIP served by the Minecraft server, so players can download it when joining instead of installing files manually.

## Target environment

- Minecraft 1.20.1
- Forge 47.x
- Ice and Fire 2.1.13-1.20.1-beta-5
- Dragon Variants 1.0.2
- Poison Dragons 0.5
- InF Expansion / Water Dragons 1.0.0

See [the mod compatibility inventory](docs/MOD-INVENTORY.md).

## Visual target

Grounded, cinematic high-fantasy dragons inspired by the material definition and presence of *Game of Thrones*, without photorealism. The art direction prioritizes readable scale patterns, distinct hide/belly/horn/wing materials, and elemental palettes that preserve each dragon's identity.

No shaders, unnecessary emissives, animated overlays or 3D model replacements are required.

## Performance profile

The current lite pilot is **256×128 per dragon atlas**, reduced from the original pilot's 512×256:

- 75% fewer texture pixels per atlas;
- indexed PNGs with up to 256 palette entries;
- original UV layout and file paths preserved;
- transparency retained;
- no animated texture sheets or extra render features.

This is aimed at the owner's Intel Core i5-10500, Intel UHD Graphics 630 integrated GPU and 8 GB RAM. Lower texture memory does not guarantee a direct FPS gain; entity count, model animation, render distance and shaders can be larger factors.

## Project structure

- docs/MOD-INVENTORY.md — mod versions, namespaces and texture roots.
- docs/ART-DIRECTION.md — visual language and design rules.
- docs/TEXTURE-PIPELINE.md — workflow and quality checks.
- docs/PILOT-LOG.md — pilot contents, technical checks and coverage gaps.
- LICENSES/ASSET-RIGHTS.md — upstream asset and redistribution precautions.
- pack/ — resource-pack working directory.

## Pilot builds

- **v0.2:** 512×256 source-resolution pilot.
- **v0.3 Lite:** 256×128 low-memory pilot. The ZIP is attached separately in the ChatGPT conversation as `CDA_Dragon_Texture_Pilot_v0.3_256x128.zip`; the binary ZIP has not been committed to this repository.

Both are partial test builds, not complete releases. The v0.3 build currently overrides six adult/elder body textures only. Other ages, variants, eyes, sleeping/scarred states, skeletons, overlays and armour textures remain pending. In-game verification with the exact installed mod JARs is also pending.

## Working title

**CDA — Dragon Texture Overhaul**
