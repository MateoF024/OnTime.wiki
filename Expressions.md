# Expressions

OnTime ships **two** related expression engines:

1. A **time-value evaluator** — parses arithmetic expressions to produce a number of seconds, used by the `/timer expr ...` commands when creating/setting/adding time.
2. A **boolean condition DSL** — parses comparisons and logical operators to produce `true`/`false`, used by `/timer condition <name> if <expr>` to decide when a timer should finish or start.

Both are recursive-descent parsers that run on the server thread. Each is capped at **512 input characters** to prevent runaway expressions.

---

## Time-value evaluator

Used by:

```
/timer expr create <name> <expression>
/timer expr set    <name> <expression>
/timer expr add    <name> <expression>
```

The expression is evaluated **once** at command execution; the result is the number of seconds to use as the timer's duration / new value / delta. Negative results are clamped to `0`.

### Grammar

```
expression  := term (('+' | '-') term)*
term        := factor (('*' | '/' | '%') factor)*
factor      := '(' expression ')'
             | '-' factor
             | '+' factor
             | number
             | variable
number      := [0-9]+
variable    := identifier
             | identifier '(' arg (',' arg)* ')'
identifier  := [A-Za-z_][A-Za-z0-9_]*
```

### Operators

| Operator | Meaning |
|---|---|
| `+` `-` | Addition / subtraction (long) |
| `*` `/` `%` | Multiplication / integer division / modulo |
| Unary `-` `+` | Negation / no-op |
| `( ... )` | Grouping |

Division by zero throws an arithmetic error; the command fails with a message.

### Variables / functions

| Symbol | Returns | Notes |
|---|---|---|
| `players_online` | Number of online players | 0 if the server hasn't fully started |
| `score(<objective>, <holder>)` | Score of `<holder>` in `<objective>` | Returns 0 if either is empty/missing |
| `ftb_quest_completed(<hex_id>)` | `1` if any online player has completed the quest, else `0` | Requires FTB Quests; otherwise 0 |
| `ftb_reward_claimed(<hex_id>)` | `1` if any online player has claimed the reward, else `0` | Requires FTB Quests; otherwise 0 |

`<objective>` and `<holder>` are scanned as raw text up to the comma / closing paren; whitespace is trimmed. They do not need to be quoted.

### Examples

```
/timer expr create event 30 * 60                    # 30 minutes
/timer expr create event players_online * 60        # 1 min per online player
/timer expr set    event score(time_pool, *) + 60   # whatever's in 'time_pool' plus 1 min
/timer expr add    event (60 + players_online * 10) # 1 min plus 10s per player
```

### Errors

If parsing or evaluation fails, the command fails with a message including:
- The parser position of the offending character (when applicable).
- The reason (`unknown variable`, `division by zero`, `expected ')' in score()`, etc.).

---

## Condition DSL

Used by:

```
/timer condition <name> if      <expression>   # finish when true
/timer condition <name> if_start <expression>  # start when true
```

The expression is evaluated **once per server tick** while the timer is active (`if`) or while it is registered and not running (`if_start`). When it returns `true`, the configured action fires.

### Grammar

```
expression  := or
or          := and ('||' and)*
and         := not ('&&' not)*
not         := '!' not | primary
primary     := '(' expression ')' | comparison
comparison  := value op value
op          := '>=' | '<=' | '>' | '<' | '==' | '!='
value       := score(<objective>, <holder>)
             | time_remaining
             | time_elapsed
             | players_online
             | [-]?[0-9]+
```

### Operators

| Operator | Type | Meaning |
|---|---|---|
| `&&` | logical AND | Short-circuit |
| `\|\|` | logical OR | Short-circuit |
| `!` | logical NOT | Unary |
| `>=` `<=` `>` `<` `==` `!=` | comparison | Operates on `long` values |
| `( ... )` | grouping | |

### Values

| Value | Returns |
|---|---|
| `score(<objective>, <holder>)` | Score of `<holder>` in `<objective>` (0 if missing) |
| `time_remaining` | Remaining seconds on the active timer (count-down value) |
| `time_elapsed` | Elapsed seconds since the timer started |
| `players_online` | Number of online players |
| `<integer>` | Literal long, supports a leading `-` |

The DSL does **not** include the `ftb_quest_completed` / `ftb_reward_claimed` functions — for FTB-based conditions, prefer [[Triggers]], which are event-driven instead of polled.

### Examples

```
# Finish when 10 kills have been made AND fewer than 60s remain
/timer condition raid if score(kills, *) >= 10 && time_remaining < 60

# Don't start the timer until at least 4 players are online
/timer condition queue if_start players_online >= 4

# Finish when a specific player gets to 100 score
/timer condition challenge if score(points, Steve) >= 100

# Finish if 30 seconds have passed since start
/timer condition warmup if time_elapsed >= 30

# Mixed conditions
/timer condition complex if (score(kills, *) >= 10 || time_elapsed >= 300) && players_online > 0
```

### Errors

Parsing failures during `/timer condition ... if <expr>` cause the command to be rejected (the existing condition is left untouched). At evaluation time, any thrown exception is caught and the condition treated as `false` — a misbehaving expression cannot break the tick loop.

---

## Notes

- Both engines use `long` arithmetic. Decimals are not supported.
- Whitespace inside expressions is allowed anywhere except inside identifiers.
- The two engines are intentionally separate: the time-value evaluator returns a number, the condition DSL returns a boolean. You cannot pass a boolean expression to `/timer expr ...` or a numeric expression alone to `/timer condition ... if`.
- For runtime context inside conditions (`time_remaining`, `time_elapsed`), the DSL is bound to the timer being checked. Score and `players_online` always reflect the live server state.
