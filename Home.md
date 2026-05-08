# OnTime Wiki

OnTime is a Minecraft mod that lets server operators create and manage on-screen timers with command execution, dynamic time expressions, event triggers, and a built-in web admin panel. All display, sound, behavior, and timer state is controlled server-side and synced automatically to connected clients.

## How it works

- A **timer** has a name, a duration, and a mode (countdown or count-up).
- Only one timer can be **active** (running) at a time.
- When a timer finishes, it executes its assigned **command** and then either repeats, advances to the next timer in its sequence, or resets.
- **Repeat and sequence cooldowns** can hold the next run for a configurable number of ticks, with the on-screen counter cleared during the gap.
- **Conditions** can short-circuit a timer: a scoreboard threshold or a full boolean expression (`time_remaining < 30 && players_online > 0`). Each condition can be configured to either **start** or **finish** the timer when met.
- **Triggers** fire timers in response to vanilla events (player death, dimension change, advancement) and FTB Quests events (quest completion, reward claim).
- A **scoreboard objective** (`ontime_active`) is kept in sync with the active timer, updated once per displayed second.
- Each timer is stored in its own JSON file at `config/ontime/timers/<name>.json`. The legacy `timers.json` is migrated automatically on first run.
- Timers can be exported and imported between worlds or instances and cloned in place.
- A **web admin panel** can be started on demand to view/edit timers and browse the history log from a browser; an optional **WebSocket feed** is also available for headless integrations such as Discord bots or stream overlays.
- All visual settings (position, colors, scale, sound) are configured on the server and pushed to every client. Operators can show or hide the timer display per player and mute tick sounds per player.
- Every timer completion is recorded in `config/ontime/history.json`.

## Pages

### Reference
- [[Commands]] — Full reference for every `/timer` subcommand and its parameters.
- [[API]] — Programmatic access to OnTime for mod developers.

### Features in depth
- [[Expressions]] — Time-value math expressions and the boolean condition DSL.
- [[Triggers]] — Wiring timers to vanilla events and FTB Quests.
- [[Web Panel]] — The built-in HTTP+SSE admin dashboard.
- [[Storage and Sharing]] — Per-timer JSON layout, migration, export/import/clone.
- [[Jade Compatibility]] — How the timer overlay coexists with Jade.

### Integrations
- [[WebSocket Integration]] — Headless event streaming for external tools and bots.
- [[Fabric — PlaceholderAPI]] — Placeholder integration for text replacement systems on Fabric.
- [[LuckPerms Integration]] — Per-node permission control for timer commands.
- [[FTB Quests Integration]] — Reflection-based detection of quest completion and reward claims.
