CrinkleMod: Design Packs
===

# Introduction
CrinkleMod supports adding diaper designs through the use of data and resource packs. The design of the diaper resides in a resource pack, while the recipe to create the design must reside in a data pack.

# What's in a Design?

## What are 'packs'?
Minecraft supports [Resource](https://minecraft.wiki/w/Resource_pack) and [Data](https://minecraft.wiki/w/Data_pack) packs. These packs, which are just [ZIP](https://en.wikipedia.org/wiki/ZIP_(file_format)) files, can contain various things based on which pack. Resource packs tend to contain client-side needs and apply to the whole client, whereas data packs pertain to the world or save and are needed on a server in multiplayer.


## Anatomy of a Design
Designs actually consist of several files across resource and data packs.

### Where do things live?
This repository has a few folders, but the important one is `src/`. Under here you will find `datapack` and `resourcepack`, which correspond to the two packs mentioned above.

### Structure of the Data Pack
```
/
├── data/
│   └── crinklemod/
│       └── recipes/
│           └── diaper_example.json
└── pack.mcmeta
```

### Structure of the Resource Pack
```
/
├── assets/
│   └── crinklemod/
│       ├── designs/
│       │   └── diaper_example.json
│       ├── models/
│       │   └── design/
│       │       └── diaper_example.json
│       └── textures/
│           ├── atlas/
│           │   └── armor/
│           │       └── diaper_example.png
│           └── item/
│               └── diaper_example.png
└── pack.mcmeta
```

### What are these files?
1. **Data Pack:** Design recipe
    - **Example:** `data/crinklemod/recipes/diaper_example.json`
    - *What it does:* Defines the recipe needed to transform the base item into the design.
    - **This is optional** You can use the CrinkleMod config menu to choose a custom design as well.
    - **Multiplayer:** Your recipe will only show if the _server_ has the data pack installed.
    - **Recipe ID**: `crinklemod:diaper_example` (for use with `/recipe` command)
2. **Resource:** Design definition
    - **Example:** `assets/crinklemod/designs/diaper_example.json`
    - *What it does:* Defines the design and provides locations for the various assets.
    - **Resource ID**: `crinklemod:designs/diaper_example`
3. **Resource:** Item model definition
    - **Example:** `assets/crinklemod/models/design/diaper_example.json`
    - *What it does:* Provides Minecraft a way to render the design as an item, as in, not worn on the body. It should point to the design's item icon texture.
4. **Resource:** Armor model texture
    - **Example:** `assets/crinklemod/textures/atlas/armor/diaper_example.png`
    - *What it does:* It's the heart of the design, the texture on the worn item.
    - **Resource ID:** `crinklemod:armor/diaper_example`
5. **Resource:** Item icon
    - **Example:** `assets/crinklemod/textures/item/diaper_example.png`
    - *What it does:* This icon represents the base item when not worn, as in held-in-hand or on the ground.
    - **Resource ID:** `crinklemod:item/diaper_example`
6. **Resource & Data:** Pack metadata
    - **Example:** `pack.mcmeta`
    - *What it does:* The [pack.mcmeta](https://minecraft.wiki/w/Pack.mcmeta) file defines the pack data for Minecraft.
    - **Note:** This MUST be in the *root* of your pack file.

The recipe being optional also makes the data pack optional.

# Creating the Design
## Textures
For CrinkleMod, we use [Blockbench](https://blockbench.net/) with the [GeckoLib Plugin](https://blockbench.net/plugins/geckolib) to create and animate the model. It also functions as a texture painting tool, making it easy to visualize the design right on the model.

## Icons
We recommend your favorite graphics editor for icon files, especially one that works well for pixel art.

An icon must be 16x16 pixels with transparency.

## JSON Files

### Design definition
```json
{
  "display_name": "Example Diaper",
  "armor_texture": "crinklemod:armor/diaper_example",
  "item_texture": "crinklemod:item/diaper_example",
  "base_item": "crinklemod:diaper",
  "stats": {
    "max_liquids": 5,
    "max_solids": 3
  },
  "texture_overlays": {
    "wet": {
      "parts": [
        "FRONT",
        "FRONT_BOTTOM",
        "BOTTOM"
      ],
      "fade_colors": [
        "#000000"
      ]
    },
    "mess": {
      "parts": [
        "BACK",
        "BACK_BOTTOM"
      ],
      "fade_colors": [
        "#000000"
      ]
    }
  }
}
```

#### Fields
- `display_name`: The name shown on the in-game item.
- `armor_texture`: The resource ID to the design's model texture. This references 4 in the [list above](README.md#what-are-these-files).
- `item_texture`: The resource ID to the design's item icon. This references 5 in the [list above](README.md#what-are-these-files).
- `base_item`: The resource ID to the item the design is for.
    - Diaper: `crinklemod:diaper`
    - Other models coming soon...
- `stats`: This block contains the max accident count for liquids and solids.
- `texture_overlays`: This block controls how the design stains when used.
    - `wet` and `mess` are the two types of staining.
    - `parts` are the diaper parts. They should be capitalized:
        - `FRONT`
        - `FRONT_BOTTOM`
        - `BOTTOM`
        - `BACK`
        - `BACK_BOTTOM`
        - `SIDES`
    - `fade_colors`: A list of color codes (hex) of the colors that should fade when stained.


### Item model definition

```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "crinklemod:item/diaper_example"
  }
}
```

#### Fields
- `parent`: This should always be `item/generated`.
- `textures`: This should always contain `layer0` and should point to the resource ID of the item's icon.

### Recipe definition
```json
{
  "type": "crinklemod:design_serializer",
  "design": "crinklemod:designs/diaper_example",
  "base_item": "crinklemod:diaper",
  "ingredients": [
    {"tag": "forge:dyes/yellow"},
    {"item":  "minecraft:stick"}
  ],
  "category": "equipment",
  "group": "designs"
}
```

#### Fields
- `type`: This should always be `crinklemod:design_serializer`
- `design`: The resource ID for the design definition.
- `base_item`: Like the design definition, this is the base model the design applies to. It's also one of the ingredients for the recipe.
- `ingredients`: Other ingredients needed for this recipe, minimum of 1. They are in the Ingredient JSON format:
    - `tag`: The tag ID for matching multiple items.
    - `item`: The item ID of a specific item match.
- `category`: The recipe book category, usually `equipment`.
- `group`: The recipe group, usually `designs`.

# Creating the packs
To create the packs, we must zip up the data and resource pack folders. The `pack.mcmeta` file *must* be in the *root* of the zip file alongside the `assets` folder for a resource pack, or `data` folder for a data pack. **Do not zip up the parent directory as it'll create a subfolder in your zip!** Always zip up the specified `assets` or `data` folder and `pack.mcmeta` together.

# TODOs
This is a work in progress, with more content planned. Stay tuned...