
## Command: /reply

`/reply` is a togglable command for the [Quick Commands](https://github.com/teakivy/teaks-tweaks/wiki/Pack:-Quick-Commands) pack. It is only enabled if `packs.quick-commands.reply` is set to `true` in `config.yml`.
## Parent Pack

[![quick_commands](https://github.com/user-attachments/assets/65604f02-c2d2-42ba-ad10-b76f8919c393)](https://github.com/teakivy/teaks-tweaks/wiki/Pack:-Quick-Commands)

*This command will only be active when it's parent pack is enabled.*
## Usage

`/reply <message>`

*This is a player-only command.*

### Aliases
- `/r`

### Sub Commands

#### `/reply <message>`
- Used to reply to the last person that messages the player.
## Permissions

`teakstweaks.command.reply`
- Default - `true`
- Description - Controls whether the player can use the `/reply` command.

## Messages

```json
"quick_commands.reply.command_description": "Reply to the last person who messaged you.",
"quick_commands.reply.error.no_reply": "<red>You have no one to reply to!",
```

### `quick_commands.reply.command_description`
- Default - `Reply to the last person who messaged you.`

### `quick_commands.reply.error.no_reply`
- Default - `<red>You have no one to reply to!`