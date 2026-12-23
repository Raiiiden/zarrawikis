# Java API

[Back to PackEngine](../packengine.md)
{: .back}

Everything on this page is for mods that build on PackEngine. Register things from your mod
constructor. PackEngine reads packs only after every mod has been constructed, so load order doesn't
matter.

## Custom action types

Register a namespaced action with `UseActionRegistry`:

```java
UseActionRegistry.register(new ResourceLocation("my_mod", "stamina"), json -> {
    float amount = json.get("amount").getAsFloat();
    return (user, target, stack) -> MyStaminaApi.add(target, amount);
});
```

A pack can then write:

```json
{ "type": "my_mod:stamina", "amount": 10 }
```

The event gets all the normal [timing, animation filter and target fields](events.md#event-timing-and-filters).
Your factory receives a copy of the whole event object, so changing it does nothing to PackEngine's
copy. Registering the same ID twice is an error.

## Addon pack folders

PackEngine can scan a folder of your own as well as `.minecraft/packengine/`, so your addon's
content and items can live in one place:

```java
PackEnginePackLoader.registerPackDirectory(FMLPaths.GAMEDIR.get().resolve("my_addon"));
```

Every folder or zip in it with a `pack.json` loads exactly as it would from
`.minecraft/packengine/`. If a namespace has already been loaded from another folder, the second one
is skipped.

## Addon-triggered animations

An item can have clips PackEngine never plays by itself. Your mod triggers them by name from whatever
it controls: a reload key, an ability coming off cooldown, a block interaction. PackEngine plays the
clip, its sound and its events. What the animation means in game is up to your mod.

```json
"extra_animations": [
  {
    "name":      "reload",
    "animation": "reload",
    "duration":  60,
    "events":    [ { "type": "my_mod:refill", "tick": 45 } ]
  }
]
```

| Field | Default | Meaning |
|---|---|---|
| `name` | required | Name you trigger it by. Lowercase letters, digits and underscores. `use`, `idle`, `equip` and `unequip` are taken. |
| `animation` | `name` | The clip to play. |
| `duration` | read from the clip | Length in ticks. |
| `events` | none | Same format as `use_events`, timing and filters included. |

To give it a sound, add its name as a key in the item's [`sounds`](animations.md#sounds) object.

Extra animations are one clip each. They don't change with charges the way the built-in families do.

### Triggering one

Call it on the server. PackEngine syncs it to every client tracking the player.

```java
// server side, e.g. when handling your own reload-key packet
ItemStack held = player.getMainHandItem();
if (PackEngineApi.hasAnimation(held, "reload")) {
    int ticks = PackEngineApi.playAnimation(player, InteractionHand.MAIN_HAND, "reload");
    // ticks > 0: running
    // -1: refused (not a PackEngine item, no such clip, or a use is running)
}
```

`PackEngineApi` also has `isPackEngineItem`, `definitionOf`, `animationNames`, `isBusy`,
`playingAnimation` and `cancelAnimation`.

While an extra animation plays, the item can't be used. Switching hotbar slot or stack cancels it,
along with its remaining events and sounds. Triggering one that's already playing restarts it.

Put the gameplay result in your own action (see [Custom action types](#custom-action-types)) and
place it on the animation's `events` at the tick it should happen. For a reload, that's the tick the
charges come back.

## Playing a third-person pose

If your mod shows an item that isn't actually held (a first-person "phantom" hand, for example),
start the body pose on the client yourself:

```java
// client side, on every client that should see it
ThirdPersonAnimations.play(entityId, packEngineItem, "flip_down"); // extra animation name or clip name
ThirdPersonAnimations.stop(entityId);                              // fades it out early
```

A pose started this way wins over the held items' paired clips until it ends.

## Rig clips on any player's arms

If your mod draws its own first-person hands from a rig item (an item whose model is only the hands,
shown with `PackEngineRig.stack`), it can show the same clip on the third-person arms of any player,
whatever they're holding:

```java
// client side, on every client that should see it
PackEngineRig.playOn(entityId, rigItem, "chop", 2); // extra animation name, blend ticks
PackEngineRig.stopOn(entityId);                     // fades it out early
PackEngineRig.playingOn(entityId);                  // true until it starts fading out
```

* The arms are posed the way [`"third_person": "auto"`](animations.md#automatic-third-person) would
  pose them, from the entity's main arm. The rig item's own `third_person` settings are used, or the
  defaults.
* The pose fades in and out over 3 ticks and ends with the clip. Playing it again while it runs
  restarts the clip without fading in from nothing.
* Nothing is drawn in the hand. The held item renders as usual.
* `playOn` returns false when the item has no extra animation with that name.

This works on every version.

## Drawing at a bone

Your mod can draw its own geometry at a bone of a pack item, such as a picture on a page that the clip
moves around:

```java
// client side, once, on the render thread
PackEngineRig.drawAtBone(rigItem, "icon", (stack, pose, buffers, light) -> {
    // pose sits at the bone's pivot, turned with it, in blocks (1/16 per Blockbench pixel)
});
```

The drawer runs after the model, so it can use any render type from `buffers`. It runs in first
person and in automatic third person, and only while the bone and its cubes are shown. It returns
false when the item isn't a pack item. This only works on 1.20.1 and 1.21.1.

## Armor hooks

`PackEngineArmorApi` lets a mod extend pack armor. Register from your mod constructor, before packs
are read.

| Method | What it does |
|---|---|
| `registerExtension("mymod", reader)` | An armor file may have a `"mymod": { ... }` block. Your reader parses it, and you get it back with `definition.extension("mymod", Type.class)`. Fields nobody reads are logged as warnings, so typos show up. |
| `registerSection("my_folder", reader)` | A pack may have extra folders next to `items/` and `armor/`, and your reader gets every `.json` file in them. Sections are read **before** items and armor, so those can refer to data a section defines. [Fracture Point's plate tiers](fracture-point.md#plate-tier) work this way. |
| `registerPackExtension("mymod", reader)` | A block of your own in `pack.json`, read **after** the pack's items and armor. |
| `addBehavior(behavior)` | Gameplay for pack armor without owning the item class: right-click use, clicking items onto the piece, tooltip lines and tooltip images. |

`PackEngineArmorClientApi` adds client-side render hooks, extra worn stacks for accessory slots, and
skin layer rules.

### Render hooks

An `ArmorRenderHook` only needs to override the methods it uses. Every method does nothing by
default, so check the definition (or your extension block on it) and only act on your own pieces.

| Method | When it's called | Use it to |
|---|---|---|
| `heldAnimation`, `trackedBones`, `hidden` | every draw | Play an animation, follow bones, show or hide bones. |
| `texture` | once per draw, before drawing | Swap the texture, for example to a damaged copy. Later hooks see what earlier ones returned. |
| `buffer` | once per draw, after `texture` | Wrap the vertex buffer to change the cubes' vertices. |
| `bone` | each bone as the model is walked | Find out which bone the next vertices belong to, with the pose at that bone. |
| `afterRender` | after drawing | Draw extra models at tracked bones. |
| `iconYaw` | while baking the icon | Add yaw to the inventory icon. |

The entity is `null` when the piece is drawn as an item: in the inventory, in hand or in a frame.
