
## Command: /message

`/message` is a togglable command for the [Quick Commands](https://github.com/teakivy/teaks-tweaks/wiki/Pack:-Quick-Commands) pack. It is only enabled if `packs.quick-commands.reply` is set to `true` in `config.yml`.
## Parent Pack

[![quick_commands](https://github.com/user-attachments/assets/65604f02-c2d2-42ba-ad10-b76f8919c393)](https://github.com/teakivy/teaks-tweaks/wiki/Pack:-Quick-Commands)

*This command will only be active when it's parent pack is enabled.*
## Usage

`/message <player> <message>`

*This is a player-only command.*

### Sub Commands

#### `/message <player> <message>`
- Used to send a message to another player. Emulates Minecraft's default `/message` command.

## Messages

```json
"quick_commands.message.command_description": "Send a private message to a player.",
"quick_commands.message.whisper_to_you": "<gray><italic><player> whispers to you: <message>",
"quick_commands.message.whisper_to_player": "<gray><italic>You whisper to <player>: <message>",
```

### `quick_commands.message.command_description`
- Default - `Send a private message to a player.`

### `quick_commands.message.whisper_to_you`
- Default - `<gray><italic><player> whispers to you: <message>`
- Placeholders
  - `player` - The player sending the message.
  - `message` - The message.

### `quick_commands.message.whisper_to_player`
- Default - `<gray><italic>You whisper to <player>: <message>`
- Placeholders
  - `player` - The player recieving the message.
  - `message` - The message.