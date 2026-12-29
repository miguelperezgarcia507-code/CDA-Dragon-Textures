# Pilot v0.3 Lite — six dragon texture samples at 256×128

## Hardware target

Owner's reported PC:
- Intel Core i5-10500
- Intel UHD Graphics 630 integrated graphics (Windows reports 128 MB dedicated video memory)
- 8 GB RAM at 2667 MT/s
- 6 game threads reported

This is a low-resource profile, not a promise of higher FPS. Reducing texture sizes primarily lowers texture memory and download/load footprint. Entity count, animation, render distance and shaders can affect FPS more strongly.

## Source and included assets

The v0.3 Lite build starts from the six-texture v0.2 pilot and resamples each atlas from 512×256 to 256×128.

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
- All six output atlases are exactly 256×128.
- Source UV layout and relative resource paths are unchanged.
- Resampling uses Lanczos filtering with premultiplied-alpha handling to reduce transparent-edge colour fringes.
- Output is indexed PNG with up to 256 palette entries.
- Alpha transparency remains present (minimum 0, maximum 255).
- pack.mcmeta uses pack format 15 for Minecraft 1.20.1.
- ZIP includes six texture overrides, pack.mcmeta and this test-build explanation.
- Compressed ZIP size: 30,979 bytes (about 31 KB).

## What the reduction means

A 256×128 atlas has one quarter of the pixels of a 512×256 atlas, a 75% reduction in pixel count. For uncompressed RGBA storage, an atlas falls from 512 KiB to 128 KiB before mipmaps. Actual client memory is affected by format conversion, mipmaps, resource-pack loading and GPU implementation.

This does not mean a 75% FPS increase. Texture downscaling is a conservative memory choice for the integrated GPU and 8 GB RAM machine.

## Not covered yet

- Fire/Ice/Lightning base dragons beyond the single red stage-5 sample.
- Dragon Variants' remaining named variants and states.
- Poison Dragons' brown, purple and yellow families.
- Other Water Dragon colours and male/female overlays.
- Growth stages 1–4, sleeping/blinking textures, eye overlays, scars, skeletons, primal variants, mouth overlays and dragon armour.
- In-game render validation with the exact installed mod JARs.

## Build artifact

The ZIP is attached separately in the ChatGPT conversation as `CDA_Dragon_Texture_Pilot_v0.3_256x128.zip`. It has not been committed as a binary file in this repository yet.

Do not deploy as the finished server pack. Test the six replacement paths first.
