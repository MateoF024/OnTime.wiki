# Web Panel

The web panel is a built-in HTTP + Server-Sent Events dashboard served by the mod itself. It lets server admins manage timers from a browser without installing any extra software — the entire UI is embedded in the mod's resources.

> If you're looking for a programmatic event feed (for bots/overlays/scripts), use the [[WebSocket Integration]] instead. Both can run side by side on different ports.

---

## Starting and stopping

```
/timer webpanel start [port]
/timer webpanel stop
/timer webpanel info
```

- `start` boots the embedded HTTP server on the given port (default `25580`). The access URL is sent to the executor as a chat message.
- `stop` closes all client connections and shuts down the executor.
- `info` reports the current state and connected client count.

The panel does **not** auto-start with the server. It runs only on demand.

---

## Auto-shutdown

The panel auto-closes after **5 minutes of inactivity**:

- "Activity" means at least one connected SSE client.
- A 1-minute warning is broadcast to ops and console before shutdown.
- Reconnecting before the deadline cancels the shutdown.

This avoids leaving a port open indefinitely when nobody is watching.

---

## Endpoints

The HTTP server uses `com.sun.net.httpserver.HttpServer` (bundled with the JDK, no extra dependency). All endpoints are CORS-enabled (`Access-Control-Allow-Origin: *`).

| Path | Method | Purpose |
|---|---|---|
| `/` | GET | Static HTML dashboard (served from mod resources) |
| `/api/state` | GET | JSON snapshot of all timers + active timer + display config |
| `/api/history` | GET | Contents of `config/ontime/history.json` |
| `/api/action` | POST | Lifecycle action (start/pause/stop/reset) |
| `/api/timer` | POST | Create / update / delete a timer |
| `/api/config` | POST | Update display config (position preset, scale, colors, thresholds, sound) |
| `/events` | GET | Server-Sent Events stream |

### `/api/action`

```json
{ "action": "start", "timer": "speedrun" }
{ "action": "pause" }
{ "action": "stop" }
{ "action": "reset", "timer": "speedrun" }
```

`pause` toggles run state on the active timer. `start` is rejected if another timer is already active. All actions are scheduled onto the server thread before being executed.

### `/api/timer`

```json
// Create
{
  "action": "create",
  "name": "speedrun",
  "hours": 0,
  "minutes": 30,
  "seconds": 0,
  "countUp": false,
  "command": "say done",
  "silent": false,
  "repeat": false,
  "repeatCount": 0,
  "repeatCooldown": 0
}

// Update
{
  "action": "update",
  "name": "speedrun",
  "command": "say still here",
  "repeat": true,
  "repeatCount": 3
}

// Delete
{ "action": "delete", "name": "speedrun" }
```

Update fields are optional — only the keys present in the JSON are changed.

### `/api/config`

```json
{
  "positionPreset": "TOP_CENTER",
  "scale": 1.5,
  "colorHigh": "#FFFFFF",
  "colorMid": "#FFFF00",
  "colorLow": "#FF0000",
  "thresholdMid": 30,
  "thresholdLow": 10,
  "soundId": "minecraft:block.note_block.hat",
  "soundVolume": 1.0,
  "soundPitch": 2.0
}
```

After saving, the updated config is pushed to all connected clients via the same packet that `/timer position`, `/timer scale`, etc. use.

### `/events` (SSE)

Wire format follows the SSE spec: `event:` and `data:` lines, terminated by a blank line. OnTime emits the following event types:

| Event | Payload |
|---|---|
| `INIT`   | Full state snapshot, sent once on connect |
| `START`  | Timer started |
| `FINISH` | Timer finished |
| `PAUSE`  | Timer paused |
| `RESUME` | Timer resumed |
| `TICK`   | Once every 4 server ticks (5 Hz) while a timer is running |
| `STATE`  | Re-broadcast snapshot triggered by config / CRUD changes |

The dashboard's heartbeat is a `: ping` comment line every 10 seconds to keep proxies / browsers from closing the connection.

---

## Threading

- HTTP requests and SSE connections are handled on a `cachedThreadPool` ("ontime-webpanel-N").
- A single-thread `ScheduledExecutorService` ("ontime-webpanel-watchdog") runs the inactivity check every 30 seconds.
- All Minecraft-state mutations dispatched from HTTP handlers are queued back to the server thread via `MinecraftServer.execute(...)`. Don't expect HTTP responses to reflect the mutation immediately — the response is sent before the server thread runs the action.
- All threads are daemon, so the panel does not block JVM shutdown.

---

## Choosing a port

The default `25580` was chosen to sit next to Minecraft's default ports (`25565` server, `25575` RCON) and avoid the heavily contested `8080`. For most setups you'll only need to:

- Allow the port through the firewall.
- Forward it on your router if you want remote access.

The panel binds to `0.0.0.0` — it accepts connections from any interface. If you only want loopback, run it behind a reverse proxy.

---

## Security

The web panel ships **without authentication**. Anyone who can reach the port can perform admin actions on your timers and display config. Treat it as you would treat the Minecraft RCON port:

- Only expose it to trusted networks.
- Use a reverse proxy (nginx / Caddy) with HTTP basic auth or SSO if you need to expose it on the public internet.
- Stop the panel when you don't need it (`/timer webpanel stop`) — auto-shutdown also takes care of this after 5 minutes of inactivity.
