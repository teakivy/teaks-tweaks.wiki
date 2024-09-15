# Pack: Quick Commands (`quick-commands`)

Quick Commands adds various commands to enhance the gameplay experience.

| Command        | Description                                          |
|----------------|------------------------------------------------------|
| [/gms](https://github.com/teakivy/teaks-tweaks/wiki/Command:-gms)           | Runs `/gamemode survival`.                           |
| [/gmc](https://github.com/teakivy/teaks-tweaks/wiki/Command:-gmc)           | Runs `/gamemode creative`.                           |
| [/gma](https://github.com/teakivy/teaks-tweaks/wiki/Command:-gma)           | Runs `/gamemode adventure`.                          |
| [/gmsp](https://github.com/teakivy/teaks-tweaks/wiki/Command:-gmsp)          | Runs `/gamemode spectator`.                          |
| [/message](https://github.com/teakivy/teaks-tweaks/wiki/Command:-message)       | Imitates Minecraft's default `/message` command      |
| [/reply](https://github.com/teakivy/teaks-tweaks/wiki/Command:-reply)         | Quickly reply to whoever last sent you a message.    |
| [/feed](https://github.com/teakivy/teaks-tweaks/wiki/Command:-feed)          | Sets the player's hunger level and saturation to 20. |
| [/heal](https://github.com/teakivy/teaks-tweaks/wiki/Command:-heal)          | Sets the player's health to max.                     |
| [/fly](https://github.com/teakivy/teaks-tweaks/wiki/Command:-fly)           | Toggles flight for the player.                        |
| [/enderchest](https://github.com/teakivy/teaks-tweaks/wiki/Command:-enderchest)    | Opens the player's Ender Chest.                       |
| [/craftingtable](https://github.com/teakivy/teaks-tweaks/wiki/Command:-craftingtable) | Opens a virtual Crafting Table for the player.       |

## Showcase

### Gamemode
![quick-commands-gamemode](https://github.com/user-attachments/assets/a037b4b1-68df-452e-a1d8-afe32b77087f)

### Reply
![quick-commands-reply](https://github.com/user-attachments/assets/46895de4-d6c2-49cb-9b78-091a5eb09152)

### Feed
![quick-commands-feed](https://github.com/user-attachments/assets/821c680b-f38c-45aa-9809-deb20e45b7c5)

### Heal
![quick-commands-heal](https://github.com/user-attachments/assets/dc1669d7-fac1-49e6-94b7-6544cb15336a)

### Fly
![quick-commands-fly](https://github.com/user-attachments/assets/bb909887-e1ea-4e7d-abd9-acd345b7fb76)

### Ender Chest
![quick-commands-enderchest](https://github.com/user-attachments/assets/6315c567-15f4-4968-8695-b41e222ffaa1)

### Crafting Table
![quick-commands-craftingtable](https://github.com/user-attachments/assets/7495f06f-9ae2-46a0-8041-66b99cbc9207)

## Config
The config for this pack can be found in the `config.yml` file for the plugin.

```yml
# Quick Commands
# Quickly switch game modes, reply, and more with simple commands.
quick-commands:
  enabled: false
  # Game mode switcher commands
  #
  # Commands:
  # /gmc (Permission: teakstweaks.command.gmc)
  # /gms (Permission: teakstweaks.command.gms)
  # /gma (Permission: teakstweaks.command.gma)
  # /gmsp (Permission: teakstweaks.command.gmsp)
  gamemode: true
  # Reply commands (/r, /reply)
  # This overrides minecraft's default message system
  #
  # Commands:
  # /reply <message> (Permission: teakstweaks.command.reply)
  reply: true
  # Feed command
  # Sets the player's food level and saturation to full
  #
  # Commands:
  # /feed [player] (Permission: teakstweaks.command.feed)
  feed: true
  # Heal command
  # Sets the player's health to full
  #
  # Commands:
  # /heal [player] (Permission: teakstweaks.command.heal)
  heal: true
  # Fly command
  # Toggles the player's ability to fly
  #
  # Commands:
  # /fly [player] (Permission: teakstweaks.command.fly)
  fly: true
  # Ender Chest command
  # Opens the player's enderchest
  #
  # Commands:
  # /enderchest (Permission: teakstweaks.command.enderchest)
  enderchest: true
  # Crafting Table command
  # Opens the crafting table
  #
  # Commands:
  # /craftingtable (Permission: teakstweaks.command.craftingtable)
  craftingtable: true
```

### Options

#### `enabled`
- Type - `boolean`
- Default - `false`
- Description - Controls whether the pack is enabled.

#### `gamemode`
- Type - `boolean`
- Default - `true`
- Description - Controls whether gamemode commands (`/gms`, `/gmc`, `/gma`, and `/gmsp`) are enabled.

#### `reply`
- Type - `boolean`
- Default - `true`
- Description - Controls whether the `/reply` command is enabled.

#### `feed`
- Type - `boolean`
- Default - `true`
- Description - Controls whether the `/feed` command is enabled.

#### `heal`
- Type - `boolean`
- Default - `true`
- Description - Controls whether the `/heal` command is enabled.

#### `fly`
- Type - `boolean`
- Default - `true`
- Description - Controls whether the `/fly` command is enabled.

#### `enderchest`
- Type - `boolean`
- Default - `true`
- Description - Controls whether the `/enderchest` command is enabled.

#### `craftingtable`
- Type - `boolean`
- Default - `true`
- Description - Controls whether the `/craftingtable` command is enabled.
## Linked Commands

- [`/gms`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-gms)
- [`/gmc`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-gmc)
- [`/gma`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-gma)
- [`/gmsp`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-gmsp)
- [`/reply`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-reply)
- [`/message`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-message)
- [`/feed`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-feed)
- [`/heal`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-heal)
- [`/fly`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-fly)
- [`/enderchest`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-enderchest)
- [`/craftingtable`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-craftingtable)
## Permissions

`teakstweaks.command.gms`
- Default - `op`
- Description - Controls whether the player can use the `/gms` command.

`teakstweaks.command.gmc`
- Default - `op`
- Description - Controls whether the player can use the `/gmc` command.

`teakstweaks.command.gma`
- Default - `op`
- Description - Controls whether the player can use the `/gma` command.

`teakstweaks.command.gmsp`
- Default - `op`
- Description - Controls whether the player can use the `/gmsp` command.

`teakstweaks.command.reply`
- Default - `true`
- Description - Controls whether the player can use the `/reply` command.

`teakstweaks.command.feed`
- Default - `op`
- Description - Controls whether the player can use the `/feed` command.

`teakstweaks.command.heal`
- Default - `op`
- Description - Controls whether the player can use the `/heal` command.

`teakstweaks.command.fly`
- Default - `op`
- Description - Controls whether the player can use the `/fly` command.

`teakstweaks.command.enderchest`
- Default - `true`
- Description - Controls whether the player can use the `/enderchest` command.

`teakstweaks.command.craftingtable`
- Default - `true`
- Description - Controls whether the player can use the `/craftingtable` command.
## Messages

```json
"quick_commands.name": "Quick Commands",
"quick_commands.description": "Quickly switch game modes, and reply to messages.",
"quick_commands.message.command_description": "Send a private message to a player.",
"quick_commands.message.whisper_to_you": "<gray><italic><player> whispers to you: <message>",
"quick_commands.message.whisper_to_player": "<gray><italic>You whisper to <player>: <message>",
"quick_commands.reply.command_description": "Reply to the last person who messaged you.",
"quick_commands.reply.error.no_reply": "<red>You have no one to reply to!",
"quick_commands.gmc.command_description": "Change your gamemode to creative.",
"quick_commands.gms.command_description": "Change your gamemode to survival.",
"quick_commands.gmsp.command_description": "Change your gamemode to spectator.",
"quick_commands.gma.command_description": "Change your gamemode to adventure.",
"quick_commands.feed.command_description": "Feed yourself.",
"quick_commands.heal.command_description": "Heal yourself.",
"quick_commands.fly.command_description": "Toggle flight.",
"quick_commands.enderchest.command_description": "Open your Ender Chest.",
"quick_commands.craftingtable.command_description": "Open a Crafting Table.",
```

`quick_commands.name`  
- Default - `Quick Commands`

`quick_commands.description`  
- Default - `Quickly switch game modes, and reply to messages.`

`quick_commands.message.command_description`  
- Default - `Send a private message to a player.`

`quick_commands.message.whisper_to_you`  
- Default - `<gray><italic><player> whispers to you: <message>`
- Placeholders
  - `player` - The player who sent the message.
  - `message` - The message.

`quick_commands.message.whisper_to_player`  
- Default - `<gray><italic>You whisper to <player>: <message>`
- Placeholders
  - `player` - The player who sent the message.
  - `message` - The message.

`quick_commands.reply.command_description`  
- Default - `Reply to the last person who messaged you.`

`quick_commands.reply.error.no_reply`  
- Default - `<red>You have no one to reply to!`

`quick_commands.gmc.command_description`  
- Default - `Change your gamemode to creative.`

`quick_commands.gms.command_description`  
- Default - `Change your gamemode to survival.`

`quick_commands.gmsp.command_description`  
- Default - `Change your gamemode to spectator.`

`quick_commands.gma.command_description`  
- Default - `Change your gamemode to adventure.`

`quick_commands.feed.command_description`  
- Default - `Feed yourself.`

`quick_commands.heal.command_description`  
- Default - `Heal yourself.`

`quick_commands.fly.command_description`  
- Default - `Toggle flight.`

`quick_commands.enderchest.command_description`  
- Default - `Open your Ender Chest.`

`quick_commands.craftingtable.command_description`  
- Default - `Open a Crafting Table.`
