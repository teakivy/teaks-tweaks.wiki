
# Command: /afk

`/afk` is the base command for the [AFK Display](https://github.com/teakivy/teaks-tweaks/wiki/Pack:-AFK-Display) pack.


## Parent Pack

[![afk_display](https://github.com/user-attachments/assets/2363684c-5837-4621-8866-b9426fcfb016)](https://github.com/teakivy/teaks-tweaks/wiki/Pack:-AFK-Display)

*This command will only be active when it's parent pack is enabled.*
## Usage

`/afk [uninstall]`

*This is a player-only command*

### Sub Commands

#### `/afk`
- Used to toggle if the player is AFK. (only when `allow-afk-command` is enabled)

#### `/afk uninstall`
- Used to remove the AFK scoreboard team.

## Permissions

`teakstweaks.command.afk`
- Default - `true`
- Description - Controls whether the player can set themself as AFK using the `/afk` command.

`teakstweaks.command.afk.uninstall`
- Default - `op`
- Description - Controls whether the player can uninstall the AFK pack using `/afk uninstall`

## Messages

```json
"afk.command_description": "Toggles AFK mode. When enabled, you will be automatically set to AFK when you are idle for 5 minutes.",
```

### `afk.command_description`
- Default - `Toggles AFK mode. When enabled, you will be automatically set to AFK when you are idle for 5 minutes.`
