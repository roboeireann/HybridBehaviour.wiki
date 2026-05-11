# HSM Tasks

Hierarchical State Machine (HSM) tasks suit behaviour where control flow is non-linear and driven by conditions rather than sequential progress. Compared to a coroutine, an HSM makes transitions between named states explicit and easy to reason about, and handles complex condition logic more naturally than chains of `if`/`continue` inside a loop.

---

## When to use an HSM vs a coroutine

Use an **HSM** when:
- You have several named modes of operation with distinct transition conditions between them
- A step in the behaviour may be revisited non-linearly (not just looped)
- The decision "which state are we in?" dominates over "what's the next sequential step?"

Use a **coroutine** when:
- The behaviour is largely top-to-bottom sequential
- Adding a step mostly means inserting a line — not rewriting transition blocks
- The flow is guarded by conditions but the overall order is fixed

The two can be mixed freely: an HSM task can call coroutine child tasks, and vice versa.

---

## Defining an HSM task

### Inline (inside the class body)

```cpp
HSM_DEFINE((myHsmTask), VARS((int, count, 0)))
{
    HSM_INITIAL_STATE(idle)
    {
        HSM_TRANSITIONS { if (readyToStart()) HSM_GOTO(working); }
    }

    HSM_STATE(working)
    {
        HSM_ON_ENTRY { count = 0; }
        HSM_TRANSITIONS { if (count >= 10 || done()) HSM_GOTO(idle); }
        count++;
    }
}
```

### Out-of-class (declared in header, defined in .cpp or included .h)

In the class header:
```cpp
HSM_DECLARE(myHsmTask);
```

In the implementation file:
```cpp
HSM_DEFINE((MyRobot, myHsmTask), VARS((int, count, 0)))
{
    // body
}
```

> **Rule:** `HSM_DECLARE` accepts only `ARGS`. `VARS` and `DEFINES_PARAMS` belong in the `DEFINE`.

---

## State definitions

### `HSM_INITIAL_STATE(name)`

The entry point of the HSM — the state the task starts in. There must be exactly one per HSM. The body following this macro executes every tick while in this state.

```cpp
HSM_INITIAL_STATE(assign_role)
{
    HSM_ON_ENTRY
    {
        theRole = computeInitialRole();
    }
    HSM_TRANSITIONS { HSM_GOTO(role_stable); }
}
```

### `HSM_STATE(name)`

A normal running state. Returns `Hbs::RUNNING` to the caller each tick.

```cpp
HSM_STATE(role_stable)
{
    HSM_TRANSITIONS
    {
        if (conditionA()) HSM_GOTO(role_disputed);
    }
    // body code — executes every tick while in this state
    doSomethingEachTick();
}
```

### `HSM_SUCCESS_STATE(name)` and `HSM_FAILURE_STATE(name)`

Terminal states — they return `SUCCESS` or `FAILURE` to the caller. Use these to signal that the HSM task has completed.

```cpp
HSM_SUCCESS_STATE(done)
{
    // optional body code on the terminal tick
}
```

---

## Within-state structure

Each state body can contain up to three ordered sections. Write them in this order when present:

### `HSM_TRANSITIONS`

A block of transition logic. It executes every tick **except the first tick in this state after a transition** (the "entry tick"). Put all `HSM_GOTO` calls here.

```cpp
HSM_TRANSITIONS
{
    if (lostBall())   HSM_GOTO(searching);
    if (goalScored()) HSM_GOTO(celebrating);
}
```

> [NOTE!]
> The reason entry ticks are excluded after a transition is to prevent a chain of transitions without ever executing the state bodies. However the transition block of the `HSM_INITIAL_STATE` **is** executed during the first tick after auto-reset as we don't consider there to be any initial transition into the initial state in this case.


### `HSM_ON_ENTRY`

Code that executes **only on the first tick** in this state — the entry tick. Use it to initialise `VARS` for the current state or trigger one-shot actions.

```cpp
HSM_ON_ENTRY
{
    disputeTicks = 0;
    logTransitionIntoState();
}
```

`HSM_TRANSITIONS` and `HSM_ON_ENTRY` are mutually exclusive on the entry tick (except in the HSM_INITIAL_STATE as noted above). Is it usually clearest to write `HSM_TRANSITIONS` first, then `HSM_ON_ENTRY`.

### State body

Ordinary C++ code after the two sections above executes every tick while in this state, including the entry tick.

```cpp
HSM_STATE(role_disputed)
{
    int closest = closestToBall();      // computed every tick

    HSM_TRANSITIONS
    {
        if (disputeResolved(closest))   HSM_GOTO(role_stable);
        if (disputeTicks >= params.hysteresisThreshold)
        {
            theRole = newRole(closest); // action code in transition — UML2 semantics
            HSM_GOTO(role_stable);
        }
    }

    HSM_ON_ENTRY { disputeTicks = 1; }

    // body — executes every tick
    if (closest != disputedBallPlayerIdx)
    {
        disputedBallPlayerIdx = closest;
        disputeTicks = 0;
    }
    else
        ++disputeTicks;
}
```

---

## Transitions

### `HSM_GOTO(targetState)`

Transitions to `targetState` immediately. **Only use inside `HSM_TRANSITIONS` or `HSM_GLOBAL_TRANSITIONS`**. You may include short run-to-completion action code (variable assignments, function calls) on the same line or in a preceding block within the `HSM_TRANSITIONS` guard before the `HSM_GOTO` — this provides transition-action (effect) semantics.

```cpp
HSM_TRANSITIONS
{
    if (needsRoleChange())
    {
        theRole = computeNewRole();   // transition action
        HSM_GOTO(role_stable);
    }
}
```

