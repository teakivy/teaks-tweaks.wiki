
# Command: /durabilityping

`/durabilityping` is the base command for the [Durability Ping](https://github.com/teakivy/teaks-tweaks/wiki/Pack:-Durability-Ping) pack.
## Parent Pack

[![durability_ping](https://github.com/user-attachments/assets/6fcb08f9-5fd9-43b8-bc42-2c56e86fa454)](https://github.com/teakivy/teaks-tweaks/wiki/Pack:-Durability-Ping)

*This command will only be active when it's parent pack is enabled.*
## Usage

`/durabilityping [preview | set] [option] [value]`

*This is a player-only command*

### Aliases
- `/duraping`
- `/dp`

### Sub Commands

#### `/durabilityping`
- Used to show the player configuration page for Durability Ping.

#### `/durabilityping preview [option]`
- Used to preview options in the Durability Ping player configuration.

#### `/durabilityping set [option] [value]`
- Used to set options in the Durability Ping player configuration.
## Permissions

`teakstweaks.command.durabilityping`
- Default - `true`
- Description - Controls whether the player can use the `/durabilityping` command.

`teakstweaks.command.durabilityping.preview`
- Default - `true`
- Description - Controls whether the player can use the `/durabilityping preview` command.

`teakstweaks.command.durabilityping.set`
- Default - `true`
- Description - Controls whether the player can use the `/durabilityping set` command.

## Messages

```json
"durabilityping.command_description": "Get pinged when your tools drop below 10% Durability.",
"durabilityping.error.missing_preview_selection": "<red>Please enter which section to preview!",
"durabilityping.error.missing_set_selection": "<red>Please enter which section to set!",
"durabilityping.preview_panel.hover": "<gray>Click to preview</gray> <name>",
"durabilityping.checkbox.yes.hover": "<red>Click to disable</red> <name>",
"durabilityping.checkbox.no.hover": "<green>Click to enable</green> <name>",
"durabilityping.config.ping_for_hand_items.name": "Ping for Hand Items",
"durabilityping.config.ping_for_hand_items.description": "Inculdes any item with durability in the mainhand or offhand slots.",
"durabilityping.config.ping_for_armor_items.name": "Ping for Armor Items",
"durabilityping.config.ping_for_armor_items.description": "Inculdes any item with durability in armor slots.",
"durabilityping.config.ping_with_sound.name": "Ping with Sound",
"durabilityping.config.display_hidden.name": "Display: Hidden",
"durabilityping.config.display_subtitle.name": "Display: Subtitle",
"durabilityping.config.display_title.name": "Display: Title",
"durabilityping.config.display_chat.name": "Display: Chat",
"durabilityping.config.display_actionbar.name": "Display: Actionbar",
```

### `durabilityping.command_description`
- Default - `Get pinged when your tools drop below 10% Durability.`

### `durabilityping.error.missing_preview_selection`
- Default - `<red>Please enter which section to preview!`

### `durabilityping.error.missing_set_selection`
- Default - `<red>Please enter which section to set!`

### `durabilityping.preview_panel.hover`
- Default - `<gray>Click to preview</gray> <name>`
- Placeholders
  - `name` - The name of the option.

### `durabilityping.checkbox.yes.hover`
- Default - `<red>Click to disable</red> <name>`
- Placeholders
  - `name` - The name of the option.

### `durabilityping.checkbox.no.hover`
- Default - `<green>Click to enable</green> <name>`
- Placeholders
  - `name` - The name of the option.

### `durabilityping.config.ping_for_hand_items.name`
- Default - `Ping for Hand Items`

### `durabilityping.config.ping_for_hand_items.description`
- Default - `Inculdes any item with durability in the mainhand or offhand slots.`

### `durabilityping.config.ping_for_armor_items.name`
- Default - `Ping for Armor Items`

### `durabilityping.config.ping_for_armor_items.description`
- Default - `Inculdes any item with durability in armor slots.`

### `durabilityping.config.ping_with_sound.name`
- Default - `Ping with Sound`

### `durabilityping.config.display_hidden.name`
- Default - `Display: Hidden`

### `durabilityping.config.display_subtitle.name`
- Default - `Display: Subtitle`

### `durabilityping.config.display_title.name`
- Default - `Display: Title`

### `durabilityping.config.display_chat.name`
- Default - `Display: Chat`

### `durabilityping.config.display_actionbar.name`
- Default - `Display: Actionbar`