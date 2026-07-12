# Commands

All commands are prefixed with `/timer` and require **operator level 4** by default. If [LuckPerms](LuckPerms-Integration) (or any other permission backend) is installed, each subcommand has its own permission node (`ontime.command.<subcommand>`).

The permission requirement applies to **players only**: non-player sources — the server console, command blocks, datapack functions and RCON — can always run every `/timer` command (since 4.0.0).

The `<name>` argument is a single word and is case-sensitive. Where a name appears in the command tree, it is offered as a suggestion of existing timers (except in `create`/`import`/`clone` destinations, where it is a free input).

---

## Timer lifecycle

### create

```
/timer create <name> <hours> <minutes> <seconds> [countUp] [command]
```
Creates a new timer. `countUp` defaults to `false` (countdown). `command` is any server command without the leading `/`, executed when the timer finishes; placeholders are supported (see [[API#placeholder-system]]).

Constraints:
- `minutes` and `seconds` are 0–59. `hours` is unbounded but the total duration must be ≤ `maxTimerSeconds` from `config.json` (default 86400 = 24 h).

**Examples**
```
/timer create speedrun 0 30 0
/timer create event 1 0 0 false say The event has ended!
/timer create race 0 5 0 false tellraw @a {"text":"{name} ended at {time}","color":"gold"}
```

### start

```
/timer start <name>
```
Starts a timer. Only one timer can be active at a time. Fails if another timer is active or a cooldown is currently pending.

### pause

```
/timer pause
```
Pauses the active timer. Running it again while paused resumes it.

### stop

```
/timer stop
```
Stops and resets the active timer. Also cancels any pending repeat/sequence cooldown.

### reset

```
/timer reset [name]
```
Resets a timer to its initial value (full duration for countdown, 0 for count-up) without removing it. If `name` is omitted, the active timer is reset.

### remove

```
/timer remove <name>
```
Permanently deletes a timer. The corresponding JSON file at `config/ontime/timers/<name>.json` is removed.

---

## Time control

### set

```
/timer set <name> <hours> <minutes> <seconds>
```
Overrides the current value of a timer. If the timer is active and running, the change is broadcast to clients immediately.

### add

```
/timer add <name> <hours> <minutes> <seconds>
```
Adds time to a timer's current value. Cannot exceed `maxTimerSeconds`.

### Expression form (advanced)

```
/timer expr create <name> <expression>
/timer expr set <name> <expression>
/timer expr add <name> <expression>
```
The same operations as above, but the duration is computed from a math expression evaluated when the command runs (e.g. `players_online * 30 + 60`). See [[Expressions]] for the full grammar.

---

## Behavior

### command

```
/timer command <name> [command]
```
Views or updates the finish command of an existing timer without recreating it. Omit `command` to view the current value.

**Examples**
```
/timer command speedrun
/timer command speedrun say {name} finished in {time}!
```

### commands

```
/timer commands <name>
/timer commands <name> add <h> <m> <s> <command>
/timer commands <name> add finish <command>
/timer commands <name> list
/timer commands <name> remove <index>
/timer commands <name> clear
```
Schedules extra commands on a timer, on top of the single finish command managed by `/timer command`.

- `add <h> <m> <s> <command>` fires the command when the displayed time crosses that value — remaining time on countdown timers, elapsed time on count-up timers. The time must be greater than 0 and less than the timer's duration (for completion commands use `add finish`).
- `add finish <command>` appends the command to the finish sequence, executed after the classic finish command.
- Several commands can share the same time point; they run in the order they were added. Repeat mode re-fires the intermediate points on every iteration.
- Manual time jumps (`/timer set` / `/timer add`) do not fire skipped points — only natural ticking does.
- `list` shows a numbered list, `remove <index>` deletes one entry by that number, `clear` removes every scheduled entry (the `/timer command` value is untouched). Bare `/timer commands <name>` is the same as `list`.
- Placeholders work in every command. The global config option **Command Delay** (`commandDelayTicks` in `config.json`, also on the config screen) adds a pause in ticks between commands that run as a sequence at the same moment; `0` (default) runs them all in the same tick. Placeholders are resolved at the trigger instant, and `/timer stop` discards commands still waiting in the delay queue.
- Shares the `ontime.command.command` permission node. Limits: 64 scheduled entries per timer, 16 commands per time point.

**Examples**
```
/timer commands event add 0 0 10 say 10 seconds left!
/timer commands event add finish say The event is over!
/timer commands event list
/timer commands event remove 2
```

### title

```
/timer title <name>
/timer title <name> <above|below|left|right> <text>
/timer title <name> <above|below|left|right> clear
/timer title <name> clear
```
Sets decorative text around the timer display, per timer. `<text>` is plain text or a tellraw-style JSON component (`{"text":"Boss Fight","color":"red","bold":true}`); invalid JSON is rejected at set time. Bare `/timer title <name>` shows the current titles.

- The titles and the counter lay out as **one block**: side titles keep the whole block centered where the counter alone sat, above/below titles center over the full block, and a title that would not fit on-screen (e.g. `above` at a top preset) pushes the counter to make room. Jade and the vanilla boss bar are displaced clear of the whole block.
- Titles inherit the display scale but not the dynamic color — color comes from the title's own JSON style (plain text renders white).
- With a custom `ITimerRenderer` the titles are still drawn by OnTime around the same rect; the custom renderer replaces only the counter.
- To set a title literally saying "clear", use the JSON form `{"text":"clear"}`.
- Permission node: `ontime.command.title`. Max 256 characters per title.

**Examples**
```
/timer title event above Boss Fight
/timer title event below {"text":"Hurry up!","color":"red","bold":true}
/timer title event above clear
```

### repeat

```
/timer repeat <name> [count] [cooldownSeconds]
```
Toggles repeat mode.

- No arguments: toggle infinite loop on/off.
- `count = -1`: loop indefinitely.
- `count > 0`: loop that many times then stop.
- `count = 0`: disable repeat.
- `cooldownSeconds`: seconds to wait between iterations. During the cooldown the on-screen counter is hidden (the active timer is still considered active; new starts are rejected).

**Examples**
```
/timer repeat event              ← toggle infinite loop
/timer repeat event 3            ← repeat 3 times then stop
/timer repeat event 3 5          ← 3 repeats with a 5-second cooldown between each
/timer repeat event 0            ← disable repeat
```

### sequence

```
/timer sequence <name> <nextName> [cooldownSeconds]
/timer sequence <name> clear
/timer sequence <name>
```
Chains timers — when `name` finishes, `nextName` starts automatically. Omit the second argument to view the current sequence. Use `clear` to remove it. `cooldownSeconds` controls a delay between the current timer ending and the next one starting; the counter is cleared during the gap.

> Sequences and repeat are evaluated in order: if a timer has both, repeat exhausts first, then the sequence fires. A timer cannot have itself as next.

**Examples**
```
/timer sequence round1 round2
/timer sequence round1 round2 5
/timer sequence round1
/timer sequence round1 clear
```

### condition

```
# Score condition
/timer condition <name> <objective> <score> [target]

# Boolean expression condition
/timer condition <name> if <expression>
/timer condition <name> if_start <expression>

# View / clear
/timer condition <name>
/timer condition <name> clear
```

A timer can have **two independent conditions** active at the same time: a score condition and an expression condition. Each runs once per server tick.

- **Score**: when `target`'s score in `objective` reaches `score`, the timer finishes (or starts, depending on the configured action). `target` defaults to `*` (any online player).
- **Expression**: a boolean expression evaluated every tick. When it evaluates to true, the timer finishes (`if`) or starts (`if_start`). See [[Expressions#condition-dsl]] for the grammar.

**Examples**
```
/timer condition event kills 10
/timer condition event kills 10 Steve
/timer condition event if score(kills, *) >= 10 && time_remaining < 60
/timer condition event if_start players_online >= 4
/timer condition event clear
```

### trigger

```
/timer trigger <name> player_death [start|finish]
/timer trigger <name> dimension_change [<dimension>] [start|finish]
/timer trigger <name> advancement <advancement_id> [start|finish]
/timer trigger <name> ftb_quest <hex_id> [start|finish]
/timer trigger <name> ftb_reward <hex_id> [start|finish]

/timer trigger <name>
/timer trigger <name> clear
```

Wires a timer to a vanilla or modded event. The `[start|finish]` suffix decides whether the event starts the timer (when not running) or finishes it (when running). Default is `finish`.

See [[Triggers]] for details on each event type and how to obtain `advancement_id` / FTB hex IDs.

**Examples**
```
/timer trigger boss_fight player_death finish
/timer trigger nether_intro dimension_change minecraft:the_nether start
/timer trigger build_test advancement minecraft:story/mine_diamond finish
/timer trigger first_quest ftb_quest 1A2B3C start
/timer trigger first_quest clear
```

---

## Sharing

### export / import / clone

```
/timer export <name>
/timer import <filename> [newName]
/timer clone <source> <dest>
```

- `export` writes a copy of the timer's JSON to `config/ontime/exports/<name>.json`. Safe to share between instances.
- `import` reads back from that folder. Use `newName` to import under a different name.
- `clone` duplicates an existing timer in place; the destination's `running`, `currentTicks`, and `repeatsDone` are reset.

See [[Storage and Sharing]] for the on-disk format.

---

## Web panel

```
/timer webpanel start [port]
/timer webpanel stop
/timer webpanel info
```

Starts or stops the embedded HTTP+SSE dashboard on the given port (default `25580`). The access URL is shown to the executor when the panel starts. See [[Web Panel]].

---

## Display & sound

### position

```
/timer position <preset>
```
Sets the on-screen position for all players.

| Preset | Description |
|---|---|
| `bossbar` | Below the boss bar (default) |
| `actionbar` | Just above the hotbar |
| `top_left` | Top-left corner |
| `top_center` | Top, centered |
| `top_right` | Top-right corner |
| `center` | Screen center |
| `bottom_left` | Bottom-left corner |
| `bottom_center` | Bottom, centered |
| `bottom_right` | Bottom-right corner |
| `custom` | Uses the manually configured X/Y values from `config.json` |

### scale

```
/timer scale <value>
```
Sets the display scale. Range: `0.1` to `5.0`.

### sound

```
/timer sound <soundId> [volume] [pitch]
```
Sets the per-second tick sound for all players. `volume` defaults to `0.75`, `pitch` to `2.0`. `soundId` is autocompleted from the server's registered sound events.

**Example**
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
Toggles tick sound for one or more players (independent from the global `silent` flag on a timer). If no target is specified, toggles for the command sender.

---

## Information

### list

```
/timer list
```
Lists all timers with their current state, mode, formatted time, and which one is the active timer.

### help

```
/timer help [page|command]
```
Shows in-game help. Pass a page number to paginate, or a subcommand name for a focused help entry.
