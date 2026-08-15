# Jade Compatibility

[Jade](https://modrinth.com/mod/jade) draws a tooltip at the top of the screen.
So does a counter placed at the top. Without help they sit on top of each other.

OnTime moves out of the way, and moves back when Jade is not showing anything.

Nothing to configure. If Jade is not installed, none of this happens.

## What it does

When Jade is drawing its tooltip and a counter would overlap it, the counter
shifts down by however much Jade is using. When the tooltip goes, the counter
returns to where it was.

This applies to counters near the top of the screen — the ones that would
actually collide. A counter at the bottom, in the action bar or as a boss bar is
left alone.

It also applies to a counter you placed by hand with `CUSTOM`, if you put it
where Jade draws.

## If it looks wrong

The shift is measured from Jade itself rather than guessed, so it follows
whatever size Jade's tooltip happens to be — including when a mod adds lines to
it.

Jade changes internally between Minecraft versions and OnTime reads it
defensively: if a version moves something OnTime is looking for, the shift stops
happening and the two overlap again. Nothing crashes, and nothing is disabled.
Report it and it will be measured again for that version.

## Moving it yourself instead

If you would rather they simply never met, put the counter somewhere Jade is
not:

```
/timer position round bottom_center
/timer position round custom 10 200
```

See [[Display]].
