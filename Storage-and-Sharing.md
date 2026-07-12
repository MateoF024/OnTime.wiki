# Storage and Sharing

OnTime stores every timer in its own JSON file under `config/ontime/`. This page documents the on-disk layout, automatic migration from older versions, and the export / import / clone commands for moving timers between worlds or instances.

---

## File layout

```
config/
└── ontime/
    ├── config.json                 # Mod config (display, sounds, ports, etc.)
    ├── history.json                # Timer completion log
    ├── timers/
    │   ├── _active.json            # Tracks which timer is currently active
    │   ├── speedrun.json           # One file per timer
    │   ├── round1.json
    │   └── ...
    └── exports/                    # Created on first export
        └── speedrun.json           # Self-contained timer copies
```

> **Since 4.0.0** every JSON file OnTime writes (timers, config, history, preferences) is written to a sibling `.tmp` file and atomically renamed over the target, so a crash mid-save can never corrupt existing data. A leftover `*.tmp` file (crash at exactly the wrong moment) is ignored on load and safe to delete.

### Timer JSON structure

```json
{
  "name": "speedrun",
  "currentTicks": 36000,
  "targetTicks": 36000,
  "countUp": false,
  "running": false,
  "command": "say {name} ended at {time}",
  "silent": false,
  "wasRunningBeforeShutdown": false,
  "repeat": false,
  "repeatCount": -1,
  "repeatsDone": 0,
  "nextTimer": "",
  "conditionObjective": "",
  "conditionScore": 0,
  "conditionTarget": "*",
  "repeatCooldownTicks": 0,
  "sequenceCooldownTicks": 0,
  "conditionExpression": "",
  "triggerType": "",
  "conditionExpressionAction": "finish",
  "scoreConditionAction": "finish",
  "triggerAction": "finish",
  "commandEvents": [ { "atSeconds": 10, "commands": ["say 10 seconds left!"] } ],
  "finishCommands": ["say The event is over!"],
  "titleAbove": "",
  "titleBelow": "",
  "titleLeft": "",
  "titleRight": ""
}
```

- **Time fields** are stored in **ticks** (20 ticks = 1 second). `targetTicks` is the timer's full duration; `currentTicks` is its current value.
- **Empty strings** are used to denote absence (e.g. `nextTimer: ""` means no sequence target). They are converted back to `null` in memory when loaded.
- **Action fields** (`conditionExpressionAction`, `scoreConditionAction`, `triggerAction`) accept `"start"` or `"finish"`. Anything else is normalized to `"finish"`.
- **`wasRunningBeforeShutdown`** is set on server stop. It controls whether OnTime auto-resumes the timer at the next start.
- **`commandEvents` / `finishCommands`** (4.0.0) hold the scheduled commands (`/timer commands`): timed points with their command lists, and the finish sequence run after the single `command`. Absent or empty in pre-4.0.0 files.
- **`titleAbove` / `titleBelow` / `titleLeft` / `titleRight`** (4.0.0) store the raw title specs (`/timer title`) exactly as typed — plain text or tellraw-style JSON. Empty string = unset.

### `_active.json`

```json
{ "activeTimer": "speedrun" }
```

A separate file pointing at the currently active timer by name. The leading underscore makes it sort first and excludes it from the timer-loading sweep (files starting with `_` are skipped). When no timer is active, the file contains `{}`.

### Filename sanitization

Timer names are sanitized for filenames by replacing `/`, `\`, `:`, `*`, `?`, `"`, `<`, `>`, `|` with `_`. The in-memory name is preserved untouched — sanitization only affects the filename. If two timers happen to sanitize to the same filename, only the last write wins; pick distinct names to avoid this.

---

## Automatic migration from `timers.json`

OnTime ≤ 2.x stored every timer as an entry inside one shared `config/ontime/timers.json` file. On first load with 3.0.0+, OnTime detects this layout and migrates automatically:

1. Reads every entry from `timers.json`.
2. Writes each entry as a separate file under `config/ontime/timers/`.
3. Renames the legacy file to `config/ontime/timers.json.bak` so it remains as a backup.
4. Logs `OnTime: migrated N timer(s).`

Migration only runs if `config/ontime/timers/` is empty or missing — a partially populated directory is left alone, so manual edits aren't overwritten.

---

## Sharing commands

### `/timer export <name>`

Writes a copy of the timer to `config/ontime/exports/<name>.json`. The file is identical in structure to a regular timer file.

```
/timer export speedrun
```

### `/timer import <filename> [newName]`

Reads back from `config/ontime/exports/<filename>.json`. The file extension is added automatically. Use `newName` to register the imported timer under a different name; otherwise, the name from the JSON is used.

```
/timer import speedrun
/timer import speedrun speedrun_v2     # under a new name
```

Constraints:
- The destination name must not already exist.
- The duration must be ≤ `maxTimerSeconds` from `config.json`.
- When using `newName`, `running` and `wasRunningBeforeShutdown` are reset to `false` regardless of the file content.

### `/timer clone <source> <dest>`

Duplicates an existing timer in place. The destination's `running`, `currentTicks`, `repeatsDone`, and `wasRunningBeforeShutdown` are all reset; everything else (command, repeat config, conditions, triggers) is copied verbatim.

```
/timer clone speedrun speedrun_backup
```

Returns failure if the destination already exists.

---

## Tips

- For version-controlled modpacks, commit `config/ontime/timers/` directly. Each timer is a separate file, so PRs no longer cause merge conflicts on a shared JSON.
- For sharing a single timer between unrelated servers, run `/timer export <name>` on the source, copy the file from `config/ontime/exports/`, paste it into the destination's `exports/` folder, then run `/timer import <name>`.
- Editing a timer file by hand while the server is running is supported but not synced back automatically. The change takes effect the next time the timer's command field is reloaded — currently only on `/timer pause` resume. For all other fields, restart the server or delete and recreate.
