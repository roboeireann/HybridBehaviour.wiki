# Installation

This page covers everything you need to get HybridBehaviour building and integrated into your own project.

---

## Prerequisites

| Requirement | Minimum version | Notes |
|---|---|---|
| C++ compiler | C++20 | Defaults to `g++` (GCC 12+ recommended); Clang 14+ also works |
| make | any | Standard GNU make |
| ncursesw | any | Preferred; the build falls back to plain `ncurses` if unavailable |
| Git | any | For cloning |

HybridBehaviour itself is header-only. The only mandatory files for your own project are:

```
HybridBehaviour.h
HbsMacroUtils.h
HbsTypes.h
TickTrace.h
```

The example project additionally requires **ncursesw** (or **ncurses**) for its terminal visualisation.

### Installing ncursesw

On Debian / Ubuntu:
```bash
sudo apt install libncursesw5-dev
```

On Fedora / RHEL:
```bash
sudo dnf install ncurses-devel
```

On macOS (Homebrew):
```bash
brew install ncurses
```

---

## Cloning the repository

```bash
git clone https://github.com/roboeireann/HybridBehaviour.git
cd HybridBehaviour
```

---

## Building the example project

The project uses a standard Makefile. From the repository root:

```bash
make
```

This builds both targets. To build them individually:

```bash
make soccerGridSim      # minimal simulation demo (no HybridBehaviour)
make behaviourExample   # HybridBehaviour demo with TickTrace visualisation
```

### Choosing a compiler

The Makefile defaults to `g++`. To use a different compiler or version, edit the `CXX` line near the top of the Makefile:

```makefile
CXX = g++          # change to e.g. g++-13 or clang++
```

or override on the command line without editing the file:

```bash
make CXX=clang++
make CXX=g++-13
```

---

## Running the examples

### `soccerGridSim`

A minimal soccer simulation with a simple hardcoded behaviour. Does **not** use HybridBehaviour. Useful for understanding the simulation environment before looking at the behaviour layer.

```bash
./soccerGridSim
```

### `behaviourExample`

The full HybridBehaviour example. Runs the soccer simulation with agents driven by the behaviour framework, and displays a per-player **TickTrace** panel in the terminal showing which tasks executed each tick, their current state, and timing information.

```bash
./behaviourExample
```

The terminal is split into three sections: the field at the top, a key-menu bar, and per-player trace panels below. Wide-character support (`ncursesw`) is used where available for better rendering.

---

## Integrating HybridBehaviour into your own project

HybridBehaviour is header-only. Copy the four core headers into your project's include path:

```
HybridBehaviour.h
HbsMacroUtils.h
HbsTypes.h
TickTrace.h
```

Then in any file that defines or calls tasks:

```cpp
#include "HybridBehaviour.h"
```

Make sure your build enables C++20:

```bash
g++ -std=c++20 -I path/to/hbs/headers myfile.cpp -o myprogram
```

---

## Verifying the installation

Create a minimal test file:

```cpp
// test_hbs.cpp
#include "HybridBehaviour.h"
#include <iostream>

class Robot
{
public:
    HBS_ENV();

    CORO_DEFINE((helloTask))
    {
        CORO_BEGIN()
        std::cout << "Hello from HybridBehaviour!\n";
        CORO_END()
    }

    void run()
    {
        HBS_BEGIN_TICK(1);
        helloTask();
    }
};

int main()
{
    Robot r;
    r.run();
}
```

Compile and run:

```bash
g++ -std=c++20 -I path/to/hbs/headers test_hbs.cpp -o test_hbs
./test_hbs
# Hello from HybridBehaviour!
```

---

## Next steps

- [Core Concepts](Core-Concepts) — understand the tick model before writing your first task
- [Worked Example](Worked-Example) — a guided end-to-end walkthrough