# Prism Gemstones — Minecraft Bedrock Add-on

Prism Gemstones is a Minecraft Bedrock Edition add-on that adds six collectible crystal gemstone items to your worlds and games. Each gemstone — Prism Ruby, Prism Sapphire, Prism Emerald Glow, Prism Topaz, Prism Amethyst Heart and Prism Diamond Pure — is a stackable, enchanted-glint item rendered with a shared faceted 3D gem geometry, a gentle floating and rotating in-hand animation, and its own item texture and localized display name. The add-on ships as a behavior pack and a matching resource pack, both compatible with recent Bedrock versions, and is intended as a high-quality decorative/collectible item set for adventure maps, servers, and fantasy-themed worlds.

## Install

1. Download or clone this repository.
2. Pack `PrismGemstones_BP` as a behavior pack and `PrismGemstones_RP` as a resource pack, then combine them into a single `.mcaddon` file (or use them as separate folders in `development_behavior_packs` and `development_resource_packs`).
3. Open the `.mcaddon` file on any device running Minecraft Bedrock Edition — it will import both packs automatically.
4. Before first use, add the six required 16x16 PNG textures (see below) into `PrismGemstones_RP/textures/items/`.
5. In your world settings, enable **Prism Gemstones BP** (behavior) and **Prism Gemstones RP** (resource).

## Use

1. Activate both packs on your world and (re)load it.
2. Give yourself the gemstones with the following commands:

```
/give @s prism:ruby
/give @s prism:sapphire
/give @s prism:emerald_glow
/give @s prism:topaz
/give @s prism:amethyst_heart
/give @s prism:diamond_pure
```

3. Each gemstone stacks up to 64, shows the vanilla enchanted-item glint, and appears as a floating, slowly rotating 3D crystal when held.

### Required textures (not included)

The repository cannot ship generated image files. Place these 16x16 PNGs in `PrismGemstones_RP/textures/items/`:

- prism_ruby.png
- prism_sapphire.png
- prism_emerald_glow.png
- prism_topaz.png
- prism_amethyst_heart.png
- prism_diamond_pure.png

Tip: use one shared faceted gem silhouette and vary only the palette (red, blue, green, orange-yellow, purple, ice-white) so all six items look like a matched set.

### Notes and limitations

- True post-processing effects such as bloom or ray-traced sparkle are not possible from a plain add-on; the glow uses the vanilla enchanted-item glint.
- UUIDs in the manifest files are placeholders — replace them with your own generated UUIDs if you modify and redistribute the packs.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/1664574c-ac20-4f4d-8117-e1617b197d22?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=1664574c-ac20-4f4d-8117-e1617b197d22
