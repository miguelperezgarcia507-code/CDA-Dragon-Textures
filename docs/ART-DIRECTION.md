# Art direction

## Target

**Cinematic high-fantasy dragons — detailed, imposing and readable at normal Minecraft play distance.**

The reference is the material treatment and visual presence of dragons in *Game of Thrones*, not photorealism. The result should still look native to Minecraft and fit the existing UVs and models.

## Surface language

- **Scales:** readable overlapping scale groups, subtle edge variation and controlled highlights. Avoid noisy, individually outlined scales across every pixel.
- **Belly and joints:** distinguish softer underside plates from tougher dorsal armor.
- **Horns and spines:** keratin, bone or mineral material appropriate to the elemental family; avoid a single generic glossy finish.
- **Wings:** visible membrane structure, restrained veins and believable translucency through color alone. Do not rely on shader transparency.
- **Claws and teeth:** lighter keratin/bone tones with restrained dark tips and cavities.
- **Eyes:** preserve the mod's eye texture/overlay behavior; avoid painting eye glow into the body texture.
- **Age:** younger dragons may be smoother and less weathered; adult and elder dragons should have richer scale variation and signs of age without changing the UV silhouette.

## Elemental identity

| Family | Surface/material direction |
|---|---|
| Fire | charcoal-red, volcanic black, ember-warm scale edges; no constant neon glow |
| Ice | cold mineral scales, pale ridges, deep blue shadowing and frosted accents |
| Lightning | storm-metal contrast, darkened scale separations and restrained electric accents |
| Poison | organic mottling and toxic colors, but not fluorescent overexposure |
| Water | aquatic scale sheen, cool gradients and natural fin/membrane definition |
| Abyssal | deep indigo/black body with limited bioluminescent accents |
| Reaper | weathered, predatory textures with restrained spectral accents |

Existing named variants keep their distinct colors and identities.

## Visual priority

1. Preserve species identity and readability.
2. Improve surface/material detail.
3. Improve age progression and consistency across related states.
4. Keep every edited texture compatible with its original UV layout.
5. Avoid effects that require shaders or additional client mods.
