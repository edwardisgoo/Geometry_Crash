# Geometry Crash

A side-scrolling platformer game built with C++ and Allegro 5, inspired by Geometry Dash. Navigate a geometric character through obstacle-filled levels by jumping over spikes and using power-ups to reach the goal.

**Course Project:** I2P(II) 2025 Mini Project 2

**Contributors:**
- 葉子毅 (112062314) — Tiles, UI, collision detection, hitboxes, navigation, game logic
- 盧昱辰 ethanlu941028 (113062327) — Scenes, player jump physics, map editor

---

## Gameplay

The player controls a rotating square that automatically moves forward. The objective is to reach the end of the level without hitting any spikes.

### Controls

| Key | Action |
|-----|--------|
| `Space` / `Up Arrow` | Jump |
| `Escape` | Pause |

### Tile Types

| Tile | Effect |
|------|--------|
| Ground | Platform to land on |
| Spike | Instant death — restart from beginning |
| Flip Orb | Reverses gravity (player flips upside down) |
| Jump Orb | Launches the player upward with a boost |
| Speed Up | Increases scroll speed |
| Speed Down | Decreases scroll speed |

---

## Screenshots

> *(Add screenshots of the title screen, gameplay, and win screen here)*

---

## Getting Started

### Prerequisites

**Linux (Ubuntu/Debian):**
```bash
sudo apt-get install liballegro5-dev liballegro-acodec5-dev \
  liballegro-audio5-dev liballegro-image5-dev liballegro-ttf5-dev
```

**Windows:**
- Allegro 5 installed at `C:/allegro/`
- The bundled `allegro_monolith-5.2.dll` in the repo root is used at runtime.

**Build tools required:** CMake 3.27+, a C++17 compiler (GCC/Clang/MSVC), and Ninja (optional but recommended).

### Build & Run

```bash
# Configure
make load

# Compile
make build

# Run
make run
```

Or manually with CMake:

```bash
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Debug -G "Ninja" ..
cmake --build . -j 8
./2025_I2P2_TowerDefense
```

---

## Project Structure

```
Geometry_Crash/
├── Engine/          # Core engine: game loop, scene manager, asset loader, audio
├── Entities/        # Game objects: player, tiles, orbs, level
├── States/          # Game screens: title, gameplay, stage select, pause, win, death
├── UI/Component/    # Reusable UI widgets: buttons, labels, sliders, images
├── Utils/           # Config constants, timer utilities
├── Resource/        # Assets: level maps, images, audio, fonts
├── CMakeLists.txt
├── Makefile
└── main.cpp
```

---

## Features

- **Physics system** — gravity, jump buffering (0.1s input forgiveness window), and upside-down mode
- **Procedural level scrolling** at 520 px/s across a 509-column tile map
- **Multiple game states** — title screen, stage select, gameplay, pause, settings, win, and death screens
- **Settings menu** — adjustable BGM volume, hitbox visualization toggle, cheat mode
- **Debug hitboxes** — toggle in settings to visualize collision shapes during gameplay

---

## Technical Details

| Property | Value |
|----------|-------|
| Language | C++17 |
| Graphics / Audio | Allegro 5 |
| Build System | CMake + Ninja |
| Window Resolution | 1600 × 832 px |
| Target FPS | 60 |
| Tile Size | 64 × 64 px |
| Level Dimensions | 509 cols × 15 rows |
| Gravity | 2300 px/s² |
| Jump Speed | 806 px/s (upward) |

---

## License

This project was created for academic purposes. All game assets are either original or used for educational use only.
