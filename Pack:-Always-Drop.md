
# Pack: Always Drop (`always-drop`)

Always drop allows you to set blocks that will always drop when broken, regardless of the tool or enchantments used.


## Showcase

![always-drop](https://github.com/user-attachments/assets/8b0bd23f-d501-4c12-b2f3-f50187414cbf)

## Config
The config for this pack can be found in the `config.yml` file for the plugin.

```yml
  # Always Drop
  # Allows you to set blocks that will always drop when broken, regardless of the tool or enchantments used.
  always-drop:
    enabled: false
    # Blocks that will always drop when broken
    blocks:
      - ender_chest
      - glass
      - tinted_glass
      - white_stained_glass
      - light_gray_stained_glass
      - gray_stained_glass
      - black_stained_glass
      - brown_stained_glass
      - red_stained_glass
      - orange_stained_glass
      - yellow_stained_glass
      - lime_stained_glass
      - green_stained_glass
      - cyan_stained_glass
      - light_blue_stained_glass
      - blue_stained_glass
      - purple_stained_glass
      - magenta_stained_glass
      - pink_stained_glass
      - glass_pane
      - white_stained_glass_pane
      - light_gray_stained_glass_pane
      - gray_stained_glass_pane
      - black_stained_glass_pane
      - brown_stained_glass_pane
      - red_stained_glass_pane
      - orange_stained_glass_pane
      - yellow_stained_glass_pane
      - lime_stained_glass_pane
      - green_stained_glass_pane
      - cyan_stained_glass_pane
      - light_blue_stained_glass_pane
      - blue_stained_glass_pane
      - purple_stained_glass_pane
      - magenta_stained_glass_pane
      - pink_stained_glass_pane
```

### Options
#### `enabled`
- Type - `boolean`
- Default - `false`
- Description - Controls whether the pack is enabled.
#### `blocks`
- Type - `string_list`
- Default - *all types of glass/glass panes (see above)*
- Description - Controls which blocks are affected by Always Drop

## Messages

```json
"always_drop.name": "Always Drop",
"always_drop.description": "Allows you to set blocks that will always drop when broken, regardless of the tool or enchantments used.",
```

`always_drop.name`
- Default - `Always Drop`

`always_drop.description`
- Default - `Allows you to set blocks that will always drop when broken, regardless of the tool or enchantments used.`
