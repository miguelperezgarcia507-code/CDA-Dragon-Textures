# Texture pipeline and acceptance checks

## Source inspection

For every texture family:

1. Record the exact installed JAR, mod ID and version.
2. Record the original relative path, dimensions, color mode and alpha behavior.
3. Identify renderer use for normal, eye, sleeping, scarred, skeleton, overlay and armor states.
4. Keep a clean local backup of the unmodified source JAR. Do not commit restricted upstream textures as convenience copies.

## Editing rules

- Preserve exact pixel dimensions and UV layout for the first pass.
- Preserve transparency and alpha edges.
- Do not move, resize or repaint between UV islands.
- Avoid blur and aggressive sharpening.
- Avoid animated texture frames or shader requirements.
- Keep a source-to-output manifest for every modified PNG.

## Pilot set

The first review set should cover these independent layouts:

- Ice and Fire fire dragon, stage 5.
- Dragon Variants named variant, stage 5.
- Poison Dragon, stage 5.
- Water Dragon, stage 5.
- Abyssal Dragon, stage 5.
- Reaper Dragon, elder stage.

Once the body treatment is approved, extend it to stages 1–4, eye/sleeping/scarred variants, skeletons, overlays and supported armor layers.

## Acceptance checklist

- [ ] Opens as PNG and has the expected dimensions.
- [ ] Alpha channel is preserved.
- [ ] UV islands are not shifted, stretched or bleeding into neighbors.
- [ ] Dragon renders correctly in all growth stages.
- [ ] Sleeping/blinking/eye overlays still align.
- [ ] Gender overlays still align where applicable.
- [ ] Skeleton/death textures are not replaced with living textures.
- [ ] Texture appearance remains clear at normal gameplay distance.
- [ ] No mandatory shaders, client mods or animated textures were introduced.
- [ ] Pack loads without missing-texture errors on target mod versions.

## Performance

Texture edits do not add entity AI or server tick work. Client memory use is influenced by the number and dimensions of loaded textures, mipmaps and graphics settings. Preserve existing dimensions in the first pass and do not increase the resolution of the full library without measurement.

Low FPS can also be caused by entity count, model animation, render distance or shaders; it should not automatically be blamed on texture resolution.
