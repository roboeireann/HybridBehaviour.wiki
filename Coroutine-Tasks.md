# Coroutine Tasks

Coroutine tasks are the workhorses of HybridBehaviour. They let you write multi-step sequential behaviour in a natural top-to-bottom style, with the framework transparently suspending and resuming execution across ticks.

---

## How coroutine tasks work

A coroutine task body executes like a normal function, but a `CORO_YIELD()` **suspends** it — it returns `RUNNING` to the caller and remembers exactly where execution paused. On the next tick, execution resumes from that exact point. (Macros that YIELD internally suspend the coroutine similarly, e.g. `CORO_AWAIT`, `CORO_UNTIL`, `CORO_WHILE`, etc.)

This is implemented using a `switch`-based stackless coroutine technique (inspired by Simon Tatham's coroutines-in-C). There is no heap allocation per suspension point and no OS thread involved.

---

## Defining a coroutine task

### Inline (inside the class body)

Use a single-element name tuple:

```cpp
class MyRobot
{
public:
    HBS_ENV();

    CORO_DEFINE((myTask), ARGS((float, speed, 1.0f)), VARS((int, step, 0)))
    {
        CORO_BEGIN()

        // step 1
        step = 0;
        while (step < 10)
        {
            doWork(args.speed);
            step++;
            CORO_YIELD();
        }

        // step 2
        doCleanup();

        CORO_END()  // falls off the end → SUCCESS
    }
};
```

### Out-of-class (declared in header, defined in .cpp or included .h)

In the class header (or a file `#include`d inside the class body):

```cpp
CORO_DECLARE(myTask, ARGS((float, speed, 1.0f)));
```

In the implementation file — use the two-element tuple `(ClassName, taskName)`. Omit default values from `ARGS` tuples here:

```cpp
CORO_DEFINE((MyRobot, myTask),
    ARGS((float, speed)),
    VARS((int, step, 0)))
{
    CORO_BEGIN()
    // ...
    CORO_END()
}
```

> **Rule:** `CORO_DECLARE` accepts only `ARGS`. `VARS` and `DEFINES_PARAMS` belong in the `DEFINE`.

---

## Structure of a coroutine body

Every coroutine body must begin with `CORO_BEGIN()` and end with `CORO_END()` (or one of its variants). Everything between is ordinary C++ plus the `CORO_*` flow macros.

```cpp
CORO_DEFINE((exampleTask))
{
    CORO_BEGIN()

    // ... body ...

    CORO_END()   // returns SUCCESS when execution reaches here
}
```

---

## Suspension macros

### `CORO_YIELD()`

Suspends the coroutine and returns `RUNNING` to the caller. Execution resumes from the line after `CORO_YIELD()` on the next tick.

```cpp
while (true)
{
    doSomethingEachTick();
    CORO_YIELD();   // come back here next tick
}
```

### `CORO_AWAIT(task_expression)`

Ticks a child task repeatedly until it returns `SUCCESS` or `FAILURE`, yielding after each tick — including after the tick on which the child finishes. This "tail yield" ensures that no more than one unit of work happens per tick.

```cpp
CORO_AWAIT(approachBallTask());
// execution resumes here on the tick *after* approachBallTask finishes
```

After `CORO_AWAIT` returns, you can inspect the child's result:

```cpp
CORO_AWAIT(approachBallTask());
if (TASK(approachBallTask).failed())
    continue;   // ball disappeared — loop and try again
```

### `CORO_AWAIT_NO_TAIL(task_expression)`

Like `CORO_AWAIT` but without the tail yield. The statement immediately after the macro executes in the same tick that the awaited child finishes. Use this only when you are certain you want to do two things in one tick or if you know that the awaited child doesn't do any real work when it returns a terminal status.

### `CORO_UNTIL(condition, statement_or_block)`

Executes `statement_or_block` each tick and yields, looping until `condition` becomes true. When `condition` is true, the block does **not** execute and execution falls through immediately.

```cpp
CORO_UNTIL(atTarget(), moveTowardTarget());
```

### `CORO_WHILE(condition, statement_or_block)`

Like `CORO_UNTIL` but loops while `condition` is true (i.e. the inverse).

```cpp
CORO_WHILE(!atTarget(), moveTowardTarget());
```

---

## Return macros

### `CORO_SUCCESS()` and `CORO_FAILURE()`

Return `SUCCESS` or `FAILURE` immediately from anywhere in the coroutine body.

```cpp
if (thePerception.ballDirection == Soccer::UNKNOWN)
    CORO_FAILURE();   // signal non-applicability to the caller
```

### `CORO_RETURN(status)`

Return a dynamically-computed terminal status. Only `SUCCESS` and `FAILURE` are valid here — use `CORO_YIELD()` to return `RUNNING`.

```cpp
CORO_RETURN(childTask() == Hbs::SUCCESS ? Hbs::SUCCESS : Hbs::FAILURE);
```

### `CORO_END()` / `CORO_END_SUCCESS()` / `CORO_END_FAILURE()`

Close the coroutine body. `CORO_END()` and `CORO_END_SUCCESS()` are synonyms — they return `SUCCESS` when execution reaches the closing brace. `CORO_END_FAILURE()` returns `FAILURE`.

---

## Terminal-yield macros

Terminal-yield macros are not commonly used; they are used to make a coroutine capable of cycling in its terminal state.

`CORO_YIELD_SUCCESS()` and `CORO_YIELD_FAILURE()`
Suspend the coroutine and return `SUCCESS` or `FAILURE` to the caller **while
retaining the resume point**. 

This is the only way to make a coroutine *capable* of cycling in its terminal
state (see [Task terminal behaviour](#task-terminal-behaviour)). Cycling will only occur
if the caller wraps the task with `HBS_CYCLE` or
`HBS_TRY_CYCLE`. Without a decorator the task auto-resets as normal because it has reached a terminal state.

The typical pattern in the cororoutine itself is a guarded loop: the yield fires each tick while the
condition holds, and execution continues normally once it no longer does.

```cpp
while (thePerception.batteryLevel < MIN_BATTERY)
{
    requestCharge();
    CORO_YIELD_FAILURE();   // signal failure each tick until resolved
}
// battery restored — continue with normal execution
```

A cororoutine that is capable of terminal state cycling like the example above, will only cycle if specifically requested at the call site.

```cpp
CYCLE(goToTacticPose(...)); // don't reset just because it succeeds
```

Note that `CORO_YIELD_SUCCESS()` and `CORO_YIELD_FAILURE()` behave like
`CORO_YIELD()` in every respect except the status returned to the caller —
the same restrictions around local variables and control flow apply.

---

## Naming execution stages: `CORO_STATE`

`CORO_STATE(name)` marks a named stage within a coroutine. It updates the context's state name and resets the state-duration timer. This is useful for tracing and debugging — the stage name appears in `TickTrace` output.

```cpp
CORO_STATE(locating_ball);
CORO_AWAIT(findBallTask());

CORO_STATE(approaching_ball);
CORO_AWAIT(approachBallTask());

CORO_STATE(kicking);
CORO_AWAIT(kickTask());
```

---

## Common patterns

### The main-loop pattern

The most common coroutine structure — runs indefinitely, doing something each tick:

```cpp
CORO_DEFINE((teamCommsTask),
    VARS((unsigned, lastPublishTick, 0)),
    DEFINES_PARAMS((unsigned, publishInterval, 5)))
{
    CORO_BEGIN()
    while (true)
    {
        if (THIS_TASK.ticksSince(lastPublishTick) >= params.publishInterval)
        {
            lastPublishTick = THIS_TASK.currentTick();
            publishMyState();
        }
        CORO_YIELD();
    }
    CORO_END()
}
```

### Sequential steps with error handling

```cpp
CORO_DEFINE((HbsExamplePlayer, ballPlayerTask))
{
    CORO_BEGIN()
    while (true)
    {
        CORO_AWAIT(approachBallTask());
        if (TASK(approachBallTask).failed())
            continue;   // lost sight of ball — restart

        CORO_AWAIT(kickBallTask());
        // after kick, win or lose, find ball again
    }
    CORO_END()
}
```

### Combining with BT constructs inline

Coroutines can embed `BT_FALLBACK` and `BT_SEQUENCE` expressions:

```cpp
CORO_AWAIT(BT_FALLBACK(clearanceTask(), interceptTask()));
// if both fail, fall through to the next statement
gotoTacticPoseTask();
CORO_YIELD();
```

### Using VARS for multi-tick counters

```cpp
CORO_DEFINE((waitNTicksTask), ARGS((int, n, 10)), VARS((int, count, 0)))
{
    CORO_BEGIN()
    count = 0;
    while (count < args.n)
    {
        count++;
        CORO_YIELD();
    }
    CORO_END()  // SUCCESS after n ticks
}
```

---

## Important constraints

- **No `return` inside a coroutine body.** Use `CORO_SUCCESS()`, `CORO_FAILURE()`, `CORO_RETURN()`, or `CORO_YIELD()` instead.
- **No `switch` statements that contain `CORO_YIELD` or `CORO_AWAIT` inside them.** The coroutine implementation itself uses a `switch`; nesting another `switch` around a yield point will break it. Move the switch into a helper function if needed.
- **Local variables whose values must survive a `CORO_YIELD` must be declared as `VARS`.** Ordinary local variables declared inside the body are re-initialised on every tick after a yield, because the function technically re-enters from the top.
- **`CORO_YIELD` / `CORO_AWAIT` may not appear inside lambdas** defined in the coroutine body. Call the lambda's logic as a regular expression before the yield instead.

---

## Next steps

- [HSM Tasks](HSM-Tasks) — for non-linear, transition-heavy behaviour
- [BT Constructs](BT-Constructs) — for ordered sequencing and prioritised fallback
- [Worked Example](Worked-Example) — see all three abstractions in context
