
## Command: /realtimeclock

`/realtimeclock` is the base command for the [Real Time Clock](https://github.com/teakivy/teaks-tweaks/wiki/Pack:-Real-Time-Clock) pack.
## Parent Pack

[![real_time_clock](https://github.com/user-attachments/assets/fb99f8d8-83af-45c4-9c18-c5d662df85b4)](https://github.com/teakivy/teaks-tweaks/wiki/Pack:-Real-Time-Clock)

*This command will only be active when it's parent pack is enabled.*
## Usage

`/realtimeclock`

*This is a player-only command*

### Aliases
- `/rtc`

### Sub Commands

#### `/realtimeclock`
- Used to view the time the world/server has been running for in days, hours, and minutes.
## Permissions

`teakstweaks.command.realtimeclock`
- Default - `true`
- Description - Controls whether the player can use the `/realtimeclock` command.

## Messages

```json
"realtimeclock.command_description": "View how long a world has been running in real time minutes and hours.",
"realtimeclock.world_time": "<yellow>This world has been active for <gold><bold><days></bold></gold> Days, <gold><bold><hours></bold></gold> Hours, and <gold><bold><minutes></bold></gold> Minutes!",
```

### `realtimeclock.command_description`
- Default - `View how long a world has been running in real time minutes and hours.`

### `realtimeclock.world_time`
- Default - `<yellow>This world has been active for <gold><bold><days></bold></gold> Days, <gold><bold><hours></bold></gold> Hours, and <gold><bold><minutes></bold></gold> Minutes!`
- Placeholders
  - `days` - The amount of days.
  - `hours` - The amount of hours.
  - `minutes` - The amount of minutes.