# ToME — Tales of Middle-earth

ToME is a [roguelike](https://en.wikipedia.org/wiki/Roguelike) set in Tolkien's Middle-earth, derived from the classic [Angband](https://angband.github.io/angband/) lineage. You descend into deep dungeons, fight monsters, find powerful items, and ultimately confront Morgoth, the original Dark Lord.

This repository is a **macOS port** of the upstream project. It contains compilation fixes and dependency modernisation to build and run cleanly on current macOS (Ventura / Sonoma / Sequoia).

![Screenshot](/doc/images/screenshot.png)

---

## Original Project

This work is based entirely on the upstream **[tome2/tome2](https://github.com/tome2/tome2)** project. Full credit and gratitude go to the original authors and contributors — see [doc/credits.txt](doc/credits.txt) for the full list.

The original codebase is copyright its respective authors. Distribution is permitted for educational, research, and non-profit purposes provided copyright notices are retained (see source file headers).

---

## What's different here

- Fixed compilation on macOS (Big Sur and later): `OVERFLOW` macro conflict with `math.h` in `key_queue.hpp`
- Modernised CMake compatibility (CMake 4.x)
- Updated Boost minimum to 1.74.0
- Unvendored fmt, jsoncons, pcg-cpp — now fetched via CPM at build time
- Dependency and build warning cleanup

---

## Building on macOS

### Prerequisites

Install dependencies with [Homebrew](https://brew.sh):

```bash
brew install cmake boost
```

For the X11 frontend (optional), install [XQuartz](https://www.xquartz.org). The ncurses terminal frontend (`tome-gcu`) works without it.

The following libraries are downloaded automatically at build time if not found locally:

- [fmt](https://github.com/fmtlib/fmt)
- [jsoncons](https://github.com/danielaparker/jsoncons)
- [pcg-cpp](https://github.com/imneme/pcg-cpp)

### Build

```bash
cmake .
make
```

### Run

The game **must be launched from the repository root** — it looks for data files relative to `./lib`.

```bash
./src/tome-gcu      # terminal / ncurses frontend (recommended on macOS)
./src/tome-x11      # X11 frontend (requires XQuartz)
```

---

## System-wide install (optional)

```bash
cmake -DSYSTEM_INSTALL:BOOL=true .
make
sudo make install
```

After installing you can run `tome-gcu` or `tome-x11` from anywhere.

---

## Tests

```bash
make harness
./src/harness
```

Tests use [Bandit](https://github.com/banditcpp/bandit) (BDD) and CppQuickCheck (property-based testing).

---

## Debug build

```bash
cmake -DCMAKE_BUILD_TYPE=Debug .
make
```

Debug builds enable ASAN and UBSAN automatically.

---

## Package maintainers

To build using only system-provided packages and avoid automatic downloads:

```bash
cmake -DCPM_LOCAL_PACKAGES_ONLY=yes -DUSE_SYSTEM_PCG_RANDOM=yes .
```
