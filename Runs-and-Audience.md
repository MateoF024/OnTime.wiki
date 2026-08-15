# Runs and Audiences

A timer is a definition. An **execution** — a run — is that definition actually
counting. One timer can have many executions at once, and each has its own
clock, its own audience and its own state.

## Shared or each

When you start a timer you choose which of the two it is:

| Mode | What happens |
|---|---|
| `shared` | One clock for the whole audience. Everyone sees the same numbers, and pausing it pauses it for all of them. |
| `each` | One clock per player in the audience. Fifty players means fifty executions, each counting on its own. |

`shared` is the default.

```
/timer start round                  the whole server, one clock
/timer start round @a each          everybody, a personal clock each
/timer start round @a[team=red]     the red team, sharing one
```

**Which to use.** A round timer, a boss fight, an event countdown — one clock
everyone watches, so `shared`. A speedrun attempt, a personal challenge, a
per-player cooldown — `each`.

## Audiences

An audience is who can see an execution. There are three shapes:

- **Everybody.** `/timer start round` with no targets. Anyone who joins later
  sees it too.
- **A list of players.** `/timer start round Bob Ann`.
- **A selector.** `/timer start round @a[team=red]`. The players are worked out
  when the command runs; it is a list from then on, not a live query.

Players outside the audience see nothing at all — no counter, no sound, no
titles.

### Changing it afterwards

`/timer audience` edits a running execution without restarting it:

```
/timer audience round list
/timer audience round add Bob
/timer audience round remove @a[team=red]
```

### Several at once, on one screen

A player can be in the audience of more than one execution. They stack in the
order the server decides, each in its own slot, so two timers never draw on top
of each other.

## Pausing, stopping and resetting

Each of the four takes either one timer or `all`:

```
/timer pause round          every execution of "round"
/timer pause all            every execution on the server
/timer stop round Bob       only the ones Bob can see
```

Adding targets narrows the command to the executions those players are in the
audience of — which is how you stop one player's personal run without touching
the other forty-nine.

## The confirmation

Starting a timer for fifty players in `each` mode creates fifty executions. So
that a mistyped selector does not do that by accident, anything above a
threshold is staged rather than run:

```
/timer start round @a each
> This will create 47 executions. Run /timer confirm to go ahead.
/timer confirm
```

The threshold is a server setting — see [[Settings]]. `0` always asks and `-1`
never does.

## Repeating and handing over

When an execution finishes, the timer decides what happens next:

- **Repeat.** `/timer repeat round -1 30` starts it again for ever, thirty
  seconds apart. A count instead of `-1` limits it.
- **Sequence.** `/timer sequence round1 round2 30` starts a different timer
  when this one ends.

During a cooldown between repeats the counter can either sit there stopped or
disappear — that is the **Hide during cooldown** setting, per timer, in
[[Display]].

## What survives a restart

Executions are saved with the world. A server that stops with a timer running
resumes it on the way back up, at the second it left off.
