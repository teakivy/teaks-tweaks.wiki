
# Pack: Spectator Alts (`spectator-alts`)

Spectator Alts allows players to add their own alts to the server's whitelist, which are automatically set to spectator mode.

## Config
The config for this pack can be found in the `config.yml` file for the plugin.

```yml
# Spectator Alts
# Allow players to add their own alt accounts as spectators
#
# Commands:
# /alts <add/remove/list> <alt> [player] (Permission: teakstweaks.command.alt / teakstweaks.command.alt.manage)
spectator-alts:
  enabled: false
  # Which gamemode to put alts in when they join
  # Options: spectator, creative, survival, adventure
  gamemode: spectator
  # Whether or not to force alts to stay in spectator mode
  force-gamemode: true
  # Maximum amount of alts a player can have
  # OP players have no limit
  # Set to 0 to only allow OP players to set alts
  # Set to -1 to allow all players to set unlimited alts
  # OP players can add alts to other players by using /alts add <alt>   <player>
  max-alts: 1
  # Whether or not to allow alts to teleport to other players
  # Alts will always be able to teleport to their main account
  allow-player-teleport: true
```

### Options

#### `enabled`
- Type - `boolean`
- Default - `false`
- Description - Controls whether the pack is enabled.

#### `gamemode`
- Type - `string`
- Default - `spectator`
- Description - Sets the gamemode the alt will be set into. Options are `spectator`, `survival`, `adventure`, or `creative`.

#### `force-gamemode`
- Type - `boolean`
- Default - `true`
- Description - Forces the player to remain in their gamemode.

#### `max-alts`
- Type - `int`
- Default - `1`
- Description - Sets the maximum amount of alt accounts a player can add. Set to 0 to only allow OP players to add alts. Set to -1 to allow all players to set unlimited alts.

#### `allow-player-teleport`
- Type - `boolean`
- Default - `true`
- Description - Controls whether the alt can teleport to other players using spectator controls. Alts can always teleport to their owning player.


## Linked Commands

- `/alts`

## Permissions

`teakstweaks.command.alts`
- Default - `true`
- Description - Controls whether the player can use the `/alts` command.

`teakstweaks.command.alts.manage`
- Default - `true`
- Description - Controls whether the player can use the `/alts` command to manage other player's alt accounts.



## Messages

```json
"alts.error.no_permission_list_others": "<red>You do not have permission to see other's alts!",
"alts.error.no_permission_modify_others": "<red>You do not have permission to modify other's alts!",
"alts.error.no_alts": "<red><player> does not have any alts!",
"alts.error.max_alts": "<red>You cannot add any more alts!",
"alts.error.self": "<red>You cannot add yourself as an alt!",
"alts.error.whitelisted": "<red>You cannot add a whitelisted player as an alt!",
"alts.error.already_alt": "<red><alt> is already an alt!",
"alts.error.not_alt": "<red><alt> is not an alt!",
"alts.list_alts": "<gold><player><yellow>'s alts",
"alts.listed_alt": "<gray> - <yellow><alt>",
"alts.added_alt": "<green><alt> is now <player>'s alt!",
"alts.removed_alt": "<green><alt> is no longer <player>'s alt!",
```

### `alts.error.no_permission_list_others`
- Default - `<red>You do not have permission to see other's alts!`

### `alts.error.no_permission_modify_others`
- Default - `<red>You do not have permission to modify other's alts!`

### `alts.error.no_alts`
- Default - `<red><player> does not have any alts!`
- Placeholders
  - `player` - The target player.

### `alts.error.max_alts`
- Default - `<red>You cannot add any more alts!`

### `alts.error.self`
- Default - `<red>You cannot add yourself as an alt!`

### `alts.error.whitelisted`
- Default - `<red>You cannot add a whitelisted player as an alt!`

### `alts.error.already_alt`
- Default - `<red><alt> is already an alt!`
- Placeholders
  - `alt` - The target player.

### `alts.error.not_alt`
- Default - `<red><alt> is not an alt!`
- Placeholders
  - `alt` - The target player.

### `alts.list_alts`
- Default - `<gold><player><yellow>'s alts`
- Placeholders
  - `player` - The target player.

### `alts.listed_alt`
- Default - `<gray> - <yellow><alt>`
- Placeholders
  - `alt` - The alt account.

### `alts.added_alt`
- Default - `<green><alt> is now <player>'s alt!`
- Placeholders
  - `alt` - The alt account.
  - `player` - The target player.

### `alts.removed_alt`
- Default - `<green><alt> is no longer <player>'s alt!`
- Placeholders
  - `alt` - The alt account.
  - `player` - The target player.