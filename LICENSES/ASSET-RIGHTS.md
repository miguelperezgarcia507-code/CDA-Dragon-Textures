# Upstream asset rights and redistribution

This repository is intended to hold original work and build metadata. Do not commit extracted mod textures as source material unless the applicable license clearly permits it.

## Rules

- Treat each mod's code license and texture-art permissions as potentially different until the author states otherwise.
- Do not redistribute an upstream PNG or derivative solely because the mod JAR is publicly downloadable.
- Keep mod JARs and original texture files in the local working copy, not in this Git repository.
- Preserve required credits and license notices in the final pack.
- Check permissions before distributing the server pack to friends.

## Metadata observed in the supplied JARs

| Mod | JAR metadata license field | Project handling |
|---|---|---|
| Ice and Fire | GNU Lesser General Public License | Verify whether bundled texture assets are covered by the same license. |
| Dragon Variants | MIT | Check the included license and any asset-specific exclusions before redistribution. |
| Poison Dragons | ARR / All Rights Reserved | Do not copy or create derivative textures from its PNGs for redistribution without permission. Prefer independently authored artwork or obtain written permission. |
| Water Dragons / InF Expansion | LGPL-3.0 | Verify whether bundled texture assets are covered and preserve required notices if reuse is permitted. |

A mods.toml license field is useful metadata, not conclusive legal advice about every bundled image. When in doubt, ask the mod author.

## Provenance

Names, versions, mod IDs and texture paths were checked against the actual JARs in the supplied Mods 3.zip snapshot. The JARs and their original PNG assets are not included here.
