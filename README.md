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

The main release keeps the mods' original atlas dimensions. The large dragon atlases are already 512×256; preserving them avoids adding any texture-resolution cost over the original mods. The pack adds no render features, entity logic, particles, animations or shaders.

The 256×128 experiment was intentionally not made the main release: reducing these sparse UV atlases made thin details softer. The native build provides a better quality/performance balance for low-end computers.

## Current build

**CDA Dragon Texture Overhaul v3.0 — Native Low-End 512×256**

- 516 modified body atlases across all four dragon mods.
- Includes regular, sleeping and scarred body states.
- Original dimensions and UV coordinates are preserved.
- 507 atlases remain 512×256; 9 smaller atlases retain their original sizes.
- 21.72 MB ZIP (20.72 MiB).
- Pack format 15 for Minecraft 1.20.1.

The pack intentionally leaves eye maps, armor, skeletons, eggs, breath effects and separate overlays untouched so their fine details remain exactly as authored by the mods. Those assets continue to load from the original mod JARs.

See [the v3.0 build report](docs/NATIVE-LOW-END-V3.0.md).

The ZIP is attached separately in the ChatGPT conversation and is not committed as a binary here because it contains modified third-party mod art. Automated ZIP and PNG integrity checks passed; in-game visual validation is still required.

## Project structure

- docs/MOD-INVENTORY.md — mod versions, namespaces and texture roots.
- docs/ART-DIRECTION.md — visual language.
- docs/TEXTURE-PIPELINE.md — editing and quality checks.
- docs/NATIVE-LOW-END-V3.0.md — native-resolution build report.
- LICENSES/ASSET-RIGHTS.md — upstream asset and redistribution precautions.
- pack/ — resource-pack working directory.

## Current branch

`redesign/v3.0-native-low-end`
