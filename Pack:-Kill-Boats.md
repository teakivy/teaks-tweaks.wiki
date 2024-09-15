
# Pack: Kill Boats (`kill-boats`)

Kill Boats adds an admin command to kill all empty boats without passengers.
## Showcase

![kill-boats](https://github.com/user-attachments/assets/53a54532-0253-47f9-a1aa-d9d1d3a4600b)
## Config
The config for this pack can be found in the `config.yml` file for the plugin.

```yml
# Kill Boats
# Adds an admin command to kill all boats without passengers.
#
# Commands:
# /killboats (Permission: teakstweaks.command.killboats)
kill-boats:
  enabled: false
```

### Options

#### `enabled`
- Type - `boolean`
- Default - `false`
- Description - Controls whether the pack is enabled.
## Linked Commands

- [`/killboats`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-killboats)
## Permissions

`teakstweaks.command.killboats`
- Default - `op`
- Description - Controls whether the player can use the `/killboats` command.
## Messages

```json
"kill_boats.name": "Kill Boats",
"kill_boats.description": "Adds an admin command to kill all boats without passengers.<newline>Command: /killboats",
```

`kill_boats.name`  
- Default - `Kill Boats`

`kill_boats.description`  
- Default - `Adds an admin command to kill all boats without passengers.<newline>Command: /killboats`


