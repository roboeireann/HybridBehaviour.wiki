# API Reference

Quick reference for all HybridBehaviour macros and context methods. For explanations and examples see the individual concept pages.

---

## Top-level environment macros

| Macro | Description |
|---|---|
| `HBS_ENV()` | Declare the shared `Hbs::Env` in your executor class. Optional: pass a `TickTrace*` as argument. |
| `HBS_BEGIN_TICK(time)` | Advance the tick counter and record current time. Call once per control cycle before any tasks. `time` is `Hbs::Time` (`unsigned int`). |

---

## Task definition and declaration

All section arguments (`ARGS`, `VARS`, `DEFINES_PARAMS`) are optional.

### Coroutine tasks

| Macro | Where | Description |
|---|---|---|
| `CORO_DEFINE((taskName), ...)` | Inside class body | Inline definition. Emits all members + body signature. `{ body }` follows. |
| `CORO_DEFINE((ClassName, taskName), ...)` | Outside class (in .cpp or included .h) | Out-of-class definition. Requires prior `CORO_DECLARE`. `{ body }` follows. |
| `CORO_DECLARE(taskName, ...)` | Inside class body (header) | Declaration only. Emits members + wrapper; defers body to out-of-class `CORO_DEFINE`. Accepts `ARGS` only. |

### HSM tasks

| Macro | Where | Description |
|---|---|---|
| `HSM_DEFINE((taskName), ...)` | Inside class body | Inline definition. |
| `HSM_DEFINE((ClassName, taskName), ...)` | Outside class | Out-of-class definition. Requires prior `HSM_DECLARE`. |
| `HSM_DECLARE(taskName, ...)` | Inside class body (header) | Declaration only. Accepts `ARGS` only. |

---

## Section tags

Used inside `CORO_DEFINE` / `HSM_DEFINE` / `CORO_DECLARE` / `HSM_DECLARE`:

| Tag | Accepted by | Description |
|---|---|---|
| `ARGS((Type, name, default), ...)` | DECLARE and DEFINE | Per-call inputs. Passed as `args.name` in the body. Defaults required in DECLARE / inline DEFINE; omit defaults in out-of-class DEFINE. |
| `VARS((Type, name, default), ...)` | DEFINE only | Per-run persistent state. Available as bare `name` references. Reset on auto-reset. |
| `DEFINES_PARAMS((Type, name, default), ...)` | DEFINE only | Configuration that persists across auto-resets. Accessed as `params.name`. |
| `LOADS_PARAMS(...)` | DEFINE only | Synonym for `DEFINES_PARAMS`. Use when values come from a config file. |

---

## Coroutine control flow macros

These are used inside a coroutine body (between `CORO_BEGIN()` and `CORO_END()`).

| Macro | Returns | Description |
|---|---|---|
| `CORO_BEGIN()` | — | Opens the coroutine body. Must be the first statement. |
| `CORO_END()` | `SUCCESS` | Closes the body. Execution reaching here returns `SUCCESS`. |
| `CORO_END_SUCCESS()` | `SUCCESS` | Synonym for `CORO_END()`. |
| `CORO_END_FAILURE()` | `FAILURE` | Closes the body, returning `FAILURE`. |
| `CORO_YIELD()` | `RUNNING` | Suspend and return `RUNNING`. Resume here next tick. |
| `CORO_YIELD_SUCCESS()` | `SUCCESS` | Suspend and return `SUCCESS`. Resume here next tick. Rare. |
| `CORO_YIELD_FAILURE()` | `FAILURE` | Suspend and return `FAILURE`. Resume here next tick. Rare. |
| `CORO_AWAIT(expr)` | — | Tick `expr` until it returns non-`RUNNING`, then yield once more (tail yield). Use for child tasks. |
| `CORO_AWAIT_NO_TAIL_YIELD(expr)` | — | Like `CORO_AWAIT` but without the tail yield. |
| `CORO_UNTIL(cond, stmt)` | — | Execute `stmt` and yield each tick until `cond` is true. |
| `CORO_WHILE(cond, stmt)` | — | Execute `stmt` and yield each tick while `cond` is true. |
| `CORO_SUCCESS()` | `SUCCESS` | Immediately return `SUCCESS` from anywhere in the body. |
| `CORO_FAILURE()` | `FAILURE` | Immediately return `FAILURE` from anywhere in the body. |
| `CORO_RETURN(status)` | `status` | Return a dynamic terminal status. `status` must not be `RUNNING`. |
| `CORO_STATE(name)` | — | Mark a named stage; resets state-duration timer. Appears in TickTrace. |

