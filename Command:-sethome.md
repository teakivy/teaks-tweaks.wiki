
# Command: /sethome

`/sethome` is a secondary command for the [Homes](https://github.com/teakivy/teaks-tweaks/wiki/Pack:-Homes:) pack.
## Parent Pack

[![homes](https://github.com/user-attachments/assets/8b5833f5-627a-4984-aecb-915a8890351c)](https://github.com/teakivy/teaks-tweaks/wiki/Pack:-Homes:)

*This command will only be active when it's parent pack is enabled.*
## Usage

`/sethome [home]`

*This is a player-only command*

### Sub Commands

#### `/sethome [home]`
- Used to set a home for the player. If no name is specified, the name will be `home`.
## Permissions

`teakstweaks.command.home.set`
- Default - `true`
- Description - Controls whether the player can use the `/home set` or `/sethome` command.## Messages

```json
"sethome.command_description": "Set a home to teleport to at a later date.",
"home.error.missing_home_name": "<red>Please specify a name for your home!",
"home.error.home_already_exists": "<red>The home <name> already exists!",
"home.error.home_dne": "<red>The home <name> does not exist!",
"home.error.max_homes": "<red>You cannot have more than <max_homes> homes!",
"home.error.cant_set_home": "<red>An unknown error has occurred while setting your home!",
"home.error.cant_delete_home": "<red>An unknown error has occurred while deleting your home!",
"home.error.no_homes_yet": "<red>You don't have any homes set! Use <gold>/home set <name></gold> to set one!",
"home.set_home": "<green>Set your home <name>!",
"home.deleted_home": "<green>Deleted your home <name>!",
```

`sethome.command_description`
- Default - `Set a home to teleport to at a later date.`

`home.error.missing_home_name`  
- Default - `<red>Please specify a name for your home!`

`home.error.home_already_exists`  
- Default - `<red>The home <name> already exists!`
- Placeholders
  - `home` - The name of the home.

`home.error.home_dne`  
- Default - `<red>The home <name> does not exist!`
- Placeholders
  - `home` - The name of the home.

`home.error.max_homes`  
- Default - `<red>You cannot have more than <max_homes> homes!`
- Placeholders
  - `max_homes` - The maximum amount of homes the player can have.

`home.error.cant_set_home`  
- Default - `<red>An unknown error has occurred while setting your home!`

`home.error.cant_delete_home`  
- Default - `<red>An unknown error has occurred while deleting your home!`

`home.error.no_homes_yet`  
- Default - `<red>You don't have any homes set! Use <gold>/home set <name></gold> to set one!`

`home.set_home`  
- Default - `<green>Set your home <name>!`
- Placeholders
  - `name` - The name of the home set.

`home.deleted_home`  
- Default - `<green>Deleted your home <name>!`
- Placeholders
  - `name` - The name of the home deleted.
