
# Pack: Track Statistics (`track-statistics`)

Track Statistics adds statistics that are processed before-hand. E.g. Km swam, Km flown, etc.

Set the scores to appear on the sidebar by using the command:
`/scoreboard objectives setdisplay sidebar <objective>`

Set the scores to appear on the player list by using the command:
`/scoreboard objectives setdisplay list <objective>`
## Showcase

![image](https://github.com/user-attachments/assets/bcc9f2db-84b3-4378-865b-5a2cd5d578ef)

![image](https://github.com/user-attachments/assets/b47eb266-1854-4dbd-b9b5-fd87fbfdcdd5)

### Statistics
| Name           | Objective           | Criteria              | Action |
|----------------|----------------|-----------------|-----------------|
| Play Minutes | `hc_playTime` | `minecraft.custom:minecraft.play_time` | / 1200 |
| Elytra km | `hc_elytraKm` | `minecraft.custom:minecraft.aviate_one_cm` | / 100000 |
| Swim km | `hc_swimKm` | `minecraft.custom:minecraft.swim_one_cm` | / 100000 |

## Config
The config for this pack can be found in the `config.yml` file for the plugin.

```yml
# Track Statistics
# Adds statistics that are processed before-hand. E.g. Km swam, Km flown, etc.
track-statistics:
  enabled: false
```

### Options

#### `enabled`
- Type - `boolean`
- Default - `false`
- Description - Controls whether the pack is enabled.
## Messages

```json
"track_statistics.name": "Track Statistics",
"track_statistics.description": "Adds statistics that are processed before-hand. E.g. Km swam, Km flown, etc.",
```

`track_statistics.name`  
- Default - `Track Statistics`

`track_statistics.description`  
- Default - `Adds statistics that are processed before-hand. E.g. Km swam, Km flown, etc.`
