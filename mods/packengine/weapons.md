# Weapons

[Back to PackEngine](../packengine.md)
{: .back}

An item with an `attack` block becomes a melee weapon. Left click plays its attack clip, and
`hitbox` events on that clip's timeline decide what gets hit. The hitbox can take its size from the
item's model, so a long blade reaches further than a short knife without you working out numbers.

A weapon can have one attack or a combo of several. It can also have a charged attack that you get
by holding the button.

Weapons need 1.20.1 or 1.21.1.

## The attack block

The simplest weapon has one attack:

```json
"attack": {
  "animation": "attack",
  "events": [
    { "type": "sound", "sound": "minecraft:entity.player.attack.sweep", "tick": 3 },
    { "type": "hitbox", "tick": 5, "damage": 6 }
  ]
}
```

| Field | Default | Meaning |
|---|---|---|
| `animation` | `attack` | The clip to play, from the item's animation file. |
| `duration` | length of the clip | How long the attack lasts, in ticks. |
| `events` | `[]` | The attack's timeline. Same format as `use_events`. See [Events](events.md). |
| `combo` | none | A list of attacks played in turn. Use it instead of `animation`, `duration` and `events`. See [Combos](#combos). |
| `combo_window` | `10` | Ticks after an attack ends in which a click still goes to the next combo step. |
| `charge` | none | A hold-to-charge attack. See [Charged attacks](#charged-attacks). |
| `max_targets` | `0` | How many different entities one swing can hit, across all its hitboxes. `0` means no limit. |
| `durability` | `0` | Gives the weapon this much durability. `0` means it never wears out. |
| `durability_per_hit` | `1` | Durability lost for each entity hit. Needs `durability`. |

An attack with no `hitbox` event loads, but logs a warning, since it can never hit anything.

A sound for the attack goes in the `sounds` object under the key `attack`, or as a timed `sound`
event.

### Reserved names

Each attack is stored as an extra animation, so `extra_animations` can't use these names: `attack`,
`attack_2`, `attack_3` and so on, `attack_charge` and `attack_heavy`.

## What left click does

With a weapon in the main hand:

* Left click asks the server to attack. There's no vanilla swing, no vanilla hit and no block
  breaking. Holding the button down doesn't mine.
* The server refuses the attack while the player is using an item, while another animation is
  playing on them, while the item is on cooldown, or if they're dead or a spectator.
* A click during an attack is dropped, unless it comes in the last 5 ticks of that attack. Then
  it's held and plays as soon as the attack ends, so clicking in time with the swings chains a
  combo without losing clicks.

A weapon can still have a normal use on right click. The [example pack](example-and-limits.md#example-pack-to-download)
heals on right click and stabs on left click.

## Combos

`combo` is a list of attacks. Each one takes `animation`, `duration` and `events`, the same as a
single attack.

```json
"attack": {
  "combo_window": 8,
  "combo": [
    {
      "animation": "stab",
      "events": [ { "type": "hitbox", "tick": 4, "damage": 3 } ]
    },
    {
      "animation": "slash",
      "events": [ { "type": "hitbox", "tick": 3, "damage": 4, "sweep": 90 } ]
    }
  ]
}
```

* The first click plays the first step.
* A click within `combo_window` ticks of a step ending plays the next one. After the last step it
  goes back to the first.
* A click later than that starts over from the first step.

The steps are stored as `attack`, `attack_2`, `attack_3` and so on. Addons that trigger or listen
for animations see them under those names.

## Charged attacks

With a `charge` block, pressing the button starts charging and letting go attacks.

```json
"attack": {
  "animation": "stab",
  "events": [ { "type": "hitbox", "tick": 4, "damage": 3 } ],
  "charge": {
    "min_ticks": 8,
    "max_ticks": 30,
    "max_multiplier": 2.5,
    "animation": "wind_up",
    "attack": {
      "animation": "heavy_stab",
      "events": [ { "type": "hitbox", "tick": 3, "damage": 4 } ]
    }
  }
}
```

| Field | Default | Meaning |
|---|---|---|
| `min_ticks` | `10` | Hold at least this long for a charged attack. Letting go sooner does a normal attack. |
| `max_ticks` | `30` | Holding this long gives the full multiplier. Holding longer adds nothing. |
| `max_multiplier` | `2` | Damage multiplier at `max_ticks`. It's 1 at `min_ticks` and rises evenly in between. |
| `animation` | none | Clip played while charging. Give it `"loop": "hold_on_last_frame"` in the animation file so it stays wound up. |
| `duration` | length of the clip | How long the charge clip plays, in ticks. |
| `events` | `[]` | Timeline for the charge clip, for example a creak when it's fully charged. |
| `attack` | first attack | The attack played on release, with `animation`, `duration` and `events`. Without it, the first attack plays. |

The multiplier scales the `damage` of every hitbox in the released attack.

While charging:

* Right click uses are blocked.
* Switching slots, dropping the item or dying cancels the charge with no attack.
* A charge held for a full minute releases on its own.

A weapon with a charge still combos. Taps shorter than `min_ticks` play the combo steps, and holding
plays the heavy attack.

## Durability

`durability` gives the weapon a durability bar, and it stops stacking. Each entity a swing hits costs
`durability_per_hit`. Players in creative don't wear it down. When it runs out, the item breaks like
a vanilla tool.

`durability` can't be set on an item with `"use_mode": "multiple"`, which already uses durability to
count its charges.

## The hitbox action

`hitbox` is an action like any other, so it goes on a timeline at a chosen tick. Put it on the tick
where the clip's swing or thrust lands.

```json
{
  "type": "hitbox",
  "tick": 5,
  "bone": "blade",
  "damage": 6,
  "sweep": 60,
  "max_targets": 3,
  "on_hit": [
    { "type": "effect", "effect": "minecraft:poison", "duration": 60 }
  ]
}
```

| Field | Default | Meaning |
|---|---|---|
| `damage` | `0` | Damage in half-hearts, credited to the player. `0` deals none and only runs `on_hit`. |
| `bone` | whole model | The bone to measure the hitbox from, with everything under it. |
| `size` | from the model | `[width, height, length]` in blocks. Set it to skip measuring the model. |
| `scale` | `1` | Multiplies the size, measured or set. |
| `offset` | `1.0` | How far in front of the eyes the hitbox starts, in blocks. |
| `sweep` | `0` | Degrees of side-to-side arc, from 0 to 360. `0` is a straight thrust. |
| `max_targets` | `1` | How many entities this one hitbox can hit. `0` means no limit. |
| `knockback` | `0.4` | Knockback strength. `0` for none. |
| `duration` | `1` | How many ticks the hitbox keeps testing. Each entity is hit at most once. |
| `follow_bone` | `false` | Move the hitbox with the animated `bone` instead of the look direction. Needs `bone`. |
| `vanilla_damage` | `false` | Apply attack cooldown, critical hits and weapon enchantments like a vanilla sword. |
| `damage_type` | player attack | A damage type id, such as `minecraft:magic` or one from a datapack. |
| `targets` | everything | Only hit these entity ids or `#tags`. |
| `exclude` | nothing | Never hit these entity ids or `#tags`. |
| `hit_players` | `true` | Set to `false` to leave other players alone. |
| `particle` | none | A particle shown on each entity hit, such as `minecraft:crit`. |
| `particle_count` | `5` | How many particles. |
| `camera_kick` | `[0, 0]` | `[pitch, yaw]` in degrees. Nudges the attacker's view when the hit lands. |
| `on_hit` | `[]` | Actions run once for each entity hit. |
| `on_miss` | `[]` | Actions run on the player if the hitbox ends without hitting anything. |

```json
{
  "type": "hitbox",
  "tick": 4,
  "damage": 5,
  "targets": ["#minecraft:undead"],
  "exclude": ["minecraft:zombie_villager"],
  "hit_players": false
}
```

### Size from the model

Without `size`, PackEngine reads the model file once at load and measures the cubes:

* With `bone` set, it measures that bone and all bones under it.
* Without `bone`, it measures the whole model except the `left_hand`, `right_hand` and `camera`
  bones and everything under them.
* The longest side becomes the length, the next the width, the shortest the height. Pixels are
  divided by 16 to get blocks.
* It uses the rest pose. Bone rotations, cube rotations and animation are not counted.

So a model 24 pixels long gets a hitbox 1.5 blocks long, starting `offset` blocks in front of the
eyes. With the default offset of 1, that weapon reaches 2.5 blocks.

`size` is required when the model is in another pack's namespace, or can't be read.

### How the hit is worked out

The hitbox is a line from `offset` to `offset + length` along where the player is looking, thickened
by the larger of width and height. It stops at the first solid block, so it can't hit through walls.

With a `sweep`, the line is tested every 10 degrees across the arc, centred on the look direction.

Entities that can be hit are living, can be targeted, aren't the player, aren't spectators and
aren't on the player's team. They also have to pass `targets`, `exclude` and `hit_players`. The
nearest are hit first, up to the hitbox's `max_targets` and the attack block's `max_targets` for the
whole swing.

### Following the bone

With `follow_bone`, the server plays the clip itself and works out where the bone is. The hitbox
becomes a line from the bone's pivot to the furthest point of its cubes, so a blade's hitbox runs
from the grip to the tip and moves the way the animation moves it.

Pair it with `duration` so the hitbox keeps testing while the weapon moves:

```json
{ "type": "hitbox", "tick": 2, "duration": 4, "bone": "blade", "follow_bone": true, "damage": 5 }
```

The bone is checked 4 times a tick, so a fast swing can't pass through an entity between ticks. If
the grip is behind a wall nothing is hit, and the line stops at walls like the normal hitbox does.

`offset` and `sweep` do nothing with `follow_bone`. `size` and `scale` still set the thickness.

### Vanilla damage

With `"vanilla_damage": true`, the hit works more like a vanilla sword:

* Attack cooldown. Clicking again before the cooldown has filled does less damage. The cooldown is
  read when the attack starts, not when the hitbox fires.
* Critical hits. Falling with a full cooldown, while not on a ladder, in water, blind, riding or
  sprinting, does 1.5 times damage with the crit sound and particles.
* Enchantments on the item: Sharpness, Smite, Bane of Arthropods, Knockback and Fire Aspect.
* Sprinting adds knockback.

Pack items can't be enchanted at an enchanting table or an anvil. The enchantments only matter when
the item gets them some other way, such as a command or another mod. On 1.21.1, a datapack can also
add the item to the vanilla enchantable item tags.

### on_hit and on_miss

Actions in `on_hit` run on the entity that was hit. Add `"target": "self"` to aim one at the player
instead, for example to heal on hit. They run straight away, so `tick` and the other timing fields
are ignored. A `hitbox` can't go inside `on_hit` or `on_miss`.

```json
"on_hit": [
  { "type": "sound", "sound": "minecraft:entity.bee.sting" },
  { "type": "effect", "effect": "minecraft:slowness", "duration": 100, "amplifier": 1 },
  { "type": "heal", "amount": 1, "target": "self" }
],
"on_miss": [
  { "type": "sound", "sound": "minecraft:entity.player.attack.weak" }
]
```

`on_hit` only runs if the hit did damage, or if `damage` is 0. A hit blocked by a shield or by the
target's short invulnerability after being hurt skips it, and so does a target the hit killed.

`on_miss` runs on the player after the hitbox's last tick, if it hit nothing. So a swing sound goes
on the attack's timeline, and a whiff sound goes in `on_miss`.

### Particles

`particle` takes particles that need no extra settings, like `minecraft:crit`,
`minecraft:sweep_attack`, `minecraft:damage_indicator` or `minecraft:enchanted_hit`. Particles that
need a block, item or color, such as `minecraft:block` or `minecraft:dust`, don't work. They log a
warning the first time they're used.

## Seeing the hitboxes

Press F3+B to show hitboxes. While they're on, your own weapon hitboxes are drawn as boxes for a
second after each test: green when it hit something, red when it didn't. A `sweep` shows one box per
10 degrees and a `follow_bone` hitbox shows one box per check, so you can see the path of the swing.

Only the player who attacked sees them.

## Client settings

`config/packengine-client.properties` is created when the game starts with PackEngine. Each player
sets these for themselves. Restart the game after changing them.

| Setting | Default | Meaning |
|---|---|---|
| `hitstop` | `true` | Freeze your weapon animation for a moment when a hit lands, so hits feel heavier. |
| `hitstop_ms` | `70` | How long the freeze lasts, in milliseconds, from 0 to 500. |
| `camera_kick` | `true` | Let a pack's `camera_kick` move your view. Turn it off if it bothers you. |

Hitstop only pauses your own view of your weapon. The game, the server and what other players see
keep running.

## Limits

* An entity hit in the last half second ignores a second hit unless it does more damage, as in
  vanilla. Fast combos and several hitboxes on one clip run into this. Space hits on the same target
  about 10 ticks apart, or make the later ones hit harder.
* `follow_bone` uses the clip alone. View bobbing, blending from the previous clip and `camera` bone
  movement aren't counted, so the hitbox can be slightly off from what you see.
* `follow_bone` reads the model and animation from this pack, so both have to be in the pack's own
  namespace.
* Weapons only attack from the main hand.
