
# Pack: Sudoku (`sudoku`)

Sudoku adds a command that allows the player to easily teleport back to their spawnpoint by playing an imaginary game of Sudoku. Aka killing themselves. 
## Showcase

![sudoku](https://github.com/user-attachments/assets/088318f9-5459-4b49-98c6-b2cb00cc7329)


## Config
The config for this pack can be found in the `config.yml` file for the plugin.

```yml
# Sudoku
# Allow players to commit sudoku
#
# Commands:
# /sudoku (Permission: teakstweaks.command.sudoku)
sudoku:
  enabled: false
```

### Options

#### `enabled`
- Type - `boolean`
- Default - `false`
- Description - Controls whether the pack is enabled.

## Linked Commands
- [/sudoku](https://github.com/teakivy/teaks-tweaks/wiki/Command:-sudoku)

## Permissions

`teakstweaks.command.sudoku`
- Default - `true`
- Description - Controls whether the player can use the `/sudoku` command.
## Messages

```json
"sudoku.name": "Sudoku",
"sudoku.description": "Allow players to commit sudoku.<newline>Command: /sudoku",
"sudoku.death_message": "<player> committed Sudoku",
```

`sudoku.name`  
- Default - `Sudoku`

`sudoku.description`  
- Default - `Allow players to commit sudoku.<newline>Command: /sudoku`

`sudoku.death_message`  
- Default - `<player> committed Sudoku`
- Placeholders
  - `player` - The player who executed `/sudoku`.