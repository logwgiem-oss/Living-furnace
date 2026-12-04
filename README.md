# Living Furnace (Minecraft Bedrock)

A custom hostile entity add-on using the supplied Blockbench geometry and animation files.

## Packs
- `Living Furnace BP` — entity behaviour and spawn egg.
- `Living Furnace RP` — geometry, animation definitions, and client rendering.

## Add the texture
Place your 64×64 entity texture at:

`Living Furnace RP/textures/entity/living_furnace.png`

The model UV layout is 64×64. The texture is intentionally not included; the project owner will add it.

## Animation controller
The client entity references the controller identifier:

`controller.animation.living_furnace.main`

Add your animation controller JSON to:
`Living Furnace RP/animation_controllers/living_furnace.animation_controllers.json`

It should declare that exact identifier and drive the supplied animation names:
- `animation.living_furnace.walk`
- `animation.living_furnace.attack`
- `animation.living_furnace.toblock`
- `animation.living_furnace.toentity`

## In-game
Enable both packs in a world with experiments/features required by your Bedrock version, then run:

```mcfunction
/summon lf:living_furnace
```

The entity is configured with 40 health and 6 melee attack damage, and targets players.

## Build
Import the two pack folders into Minecraft's development behavior/resource pack folders, or zip each folder as a pack. A combined `.mcaddon` can be made by packaging both pack folders in one archive with the appropriate extension.

This repository has not yet been validated in-game. Add the texture and controller, then test in your target Bedrock version.
