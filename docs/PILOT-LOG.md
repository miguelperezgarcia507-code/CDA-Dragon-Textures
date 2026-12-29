# Pilot v0.2 — six dragon texture samples

## Purpose

First visual pass for six representative dragon texture atlases. This is a test build to validate the material treatment and exact resource-pack override paths before extending the work to every colour, growth stage and special state.

## Included textures

| Sample | Source mod namespace | Resource-pack override |
|---|---|---|
| Fire Dragon, red, stage 5 | iceandfire | assets/iceandfire/textures/models/firedragon/red_5.png |
| Voidflare | dragonvariants | assets/dragonvariants/textures/entity/dragon/lightning/black/voidflare.png |
| Poison Dragon, green, stage 5 | poison_dragons | assets/poison_dragons/textures/models/poisondragon/green_5.png |
| Water Dragon, aquamarine, stage 5 | waterdragons | assets/waterdragons/textures/entity/water_dragon/aquamarine/aquamarine_5.png |
| Abyssal Dragon, void, stage 5 | waterdragons | assets/waterdragons/textures/entity/abyssal_dragon/void/void_5.png |
| Reaper Dragon, soul, elder | waterdragons | assets/waterdragons/textures/entity/reaper_dragon/reaper_soul_elder.png |

## Technical checks

- All six images decode successfully as PNG.
- All six retain their original 512×256 dimensions.
- UV island layout is unchanged.
- Alpha values are preserved.
- Indexed PNG encoding is used where possible to reduce file size without flattening transparency.
- Pack metadata uses format 15 for Minecraft 1.20.1.
- The ZIP contains six texture overrides, pack.mcmeta and a test-build note.
- Total compressed pack size: approximately 76 KB.

## Visual treatment

This first pass uses controlled tonal separation, element-specific colour grading, fine surface relief and low-amplitude texture grain. It does not add shader requirements, emissive layers, animation sheets, models or additional client mods.

## Not covered yet

- Fire/Ice/Lightning base dragons beyond the single red stage-5 sample.
- Dragon Variants' remaining named variants and states.
- Poison Dragons' brown, purple and yellow families.
- Other Water Dragon colours and male/female overlays.
- Growth stages 1–4, sleeping/blinking textures, eye overlays, scars, skeletons, primal variants, mouth overlays and dragon armour.
- In-game render validation. The UV and file integrity checks pass, but the pilot still needs a visual test with the installed client mods.

## Build artifact

The ZIP is attached separately in the ChatGPT conversation as **CDA_Dragon_Texture_Pilot_v0.2.zip**. It has not been committed as a binary file in this repository yet.

Do not deploy as the finished server pack. Test it first with the exact installed mod JARs and confirm that all six override paths are selected by their renderers.
