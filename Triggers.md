# Triggers

A **trigger** ties a timer to an external event. When the event fires, the timer is either **finished** (if currently running) or **started** (if currently registered but not running), depending on how the trigger is configured.

The trigger is set per-timer; a timer can only have one trigger at a time. Setting a new one replaces the previous.

```
/timer trigger <name> <type> [...] [start|finish]
/timer trigger <name>          # show current
/timer trigger <name> clear    # remove
```

The `[start|finish]` suffix is the **action**:

| Action | Behavior |
|---|---|
| `finish` *(default)* | If the timer is currently running, finish it (executing the command, applying repeat/sequence rules). Ignored otherwise. |
| `start` | If the timer is registered and not running, start it. Ignored otherwise. |

---

## Vanilla event types

### `player_death`

Fires whenever **any** server player dies.

```
/timer trigger boss_fight player_death
/timer trigger boss_fight player_death start
```

Implementation: `ServerLivingEntityEvents.AFTER_DEATH` on Fabric, `LivingDeathEvent` on Forge/NeoForge. Filtered to `ServerPlayer` entities only.

### `dimension_change`

Fires when **any** player changes dimension. You can optionally restrict it to a specific destination dimension.

```
# Any dimension change
/timer trigger nether_intro dimension_change

# Only when entering the Nether
/timer trigger nether_intro dimension_change minecraft:the_nether start

# Only when entering a custom dimension
/timer trigger custom_dim dimension_change yourmod:custom_world finish
```

The dimension argument is autocompleted from the server's loaded dimensions. The match is exact against `<namespace>:<path>`.

Implementation: `ServerEntityWorldChangeEvents.AFTER_PLAYER_CHANGE_WORLD` on Fabric, `PlayerChangedDimensionEvent` on Forge/NeoForge.

### `advancement`

Fires when a player **first** earns a specific advancement. Re-awards (which Minecraft can emit if criteria are revoked and re-completed) are filtered out by capturing the `isDone` state before the award and only firing on the transition.

```
/timer trigger build_test advancement minecraft:story/mine_diamond finish
/timer trigger end_run    advancement minecraft:end/root            finish
```

`<advancement_id>` is required and must be a valid `ResourceLocation` (`namespace:path`). It is not autocompleted in vanilla, since the registry is data-driven and grows at runtime — type the full ID.

Implementation: a Mixin on `PlayerAdvancements.award` that checks the previous progress before the call returns, ensuring only fresh completions emit the trigger.

> Forge 1.20.1 uses `AdvancementEvent.AdvancementEarnEvent` directly instead of a mixin.

---

## FTB Quests events

These are gated on the `ftbquests` mod being installed. If it isn't, setting the trigger still succeeds but the trigger never fires.

### `ftb_quest`

Fires when **any** online player completes the quest with the given hex ID.

```
/timer trigger first_quest ftb_quest 1A2B3C start
```

### `ftb_reward`

Fires when **any** online player claims the reward with the given hex ID.

```
/timer trigger first_reward ftb_reward 4D5E6F finish
```

### Finding hex IDs

FTB Quests stores quests and rewards under hex-encoded `long` IDs.

- In-game: hover over a quest, look at the bottom of the tooltip, or use FTB Quests' editor mode.
- On disk: open `config/ftbquests/quests/.../quest.snbt` (or the structured equivalents). The `id:` line is the hex ID.

Each ID is a single hex string up to 16 chars (no `0x` prefix).

### Implementation

FTB Quests integration uses **reflection** through `dev.ftb.mods.ftbquests.api.FTBQuestsAPI`. Detection happens lazily on first poll. There is no `compileOnly` build dependency — the integration is a no-op without the mod present, and a single short log line on init when present.

Polling runs once per second from `FTBQuestsPoller`. Each timer with an `ftb_quest` or `ftb_reward` trigger keeps a "fired-once" record so it doesn't fire repeatedly while the player still has the quest/reward completed. The record clears when the trigger is changed or removed.

---

## Coexistence with conditions

A timer can have a trigger **and** a condition (score and/or expression) at the same time. They are evaluated independently:

- A `finish` trigger fires the moment the event happens.
- A `finish` condition fires on the next tick where it evaluates to true.
- Whichever happens first wins; the other is ignored once the timer transitions.

For `start` triggers, OnTime checks every 20 ticks (1 second) whether any non-running timer should start, and picks the **first** matching one. If multiple timers are eligible at the same tick, the iteration order is the natural order of the timer map.

---

## Persistence

Trigger state is part of each timer's JSON file (`triggerType` + `triggerAction`). It survives server restarts. The internal "fired-once" map for FTB triggers is **not** persisted — it resets on server restart, so a quest that was completed before the restart will fire again the first time the poller sees the player.

---

## Reference

| Type | Argument | Source |
|---|---|---|
| `player_death` | (none) | Vanilla event |
| `dimension_change` | optional `<dimension>` | Vanilla event |
| `advancement` | required `<advancement_id>` | Vanilla mixin |
| `ftb_quest` | required `<hex_id>` | FTB Quests API (reflection) |
| `ftb_reward` | required `<hex_id>` | FTB Quests API (reflection) |

For FTB-related **time durations** (rather than triggers), see the `ftb_quest_completed` and `ftb_reward_claimed` variables in the [[Expressions#variables--functions|time-value evaluator]].
