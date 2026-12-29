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

A grounded, cinematic high-fantasy look inspired by the scale, presence and material definition of dragons in *Game of Thrones*, without photorealism:

- richer scale definition and believable surface variation;
- stronger separation between hide, belly plates, horns, claws and wing membranes;
- coherent elemental palettes that preserve each dragon's identity;
- consistent adult, juvenile, sleeping, eye, scarred and skeleton states where supported;
- no unnecessary glow spam, animated overlays, shaders or 3D model replacements.

## Performance policy

- Preserve each original texture's exact dimensions and UV layout in the first pass.
- Do not upscale textures just to advertise a larger resolution.
- Avoid animated texture sheets or extra render features.
- Test memory footprint and visual quality in-game before expanding each texture family.

## Project structure

- docs/MOD-INVENTORY.md — inspected mod versions, namespaces and texture roots.
- docs/ART-DIRECTION.md — visual language and design rules.
- docs/TEXTURE-PIPELINE.md — workflow, testing and quality checks.
- LICENSES/ASSET-RIGHTS.md — upstream asset and redistribution precautions.
- pack/ — final resource-pack files after the first texture set is approved.

## Status

**Pre-production:** compatibility inventory complete; original texture work and in-game validation are pending.

No upstream texture files have been copied into this repository. Every source asset's redistribution terms must be checked before modified textures are included in the server pack.
