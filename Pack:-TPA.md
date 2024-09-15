
# Pack: TPA (`tpa`)

TPA allows players to teleport between each other using the commands `/tpa` and `/tpahere`, requiring the target player to accept the request before teleporting.
## Showcase

![tpa](https://github.com/user-attachments/assets/3870e186-411e-4aef-89ec-23980891b99b)
## Config
The config for this pack can be found in the `config.yml` file for the plugin.

```yml
# TPA
# Enter '/tpa <player>' to request to teleport to another player.
#
# Commands:
# /tpa <player> (Permission: teakstweaks.command.tpa)
# /tpa accept (Permission: teakstweaks.command.tpa)
# /tpa cancel (Permission: teakstweaks.command.tpa)
# /tpahere <player> (Permission: teakstweaks.command.tpahere)
# /tpahere accept (Permission: teakstweaks.command.tpahere)
# /tpahere cancel (Permission: teakstweaks.command.tpahere)
tpa:
  enabled: false
```

### Options

#### `enabled`
- Type - `boolean`
- Default - `false`
- Description - Controls whether the pack is enabled.
## Linked Commands

- [`/tpa`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-tpa)
- [`/tpahere`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-tpahere)
## Permissions

`teakstweaks.command.tpa`
- Default - `true`
- Description - Controls whether the player can use the `/tpa` command.

`teakstweaks.command.tpahere`
- Default - `true`
- Description - Controls whether the player can use the `/tpahere` command.
## Messages

```json
"tpa.name": "TPA",
"tpa.description": "Allows you to request to teleport to another player.<newline>Command: /tpa",
```

`tpa.name`  
- Default - `TPA`

`tpa.description`  
- Default - `Allows you to request to teleport to another player.<newline>Command: /tpa`