### `HSM_GLOBAL_TRANSITIONS`

A marker for a transitions block that appears **before any state declarations** and applies globally — it is checked every tick regardless of which state is active. Use it for emergency or priority transitions that should be evaluated in every state.

```cpp
HSM_DEFINE((HbsExamplePlayer, safetyTask))
{
    HSM_GLOBAL_TRANSITIONS
    {
        if (criticalBatteryLevel()) HSM_GOTO(emergency_stop);
    }

    HSM_INITIAL_STATE(normal_operation)
    {
        // ...
    }

    HSM_STATE(emergency_stop)
    {
        stopAllMotors();
    }
}
```

---

## Helper lambdas and local code

You can place helper lambdas and local variable declarations at the top of the HSM body, before the first state. These are re-evaluated each tick and available in all states.

```cpp
HSM_DEFINE((HbsExamplePlayer, coordinateTeamTask),
    VARS((int, disputeTicks, 0), (int, disputedBallPlayerIdx, -1)),
    DEFINES_PARAMS((int, hysteresisThreshold, 5), (unsigned, maxStaleness, 10)))
{
    // helpers — available in all states
    auto dataValid = [&](int idx)
    { return (THIS_TASK.currentTick() - theSharedState[idx].lastPublishTick) <= params.maxStaleness; };

    auto closestToBall = [&]
    {
        int bestIdx = -1, bestDist = INT_MAX;
        for (int i = 0; i < MAX_PLAYERS; ++i)
        {
            int d = theSharedState[i].ballDistance;
            if (d >= 0 && dataValid(i) && d < bestDist) { bestDist = d; bestIdx = i; }
        }
        return bestIdx;
    };

    HSM_INITIAL_STATE(assign_role) { /* ... */ }
    HSM_STATE(role_stable)         { /* ... */ }
    HSM_STATE(role_disputed)       { /* ... */ }
}
```

---

## Returning status from child tasks

HSM tasks set their own status implicitly through `HSM_STATE`, `HSM_SUCCESS_STATE`, and `HSM_FAILURE_STATE`. But an HSM can also call child tasks (coroutines or other HSMs) and act on their status:

```cpp
HSM_STATE(waiting_for_child)
{
    HSM_TRANSITIONS
    {
        if (TASK(childTask).succeeded()) HSM_GOTO(child_succeeded);
        else if (TASK(childTask).failed()) HSM_GOTO(child_failed);
    }

    childTask();
}
```

---

## Complete example: role coordination

This is the full `coordinateTeamTask` from the soccer example. It manages which player is the ball-player and which is the supporter, with hysteresis to avoid rapid role switching:

```cpp
HSM_DEFINE((HbsExamplePlayer, coordinateTeamTask),
    VARS((int, disputeTicks, 0), (int, disputedBallPlayerIdx, -1)),
    DEFINES_PARAMS((int, hysteresisThreshold, 5), (unsigned, maxStaleness, 10)))
{
    auto dataValid = [&](int idx)
    { return (THIS_TASK.currentTick() - theSharedState[idx].lastPublishTick) <= params.maxStaleness; };

    auto closestToBall = [&]
    {
        int bestIdx = -1, bestDist = INT_MAX;
        for (int i = 0; i < MAX_PLAYERS; ++i)
        {
            int d = theSharedState[i].ballDistance;
            if (d >= 0 && dataValid(i) && d < bestDist) { bestDist = d; bestIdx = i; }
        }
        return bestIdx;
    };

    // On entry: assign initial role based on who is closest to the ball
    HSM_INITIAL_STATE(assign_role)
    {
        HSM_ON_ENTRY
        {
            int closest = closestToBall();
            theRole = (closest == playerIndex || closest == -1) ? Role::BALL_PLAYER : Role::SUPPORTER;
        }
        HSM_TRANSITIONS { HSM_GOTO(role_stable); }
    }

    // Stable: keep current role; watch for a reason to dispute it
    HSM_STATE(role_stable)
    {
        HSM_TRANSITIONS
        {
            int closest = closestToBall();
            if (closest != -1 && closest != playerIndex && theRole == Role::BALL_PLAYER)
            {
                disputedBallPlayerIdx = closest;
                HSM_GOTO(role_disputed);
            }
            if (closest == playerIndex && theRole == Role::SUPPORTER)
            {
                disputedBallPlayerIdx = playerIndex;
                HSM_GOTO(role_disputed);
            }
        }
    }

    // Disputed: wait for hysteresis threshold before committing to a role change
    HSM_STATE(role_disputed)
    {
        int closest = closestToBall();

        HSM_ON_ENTRY { disputeTicks = 1; }

        HSM_TRANSITIONS
        {
            if (theRole == Role::BALL_PLAYER && closest == playerIndex)
                HSM_GOTO(role_stable);
            else if (theRole == Role::SUPPORTER && closest == disputedBallPlayerIdx)
                HSM_GOTO(role_stable);
            else if (disputeTicks >= params.hysteresisThreshold)
            {
                theRole = (disputedBallPlayerIdx == playerIndex) ? Role::BALL_PLAYER : Role::SUPPORTER;
                HSM_GOTO(role_stable);
            }
        }

        if (closest != disputedBallPlayerIdx)
        {
            disputedBallPlayerIdx = closest;
            disputeTicks = 0;
        }
        else
            ++disputeTicks;
    }
}
```

---

## Next steps

- [BT Constructs](BT-Constructs) — `BT_SEQUENCE` and `BT_FALLBACK`
- [Worked Example](Worked-Example) — see HSMs and coroutines working together
- [API Reference](API-Reference) — quick macro lookup
