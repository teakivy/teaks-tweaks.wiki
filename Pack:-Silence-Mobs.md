# Pack: Silence Mobs (`silence-mobs`)

Silence Mobs allows players to silence mobs by naming them `Silence Me` with a nametag.
## Showcase

![silence-me](https://github.com/user-attachments/assets/26f31f1c-5767-4f5b-a1a3-09c245e6f3a5)
## Config
The config for this pack can be found in the `config.yml` file for the plugin.

```yml
# Silence Mobs
# Adds the ability to silence mobs using a name tag. 'Silence Me'; 'Silence me'; 'silence me'; 'silence_me'; are all acceptable names.
#
# Permissions:
# teakstweaks.silence-mobs
silence-mobs:
  enabled: false
  # Whether or not you can silence minecart types
  allow-minecarts: false
```

### Options

#### `enabled`
- Type - `boolean`
- Default - `false`
- Description - Controls whether the pack is enabled.

#### `allow-minecarts`
- Type - `boolean`
- Default - `false`
- Description - Controls whether minecarts can be silenced.
## Permissions

`teakstweaks.silence-mobs`
- Default - `true`
- Description - Controls whether the player can use the Silence Mobs pack.
## Messages

```json
"silence_mobs.name": "Silence Mobs",
"silence_mobs.description": "Adds the ability to silence mobs using a name tag. 'Silence Me'; 'Silence me'; 'silence me'; 'silence_me'; are all acceptable names.",
"silence_mobs.activation_name": "silence me",
"silence_mobs.silenced_name": "silenced",
```

`silence_mobs.name`  
- Default - `Silence Mobs`

`silence_mobs.description`  
- Default - `Adds the ability to silence mobs using a name tag. 'Silence Me'; 'Silence me'; 'silence me'; 'silence_me'; are all acceptable names.`

`silence_mobs.activation_name`  
- Default - `silence me`

`silence_mobs.silenced_name`  
- Default - `silenced`
