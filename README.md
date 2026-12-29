# CDA Dragon Textures

**Crónicas del Abismo — Dragon Texture Overhaul**

A low-resource, cinematic fantasy texture overhaul for the dragon content in the Crónicas del Abismo 3 modpack.

> This is a **resource pack**, not a datapack. Entity textures are client assets. The intended server delivery is one ZIP offered by the Minecraft server when a player joins.

## Target environment

- Minecraft 1.20.1
- Forge 47.x
- Ice and Fire 2.1.13-1.20.1-beta-5
- Dragon Variants 1.0.2
- Poison Dragons 0.5
- InF Expansion / Water Dragons 1.0.0

The installed JARs were inspected from the supplied Mods 3.zip snapshot. See [the compatibility inventory](docs/MOD-INVENTORY.md).

## Low-end visual direction

The goal is not photorealism. It is readable, imposing, high-fantasy dragons at ordinary gameplay distance:

- stronger scale relief and clear surface separation;
- dark, cinematic shadows with controlled elemental highlights;
- leathery wing detail, rather than noisy high-frequency texture;
- distinct palettes for fire, ice, lightning, poison, water, abyssal and reaper families;
- no shaders, emissive render features, animated sheets, added models or extra client mods.

## Performance target

- Every 512×256 dragon atlas is reduced to 256×128.
- Already-small textures retain their original dimensions.
- No texture is enlarged.
- No new entity, AI, particle system or animation is added.
- The pack contains 1,024 PNG overrides from the four installed dragon mods.

This is intended to lower texture memory and loading pressure on low-end systems, including Intel UHD 630-class integrated graphics. It does not guarantee a particular FPS: entity count, model animation, render distance and shaders can matter more.

## Current full-pack build

**CDA Dragon Texture Overhaul v1.2 — Low-End 256×128**

- 1,024 PNGs total.
- Ice and Fire: 342.
- Dragon Variants: 156.
- Poison Dragons: 80.
- Water Dragons / InF Expansion: 446.
- 978 large atlases converted from 512×256 to 256×128.
- 46 already-small textures kept at their original dimensions.
- ZIP size: approximately 6.8 MiB.
- Pack format: 15 (Minecraft 1.20.1).

See [the v1.2 build report](docs/LOW-END-OVERHAUL-V1.2.md).

The ZIP is provided as a separate download in the current ChatGPT conversation; the binary pack is not committed in this Git repository. The build still requires in-game validation with the exact installed mod versions.

## Project structure

- docs/MOD-INVENTORY.md — mod versions, namespaces and texture roots.
- docs/ART-DIRECTION.md — visual language.
- docs/TEXTURE-PIPELINE.md — editing and quality checks.
- docs/LOW-END-OVERHAUL-V1.2.md — current full-pack build report.
- LICENSES/ASSET-RIGHTS.md — upstream asset and redistribution precautions.
- pack/ — resource-pack working directory.

## Current branch

`redesign/low-end-v1.2`
