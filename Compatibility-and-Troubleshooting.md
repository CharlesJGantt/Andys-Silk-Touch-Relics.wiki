# Compatibility and Troubleshooting

## Compatibility

- Minimum supported version: Minecraft Bedrock 26.30 (`1.26.30` engine
  version).
- Intended for Windows, Android, iOS/iPadOS, Xbox, PlayStation, Nintendo
  Switch, local multiplayer, and Realms.
- No Cheats, Experiments, Beta APIs, or dedicated server are required.
- The linked Resource Pack declares stable PBR capability for Vibrant Visuals,
  but replaces no vanilla textures, lighting, water, atmosphere, or color
  grading.
- The add-on targets the listed vanilla relic blocks only. Third-party blocks
  and custom pickaxes do not trigger relic harvesting.

## Achievement guidance

The add-on is designed to preserve vanilla achievement eligibility through
stable APIs and add-on metadata. Minecraft decides eligibility for each world.
For the safest result, use a Survival world that has never enabled Creative
mode, Cheats, Experiments, or an ineligible world template. Adding or removing
an add-on cannot restore achievements to a world already marked ineligible.

## Troubleshooting

### The updated add-on will not import

Make sure you are opening `Andys_Silk_Touch_Relics_v1.6.1.mcaddon`, not the
older 1.6.0 file. Close Minecraft before importing if it is holding an older
pack instance, then reopen the game and confirm the import message.

### The gear menu does not show the free settings

Confirm version 1.6.1 is the active Behavior Pack in that world. Save and exit,
then open the world editor, choose **Behavior Packs > Active**, select the
pack, and open its gear icon.

### SilkyControl is not recognized

Confirm the current Behavior Pack and linked Resource Pack are active. Use the
full command `/andy_stms:silkycontrol`, including the namespace. Cheats should
remain off.

### A free relic will not mine

The payment toggle removes only the cost. Confirm that the matching master
mineable-feature setting is on, the player is in Survival, the correct Silk
Touch Pickaxe is held, and the required crouching action is used.

### A paid relic will not unlock

Check that payment is required for that category, it is not already off in pack
settings, and the player has enough exact block items in the hotbar or main
inventory. Items stored inside containers do not count.

### Vibrant Visuals does not appear

Vibrant Visuals requires a supported device and current graphics drivers. Set
it through Minecraft's main **Settings > Video > Graphics Mode** before
entering the world. The add-on does not replace Minecraft's lighting or
textures. Split-screen does not support Vibrant Visuals.

### I am on console

Prepare the world on Windows or mobile, upload it to a Realm, then open that
Realm from the console. Local arbitrary file import is generally unavailable on
console platforms.
