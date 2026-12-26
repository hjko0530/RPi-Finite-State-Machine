# Stage Light Controller for Raspberry Pi

C++ software that plays synchronized light shows on dancers' costumes, built for NTUEE Light Dance 2024. It drives LED strips and optical fibers from a Raspberry Pi.

This repo is where I rewrote the playback loop as a finite state machine, working with [murphy-cthsu](https://github.com/murphy-cthsu). The final version was merged into the team's LightDance-RPi repository in PR #250.

## How it works

`player` runs the show and listens for commands. `playerctl` sends them through a named pipe.

| State | play | pause | stop | resume |
|---|---|---|---|---|
| **Playing** | ignored | → Paused | → Stopped | invalid |
| **Paused** | invalid | ignored | → Stopped | → Playing |
| **Stopped** | → Playing | ignored | ignored | invalid |

Each state has its own entry, running and exit functions. LED strips and optical fibers play in separate threads.

## Layout

| Folder | Contents |
|---|---|
| `software/src/player/` | State machine, play loop, LED and fiber players |
| `software/src/commands/` | Command-line tools, including `player` and `playerctl` |
| `hardware/` | LED strip (WS2812) and fiber (I2C) drivers from the team's hardware library |

## Build

Needs CMake, a C++17 compiler and the Boost serialization library.

```bash
mkdir build && cd build
cmake ..
cmake --build .
```

Playing a show needs the Raspberry Pi hardware and a loaded light-show file.
