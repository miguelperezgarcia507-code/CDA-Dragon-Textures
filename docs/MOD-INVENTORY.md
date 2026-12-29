# Mod and texture inventory

Snapshot inspected: Mods 3.zip supplied for Crónicas del Abismo 3.

Target: Minecraft 1.20.1 / Forge 47.x. The JAR metadata and actual archive paths were inspected.

## Installed dragon mods

| Mod JAR | Mod ID | Version | Texture root |
|---|---|---:|---|
| iceandfire-2.1.13-1.20.1-beta-5 (1).jar | iceandfire | 2.1.13-1.20.1-beta-5 | assets/iceandfire/textures/models/ |
| Ice-and-Fire_Dragon-Variants.jar | dragonvariants | 1.0.2 | assets/dragonvariants/textures/entity/dragon/ |
| poison_dragons-0.5.jar | poison_dragons | 0.5 | assets/poison_dragons/textures/models/poisondragon/ |
| waterdragons-1.0.0-dedicated-server-patched.jar | waterdragons | 1.0.0 | assets/waterdragons/textures/entity/ |

iceandfire_curios-1.3.0-forge-1.20.1.jar is also present, but it is not a dragon-species addon and is outside the first texture scope.

## Coverage by family

### Ice and Fire

The base mod has separate texture families for fire dragons (models/firedragon/), ice dragons (models/icedragon/), lightning dragons (models/lightningdragon/) and sea serpents (models/seaserpent/).

The renderer selects separate textures for growth stages and can also use sleeping/blinking, eye, skeleton, armor and overlay textures. Related files must be kept in sync.

### Dragon Variants

The mod metadata describes 48 standalone dragon variants. Textures are organized below entity/dragon/, with elemental and color-family subdirectories. The inspected archive contains normal, eye, sleeping and scarred texture variants, alongside separate armor textures.

Changing only the normal body image does not cover a variant completely.

### Poison Dragons

The namespace is poison_dragons. Body textures are stored at models/poisondragon/.

The inspected archive includes brown, green, purple and yellow dragon families, five growth stages, eye and sleeping textures, male overlays and skeleton textures.

### InF Expansion / Water Dragons

The namespace is waterdragons. Entity textures are stored below textures/entity/.

The inspected archive contains water dragons, abyssal dragons and reaper dragons, plus primal, sleeping, eye, gender, mouth-overlay, skeleton and armor textures. The Water Dragons JAR also contains a small number of assets under the iceandfire namespace; only override those after confirming the addon uses them.

## Resource-pack override rule

A Minecraft resource pack overrides a mod asset by reproducing the exact namespace and relative path inside the pack's assets/ directory. Paths must be copied from the installed JAR, not guessed from the mod name.

Illustrative path:

    pack/
    └── assets/
        └── iceandfire/
            └── textures/
                └── models/
                    └── firedragon/
                        └── red_5.png

The final pack must be tested with the exact installed JARs, including the dedicated-server-patched Water Dragons file. A successful ZIP build alone does not prove that every renderer uses the expected path.
