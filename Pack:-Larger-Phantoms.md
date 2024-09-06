
# Pack: Larger Phantoms (`larger-phantoms`)

Larger Phantoms make naturally spawning Phantoms larger and stronger the longer you do not sleep.

| Time Since Last Sleep | Size        | Health      | Speed       | Range       | Damage      |
| --------------------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| < 2 Hours             | *Default* | *Default* | *Default* | *Default* | *Default* |
| 2 - 3 Hours           | 3           | 25          | 1.0         | 20          | 15          |
| 3 - 4 Hours           | 5           | 30          | 1.3         | 24          | 17          |
| 4 - 24 Hours          | 7           | 35          | 1.6         | 28          | 20          |
| \> 24 Hours           | 20          | 100         | 2.0         | 50          | 30          |

## Showcase

<img src="https://github.com/user-attachments/assets/77382a45-3ee0-4568-b4b7-15355a10e2d6" width="720">

## Config
The config for this pack can be found in the `config.yml` file for the plugin.

```yml
# Larger Phantoms
# Makes the naturally spawning phantoms larger the longer you do not sleep.
larger-phantoms:
  enabled: false
```

### Options

#### `enabled`
- Type - `boolean`
- Default - `false`
- Description - Controls whether the pack is enabled.
## Messages

```json
"larger_phantoms.name": "Larger Phantoms",
"larger_phantoms.description": "Makes the naturally spawning phantoms larger and more powerful the longer you do not sleep.",
```

`larger_phantoms.name`  
- Default - `Larger Phantoms`

`larger_phantoms.description`  
- Default - `Makes the naturally spawning phantoms larger and more powerful the longer you do not sleep.`
