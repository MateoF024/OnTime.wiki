# Commands

All commands require **operator permission level 4** by default. If [LuckPerms](LuckPerms-Integration) is installed, each subcommand has its own permission node (`ontime.command.<subcommand>`).

All commands are prefixed with `/timer`.

---

## Timer Management

### create
```
/timer create <name> <hours> <minutes> <seconds> [countUp] [command]
```
Creates a new timer. `countUp` defaults to `false` (countdown). `command` is any server command without the leading `/`, executed when the timer finishes. Supports [placeholders](API#placeholder-system).

**Examples:**
```
/timer create speedrun 0 30 0
/timer create event 1 0 0 false say The event has ended!
/timer create race 0 5 0 false tellraw @a {"text":"{name} ended at {time}","color":"gold"}
```

### start
```
/timer start <name>
```
Starts a timer. Only one timer can be active at a time.

### pause
```
/timer pause
```
Pauses the active timer. Running it again while paused resumes it.

### stop
```
/timer stop
```
Stops and resets the active timer.

### reset
```
/timer reset [name]
```
Resets a timer to its initial value without removing it. If `name` is omitted, resets the active timer.

### remove
```
/timer remove <name>
```
Permanently deletes a timer.

---

## Time Control

### set
```
/timer set <name> <hours> <minutes> <seconds>
```
Overrides the current time of a timer.

### add
```
/timer add <name> <hours> <minutes> <seconds>
```
Adds time to a timer's current value.

---

## Command & Behavior

### command
```
/timer command <name> [command]
```
Views or updates the finish command of an existing timer without recreating it. Omit `command` to view the current value.

**Examples:**
```
/timer command speedrun
/timer command speedrun say {name} finished in {time}!
```

### repeat
```
/timer repeat <name> [count]
```
Toggles repeat mode. Without `count`, the timer loops indefinitely. Pass a number to limit repetitions. Pass `0` to disable repeat.

**Examples:**
```
/timer repeat event        ← infinite loop
/timer repeat event 3      ← repeat 3 times then stop
/timer repeat event 0      ← disable repeat
```

### sequence
```
/timer sequence <name> [nextName|clear]
```
Chains timers — when `name` finishes, `nextName` starts automatically. Omit the second argument to view the current sequence. Use `clear` to remove it.

> Sequences and repeat mode are mutually exclusive per completion: if repeat is active it takes priority until exhausted, then the sequence fires.

**Examples:**
```
/timer sequence round1 round2
/timer sequence round1
/timer sequence round1 clear
```

### condition
```
/timer condition <name> <objective> <score> [target]
/timer condition <name> clear
```
Sets a scoreboard finish condition. The timer stops early when `target`'s score in `objective` reaches `score`. Use `*` as target to match any online player.

**Examples:**
```
/timer condition event kills 10
/timer condition event kills 10 Steve
/timer condition event clear
```

---

## Display & Sound

### position
```
/timer position <preset>
```
Sets the on-screen position for all players. Available presets:

| Preset | Description |
|---|---|
| `bossbar` | Below the boss bar (default) |
| `actionbar` | Above the hotbar |
| `top_left` | Top-left corner |
| `top_center` | Top, centered |
| `top_right` | Top-right corner |
| `center` | Screen center |
| `bottom_left` | Bottom-left corner |
| `bottom_center` | Bottom, centered |
| `bottom_right` | Bottom-right corner |
| `custom` | Uses manually configured X/Y values |

### scale
```
/timer scale <value>
```
Sets the display scale. Range: `0.1` to `5.0`.

### sound
```
/timer sound <soundId> [volume] [pitch]
```
Sets the tick sound for all players. `volume` defaults to `0.75`, `pitch` to `2.0`.

**Example:**
```
/timer sound minecraft:entity.experience_orb.pickup 0.5 1.5
```

### hide
```
/timer hide [targets]
```
Toggles timer visibility for one or more players. If no target is specified, toggles for the command sender.

### silent
```
/timer silent [targets]
```
Toggles tick sound for one or more players. If no target is specified, toggles for the command sender.

---

## Information

### list
```
/timer list
```
Lists all timers with their current state, mode, and whether they are active.

### help
```
/timer help [page|command]
```
Shows in-game help. Pass a page number or a command name for detailed info.