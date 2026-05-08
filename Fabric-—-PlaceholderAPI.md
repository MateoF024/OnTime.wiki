# Fabric — PlaceholderAPI Integration

OnTime integrates with [Placeholder API](https://modrinth.com/mod/placeholder-api) (by pb4) on Fabric. When the mod is present at runtime, OnTime automatically registers all placeholders below. No configuration is required.

The dependency is **optional** — OnTime loads without it.

---

## Available placeholders

All placeholders use the `ontime` namespace and follow Placeholder API's `%namespace:key%` and `%namespace:key:argument%` forms.

### Active timer

These apply to whichever timer is currently running. They return an empty value if no timer is active (or `"false"` / `"0"` for booleans/numbers, see the table).

| Placeholder | Returns | Example |
|---|---|---|
| `%ontime:active_name%` | Name of the active timer | `speedrun` |
| `%ontime:active_time%` | Formatted time with dynamic color | `00:14:32` |
| `%ontime:active_percent%` | Progress percentage (1 decimal) | `48.3` |
| `%ontime:active_seconds%` | Current seconds | `872` |
| `%ontime:active_running%` | Whether the timer is ticking | `true` |
| `%ontime:active_mode%` | Timer mode | `countdown` or `count-up` |

### Specific timer

These accept the timer name as the placeholder argument using the `name:argument` syntax. They return `Invalid` (Placeholder API's failure variant) if the timer does not exist.

| Placeholder | Returns | Example |
|---|---|---|
| `%ontime:timer_time:speedrun%` | Formatted time of `speedrun` with dynamic color | `00:14:32` |
| `%ontime:timer_percent:speedrun%` | Progress percentage of `speedrun` | `48.3` |
| `%ontime:timer_seconds:speedrun%` | Current seconds of `speedrun` | `872` |
| `%ontime:timer_running:speedrun%` | Whether `speedrun` is running | `false` |
| `%ontime:timer_exists:speedrun%` | Whether `speedrun` exists | `true` |

---

## Color on time placeholders

`%ontime:active_time%` and `%ontime:timer_time:<name>%` return a colored `Component` — the color comes from the server-side gradient configured under `colorHigh` / `colorMid` / `colorLow` and the two thresholds:

- **Above mid threshold** → high color (default white)
- **Between thresholds** → mid color (default yellow)
- **Below low threshold** → low color (default red)

These values live in `config/ontime/config.json` and can be edited via the in-game Cloth Config screen.

---

## Registering custom placeholders

Through the [[API|OnTime API]]:

```java
OnTimeAPI api = OnTimeAPI.getInstance();
api.registerTimerPlaceholder("mylabel",
        timer -> String.valueOf(timer.getTargetTicks() / 20L - timer.getCurrentTicks() / 20L));
```

This adds `{mylabel}` to OnTime's **internal** placeholder system used by timer finish commands.

> Custom placeholders registered via `registerTimerPlaceholder` are **not** automatically bridged to Placeholder API. They are only resolved inside timer finish commands.

To expose your custom keys to Placeholder API consumers (chat formatters, scoreboard plugins, etc.), call `Placeholders.register` yourself alongside your OnTime entrypoint:

```java
Placeholders.register(
    ResourceLocation.fromNamespaceAndPath("yourmod", "my_timer_value"),
    (ctx, arg) -> {
        return OnTimeAPI.getInstance().getActiveTimer()
                .map(t -> PlaceholderResult.value(Component.literal(/* ... */)))
                .orElse(PlaceholderResult.value(Component.empty()));
    }
);
```

---

## Compatibility

- The integration is registered only when `placeholder-api` is reported by the Fabric loader. If it isn't, the registration code is skipped and the mod logs a warning if registration fails.
- The placeholders are version-targeted: each Fabric subproject (`v1.20.1`, `v1.21.1`, `v1.21.6`) has its own copy that uses the matching `ResourceLocation` API for that MC version.
- NeoForge and Forge 1.20.1 do not ship a Placeholder API integration, since the mod does not exist on those loaders.
