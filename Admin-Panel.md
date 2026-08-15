# Admin Panel

`/timer gui` opens the panel. Everything the mod can do is in it, and nothing in
it is missing from the commands or the [[Web Panel]].

It needs the same permission the commands need.

## The three tabs

### In progress

What is running right now, one row per execution: which timer, its clock, who
can see it, and whether it is shared or one each.

Picking a row fills the column on the right with everything about that
execution — where it draws, what starts and ends it, what it will run and when.
That column scrolls.

The buttons on a row pause, resume, reset or stop that execution. **Stop all**
sits above the list and asks before it does anything.

### Timers

Every timer you have. Each row can start, clone or delete it, and clicking the
row itself opens the editor.

**New** makes one. It asks for a name, a length, a direction and — optionally —
one command to run at the end.

### Settings

The server defaults: where new timers draw, their colours, their sound, and the
mod's own settings such as the ports and the confirmation threshold. See
[[Settings]].

Changing a default only affects timers created afterwards. Timers that already
exist keep their own values, which is what makes them independent.

## The editor

Clicking a timer opens it full-screen. Everything it has is here:

- **The timer** — its length, whether it is silent, the text around it, whether
  it repeats, and what it hands over to.
- **Where it draws** — position, custom placement, scale, and whether it hides
  during a cooldown.
- **Colours** — the three colours and the two thresholds they change at.
- **Sound** — which sound ticks, how loud and how high.
- **Commands** — the list, grouped by the moment each one runs at.
- **Triggers** — what starts and ends it, drawn as a tree.

Nothing is saved until **Apply**. The button is greyed out until something has
actually changed, and it tells you how many changes went through. **Discard**
puts everything back.

## Two things worth knowing

**A button that is greyed out is a button that has nothing to do.** The panel
never uses colour to say "this is selected" — a selected thing is a button you
cannot press, because pressing it again would do nothing.

**Colour means one thing.** Green is what starts, runs or is on. Light red is
what ends, stops or is off. Nothing else uses them.

## Typing in it

Text boxes complete as you type, from what the server actually has: sound ids,
timer names, advancements, dimensions, player names and selectors.

The command box is the command block's own. It offers the same completions,
colours each argument, and paints red from wherever the game stops being able to
read the line.

Clicking anywhere outside a box lets go of it. Escape steps back one level —
closing a question, then leaving the editor, then leaving the panel, asking
first if there is anything unapplied.

## Placing a counter by hand

Choosing `CUSTOM` as a position offers a placement screen: the world behind,
the counter under your pointer, and nothing else in the way. Drag it where you
want it and save.
