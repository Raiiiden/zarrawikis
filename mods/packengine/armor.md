# Armor

[Back to PackEngine](../packengine.md)
{: .back}

Each file in a pack's `armor/` folder, next to `items/`, is one wearable piece. PackEngine draws it
with its own renderer from a Blockbench or GeckoLib format `.geo.json` model. GeckoLib doesn't need to
be installed.

Armor is registered as `packengine:<namespace>_<id>`, the same way items are, and `items/` and
`armor/` share one set of IDs per pack.

```json
{
  "id": "field_helmet",
  "display_name": "Field Helmet",
  "lore": ["Steel shell, padded liner"],
  "creative_tab": "my_tab",
  "slot": "head",
  "model": "my_pack:geo/armor/field_helmet.geo.json",
  "texture": "my_pack:textures/armor/field_helmet.png",
  "animation": "my_pack:animations/armor/field_helmet.animation.json",
  "idle_animation": "idle",
  "hide_skin_layer": ["head"],
  "armor": 3,
  "toughness": 2.0,
  "knockback_resistance": 0.05,
  "durability": 400,
  "repair_ingredient": "minecraft:iron_ingot",
  "equip_sound": "minecraft:item.armor.equip_iron",
  "attributes": [
    { "attribute": "minecraft:generic.movement_speed", "amount": -0.02, "operation": "multiply_total" }
  ]
}
```

## Fields

| Field | Default | Meaning |
|---|---|---|
| `id` | required | Lowercase ID, unique across the pack's `items/` and `armor/`. |
| `display_name`, `translation_key` | `id`, tidied up | The name, or a lang key that replaces it. |
| `lore`, `lore_translation_keys` | none | Tooltip lines, as for items. |
| `icon` | 3D model | Item texture for the inventory icon. Without one the model is baked into the icon at a three-quarter angle and framed to fit. |
| `baked_icon` | three-quarter view | How that baked icon is drawn. See [Inventory icons](#inventory-icons). |
| `creative_tab` | PackEngine's tab | Tab ID. A bare ID uses the pack's namespace. |
| `slot` | required | `head`, `chest`, `legs`, `feet`, or `none` for gear another mod equips, such as a [Curios slot](#curios-slots). |
| `render_as` | the slot | Which bones are drawn and how they follow the body: `head`, `chest`, `legs`, `feet`, or `body` for a uniform that covers everything but the head from one slot. `none` pieces default to `chest`. |
| `model`, `texture` | required | Model and texture. |
| `animation`, `idle_animation` | none | Animation file and the clip that loops while worn. `idle_animation` needs `animation`. |
| `hidden_bones` | none | Model bones that are never drawn. |
| `hide_skin_layer` | `false` | `true`, or a list of `head`, `chest`, `legs`. Hides the wearer's outer skin layer (hat, jacket and sleeves, trousers) there so it can't poke through. |
| `armor` | `0` | Armor points, 0 to 100. |
| `toughness` | `0` | Armor toughness. |
| `knockback_resistance` | `0` | 0 to 1. |
| `durability` | `0` | `0` never breaks. |
| `enchantability` | `15` | |
| `repair_ingredient` | none | Item ID or `#tag` for anvil repair. |
| `equip_sound` | leather | Sound played when it's put on. |
| `fire_resistant` | `false` | Survives fire and lava when dropped. |
| `stack_size` | `1` | 1 to 64. |
| `attributes` | none | Extra modifiers while worn. Each has `attribute`, `amount` and `operation`. |
| `curios` | none | Curios slots the piece can be worn in. See [Curios slots](#curios-slots). |

`operation` is `add`, `multiply_base` or `multiply_total`. The 1.21 names `add_value`,
`add_multiplied_base` and `add_multiplied_total` work too.

## Models

The model is fitted to the wearer through eight bones named as in GeckoLib armor:

| Bone | Drawn for `render_as` |
|---|---|
| `armorHead` | `head` |
| `armorBody`, `armorRightArm`, `armorLeftArm` | `chest`, `body` |
| `armorRightLeg`, `armorLeftLeg` | `legs`, `body` |
| `armorRightBoot`, `armorLeftBoot` | `feet`, `body` |

Put everything else in the model under one of these bones. The arms are narrowed for players with
slim skins. A `body` piece's icon shows only the chest.

The same renderer draws the piece in the inventory, in hand, on the ground and in item frames, so
the icon always matches what's worn.

## Inventory icons

Unless the piece has a flat `icon`, its model is drawn once in its rest pose and kept as the
inventory picture. `baked_icon` changes how that picture is taken:

| Field | Default | Meaning |
|---|---|---|
| `yaw` | `30` | Degrees the model is turned around its vertical axis. `0` is the front. |
| `pitch` | `12` | Degrees the camera looks down on it. |
| `hide_arms` | `false` | Leave `armorRightArm` and `armorLeftArm` out of the icon. |
| `hidden_bones` | `[]` | Extra bones to leave out of the icon only. They still show when worn. |

A chest piece whose icon should show only the vest, without the sleeves:

```json
"baked_icon": { "hide_arms": true }
```

The icon is made once per resource reload.

Mods that build on PackEngine armor can add their own fields and folders. See
[Armor hooks](java-api.md#armor-hooks).

## Curios slots

With [Curios](https://www.curseforge.com/minecraft/mc-mods/curios) installed, any pack item or armor
piece can be worn in Curios slots. This works on Forge 1.20.1 and on NeoForge 1.21.1, 26.1.2 and 26.2.
Curios has no Fabric build, so on Fabric the field is read and then ignored. It's also ignored when
Curios isn't installed.

```json
"curios": "necklace"
```

```json
"curios": ["ring", "charm"]
```

```json
"curios": {
  "slots": ["back"],
  "render": true,
  "equip_on_use": true,
  "add_slots": true,
  "attributes": [
    { "attribute": "minecraft:generic.movement_speed", "amount": 0.05, "operation": "multiply_total" }
  ]
}
```

| Field | Default | Meaning |
|---|---|---|
| `slots` | required | Curios slot IDs: `back`, `belt`, `body`, `bracelet`, `charm`, `curio`, `hands`, `head`, `necklace`, `ring`, and `feet` from 26.1. Any other ID makes a new slot. A `curios:` prefix is allowed. |
| `render` | `true` | Armor only. Draws the piece on the wearer while its curio slot is visible, posed by `render_as` as in an armor slot. A cosmetic slot's stack is drawn instead of the worn one. It also hides the skin layers listed in `hide_skin_layer`. |
| `equip_on_use` | `true` for `slot: none` armor, else `false` | Right-clicking the item puts it in a free matching slot. Items keep their own use action unless this is set. |
| `add_slots` | `true` | Gives every player the listed slots. Curios doesn't give players any slots by itself, so only turn this off when another mod or data pack adds them. |
| `attributes` | none | Extra modifiers while it's worn as a curio, in the same format as armor `attributes`. |

While an armor piece is worn as a curio, its `armor`, `toughness`, `knockback_resistance`,
`attributes` and `equip_sound` apply too. Each slot gets its own modifiers, so two rings stack.

PackEngine makes the data Curios needs:

* a `curios:<slot>` item tag for each slot,
* a slot definition for each ID Curios doesn't ship,
* `data/packengine/curios/entities/packengine.json`, which gives the slots to `minecraft:player`.

A data pack can still add more items to those tags or change the slots.
