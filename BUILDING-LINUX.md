# Building and running Wyrmsun on a modern Linux distro

This fork of [Wyrmgus](https://github.com/Andrettin/Wyrmgus) (the engine) builds and runs [Wyrmsun](https://github.com/Andrettin/Wyrmsun) on **Ubuntu 24.04 LTS with GCC 14 and Qt 6.10.3**. Upstream is developed mainly on Windows with MSVC. Building it on Linux needed four engine fixes and three game-data fixes, plus a resizable game window and a fog-of-war crash fix it needed. They're in this fork on the `local-linux-fixes` branch; the latest set is tagged `linux-fixes-v3`.

Tested December 2026 against upstream Wyrmgus `e4f8e54` (Aug 2025), Archimedes `a564b02` and Wyrmsun `f0330d2` (Apr 2025). In testing, the game loaded its database, played music and ran campaign scenarios through to completion, and save/load worked.

## 1. Get the source

Clone the three forks. The engine's `archimedes` submodule points at the Archimedes fork, so `--recursive` picks up its fix too.

```bash
mkdir -p ~/wyrmsun && cd ~/wyrmsun
git clone --recursive -b local-linux-fixes https://github.com/MigraineMan33/Wyrmgus.git
git clone -b local-linux-fixes https://github.com/MigraineMan33/Wyrmsun.git     # game data, about 1.3 GB
```

The engine bundles its own Lua 5.1, tolua++ and zlib (`src/third_party`), so you don't need a system tolua++. A GitHub "Download ZIP" of the engine is missing the `archimedes` submodule and won't build.

## 2. Install the build dependencies (Ubuntu 24.04)

```bash
sudo apt update
sudo apt install g++-14 cmake ninja-build python3-venv libboost-dev \
  libsdl2-dev libsdl2-mixer-dev libx11-dev libgl-dev libegl-dev libgles-dev \
  libsqlite3-dev libxkbcommon-dev libxcb-cursor0 libxkbcommon-x11-0 \
  libxcb-icccm4 libxcb-keysyms1 libxcb-xinerama0 libxcb-xinput0
```

- Run `apt update` first. With an out-of-date package list, one download can fail with a 404, and apt then installs nothing at all.
- `g++-14` is needed because the engine uses C++23. Ubuntu 24.04's default GCC 13 isn't enough.
- Qt's X11 platform plugin needs the `libxcb-*` packages. Without `libxcb-icccm4` and `libxcb-keysyms1` the game aborts with *Could not load the Qt platform plugin "xcb"*.

## 3. Install Qt 6.10

The engine requires Qt 6.8 or newer, and Ubuntu 24.04 ships Qt 6.4. Install Qt into your home folder with [aqtinstall](https://github.com/miurahr/aqtinstall); no sudo is needed, and it takes about 1.7 GB:

```bash
python3 -m venv ~/wyrmsun/tools/aqt-venv
~/wyrmsun/tools/aqt-venv/bin/pip install aqtinstall
~/wyrmsun/tools/aqt-venv/bin/aqt install-qt linux desktop 6.10.3 linux_gcc_64 -O ~/Qt \
  -m qtmultimedia qtlocation qtpositioning qtwebsockets qtimageformats
```

`qtwebsockets` is needed by the bundled QCoro, not by the engine itself.

## 4. Configure and build

```bash
cd ~/wyrmsun/Wyrmgus
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=gcc-14 -DCMAKE_CXX_COMPILER=g++-14 \
  -DCMAKE_PREFIX_PATH=$HOME/Qt/6.10.3/gcc_64 \
  -DBUILD_TESTING=OFF -DQT_FIND_PRIVATE_MODULES=ON \
  -DCMAKE_CXX_FLAGS="-Wno-changes-meaning"
ninja -C build
```

| Flag | Why |
| --- | --- |
| `-DBUILD_TESTING=OFF` | Skips QCoro's test suite, which needs extra private Qt targets. |
| `-DQT_FIND_PRIVATE_MODULES=ON` | Since Qt 6.10, private modules must be requested explicitly. The bundled QCoro predates that, and this flag restores the old behaviour. |
| `-Wno-changes-meaning` | `character_base.h` declares a member named `gender` of type `gender`, which GCC rejects by default. |

Messages about missing Vulkan headers and Doxygen during configure are harmless. After changing dependencies or flags, delete `build/CMakeCache.txt` and `build/CMakeFiles/` before configuring again. A full build takes several minutes on 6 cores.

## 5. Run

The engine looks for its data in the current directory, so start it from inside the data folder:

```bash
cd ~/wyrmsun/Wyrmsun && ../Wyrmgus/build/wyrmgus
```

Messages at startup like `qt.qpa.theme.gnome: dbus reply error ... org.freedesktop.portal.Settings` are harmless.

### In a virtual machine: use software rendering

In a VMware VM (tested on VMware Player 16, SVGA3D, OpenGL 4.1), every frame waited on the virtual GPU. That gave 5 to 10 seconds between a click and the response, and slowed the whole desktop, while the guest CPU sat idle. Mesa's software renderer fixes it, and used about 3 of 6 vCPUs in a match:

```bash
cd ~/wyrmsun/Wyrmsun && LIBGL_ALWAYS_SOFTWARE=1 GALLIUM_DRIVER=llvmpipe ../Wyrmgus/build/wyrmgus
```

A machine with a real GPU shouldn't need this.

### Desktop launcher (optional)

Save as `~/wyrmsun/tools/launcher/wyrmsun.sh` and make it executable with `chmod +x`. Drop the `export` line on a machine with a real GPU.

```sh
#!/bin/sh
cd "$HOME/wyrmsun/Wyrmsun" || exit 1
export LIBGL_ALWAYS_SOFTWARE=1 GALLIUM_DRIVER=llvmpipe
exec "$HOME/wyrmsun/Wyrmgus/build/wyrmgus" "$@" >"$HOME/wyrmsun/last-run.log" 2>&1
```

Then add `~/.local/share/applications/wyrmsun.desktop` (use your full home path, since `.desktop` files don't expand `~` or `$HOME`). For an icon, convert `src/win32/wyrmsun.ico` to PNG; it's 32 px only.

```ini
[Desktop Entry]
Type=Application
Name=Wyrmsun
Exec=/home/YOU/wyrmsun/tools/launcher/wyrmsun.sh
Path=/home/YOU/wyrmsun/Wyrmsun
Icon=/home/YOU/wyrmsun/tools/launcher/wyrmsun.png
Terminal=false
Categories=Game;StrategyGame;
```

Settings and saves live in `~/.local/share/Wyrmsun/`. A copy of the game that's already running keeps its old code after a rebuild, so quit it from the main menu before testing a change.

## What was fixed

### Engine (Wyrmgus and Archimedes)

| Commit | File | Problem | Fix |
| --- | --- | --- | --- |
| Archimedes `d6c1ba8` | `src/util/aggregate_exception.h` | GCC rejects `what()` without `noexcept` (looser exception specification on an override). | Add `noexcept`. |
| Archimedes `d6c1ba8` | `src/database/database.cpp` | The database loader compares Qt property type names as text. With libstdc++, Qt reports `std::__cxx11::basic_string<char>` and `std::filesystem::__cxx11::path`, so every string or path property fails with *Unknown type (...) for object reference property*, and the game quits with exit code 1 while loading the database, printing nothing. | A `normalize_type_name()` helper strips `__cxx11::` and maps `std::basic_string<char>` to `std::string`. It's applied wherever a type name is read and in both type-name registration functions. |
| Wyrmgus `a77d183` | `src/network/net_message.cpp` | `htonl`, `htons`, `ntohl`, `ntohs` are undeclared. | `#include <arpa/inet.h>` inside `#ifndef _WIN32`. |
| Wyrmgus `0bdd19c` | `src/game/game.cpp` | Loading a save from the in-game menu started the load before the old game's cleanup ran, and that cleanup (`GameSettings.reset()`, `set_current_campaign(nullptr)`) wiped the loaded game's campaign. Quests still completed, but a finished scenario showed no Victory screen, and later saves had no `current_campaign`. | Start the pending load with `QTimer::singleShot(0, ...)`, after the cleanup. |
| Wyrmgus `e341561` | `src/map/map_fog.cpp` | With a resizable window, a map narrower or shorter than the window lets the view extend past the map's edge. The fog-of-war drawing then indexed its table with negative or past-the-end tile positions and crashed on the first frame. | Skip tiles outside the map when drawing fog of war, as the terrain drawing already does. |

### Game data (Wyrmsun)

| Commit | File | Problem | Fix |
| --- | --- | --- | --- |
| `240b497` | `interface/dialogs/LoadGameDialog.qml`, `SaveGameDialog.qml`, `menus/LoadMapMenu.qml`, `Launcher.qml` | The file dialogs read `fileUrl`, the Qt 5 property name. Qt 6's `FileDialog` calls it `selectedFile`, so Load Game, Save Game and Load Map silently did nothing. | Use `selectedFile`. |
| `918b4b9` | `interface/dialogs/SaveGameDialog.qml` | Qt 6's `FileDialog` defaults to opening an existing file, so the Save dialog had no field for a new name. | `fileMode: FileDialog.SaveFile`. |
| `0b59f36` | `interface/Main.qml`, `menus/VideoAndAudioOptionsMenu.qml` | In windowed mode the window's minimum and maximum size were both fixed to the chosen size, with no maximize button, so it couldn't be resized by dragging. | Allow any size from the interface's minimum (800×600 at scale 1) upwards, add the maximize button, remember the size, and keep a custom size in the Options list. |
| `0028638` | `scripts/civilizations/germanic/quests.lua` | *On the Vanaquisl* required destroying a `unit-germanic-town-hall` owned by the Vana, but the Celtic Vana build `unit_gaulish_town_hall`, so the scenario could never be won. | Match the `town_hall` unit class. |

## Troubleshooting

- **The game quits silently.** The engine doesn't always print its exceptions. Run it under gdb, from inside the data folder, to see the message of the next exception thrown:

  ```bash
  cd ~/wyrmsun/Wyrmsun
  gdb -batch -ex 'catch throw' -ex run -ex 'x/s *(char**)($rdi+8)' --args ../Wyrmgus/build/wyrmgus 2>&1 | tail -3
  ```

  Use `-ex bt` instead of the `x/s` command to see where it was thrown.
- **Exit codes:** 0 is a normal quit, 1 has meant an exception while loading the database, and 255 would mean the QML interface failed to load.
- **A quest won't complete.** Saves are gzipped Lua text. `zcat` one and look at `"quest-objectives"` for the counters, and at `"unit-type-kills"` for what was actually destroyed. Comparing those with the quest's definition in `Wyrmsun/data/quests` or `Wyrmsun/scripts` is how the Vanaquisl bug was found.

## Other distros

On Ubuntu 26.04 (GCC 15, Qt 6.10 from the distro) the same source fixes and configure flags apply. Install the distro's `qt6-*-dev` packages, including `qt6-base-private-dev` and `qt6-declarative-private-dev`, instead of using aqtinstall. GCC 14 and 15 both use the `__cxx11` type names, so the type-name fix is needed with either.
