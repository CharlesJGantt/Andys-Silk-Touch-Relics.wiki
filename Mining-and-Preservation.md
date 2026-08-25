# Mining and Preservation

## Tool and action requirements

| Relic | Eligible pickaxe | Required action |
| --- | --- | --- |
| Monster Spawner | Diamond or Netherite with Silk Touch | Mine normally |
| Budding Amethyst | Diamond or Netherite with Silk Touch | Mine normally |
| Trial Spawner | Diamond or Netherite with Silk Touch | Crouch + Mine/Attack |
| Trial Chamber Vault | Diamond or Netherite with Silk Touch | Crouch + Mine/Attack |
| Stronghold End Portal Frame | Netherite with Silk Touch only | Crouch + Mine/Attack |

Crouch + Use/Place is also available as a compatibility fallback for Trial
Spawners, Vaults, and End Portal Frames.

Wood, Stone, Gold, Iron, and custom pickaxes do not trigger special relic
harvesting. Creative mode is excluded from special drops to prevent
duplication.

## Durability

The add-on applies its additional durability attempts on top of ordinary mining
wear. Diamond Pickaxes receive more extra wear than Netherite Pickaxes. Extra
wear respects the Unbreaking enchantment.

## What is preserved

- **Monster Spawners** use Bedrock's data-bearing block item so their configured
  mob can be retained when placed again.
- **Trial Spawners** use Bedrock's native data-bearing item to keep their Trial
  Chamber behavior when placed again.
- **Normal and Ominous Vaults** are saved before removal and restored when the
  preserved item is placed. Their configuration and key/reward presentation
  data are retained.
- **End Portal Frames** use the same saved-structure approach so orientation
  and Eye state can be restored.

If Bedrock cannot safely create the preservation item before removal, the
add-on leaves the original block in place rather than risking data loss.

## End Portal safety

Only End Portal Frame blocks in Overworld Strongholds are supported. The add-on
does not collect active End Portal tiles, End Gateway blocks, Bedrock, or any
part of the End return portal fountain. Removing a frame from an already active
Stronghold portal does not remove or alter the portal tiles.

## Vault interaction

Normal Trial Key interaction remains vanilla behavior. The add-on only handles
a Vault when the player meets the enabled setting, payment state, pickaxe, and
crouching requirements above.
