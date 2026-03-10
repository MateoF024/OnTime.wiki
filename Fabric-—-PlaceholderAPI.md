# Fabric — PlaceholderAPI Integration

OnTime integrates with [Placeholder API](https://modrinth.com/mod/placeholder-api) (by pb4) on Fabric. When the mod is present at runtime, OnTime automatically registers all placeholders below. No configuration is required.

The dependency is **optional** — OnTime loads without it.

---

## Available Placeholders

All placeholders use the `ontime` namespace.

### Active Timer

These apply to whichever timer is currently running. They return an empty value if no timer is active.

| Placeholder | Returns | Example |
|---|---|---|
| `%ontime:active_name%` | Name of the active timer | `speedrun` |
| `%ontime:active_time%` | Formatted time with dynamic color | `00:14:32` |
| `%ontime:active_percent%` | Progress percentage (1 decimal) | `48.3` |
| `%ontime:active_seconds%` | Current seconds remaining/elapsed | `872` |
| `%ontime:active_running%` | Whether the timer is ticking | `true` |
| `%ontime:active_mode%` | Timer mode | `countdown` or `count-up` |

### Specific Timer

These accept the timer name as an argument using the `name:argument` syntax.

| Placeholder | Returns | Example |
|---|---|---|
| `%ontime:timer_time:speedrun%` | Formatted time of `speedrun` with dynamic color | `00:14:32` |
| `%ontime:timer_percent:speedrun%` | Progress percentage of `speedrun` | `48.3` |
| `%ontime:timer_seconds:speedrun%` | Current seconds of `speedrun` | `872` |
| `%ontime:timer_running:speedrun%` | Whether `speedrun` is running | `false` |
| `%ontime:timer_exists:speedrun%` | Whether `speedrun` exists | `true` |

---

## Color on Time Placeholders

`%ontime:active_time%` and `%ontime:timer_time:<name>%` return a colored `Component` using the server's configured color thresholds:

- **Above mid threshold** → high color (default white)
- **Between thresholds** → mid color (default yellow)
- **Below low threshold** → low color (default red)

These colors are configured in `config/ontime/config.json` and can be changed via the in-game Cloth Config screen.

---

## Registering Custom Placeholders

Via the [OnTime API](API), you can register additional placeholders that are also available to Placeholder API consumers:
```java
OnTimeAPI api = OnTimeAPI.getInstance();
api.registerTimerPlaceholder("mylabel", timer -> String.valueOf(timer.getTargetSeconds() - timer.getCurrentSeconds()));
```

This exposes `%ontime:active_mylabel%` and `%ontime:timer_mylabel:<name>%` is **not** automatically bridged — custom placeholders registered via `registerTimerPlaceholder` are only used in **timer commands** (the built-in placeholder system). For full Placeholder API exposure of custom keys, implement your own `Placeholders.register` call alongside the OnTime entrypoint.

---

> **Note:** Custom placeholders registered via `registerTimerPlaceholder` are only resolved inside timer finish commands. To expose them through Placeholder API to other mods or chat formatters, you must call `Placeholders.register` manually alongside your OnTime entrypoint.