# Worked Example

This example walks through the HybridBehaviour soccer simulation included in the repository. Three agents share a grid-based field. Each agent independently perceives the field, shares state with teammates, and decides its action for the tick. The behaviour system determines each agent's role and drives it toward the ball or into a support position.

The example demonstrates all three HybridBehaviour abstractions working together:

- An **HSM** for role coordination (`coordinateTeamTask`)
- A **coroutine** with a `BT_FALLBACK` for the ball-player's sequential approach behaviour (`ballPlayerTask`, `approachBallTask`)
- A **coroutine** with `VARS` and `DEFINES_PARAMS` for periodic team communication (`teamCommsTask`)

---

## Step 1 — The executor class

The executor is `HbsExamplePlayer`. It inherits from the simulation's `Soccer::Agent` and contains the `HBS_ENV` plus all task declarations.

```cpp
class HbsExamplePlayer : public Soccer::Agent
{
public:
    explicit HbsExamplePlayer(int playerIndex, int numPlayers, TeamSharedState& sharedState);

    Soccer::Action decide(const Soccer::Perception& p) override
    {
        simulatedTime += 100;
        thePerception = p;

        HBS_BEGIN_TICK(simulatedTime);   // advance the HBS clock

        rootTask();                      // tick the root behaviour

        displayTaskTrace();
        return theActionOutput;
    }

protected:
    enum Role { BALL_PLAYER, SUPPORTER, DEFENDER };

    int playerIndex;
    int numPlayers;
    TeamSharedState& theSharedState;
    Role theRole = SUPPORTER;

    Soccer::Perception thePerception;
    Soccer::Action theActionOutput;

    HBS_ENV(&tickTrace);   // shared environment for all tasks in this class

    // Root task — inline coroutine defined directly in the class body
    CORO_DEFINE((rootTask))
    {
        CORO_BEGIN()
        while (true)
        {
            coordinateTeamTask();   // always run: determines theRole

            if (theRole == BALL_PLAYER)
                ballPlayerTask();
            // else
            //   supporterTask();  // TODO: add supporter behaviour

            teamCommsTask();

            THIS_TASK.trace("role {}", theRole == BALL_PLAYER ? "BALL_PLAYER" : "SUPPORTER");
            CORO_YIELD();
        }
        CORO_END_FAILURE()
    }

    void setAction(Soccer::Action action) { theActionOutput = action; }

    // Pull in out-of-class task declarations
    #include "Behaviour/BehaviourDeclarations.h"

private:
    unsigned simulatedTime = 1000;
    Hbs::TickTrace tickTrace;
    void displayTaskTrace();
};
```

### Key points

- `HBS_ENV(&tickTrace)` declares the shared `Hbs::Env` and wires in the optional `TickTrace` for debugging.
- `HBS_BEGIN_TICK(simulatedTime)` is called **once per `decide()` call**, before any tasks.
- `rootTask()` is an inline `CORO_DEFINE` — a simple example of a task defined directly in the class body without a separate declaration.
- The `#include "Behaviour/BehaviourDeclarations.h"` is placed **inside the class body**. It expands `CORO_DECLARE` and `HSM_DECLARE` macros which emit `Context` members and wrapper methods as class members.

---

## Step 2 — Declaring the tasks

`BehaviourDeclarations.h` is `#include`d inside the class body. It only declares tasks — no bodies here:

```cpp
// Behaviour/BehaviourDeclarations.h
#pragma once
#include "HybridBehaviour.h"

HSM_DECLARE(coordinateTeamTask);

CORO_DECLARE(ballPlayerTask);
CORO_DECLARE(approachBallTask);

CORO_DECLARE(teamCommsTask);
```

Each macro emits:
- A `Context` member (`coordinateTeamTask_ctx`, etc.)
- An `Args` struct (empty here — none of these tasks take `ARGS`)
- A public wrapper method `coordinateTeamTask(const coordinateTeamTask_Args&)` (callable as `coordinateTeamTask()` since `Args` is default-constructible)

The bodies are defined in separate `.h` files that are `#include`d in the `.cpp`.

---

## Step 3 — Team communications (coroutine with VARS and DEFINES_PARAMS)

`TeamComms.h` — included in `HbsExampleTeamPlayers.cpp`:

```cpp
CORO_DEFINE((HbsExamplePlayer, teamCommsTask),
    VARS((unsigned, lastPublishTick, 0)),
    DEFINES_PARAMS((unsigned, publishInterval, 5)))
{
    CORO_BEGIN()
    while (true)
    {
        if ((lastPublishTick == 0) ||
            (THIS_TASK.ticksSince(lastPublishTick) >= params.publishInterval))
        {
            lastPublishTick = THIS_TASK.currentTick();
            theSharedState[playerIndex] = {
                thePerception.agentX,
                thePerception.agentY,
                thePerception.ballDistance,
                lastPublishTick
            };
        }
        CORO_YIELD();
    }
    CORO_END()
}
```

