# Fracture Point packs

[Back to PackEngine](../packengine.md)
{: .back}

Fracture Point adds plate carriers, plates, storage, goggles, visions and patches to PackEngine packs.
A Fracture Point pack is a normal [PackEngine pack](packs.md) with a few extra folders and a
`"fracturepoint"` block in its armor files. You don't need any Java.

It works on 1.20.1 Forge and 1.21.1 NeoForge, with Fracture Point and
[Curios](https://www.curseforge.com/minecraft/mc-mods/curios) installed.

## Example pack to download

[fracture_example.zip](../../assets/packengine/fracture_example.zip) is a small complete pack. Put the
zip in `.minecraft/packengine/` as it is, without renaming it, and restart.

| Item | Command |
|---|---|
| Plate carrier with three pouches and a patch slot | `/give @s packengine:fracture_example_scout_vest` |
| Titanium plate, with its own tier and material | `/give @s packengine:fracture_example_titanium_plate` |
| Patch that glows through night vision | `/give @s fracturepoint:fracture_example_star` |

To try it:

1. Right-click the patch onto the vest in your inventory.
2. Put the vest on.
3. Hold the plate and right-click to insert it.
4. Press `U` to take the plate out again.

The plate borrows Fracture Point's steel plate model, animations and sounds. To use your own, point those
fields at files in your pack.

## Layout

```text
fracture_example/
|-- pack.json
|-- armor/scout_vest.json
|-- items/titanium_plate.json
|-- plate_tiers/level_v.json
|-- plate_materials/titanium.json
|-- patches/star.json
|-- geo/armor/scout_vest.geo.json
|-- textures/armor/scout_vest.png
`-- textures/patch/star.png
```

These folders are read by Fracture Point:

| Folder | Holds |
|---|---|
| `plate_tiers/` | How much damage a plate stops. |
| `plate_materials/` | How long a plate lasts and how heavy it is. |
| `patches/` | Patches for gear. |
| `goggles/` | Goggles that fit into helmets. |
| `visions/` | The screen effects goggles use. |
| `accessories/` | Glasses, headsets and other helmet parts. |

### Names in game

| Content | Name |
|---|---|
| Armor and items | `packengine:<pack>_<id>` |
| Patches, goggles and accessories | `fracturepoint:<pack>_<id>` |
| Tiers, materials and visions | `<pack>:<id>` |

## pack.json

```json
{
  "format_version": 1,
  "name": "Fracture Point Example",
  "version": "1.0.0",
  "required_mods": ["fracturepoint"],
  "fracturepoint": {
    "creative_tabs": [
      {
        "id": "main",
        "title": "Fracture Example",
        "icon": "packengine:fracture_example_scout_vest",
        "extra_items": ["packengine:fracture_example_titanium_plate"]
      }
    ]
  }
}
```

`required_mods` skips the pack when Fracture Point isn't installed.

Armor, patches, goggles and accessories join a tab with `"creative_tab": "main"`. Files in `items/`, such
as plates, have to be listed in `extra_items`.

## Plate carrier

A carrier is a normal [armor file](armor.md) with a `fracturepoint` block:

```json
{
  "id": "scout_vest",
  "display_name": "Scout Plate Carrier",
  "creative_tab": "main",
  "slot": "chest",
  "model": "fracture_example:geo/armor/scout_vest.geo.json",
  "texture": "fracture_example:textures/armor/scout_vest.png",
  "armor": 6,
  "toughness": 2.0,
  "durability": 560,
  "fracturepoint": {
    "category": "vest",
    "plates": {
      "front": true,
      "back": true,
      "tiers": ["level_iii", "level_iv", "fracture_example:level_v"]
    },
    "storage": { "style": "pouch", "slots": 3, "max_stack": 64 },
    "patch_slots": [
      { "id": "chest", "bone": "armorBody", "offset": [0, -3, -3.45], "size": [3, 3] }
    ],
    "recipe": {
      "ingredients": [
        { "item": "minecraft:leather", "count": 4 },
        { "item": "minecraft:string", "count": 2 }
      ],
      "processTime": 120
    }
  }
}
```

An armor file without the block is plain PackEngine armor, and Fracture Point leaves it alone.

### The fracturepoint block

Every field is optional.

| Field | Meaning |
|---|---|
| `category` | `helmet`, `headgear`, `mask`, `chestplate` (default), `vest`, `uniform`, `leggings`, `boots`, `shoulderpads`, `backpack`, `belt`, `gloves` or `accessory`. Sets the tooltip label and the default Curios slots. It doesn't set `armor` or other stats. |
| `curios` | List of Curios slots, replacing the category's. |
| `plates` | `true` takes any plate, front and back. Or an object with `front`, `back` and `tiers`. |
| `storage` | `style` is `pouch` or `backpack`. `slots` is 1 to 54, or a list with one count per upgrade, such as `[9, 27, 54]`. `max_stack` is 1 to 127. |
| `patch_slots` | Where patches go. `offset` is from the bone's pivot, in Blockbench pixels. `size` is width and height. |
| `goggles` | A goggle mount. See [Goggles and visions](#goggles-and-visions). |
| `toggle` | Lets the wearer flip a visor or goggles with `H`. |
| `overlay` | A first-person screen overlay, from a `texture` or with `"glass": true`. |
| `respirator` | Makes the piece a gas mask that takes filters. |
| `accessories` | Helmet slots for accessories. See [Accessories](#accessories). |
| `tags` | Item tags to add the piece to. |
| `recipe` | A recipe. `type` defaults to `fracturepoint:ballistics_bench` and `result` to this item. |

## Plate tier

```json
{
  "id": "level_v",
  "display_name": "Level V",
  "color": "#B48CFF",
  "lower_threshold": 12,
  "upper_threshold": 20,
  "full_protection": 0.95,
  "partial_protection": 0.8,
  "minimal_protection": 0.5
}
```

| Hit damage | Share stopped | Default |
|---|---|---|
| Below `lower_threshold` (default `7`) | `full_protection` | `0.9` |
| Below `upper_threshold` (default `10`) | `partial_protection` | `0.6` |
| Anything heavier | `minimal_protection` | `0.3` |

Fracture Point comes with `level_iia`, `level_ii`, `level_iiia`, `level_iii` and `level_iv`.

## Plate material

```json
{
  "id": "titanium",
  "display_name": "Titanium",
  "color": "#B0C4DE",
  "durability": 110,
  "weight": 2.1,
  "wear": 0.8
}
```

| Field | Default | Meaning |
|---|---|---|
| `durability` | `60` | Damage the plate takes before it breaks. |
| `weight` | `0` | Weight in kg. Heavier plates slow the wearer more. |
| `speed_modifier` | none | A fixed speed change used instead of the weight. `-0.05` is 5% slower. |
| `wear` | `1` | How much of each hit counts against durability. |

Fracture Point comes with `soft_kevlar`, `polyethylene`, `ceramic`, `composite` and `steel`.

## Plate item

A plate is a PackEngine [item](items.md). The `fracturepoint:insert_plate` [event](events.md) makes it
a plate:

```json
{
  "id": "titanium_plate",
  "display_name": "Titanium Plate (Level V)",
  "type": "consumable",
  "stack_size": 2,
  "model": "fracturepoint:geo/item/plate/steel_plate_level_iii.geo.json",
  "texture": "fracturepoint:textures/item/plate/steel_plate_level_iii.png",
  "animation": "fracturepoint:animations/item/plate/steel_plate_level_iii.animation.json",
  "icon": "fracturepoint:textures/item/icon/steel_plate_level_iii.png",
  "idle_animation": "animation.idle",
  "use_animation": "animation.use",
  "duration": 55,
  "sounds": {
    "use": "fracturepoint:item.armor.warborn_plate_insert",
    "remove": "fracturepoint:item.armor.warborn_plate_remove"
  },
  "consume_tick": "end",
  "use_events": [
    {
      "type": "fracturepoint:insert_plate",
      "tier": "fracture_example:level_v",
      "material": "fracture_example:titanium",
      "tick": "end"
    }
  ],
  "extra_animations": [
    { "name": "remove", "animation": "animation.remove", "duration": 55 }
  ]
}
```

* **Write your pack's name in front of your own tiers and materials.** A bare `level_v` means
  `fracturepoint:level_v`, here and in a carrier's `tiers`. If the name isn't found, the plate is skipped.
* The `remove` animation plays when the plate is taken out.
* The durations are written out because the animation file is in another mod. For an animation in your own
  pack you can leave them out.

## Patches

Drop a PNG in `textures/patch/` and it becomes a patch. `textures/patch/crest.png` in a pack called
`my_pack` is `fracturepoint:my_pack_crest`.

Add a file in `patches/` when you want more control:

```json
{
  "id": "star",
  "display_name": "Star Patch",
  "creative_tab": "main",
  "texture": "fracture_example:textures/patch/star.png",
  "infrared": true,
  "stack_size": 16
}
```

| Field | Default | Meaning |
|---|---|---|
| `texture` | `textures/patch/<id>.png` | The picture. |
| `glow` | `false` | Always fully lit. |
| `infrared` | `false` | Glows only for players looking through night vision. |
| `custom` | `false` | A blank patch the player paints in game. |

## Goggles and visions

These aren't in the example pack. A goggles file needs an `id` and a `vision`:

```json
{
  "id": "field_nvg",
  "display_name": "Field NVG",
  "creative_tab": "main",
  "vision": "my_pack:amber",
  "model": "my_pack:geo/item/field_nvg.geo.json",
  "texture": "my_pack:textures/item/field_nvg.png",
  "mount_bone": "mount",
  "battery_drain": 2
}
```

A bare `vision` name means one from your own pack. To use a bundled one, write `fracturepoint:nvg`,
`fracturepoint:thermal`, `fracturepoint:dual_white` or similar.

A vision can reuse a bundled shader with its own values:

```json
{
  "id": "amber",
  "display_name": "Amber Night Vision",
  "type": "night_vision",
  "post_effect": "fracturepoint:shaders/post/nvg-tubes.json",
  "color": "#FFB347",
  "uniforms": { "TubeCount": 2, "Phosphor": [1.0, 0.7, 0.28], "Gain": 1.3 }
}
```

`type` is `night_vision`, `thermal`, `digital` or `custom`.

The helmet needs a mount in its `fracturepoint` block. The goggles are drawn at `mount_bone`:

```json
"goggles": { "mount_bone": "goggle_socket" }
```

Right-click the goggles onto the helmet in your inventory, then a battery, and press `N` to switch them
on.

## Accessories

An accessory has a `kind`, and a helmet slot lists the kinds it accepts. The accessory file:

```json
{
  "id": "field_glasses",
  "display_name": "Field Glasses",
  "creative_tab": "main",
  "kind": "glasses",
  "model": "my_pack:geo/item/field_glasses.geo.json",
  "texture": "my_pack:textures/item/field_glasses.png",
  "mount_bone": "Head"
}
```

In the helmet's `fracturepoint` block:

```json
"accessories": [
  { "id": "eyes", "mount_bone": "armorHead", "accepts": { "glasses": [] } }
]
```

The list after each kind names helmet bones to show while the accessory is fitted. Leave it empty to draw
the accessory's own model at `mount_bone`, which is then required.

## When something doesn't load

* Packs are read once at startup, so restart after changing JSON. Textures and models reload with
  `F3`+`T`.
* A broken file is skipped on its own. Search the log for `[PackEngine]` to see the file and field.
* `/fracturepoint packs` lists the packs Fracture Point found and what's in them.
* The folder or zip name is part of every item name and file path. If you rename it, change
  `fracture_example` everywhere in the JSON too.
