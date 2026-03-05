# OnTime Wiki

OnTime is a Minecraft mod that lets server operators create and manage on-screen timers with command execution on completion. All display, sound, and behavior settings are controlled server-side and synced automatically to connected clients.

## How it works

- A **timer** has a name, a duration, and a mode (countdown or count-up).
- Only one timer can be **active** (running) at a time.
- When a timer finishes, it executes its assigned **command** and resets automatically.
- All visual settings (position, colors, scale, sound) are configured on the server and pushed to every client.
- Operators can show or hide the timer display per player, and mute tick sounds per player.

## Pages

- [[Commands]] — Full reference for all `/timer` commands and their parameters.
- [[API]] — Programmatic access to OnTime for mod developers.
- [[Fabric — PlaceholderAPI]] — Placeholder integration for text replacement systems on Fabric.