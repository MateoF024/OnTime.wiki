# Settings

The server's own settings, and the defaults new timers are made with. They live
in the **Settings** tab of the [[Admin Panel]], and on disk at
`config/ontime/config.json`.

## Defaults, and what they are for

The display settings here are **defaults, not rules**. A timer takes a copy of
them when it is created and owns that copy afterwards.

So changing "Position" here moves nothing that already exists — it decides
where the next timer you make will draw. To move an existing one, edit that
timer. See [[Display]].

That is deliberate: it is what lets twenty timers each look however they need
to without fighting over one shared setting.

### Where it draws

| Setting | What it decides |
|---|---|
| Position | Where the counter sits. `CUSTOM` to place it by hand |
| Custom position | The spot `CUSTOM` puts it in |
| Scale | How big it is drawn, `0.1` to `5.0` |
| Hide during cooldown | Whether a counter waiting out a repeat disappears instead of sitting there stopped |

### Colours

| Setting | What it decides |
|---|---|
| Plenty left | The colour while there is time to spare |
| Running low | The colour between the two thresholds |
| Almost out | The colour once it is nearly gone |
| Running low below (%) | Where the middle colour takes over |
| Almost out below (%) | Where the last one does |

### Sound

| Setting | What it decides |
|---|---|
| Tick sound | The sound played each second |
| Tick volume | `0.0` to `1.0` |
| Tick pitch | `0.5` to `2.0` |

## The server's own

These are not copied by anything — they are the mod's settings.

| Setting | What it decides |
|---|---|
| Longest timer (s) | The longest a timer may be. Anything above is refused |
| Confirm above N executions | How many executions may be created at once without asking. `0` always asks, `-1` never does |
| WebSocket | Whether the event feed accepts connections at all |
| WebSocket port | Which port it listens on. Applies at the next start |
| Web panel port | The same, for the dashboard |

The confirmation is what stands between a mistyped selector and fifty
executions — see [[Runs and Audiences]].

## Restoring them

**Restore everything** in the Settings tab puts every setting back to what the
mod ships with. It applies at once and cannot be undone.

Timers that already exist keep their own values. Only the defaults change, so
only timers made afterwards feel it.

## Per-player, and not a setting

Two things are chosen per player rather than configured here:

- `/timer hide <targets> <show|hide|toggle>` — whether they see counters at all.
- `/timer silent <targets> <mute|unmute|toggle>` — whether they hear them.

Both are remembered across sessions, in `config/ontime/preferences.json`.
