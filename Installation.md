# Installation

This page covers everything you need to get HybridBehaviour building and integrated into your own project.

---

## Prerequisites

| Requirement | Minimum version | Notes |
|---|---|---|
| C++ compiler | C++20 | GCC 12+, Clang 14+, or MSVC 19.29+ |
| CMake | 3.20+ | Used for the example project |
| Git | any | For cloning |

HybridBehaviour itself is header-only. The only mandatory files are:

```
HybridBehaviour.h
HbsMacroUtils.h
HbsTypes.h
TickTrace.h
```

The example project additionally requires **ncurses** (for its terminal display).

---

## Cloning the repository

```bash
git clone https://github.com/roboeireann/HybridBehaviour.git
cd HybridBehaviour
```

---

## Building the example project

> ⚠️ **Note:** Full build instructions will be finalised when the repository reaches its first stable release. The steps below reflect the expected structure — check the repository `README` for any updates.

```bash
mkdir build && cd build
cmake ..
cmake --build .
```

To run the included soccer simulation example:

```bash
./HbsExample
```

---

## Integrating into your own project

HybridBehaviour is header-only, so integration is straightforward.

### Option A — copy the headers

Copy the four core headers into your project's include path:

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

### Option B — add as a subdirectory (CMake)

If your project uses CMake you can add HybridBehaviour as a subdirectory or use `FetchContent`:

```cmake
# In your CMakeLists.txt
add_subdirectory(extern/HybridBehaviour)
target_link_libraries(MyTarget PRIVATE HybridBehaviour)
```

> ⚠️ A proper CMake install target is planned. The exact target name may change — check the repository `CMakeLists.txt`.

---

## Compiler flags

HybridBehaviour requires C++20. Make sure your build system enables it:

```cmake
target_compile_features(MyTarget PRIVATE cxx_std_20)
```

or with raw flags:

```bash
g++ -std=c++20 ...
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

If it compiles and prints `Hello from HybridBehaviour!` your setup is correct.

---

## Next steps

- [Core Concepts](Core-Concepts) — understand the tick model before writing your first task
- [Worked Example](Worked-Example) — a guided end-to-end walkthrough
