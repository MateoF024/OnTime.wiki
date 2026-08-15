# OnTime Wiki

OnTime puts timers on your players' screens and lets the server decide
everything about them: how long they run, who sees them, what starts and ends
them, and what they do along the way.

Everything here is controlled server-side and pushed to clients automatically.
Players never configure anything.

## How it works

A **timer** is a definition you set up once. It has a name, a length, a
direction (down to zero or up to its length), somewhere to sit on screen,
colours, a sound, and a list of commands to run.

An **execution** is that timer actually running. One timer can have many
executions at the same time:

- **Shared** — one clock, one countdown, and everybody in the audience watches
  the same numbers.
- **Each** — one clock per player, each counting independently. Fifty players
  can be on their own five-minute timer at once.

Every execution has an **audience**: everybody, a list of players, or a
selector such as `@a[team=red]`. Players outside the audience see nothing.

What starts and ends an execution is up to you. A timer can simply be started
by command, or it can wait for the world: somebody dying, reaching a dimension,
earning an advancement, a score passing a number, an FTB quest being completed.
Those can be combined — any of them, all of them at once, or at least three of
five players.

Three places do the same work, and none of them can do something the others
cannot:

- The **in-game panel**, opened with `/timer gui`.
- The **commands**, `/timer …`.
- The **web panel**, served by the mod itself and opened in a browser.

## Where to start

New to the mod? Install the jar, run `/timer gui`, and make a timer. Then come
back to [[Runs and Audiences]] when you want more than one of it at once.

## Pages

### Using it

- [[Admin Panel]] — the in-game screen, and everything you can do from it.
- [[Commands]] — every `/timer` command, its arguments and examples.
- [[Runs and Audiences]] — several executions at once, shared and each, and who
  sees them.
- [[Triggers]] — starting and ending a timer from what happens in the world.
- [[Timer Commands]] — running commands at the end and along the way.
- [[Display]] — position, colours, scale, sound and the text around the counter.
- [[Settings]] — the server defaults and what each one changes.
- [[Expressions]] — maths for durations, and the boolean language for
  conditions.
- [[Storage and Sharing]] — where timers live, and moving them between worlds.

### Beyond the game

- [[Web Panel]] — the dashboard in your browser.
- [[WebSocket Integration]] — the live event feed for bots and overlays.
- [[API]] — for mod developers.

### Other mods

- [[Jade Compatibility]] — how the counter and Jade stay out of each other's way.
- [[FTB Quests Integration]] — quests and rewards as triggers.
- [[Fabric — PlaceholderAPI]] — timer values inside other mods' text.
- [[LuckPerms Integration]] — permission nodes instead of operator level.
