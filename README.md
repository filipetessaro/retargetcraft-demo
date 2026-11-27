# Retargetcraft Demo

Windows demo of **Retargetcraft**, an editor tool for Unreal Engine 5.6 to 5.8 that retargets a folder of animations to any
humanoid in one click, gives every clip a verdict with numbers, and fixes the feet in the clip. Every clip in the demo was
made by Retargetcraft. Packaged as a Shipping build with UE 5.8.

**Download:** [RetargetcraftDemo_Win64.zip](https://github.com/filipetessaro/retargetcraft-demo/releases/latest/download/RetargetcraftDemo_Win64.zip)
(288 MB). Windows 64-bit. No engine needed.

Unzip it anywhere and run `Retargetcraft.exe`. Five stations, one per feature, each character with its verdict over its head:

1. One button retarget: the source and four other skeletons (UE4 mannequin, a Blender rig, the same rig with Mixamo names, a giant 1.45x taller)
2. Check and fix: feet pushed 8 cm under the floor on purpose, and the same clip after the fix
3. Rigs outside Epic's templates: Blender at scale 100 facing -Y, Mixamo with no root bone, the giant
4. Clip edits: mirror, root motion and in place
5. More than locomotion: a turn in place, a sprint and a crouched turn

| Key | What it does |
|---|---|
| 1 to 5 | Go to a station |
| Right, Left or Space | Next or previous station |
| Esc | Quit |

The mannequins and the animations come from Epic Games' Game Animation Sample; the yellow character is Quaternius' Universal
Animation Library (CC0). They are in the demo only, not in the plugin.

Documentation: https://apps.tessaroapps.com/retargetcraft/docs/

Support: contato@tessaroapps.com
