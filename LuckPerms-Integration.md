# LuckPerms Integration

By default, all `/timer` subcommands require **operator level 4**. When LuckPerms (or any other permission backend) is installed, OnTime can delegate permission checks to it through `setPermissionProvider`, giving you fine-grained per-node control.

## How it works

OnTime's `PermissionHelper` takes an `IPermissionProvider`:

```java
@FunctionalInterface
interface IPermissionProvider {
    boolean hasPermission(CommandSourceStack source, String node, int fallbackLevel);
}
```

The default implementation falls back to `source.hasPermission(fallbackLevel)`. Replace it via the API during your mod's initialization:

```java
api.setPermissionProvider((source, node, fallback) -> {
    // Resolve the player from the command source
    if (source.getEntity() instanceof ServerPlayer player) {
        return YourPermAPI.hasPermission(player.getUUID(), node);
    }
    // Console / command blocks always pass
    return source.hasPermission(fallback);
});
```

Call this inside your `OnTimeEntrypoint` (see [[API#entrypoint-registration]]) so it runs after OnTime is fully initialized.

---

## Permission nodes

| Node | Subcommand |
|---|---|
| `ontime.command` | Global access (parent gate — required to use `/timer` at all) |
| `ontime.command.create` | `/timer create` (and `/timer expr create`) |
| `ontime.command.start` | `/timer start` |
| `ontime.command.stop` | `/timer stop` |
| `ontime.command.pause` | `/timer pause` |
| `ontime.command.reset` | `/timer reset` |
| `ontime.command.remove` | `/timer remove` |
| `ontime.command.set` | `/timer set` (and `/timer expr set`) |
| `ontime.command.add` | `/timer add` (and `/timer expr add`) |
| `ontime.command.list` | `/timer list` |
| `ontime.command.hide` | `/timer hide` |
| `ontime.command.silent` | `/timer silent` |
| `ontime.command.position` | `/timer position` |
| `ontime.command.sound` | `/timer sound` |
| `ontime.command.scale` | `/timer scale` |
| `ontime.command.command` | `/timer command` |
| `ontime.command.repeat` | `/timer repeat` |
| `ontime.command.sequence` | `/timer sequence` |
| `ontime.command.condition` | `/timer condition` |
| `ontime.command.trigger` | `/timer trigger` |
| `ontime.command.export` | `/timer export` |
| `ontime.command.import` | `/timer import` |
| `ontime.command.clone` | `/timer clone` |
| `ontime.command.webpanel` | `/timer webpanel start | stop | info` |
| `ontime.command.title` | `/timer title` |
| `ontime.command.help` | `/timer help` |

The `expr` subcommands (`/timer expr create | set | add`) intentionally share their permission nodes with their non-expression equivalents, so granting `ontime.command.set` also lets the player run `/timer expr set ...`. Likewise, `/timer commands` (scheduled commands) shares `ontime.command.command` with `/timer command`.

---

## Notes

- If no permission provider is set, OnTime always falls back to OP level 4 — no configuration needed for vanilla setups.
- Since 4.0.0, permission checks apply to **players only**: non-player sources — server console, command blocks, datapack functions, RCON — always pass, and the custom provider is **not** consulted for them.
- Nodes are evaluated independently; a player can have `ontime.command.list` without `ontime.command.create`.
- The global node `ontime.command` is checked at the root of the `/timer` command. If a player fails this check, **none** of the subcommands are visible in autocomplete and none can be executed.
- The `setPermissionProvider` API is not LuckPerms-specific — any permission backend can plug in by implementing `IPermissionProvider`.
