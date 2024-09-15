# Pack: Real Time Clock (`real-time-clock`)

Real Time Clock adds a command that allows you to view how long a world has been running for in real time.

## Showcase

![image](https://github.com/user-attachments/assets/bd97be31-103c-4ca9-b2e1-66b93259ba33)
## Config
The config for this pack can be found in the `config.yml` file for the plugin.

```yml
# Real Time Clock
# Adds a command that allows you to view how long a world has been running in real time minutes and hours.
#
# Commands:
# /realtimeclock (Permission: teakstweaks.command.realtimeclock)
real-time-clock:
  enabled: false
```

### Options

#### `enabled`
- Type - `boolean`
- Default - `false`
- Description - Controls whether the pack is enabled.
## Linked Commands

- [`/realtimeclock`](https://github.com/teakivy/teaks-tweaks/wiki/Command:-realtimeclock)
## Permissions

`teakstweaks.command.realtimeclock`
- Default - `op`
- Description - Controls whether the player can use the `/realtimeclock` command.
## Messages

```json
"real_time_clock.name": "Real Time Clock",
"real_time_clock.description": "Adds a command that allows you to view how long a world has been running in real time minutes and hours.<newline>Command: /rtc",
```

`real_time_clock.name`  
- Default - `Real Time Clock`

`real_time_clock.description`  
- Default - `Adds a command that allows you to view how long a world has been running in real time minutes and hours.<newline>Command: /rtc`
