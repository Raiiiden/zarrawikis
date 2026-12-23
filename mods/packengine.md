# PackEngine

[Back to all mods](../index.md)
{: .back}

PackEngine lets you add animated first-person items and wearable 3D armor to Minecraft with JSON
files instead of Java. You describe an item's model, texture and animations, what it costs to use,
and what happens at each point of its use animation. PackEngine draws it, plays it and runs the
actions.

Most medicines, food, drinks, injectors, rechargeable tools and simple melee weapons can be built
this way. When the
built-in actions aren't enough, an item can run a command, call Legendary Survival Overhaul's thirst
and limb health, or use an action type another mod registers.

This wiki is for pack authors and for developers building on PackEngine. If you only want to install
a pack, put its folder or zip in `.minecraft/packengine/` and restart the game.

## Supported versions

| Minecraft | Loaders | Java |
|---|---|---|
| 1.20.1 | Forge, Fabric | 17 |
| 1.21.1 | NeoForge, Fabric | 21 |
| 26.1.2 | NeoForge, Fabric | 25 |
| 26.2 | NeoForge, Fabric | 25 |

The current version is `1.3.0`.

Weapons and `held_icon` only work on 1.20.1 and 1.21.1 so far. On 26.1.2 and 26.2 those fields
aren't read. Armor, baked inventory icons, third-person poses and Curios slots work on every version.

With [Curios](packengine/armor.md#curios-slots) installed, items and armor can be worn in Curios slots.
That works on Forge 1.20.1 and on NeoForge 1.21.1, 26.1.2 and 26.2. Curios has no Fabric build.

## Pages

* [Packs](packengine/packs.md): the folder layout, `pack.json`, packs inside a mod jar, data files.
* [Items](packengine/items.md): a minimal item, every core field, inventory icons, names and translations, first-person arms.
* [Animations and sounds](packengine/animations.md): clip fields, staged clips, sounds, durations, third-person poses and automatic third person.
* [Using items](packengine/using-items.md): charges, when a use commits, cooldowns, use requirements.
* [Events](packengine/events.md): the event timeline, timing and filters, every action type.
* [Weapons](packengine/weapons.md): left-click attacks and hitboxes sized from the model.
* [Legendary Survival Overhaul](packengine/lso.md): the optional thirst and limb healing actions.
* [Armor](packengine/armor.md): wearable pieces from the `armor/` folder, their models and Curios slots.
* [Fracture Point packs](packengine/fracture-point.md): plate carriers, plates, patches and goggles, with a pack to download.
* [Java API](packengine/java-api.md): custom actions, extra pack folders, addon-triggered animations, rig clips, drawing at a bone, armor hooks.
* [Full example and limits](packengine/example-and-limits.md): a pack to download, one item using most features, and what gets validated.

## Conventions used on every page

**Ticks.** Durations and event times are in ticks. There are 20 ticks per second.

**Health.** Health amounts are in half-hearts, as in vanilla. `"amount": 4` is two hearts.

**Resource locations.** A bare name such as `medkit_use` resolves inside your own pack's namespace.
Anything with a namespace, such as `minecraft:item.armor.equip_leather`, points wherever it says.

**Optional fields.** A field is optional unless its table says it's required.
