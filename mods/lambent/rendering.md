# Rendering

[Back to Lambent](../lambent.md)
{: .back}

This page explains what Lambent does in a frame. You need it to work on Lambent itself, to draw
something in step with its lights, or to work out why a light looks wrong.

## When it draws

Lambent hooks the game renderer right after the level is drawn and before the hand:

1. A mixin on `GameRenderer.renderLevel`, right after it has the level drawn, keeps the view the
   level was drawn with: model view, projection (with view bobbing and the nausea warp in it), camera
   and partial tick.
2. Then (and, under a shader pack, after the pack's last pass) `LightRenderer.afterLevel` runs:
   * every `BeforeLights` registered with `LambentClient.beforeLights` draws, lights or not;
   * every source is asked for its lights (`Frame`);
   * the spot lights' shadow maps are drawn;
   * the light pass lights the scene;
   * every `AfterLights` registered with `LambentClient.afterLights` draws.
3. Once the first-person hand is drawn, the same lights are drawn over it, so a flashlight in the other
   hand or a nearby flare lights it too. This is skipped under a shader pack, and on 26.3 while post
   effects are on, since the hand then draws with a depth of its own.

So everything Lambent draws, and everything drawn after it, sits over the finished level, a shader
pack's included.

## One frame

| Step | Class | What it does |
|---|---|---|
| Before | `BeforeLights` | Whatever mods draw over the level for the lights to land on. |
| Collect | `Frame` | Sources hand over their lights. The light shaders grow to fit them (see [Lights](lights.md#how-many-lights)). |
| Shut-in air | `Enclosure` | A few short block probes along each beam, eased toward, say how shut in the air is: more dust in a barn than in a field. |
| Shadow blocks | `Occluders` | The blocks round each beam as meshes, built a little each frame and kept by key. See below. |
| Shadow maps | `ShadowMaps` | Each spot light's depth from just behind its lamps, one tile of a shared atlas each: the block meshes, then every entity in the beam but the holder, then every [shadow caster](#shadow-casters). A lamp without block or entity shadows skips that part. |
| Lamp visibility | `LightPass` | How much of each lamp shows from the eye, worked out once a frame into a small texture, for its glare. |
| Point shadows | `Solids`, `Skyline` | Only while a point light is lit: which blocks round the eye stop light, as a 3D texture and a height map. |
| Bloom | `Bloom` | The lenses at half size where the scene shows them, blurred twice into a glow and a halo. |
| Dust | `Dust` | Motes placed and lit on the GPU, drawn as specks over the scene behind its depth. |
| Light pass | `LightPass`, `lamps.fsh` | The light in the air at half size, then the lit scene. |
| After | `AfterLights` | Whatever mods draw over the lights. |

## Shadow blocks

The shadow map does not draw the level's chunk meshes. It draws meshes of its own, built from the
blocks round each beam:

* Plain full blocks give only the faces between them and something else.
* Every other block with a collision shape gives its model's faces, so a fence is posts and rails and
  a door is a door.
* Where a texture has holes (a door's windows, leaves, the clear middle of glass) the light goes
  through them.
* See-through colored blocks (stained glass, ice) go in a mesh of their own that tints the light
  instead of stopping it. The tint and how far the nearest pane is are kept in the shadow map's color.
* Grass, flowers, crops and other blocks with nothing to bump into give their model's faces too,
  unless `foliageShadows` is off. All the meshes are built again when that setting changes.
* Closed doors and trapdoors stop light like a solid block, so a lamp's light stays on its own side.
  Open, light goes through the doorway. A thin block that counts as solid (a shut door) does not shadow
  its own lit face.
* Only faces turned away from the lamp are drawn. Nothing lit can shadow itself, however glancing the
  light, and anything behind a block is still behind that block's back face.

A handheld lamp gathers its blocks in a box up to 40 blocks across and 24 up or down round it, so a
long flashlight beam still has block shadows near the holder.

The meshes cover a margin round the beam, longer in the direction the holder is moving, so they last a
while. They are rebuilt a little each frame: when the beam nears the edge, at once when a block in
them changes (a block change mixin reports it), and every so often in case one changed unseen. The
old mesh is drawn until the new one is ready, so a rebuild never holds up a frame.

## The light pass

`lamps.fsh` runs twice:

1. **The air**, at half size, because it is soft and the costliest part: how much light each beam and
   point light scatters toward the eye along the view ray, through the shadow maps, with the haze
   thicker where the air is shut in.
2. **The lit scene**: each pixel's world position from the depth buffer, lit by every beam that reaches
   it (shadow-mapped, tinted through glass), every point light inside its box and not blocked, plus the
   air from step 1, the glows and their glare, and the bloom.

The added light is weighed against `ambient`, the lightmap color the scene was drawn with round each
light, so a lamp brightens a dark surface by about what it should and never turns it past white.

Where it can, Lambent lights what a surface really is rather than guessing from how it shows in the
dark. While the level draws, the opaque terrain and entity shaders (vanilla's, and Sodium's or
Embeddium's terrain) write the surfaces' own colors to a second texture (`Albedo`). Where something
covers a surface afterwards (a translucent block in front, a decal, a particle), or a shader was not
patched, the light pass falls back to the guess. There is no such texture under a shader pack or on
Vulkan. Near black, a pixel's color is trusted only as far as it is bright, so a dark wisp of smoke
does not turn into a strong tint.

Where the hardware lets a pass read the pixel it writes (a texture barrier), the lit scene goes
straight over the scene and leaves untouched what no light reaches. Elsewhere it is written to a
target of its own and copied back.

## Drawing before and after the lights

```java
LambentClient.beforeLights((modelView, projection, camera, partialTick) -> {
    // draw over the finished level, before the lights, so the lights land on it
});

LambentClient.afterLights((modelView, projection, camera, partialTick) -> {
    // draw over the lit level, with the view it was drawn with
});
```

`BeforeLights` runs every frame, whether or not anything is lit. Whatever it draws is lit by the
lamps as if it were part of the level. A `BeforeLights` that throws is switched off until the
resources reload. `AfterLights` runs right after the lights. Veltorque draws its smoke and fire there,
so they sit over the lit level and in front of the beams' haze.

`LambentClient.albedo()` returns the GL texture of the surfaces' own colors as the level was just
drawn, or 0 when it was not caught this frame (a shader pack, Vulkan). Asking for it keeps it caught in
later frames.

## Shadow casters

Things that are not entities (a mod's block entity renderer, a projectile drawn by hand) can still
cast shadows in the beams. Register a `ShadowCaster`:

```java
// 1.20.1 and 1.21.1
LambentClient.shadowCaster((pose, buffers, eye, partialTick, inBeam) -> {
    // translate by -eye first: the shadow map is camera-relative
    // inBeam.test(box) tells whether a world box can stand in this lamp's beams
});
```

It is asked once per lamp, into that lamp's tile of the shadow atlas, unless the lamp has entity
shadows off. On 26.x a caster submits rather than draws, into the same submits as the entities in the
lamp's beams:

```java
void submit(PoseStack pose, SubmitNodeCollector collector, CameraRenderState camera,
            Vec3 eye, float partialTick, Predicate<AABB> inBeam)
```

A caster that throws is logged once and skipped.

## While the shadow maps draw

Entities in a beam are drawn into its shadow map with their own renderers. During that,
`LambentClient.drawingShadows()` returns `true`, and:

* name tags are skipped;
* on 1.20.1 and 1.21.1, Fabulous graphics' extra item and translucent targets stay unbound, since
  binding them would move the drawing off the shadow atlas (on 26.x the entities draw into a render
  pass over the atlas, so nothing needs holding back);
* a mod's renderer can check `drawingShadows()` to skip what should cast no shadow. Veltorque's
  vehicles skip their own shadow and the back-face trimming they do for the eye.

## Shader packs

Lambent checks `net.irisshaders.iris.api.v0.IrisApi.isShaderPackInUse()` by reflection, so Iris and
Oculus are optional. Under a pack, entity shadows in the beams are off (the pack's programs replace
the entity renderers'), and Lambent's own programs, buffers and meshes keep the pack from standing in
for them.

## Lambent's GL state

Lambent links its own GL programs and binds its own vertex arrays and buffers on every version. It
puts back the state Minecraft tracks (the bound program, textures, vertex array, blend and depth)
afterwards. Two helpers are public for mods that draw with their own programs after the lights (on
26.x they take an `Identifier` rather than a `ResourceLocation`):

```java
int program = LambentClient.program(mc, vertexId, fragmentId, "Position");   // throws IOException
LambentClient.texture(unit, textureId);                                       // leaves GL_TEXTURE0 active
```

On 26.x Lambent sets state through `GlStateManager` wherever Minecraft keeps
its own copy, unbinds Minecraft's sampler objects from the units it uses, and from 26.2 handles
Minecraft's reversed depth. It needs the OpenGL backend: on Vulkan it draws no lights. See
[Version differences](version-differences.md).
