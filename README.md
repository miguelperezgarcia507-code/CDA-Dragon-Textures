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

The exact mod JARs were inspected from the supplied Mods 3.zip. See [the compatibility inventory](docs/MOD-INVENTORY.md).

## Visual target

Grounded, cinematic high-fantasy dragons inspired by the material definition and presence of *Game of Thrones*, without photorealism:

- richer scale definition and believable surface variation;
- clearer separation between hide, belly plates, horns, claws and wing membranes;
- coherent elemental palettes that preserve each dragon's identity;
- consistent adult, juvenile, sleeping, eye, scarred and skeleton states where supported;
- no shaders, unnecessary emissives, animated overlays or 3D model replacements.

## Performance policy

- Preserve original texture dimensions and UV layout.
- Do not upscale textures just to advertise a larger resolution.
- Use indexed PNGs where they preserve source alpha and reduce download size.
- Avoid animated texture sheets or extra render features.
- Test memory footprint and visual quality in-game before expanding each texture family.

## Project structure

- docs/MOD-INVENTORY.md — inspected mod versions, namespaces and texture roots.
- docs/ART-DIRECTION.md — visual language and design rules.
- docs/TEXTURE-PIPELINE.md — workflow, testing and quality checks.
- docs/PILOT-LOG.md — first six-texture pilot and current coverage gaps.
- LICENSES/ASSET-RIGHTS.md — upstream asset and redistribution precautions.
- pack/ — resource-pack working directory.
- releases/ — downloadable test builds once approved.

## Pilot v0.2

The six-texture test package has been built and is attached separately in the ChatGPT conversation as **CDA_Dragon_Texture_Pilot_v0.2.zip**. It is not yet committed as a binary file in this repository.

**This is a test build, not a complete release.** It replaces six adult/elder body textures only. Other growth stages, sleeping/eye overlays, scars, skeletons, overlays and remaining variants are still pending. See [PILOT-LOG.md](docs/PILOT-LOG.md).

## Working title

**CDA — Dragon Texture Overhaul**
