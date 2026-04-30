# HybridBehaviour

**HybridBehaviour** is an open-source C++20 framework for real-time robot behaviour control. It unifies three complementary reactive-control paradigms — Hierarchical State Machines (HSMs), coroutine-based sequential behaviours, and Behaviour Tree combinators — under a single tick-driven execution model.

Rather than forcing every behaviour into one paradigm, HybridBehaviour lets you choose the most appropriate abstraction for each concern and mix them freely within the same behaviour tree.

> **Source code:** [github.com/roboeireann/HybridBehaviour](https://github.com/roboeireann/HybridBehaviour)

---

## When to use each abstraction

| Situation | Best fit |
|---|---|
| Multi-step sequential logic (go here, then do this, then that) | **Coroutine task** |
| Non-linear control flow with many conditional transitions | **HSM task** |
| Try A, fall back to B; require A then B in order | **BT combinators** |

All three are implemented as C++ macros and share the same `Status` type (`RUNNING`, `SUCCESS`, `FAILURE`), so a parent task never needs to know whether its child is a coroutine, an HSM, or a combinator expression.

---

## Key properties

- **Tick-driven, synchronous.** One call per control cycle; all ticked behaviours complete their update before the call returns. Designed for 30–60 Hz or higher.
- **Auto-reset.** Any task not ticked in the previous cycle is automatically reset to its initial state — no explicit housekeeping.
- **No enforced hierarchy.** Any task may call any other task regardless of abstraction.
- **No heap allocation in the hot path.** Coroutines are stackless (Tatham-style), avoiding the heap-allocated frames of native C++20 coroutines.
- **Macro-based API.** Adoption requires basic C++ proficiency; no prior knowledge of BTs, HSMs, or coroutines required.

---

## Wiki pages

- [Installation](Installation) — prerequisites, cloning, building, and integrating into your project
- [Core Concepts](Core-Concepts) — the tick model, `Env`, `Context`, task status, and auto-reset
- [Coroutine Tasks](Coroutine-Tasks) — sequential behaviours with `CORO_DEFINE`, `CORO_AWAIT`, `CORO_YIELD`, and friends
- [HSM Tasks](HSM-Tasks) — state-machine behaviours with `HSM_DEFINE`, `HSM_STATE`, `HSM_TRANSITIONS`, and `HSM_GOTO`
- [BT Constructs](BT-Constructs) — `BT_SEQUENCE` and `BT_FALLBACK` reactive combinators
- [Worked Example](Worked-Example) — a complete multi-player soccer agent built from scratch using all three abstractions
- [API Reference](API-Reference) — concise macro cheatsheet with signatures and descriptions

---

## Quick-start sketch

```cpp
#include "HybridBehaviour.h"

class MyRobot
{
public:
    // 1. Declare the shared tick environment
    HBS_ENV();

    // 2. Define a simple coroutine task inline
    CORO_DEFINE((approachTask), ARGS((float, targetX, 0.f)))
    {
        CORO_BEGIN()
        while (std::abs(x - args.targetX) > 0.05f)
        {
            moveToward(args.targetX);
            CORO_YIELD();
        }
        CORO_END()  // returns SUCCESS
    }

    // 3. Drive execution each control cycle
    void tick(float timeNow)
    {
        HBS_BEGIN_TICK(static_cast<Hbs::Time>(timeNow * 1000));
        approachTask({.targetX = 1.5f});
    }
};
```

See the [Worked Example](Worked-Example) for a full, runnable treatment.
