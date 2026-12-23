# Cub3D

Cub3D is a first-person maze exploration game written in C for the 42 / 1337 curriculum. It uses raycasting to turn a two-dimensional tile map into a textured 3D view without a 3D engine.

![Cub3D gameplay showing textured walls and the minimap](docs/gameplay.png)

*Actual gameplay captured from the included `maps/map.cub` on Linux using a virtual X11 display.*

## Features

- Raycast walls with directional textures and configurable floor and ceiling colors.
- First-person movement and rotation, wall collisions, door tiles and an on-screen minimap.
- Map parsing and validation, including required texture identifiers, player spawn and closed boundaries.
- MiniLibX graphics and event loop, with keyboard and mouse input.

## Build and run

Requirements: Linux with a running X11 display, a C compiler, GNU Make, and X11 development libraries. On Debian or Ubuntu, install the required build tools and headers:

```sh
sudo apt install build-essential libx11-dev libxext-dev libxrandr-dev
make -C minilibx-linux
make
./cub3d maps/map.cub
```

Run from the repository root so relative texture paths resolve correctly. In an isolated build, the X11 headers and libraries can instead be supplied through compiler include and library paths.

## Controls

| Input | Action |
| --- | --- |
| W / Up | Move forward |
| S / Down | Move backward |
| A / Left | Rotate left |
| D / Right | Rotate right |
| Mouse | Turn the camera |
| Esc | Exit |

## Source layout

- `game/` – raycasting, rendering, minimap, camera and movement.
- `parser/` – .cub configuration, texture and map validation.
- `gnl/`, `utils/` – file reading, utility functions and resource cleanup.
- `maps/`, `textures/` – sample levels and XPM graphics.
- `minilibx-linux/` – bundled MiniLibX Linux dependency.

## Credits

Collaborative 42 / 1337 project by [aylaaouf](https://github.com/aylaaouf) and [aelasefa](https://github.com/aelasefa). This repository is a fork of [aylaaouf/3D-game](https://github.com/aylaaouf/3D-game). MiniLibX has its own license in the bundled library directory.
