# CDA Dragon Textures

**Crónicas del Abismo — Dragon Texture Overhaul**

A performance-conscious, cinematic high-fantasy texture overhaul for the dragon content in Crónicas del Abismo 3.

> This is a **resource pack**, not a datapack. Entity textures are client assets. The intended delivery is one ZIP offered by the Minecraft server when a player joins.

## Target environment

- Minecraft 1.20.1
- Forge 47.x
- Ice and Fire 2.1.13-1.20.1-beta-5
- Dragon Variants 1.0.2
- Poison Dragons 0.5
- InF Expansion / Water Dragons 1.0.0

The installed JARs were inspected from the supplied Mods 3.zip snapshot. See [the compatibility inventory](docs/MOD-INVENTORY.md).

## Visual direction

The aim is imposing, readable high-fantasy dragons rather than photorealism:

- sculpted scale shading and stronger material separation;
- leathery wing grain with restrained membrane ribbing;
- individual elemental colour grading that preserves variant identity;
- original models, UV maps, dimensions and alpha channels;
- no shaders, added geometry, animated texture sheets or extra client mods.

## Low-end performance strategy

The main pack keeps each source texture's original dimensions. The large atlases already used by the mods are 512×256; preserving them avoids increasing texture-resolution cost over the unmodified game. The pack adds no render features, entity logic, particles, animations or shaders.

The 256×128 experiment was not selected as the main release: reducing sparse UV atlases softened narrow details. Native dimensions provide a better quality/performance balance for low-end computers.

## Current full build

**CDA Dragon Texture Overhaul v4.0 — All Dragon Textures**

- **1,024 PNG overrides** across the four installed dragon mods.
- Includes body atlases, growth-stage and sleeping variants, eye maps, mouth/gender overlays, skeletons, eggs, dragon body-armor atlases and entity effects found in the selected texture folders.
- Ice and Fire: 342.
- Dragon Variants: 156.
- Poison Dragons: 80.
- Water Dragons / InF Expansion: 446.
- Original dimensions and UV positions are preserved: 978 images at 512×256 and 46 smaller images at their native sizes.
- ZIP size: 23.61 MB (about 22.51 MiB).
- Pack format 15 for Minecraft 1.20.1.

See [the v4.0 complete texture report](docs/ALL-DRAGON-TEXTURES-V4.0.md).

The ZIP is attached separately in the ChatGPT conversation and is not committed as a binary here because it contains modified third-party mod art. Automated ZIP and PNG integrity checks passed; in-game visual validation is still required.

## Project structure

- docs/MOD-INVENTORY.md — mod versions, namespaces and texture roots.
- docs/ART-DIRECTION.md — visual language.
- docs/TEXTURE-PIPELINE.md — editing and quality checks.
- docs/NATIVE-LOW-END-V3.0.md — previous body-only build report.
- docs/ALL-DRAGON-TEXTURES-V4.0.md — complete v4.0 report.
- LICENSES/ASSET-RIGHTS.md — upstream asset and redistribution precautions.
- pack/ — resource-pack working directory.

## Current branch

`release/v4.0-all-dragon-textures`
