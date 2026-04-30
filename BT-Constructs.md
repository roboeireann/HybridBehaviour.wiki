# BT Constructs

HybridBehaviour includes two Behaviour Tree combinators — `BT_FALLBACK` and `BT_SEQUENCE` — as inline expressions that can appear anywhere a status value is expected. They eliminate boilerplate when you need to tick an ordered list of children and short-circuit on the first meaningful result.

---

## `BT_FALLBACK(...)`

Ticks each child task in order. Returns as soon as one child does **not** return `FAILURE`. If all children return `FAILURE`, the fallback itself returns `FAILURE`.

```
FAILURE   → try next child
SUCCESS   → return SUCCESS immediately (don't tick remaining children)
RUNNING   → return RUNNING immediately (don't tick remaining children)
All fail  → return FAILURE
```

**Use case:** try options in priority order, accepting the first one that is applicable.

```cpp
// Try to clear the ball; if not applicable, try to intercept;
// if neither applies, the fallback returns FAILURE.
auto status = BT_FALLBACK(clearanceTask(), interceptTask());
```

In this pattern, `FAILURE` from a child means "I'm not applicable right now", not "something went wrong". The fallback moves on to the next candidate.

---

## `BT_SEQUENCE(...)`

Ticks each child task in order. Returns as soon as one child does **not** return `SUCCESS`. If all children return `SUCCESS`, the sequence returns `SUCCESS`.

```
SUCCESS  → tick next child
FAILURE  → return FAILURE immediately (don't tick remaining children)
RUNNING  → return RUNNING immediately (don't tick remaining children)
All pass → return SUCCESS
```

**Use case:** require a series of conditions or steps all to succeed before proceeding.

```cpp
// Only proceed if the ball is visible AND we have a clear shot.
auto status = BT_SEQUENCE(ballVisibleTask(), clearShotTask());
if (status == Hbs::SUCCESS)
    kickTask();
```

---

## Using combinators as expressions

`BT_FALLBACK` and `BT_SEQUENCE` expand to lambda invocations that return `Hbs::Status`. They are expressions, not statements, so they can appear anywhere a status is valid:

```cpp
// As the argument to CORO_AWAIT
CORO_AWAIT(BT_FALLBACK(clearanceTask(), interceptTask()));

// As an inline condition
if (BT_SEQUENCE(seesBall(), hasEnergy()) == Hbs::SUCCESS)
    approachBallTask();

// As the return value of a coroutine
CORO_RETURN(BT_FALLBACK(primaryTask(), fallbackTask()));
```

---

## Skip optimisation

When a child task has a persistent `Context` (i.e. you called it using a task macro, not a plain method), `BT_SEQUENCE` and `BT_FALLBACK` apply a skip optimisation:

- `BT_SEQUENCE` skips re-ticking a child that already returned `SUCCESS` this tick
- `BT_FALLBACK` skips re-ticking a child that already returned `FAILURE` this tick

This avoids redundant work when the same combinator is evaluated multiple times within a tick. If the child does not have a persistent context (e.g. it is a plain function call), the skip logic is omitted and the child is always called.

---

## Combining with coroutines

The most common pattern in HybridBehaviour is embedding a `BT_FALLBACK` inside a coroutine to handle prioritised reactive decisions within an otherwise sequential flow:

```cpp
CORO_DEFINE((SupporterPlay), ...)
{
    CORO_BEGIN()
    while (true)
    {
        if (isKickoff())
            CORO_AWAIT(kickoffTask());

        // Try reactive options in priority order.
        // If both fail, fall through to the positioning task.
        CORO_AWAIT(BT_FALLBACK(clearanceTask(), interceptTask()));

        // Always produce a meaningful output each cycle.
        gotoTacticPoseTask();
        CORO_YIELD();
    }
    CORO_END()
}
```

The `CORO_AWAIT` waits until the fallback expression resolves — but since `BT_FALLBACK` itself only returns `RUNNING` if one of its children is running, the coroutine may continue immediately in the same tick if both children are non-applicable (both returned `FAILURE`). In that case `gotoTacticPoseTask()` runs and `CORO_YIELD()` suspends until the next tick.

---

## Nesting

Combinators can be nested:

```cpp
// Sequence of two fallbacks: both reactive options must be non-failing
BT_SEQUENCE(
    BT_FALLBACK(primaryDefend(), secondaryDefend()),
    BT_FALLBACK(primaryAttack(), secondaryAttack())
)
```

Deep nesting can become hard to read. For complex priority structures consider factoring sub-trees into named tasks.

---

## Limitations

- `BT_SEQUENCE` and `BT_FALLBACK` currently only support tasks passed as **direct call expressions** (e.g. `myTask()`). They cannot currently be driven from a runtime-specified list of callables or a vector of task names loaded from configuration. This is a known limitation; configuration-file-driven behaviour selection is planned for a future release.

---

## Next steps

- [Coroutine Tasks](Coroutine-Tasks) — the most common context in which combinators appear
- [Worked Example](Worked-Example) — all three abstractions in context
- [API Reference](API-Reference) — quick macro lookup