---

## HSM control flow macros

These are used inside an HSM body.

| Macro | Description |
|---|---|
| `HSM_INITIAL_STATE(name)` | Declares the initial (entry) state. Exactly one per HSM. |
| `HSM_STATE(name)` | Declares a normal running state (returns `RUNNING`). |
| `HSM_SUCCESS_STATE(name)` | Declares a terminal state that returns `SUCCESS`. |
| `HSM_FAILURE_STATE(name)` | Declares a terminal state that returns `FAILURE`. |
| `HSM_TRANSITIONS` | Guards a block executed every tick **except** the entry tick. Put `HSM_GOTO` calls here. |
| `HSM_ON_ENTRY` | Guards a block executed **only** on the entry tick. |
| `HSM_GOTO(target)` | Transition to `target` state. Use inside `HSM_TRANSITIONS` or `HSM_GLOBAL_TRANSITIONS` only. |
| `HSM_GLOBAL_TRANSITIONS` | Marker for a transitions block before all states. Evaluated every tick regardless of current state. |

---

## BT combinators

Both macros are **expressions** returning `Hbs::Status`. They can appear anywhere a status is expected.

| Macro | Description |
|---|---|
| `BT_FALLBACK(task1(), task2(), ...)` | Tick children in order; return as soon as one does not return `FAILURE`. If all fail, return `FAILURE`. |
| `BT_SEQUENCE(task1(), task2(), ...)` | Tick children in order; return as soon as one does not return `SUCCESS`. If all succeed, return `SUCCESS`. |

---

## Context accessors

Available inside any task body via `THIS_TASK` (own context) or `TASK(taskName)` (another task's context).

| Method | Return type | Description |
|---|---|---|
| `taskDuration()` | `Hbs::Time` | Time elapsed since the current run of this task started. |
| `taskTicks()` | `unsigned` | Ticks elapsed since the current run started. |
| `stateDuration()` | `Hbs::Time` | Time elapsed since the current `CORO_STATE` or HSM state was entered. |
| `stateTicks()` | `unsigned` | Ticks elapsed since the current state was entered. |
| `currentTick()` | `unsigned` | Absolute tick counter from `Env`. |
| `timeSince(before)` | `Hbs::Time` | `currentTickTime - before`. |
| `ticksSince(before)` | `unsigned` | `currentTick - before`. |
| `isRunning()` | `bool` | Last status was `RUNNING`. |
| `succeeded()` | `bool` | Last status was `SUCCESS`. |
| `failed()` | `bool` | Last status was `FAILURE`. |
| `finished()` | `bool` | Last status was `SUCCESS` or `FAILURE`. |
| `stateName()` | `const char*` | Name of the current `CORO_STATE` or HSM state. |
| `taskName()` | `const char*` | Name passed at context construction. |
| `trace(fmt, ...)` | `void` | Write a formatted debug string to the `TickTrace` for this task. Uses `std::format` syntax. |

---

## Types

Defined in `HbsTypes.h` in namespace `Hbs`:

```cpp
enum Status { INITIAL, RUNNING, SUCCESS, FAILURE };
using Time = unsigned int;
struct VarStorage { virtual ~VarStorage() = default; };
```

---

## Context access macros

| Macro | Description |
|---|---|
| `TASK(methodName)` | Access the `Context` of the named task (e.g. `TASK(approachBallTask).failed()`). |
| `THIS_TASK` | Alias for `ctx` — the current task's own `Context`. |