**What to notice:**

- `VARS((unsigned, lastPublishTick, 0))` — persists across ticks within this run of the task. Initialised to `0` when the task first starts. Reset automatically if the task is auto-reset.
- `DEFINES_PARAMS((unsigned, publishInterval, 5))` — also persists, but survives auto-reset. Changing `params.publishInterval` elsewhere (e.g. from a config loader) sticks across restarts.
- `THIS_TASK.ticksSince(lastPublishTick)` uses the `Context` timing helpers to measure elapsed ticks.
- The task runs forever in a `while(true)` loop, publishing state every `publishInterval` ticks.

---

## Step 4 — Role coordination (HSM)

`CoordinateTeam.h` — included in `HbsExampleTeamPlayers.cpp`:

The HSM has three states: `assign_role` (initial), `role_stable`, and `role_disputed`. It uses hysteresis to prevent rapid role switching when two players are nearly equidistant from the ball.

```cpp
HSM_DEFINE((HbsExamplePlayer, coordinateTeamTask),
    VARS((int, disputeTicks, 0), (int, disputedBallPlayerIdx, -1)),
    DEFINES_PARAMS((int, hysteresisThreshold, 5), (unsigned, maxStaleness, 10)))
{
    // Helper lambdas — re-evaluated each tick, available in all states
    auto dataValid = [&](int idx)
    { return (THIS_TASK.currentTick() - theSharedState[idx].lastPublishTick) <= params.maxStaleness; };

    auto closestToBall = [&]
    { /* returns index of player closest to ball, or -1 */ };

    // ── State 1: assign initial role ─────────────────────────────────────
    HSM_INITIAL_STATE(assign_role)
    {
        HSM_ON_ENTRY   // runs only on first tick in this state
        {
            int closest = closestToBall();
            theRole = (closest == playerIndex || closest == -1) ? BALL_PLAYER : SUPPORTER;
        }
        HSM_TRANSITIONS { HSM_GOTO(role_stable); }  // immediately transition on tick 2
    }

    // ── State 2: stable role — watch for a reason to dispute ─────────────
    HSM_STATE(role_stable)
    {
        HSM_TRANSITIONS
        {
            int closest = closestToBall();
            if (closest != -1 && closest != playerIndex && theRole == BALL_PLAYER)
            { disputedBallPlayerIdx = closest; HSM_GOTO(role_disputed); }
            if (closest == playerIndex && theRole == SUPPORTER)
            { disputedBallPlayerIdx = playerIndex; HSM_GOTO(role_disputed); }
        }
    }

    // ── State 3: disputed — wait for hysteresis before committing ────────
    HSM_STATE(role_disputed)
    {
        int closest = closestToBall();

        HSM_ON_ENTRY { disputeTicks = 1; }

        HSM_TRANSITIONS
        {
            if (theRole == BALL_PLAYER && closest == playerIndex)
                HSM_GOTO(role_stable);
            else if (theRole == SUPPORTER && closest == disputedBallPlayerIdx)
                HSM_GOTO(role_stable);
            else if (disputeTicks >= params.hysteresisThreshold)
            {
                theRole = (disputedBallPlayerIdx == playerIndex) ? BALL_PLAYER : SUPPORTER;
                HSM_GOTO(role_stable);  // action code before goto = UML2 transition action
            }
        }

        if (closest != disputedBallPlayerIdx) { disputedBallPlayerIdx = closest; disputeTicks = 0; }
        else ++disputeTicks;
    }
}
```

**What to notice:**

- Helper lambdas at the top are available in all states — a common idiom for shared computation.
- `HSM_INITIAL_STATE(assign_role)` runs `HSM_ON_ENTRY` on tick 1, then `HSM_TRANSITIONS` (which unconditionally goes to `role_stable`) on tick 2.
- `HSM_TRANSITIONS` is skipped on entry ticks, preventing immediate self-transitions.
- Action code before `HSM_GOTO` (`theRole = ...`) is UML2-compatible transition action semantics.
- `VARS` (`disputeTicks`, `disputedBallPlayerIdx`) persist across ticks within a state but reset if the task auto-resets.
- `DEFINES_PARAMS` (`hysteresisThreshold`, `maxStaleness`) could be loaded from a config file — they survive auto-reset.

---

## Step 5 — Ball player behaviour (coroutines)

`BallPlayer.h` — included in `HbsExampleTeamPlayers.cpp`:

### `ballPlayerTask` — top-level orchestration

```cpp
CORO_DEFINE((HbsExamplePlayer, ballPlayerTask))
{
    CORO_BEGIN()
    while (true)
    {
        CORO_AWAIT(approachBallTask());
        if (TASK(approachBallTask).failed())
            continue;   // lost ball mid-approach — restart loop

        // CORO_AWAIT(kickBallTask());  // TODO: add kick
    }
    CORO_END()
}
```

