# tank_wars

A two-player 2D artillery game in **C++ and OpenGL**, inspired by *Tank Wars*: two tanks drive
over a hilly terrain, aim their cannons and shoot projectiles that follow a ballistic trajectory
and dig craters into the ground.

> It is built on a provided OpenGL framework (`gfx-framework-master`); my code is in
> [`src/lab_m1/tank_wars`](gfx-framework-master/src/lab_m1/tank_wars).

![Gameplay](docs/gameplay.gif)

## Features

- **Terrain** generated as a sum of sine waves and drawn segment by segment.
- **Deformable ground:** a projectile that hits the terrain carves a circular crater into it.
- **Landslides:** steep slopes left by craters slowly level out over time.
- **Tanks that follow the ground:** each tank moves along the terrain and tilts with its slope.
- **Ballistic projectiles** with gravity, and a **trajectory preview** drawn from the cannon.
- **Collisions** of projectiles with the terrain and with the tanks (circle tests).
- **Health bars:** each hit lowers the target's life, and a destroyed tank can no longer shoot.
- All transformations (translation, rotation, scaling) are written by hand as 3x3 matrices.

## Controls

| Action | Player 1 | Player 2 |
|---|---|---|
| Move left / right | `A` / `D` | `←` / `→` |
| Raise / lower the cannon | `W` / `S` | `↑` / `↓` |
| Fire | `Space` | `Enter` |

## Code structure

| File | What it does |
|---|---|
| `tank_wars.cpp` | game loop, rendering and input |
| `lib/field.cpp` | terrain generation, crater deformation and landslides |
| `lib/tank.cpp` | tank shape and position on the terrain |
| `lib/projectile.cpp` | projectile motion and collision tests |
| `lib/objects2D.cpp` | meshes: tank parts, projectile, health bar, trajectory |

## Build and run

```bash
cd gfx-framework-master
mkdir build && cd build
cmake ..
cmake --build .
```

Then run the generated executable from the `build` folder; the framework's
[README](gfx-framework-master/README.md) has the details for each operating system.
