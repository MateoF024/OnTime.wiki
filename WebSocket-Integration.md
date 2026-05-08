# WebSocket Integration

OnTime ships **two** independent web-facing features. Pick the one that matches your use case:

| | [[Web Panel]] | **WebSocket feed** *(this page)* |
|---|---|---|
| Protocol | HTTP + Server-Sent Events | Raw TCP, newline-delimited JSON |
| Audience | Humans (browser dashboard) | Programs (bots, overlays, scripts) |
| Includes a UI? | Yes (built-in HTML) | No |
| Default port | `25580` | `25581` |
| Lifecycle | On-demand: `/timer webpanel start` | Auto-starts with the server when enabled in config |

The WebSocket feed is intended as a **headless event stream** for external tools — Discord bots, OBS overlays, custom dashboards, etc. The wire format is deliberately minimal so it can be consumed by anything that can open a TCP socket.

> Despite the name, the protocol is **not** an RFC 6455 WebSocket handshake. It is a plain TCP connection where each event is one line of JSON. Most "websocket" client libraries will not connect — use a generic TCP client.

---

## Enabling

In `config/ontime/config.json`:

```json
"webSocketEnabled": true,
"webSocketPort": 25581
```

The server starts automatically when the Minecraft server starts and stops on shutdown. The default port is `25581` (chosen to be adjacent to the Minecraft server port range and avoid collision with common HTTP-alternate ports).

---

## Event format

Each event is a single JSON object followed by a newline. All fields are always present.

```json
{
  "event": "FINISH",
  "name": "speedrun",
  "currentSeconds": 0,
  "targetSeconds": 1800,
  "formattedTime": "00:00",
  "percentage": 0.0,
  "countUp": false,
  "running": false
}
```

### Event types

| `event` | Fired when |
|---|---|
| `START`  | A timer becomes active |
| `FINISH` | A timer reaches its end (countdown to 0, count-up to target, score/expression/external condition met) |
| `PAUSE`  | The active timer is paused |
| `RESUME` | The active timer is resumed after a pause |
| `TICK`   | Once per second while a timer is running |

### Field semantics

| Field | Type | Meaning |
|---|---|---|
| `event` | string | One of the values above |
| `name` | string | Timer name |
| `currentSeconds` | long | Current value in seconds |
| `targetSeconds` | long | Total duration in seconds |
| `formattedTime` | string | `HH:MM:SS` if hours > 0, otherwise `MM:SS` |
| `percentage` | float | 0–100; for count-up returns `100 - elapsed%` |
| `countUp` | boolean | Mode |
| `running` | boolean | Whether the timer was running at the moment the event was emitted |

`TICK` events are emitted at 1 Hz from the server tick handler — they match the on-screen counter, not the underlying tick rate.

---

## Connecting

Any TCP client that reads newline-delimited text can consume the feed. Example with Python:

```python
import socket

s = socket.socket()
s.connect(("localhost", 25581))
f = s.makefile()
for line in f:
    print(line.strip())
```

Example with Node.js:

```js
const net = require("net");
const c = net.createConnection({ host: "localhost", port: 25581 });
c.setEncoding("utf8");
let buf = "";
c.on("data", chunk => {
    buf += chunk;
    let i;
    while ((i = buf.indexOf("\n")) !== -1) {
        const line = buf.slice(0, i);
        buf = buf.slice(i + 1);
        if (line) console.log(JSON.parse(line));
    }
});
```

Example with `nc` for a quick smoke test:

```bash
nc localhost 25581
```

The server will accept multiple concurrent clients. Disconnecting clients are removed transparently from the broadcast list.

---

## API control

The WebSocket server can also be started or stopped programmatically:

```java
OnTimeAPI api = OnTimeAPI.getInstance();
api.startWebSocket(25581);
api.stopWebSocket();
boolean running = api.isWebSocketRunning();
```

This is useful if you want to gate the feed on a runtime flag instead of `config.json`.

---

## Choosing between WebSocket feed and Web Panel

- **WebSocket feed** — read-only, machine-friendly, always-on while configured. Pick this for bots and overlays.
- **Web Panel** — full HTML UI, two-way (you can start/stop/edit timers from the browser), auto-shut down after 5 minutes of inactivity. Pick this for human admins.

Both can run at the same time on different ports.