`TASK(approachBallTask)` accesses the `Context` of `approachBallTask` after the await. Since `CORO_AWAIT` always yields after the child finishes, the next iteration of the while loop begins on the following tick.

### `approachBallTask` — reactive positioning

```cpp
CORO_DEFINE((HbsExamplePlayer, approachBallTask),
    DEFINES_PARAMS((int, yAlignThreshold, 6)))
{
    CORO_BEGIN()
    while (true)
    {
        if (thePerception.ballDirection == Soccer::UNKNOWN)
            CORO_FAILURE();   // signal non-applicability upward

        {
            Soccer::Direction targetBallDir;
            if      (thePerception.agentY >  params.yAlignThreshold) targetBallDir = Soccer::FWD_RIGHT;
            else if (thePerception.agentY < -params.yAlignThreshold) targetBallDir = Soccer::FWD_LEFT;
            else                                                       targetBallDir = Soccer::FWD;

            if (thePerception.localArea[targetBallDir] == Soccer::BALL)
                CORO_SUCCESS();   // ball is where we want it — done

            // Not yet in position — choose an action to reposition
            if      (/* ball forward */)  setAction(/* shift laterally */);
            else if (/* ball to side */)  setAction(Soccer::Action::MOVE_BACK);
            else if (/* ball behind */)   setAction(/* diagonal back */);
            else                          setAction(/* move toward ball */);
        }

        CORO_YIELD();
    }
    CORO_END()
}
```

**What to notice:**

- `CORO_FAILURE()` signals that the task cannot currently do anything useful (ball is `UNKNOWN`). The parent (`ballPlayerTask`) checks this and restarts.
- `CORO_SUCCESS()` signals completion — the ball is in the correct position for a kick.
- `DEFINES_PARAMS((int, yAlignThreshold, 6))` tunes the lateral alignment tolerance; it persists across restarts of this task.
- No `VARS` are needed here — every tick re-reads fresh perception data.

---

## Step 6 — The .cpp wiring

`HbsExampleTeamPlayers.cpp` ties everything together by including the implementation files:

```cpp
#include "HbsExampleTeamPlayers.h"

#include "Behaviour/CoordinateTeam.h"
#include "Behaviour/BallPlayer.h"
#include "Behaviour/TeamComms.h"
```

Each included `.h` file contains out-of-class `CORO_DEFINE` or `HSM_DEFINE` macros. Including them all in one `.cpp` is a convenience — each could equally be its own `.cpp` compilation unit.

---

## File layout summary

```
HbsExampleTeamPlayers.h      ← class definition; HBS_ENV; inline rootTask;
                               #include "Behaviour/BehaviourDeclarations.h" inside class body

HbsExampleTeamPlayers.cpp    ← #includes the task implementation headers

Behaviour/
  BehaviourDeclarations.h    ← CORO_DECLARE / HSM_DECLARE — included inside class body
  CoordinateTeam.h           ← HSM_DEFINE((HbsExamplePlayer, coordinateTeamTask), ...)
  BallPlayer.h               ← CORO_DEFINE((HbsExamplePlayer, ballPlayerTask), ...)
                               CORO_DEFINE((HbsExamplePlayer, approachBallTask), ...)
  TeamComms.h                ← CORO_DEFINE((HbsExamplePlayer, teamCommsTask), ...)
```

---

## Execution trace

A typical tick for player 0 (ball player):

```
rootTask         [RUNNING]  state=Start       0ms
  coordinateTeamTask  [RUNNING]  state=role_stable   45ms
  ballPlayerTask      [RUNNING]  state=Start         12ms
    approachBallTask  [RUNNING]  state=Start          3ms
  teamCommsTask       [RUNNING]  state=Start          1ms
  role BALL_PLAYER
  agent x=3, y=0
  ball dirn=1, dist=2
```

The `TickTrace` system records per-task timing and state information every tick, displayed per-player in the terminal UI.

---

## What's next

The following tasks are declared but not yet implemented in this release:

- `supporterTask` — positioning behaviour for non-ball players
- `kickBallTask` — kick action once the ball is positioned

These are good starting points if you want to extend the example.

---

## Further reading

- [Core Concepts](Core-Concepts) — auto-reset, ARGS/VARS/DEFINES_PARAMS, hold-terminal-status
- [Coroutine Tasks](Coroutine-Tasks) — full reference for `CORO_*` macros
- [HSM Tasks](HSM-Tasks) — full reference for `HSM_*` macros
- [BT Constructs](BT-Constructs) — `BT_SEQUENCE` and `BT_FALLBACK`
- [API Reference](API-Reference) — macro quick-reference
