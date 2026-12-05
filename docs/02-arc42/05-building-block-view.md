# 5. Building Block View

This section shows the programs and modules that make up the repo, and what each one contains.
The C4 diagrams are in [03-c4-model](../03-c4-model/README.md).

## Level 1: whole repo

Level 1 is a whitebox of the repo. The diagram is [C4 Level 2: Container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Desert Animation | Draws and animates the desert. Handles Esc, P and R keys. | `main.c` |
| Static Desert | Draws one frame of a desert scene. No animation. | `desert_scene.c` |
| Platformer Background | Draws sky, sun, clouds, mountains, trees, bushes, ground and a box. No animation. | `platformer_game.c` |
| Platformer Scene | Draws a scene with floating platforms and crates. No animation. | `platformer_scene.c` |
| Animated Platformer | Draws the platformer background, moves clouds on a timer, and draws the girl. | `platformer_player.c` |
| Girl Module | Run cycle, jump arc and girl drawing, behind the API in `player.h`. Not linked by any program. | `player.c`, `player.h` |
| Dev Container | Ubuntu image with compilers and display tools, and the start script. | `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `.devcontainer/start-vnc.sh` |
| Prebuilt binaries | Compiled programs in the repo root. `platformer_app` has no source file. | `main`, `desert_scene`, `platformer_app`, `platformer_game`, `platformer_player` |

Links between blocks: each program draws its shapes with its own helper functions. `drawPlayer` is
defined twice, once in `player.c` and once in `platformer_player.c`. The Girl Module is not linked
into any program. Nothing in the repo links the programs to one another.

## Level 2: inside the important blocks

The C4 Level 3 pages show the components of each block: [Desert Animation](../03-c4-model/03-component.md#desert-animation-mainc), [Girl Module](../03-c4-model/03-component.md#girl-module-playerc-and-playerh) and [Animated Platformer](../03-c4-model/03-component.md#animated-platformer-platformer_playerc). The three static programs have a single `display` function and shape helpers, and are not split further.

### Desert Animation (`main.c`)

`main.c` is the largest file and the only one with keyboard input.

| Section of `main.c` | Responsibility | Lines (approx.) |
|---------------------|----------------|-----------------|
| Time and wrap | `gTime`, `wrapX` scrolls objects left and back in from the right | 12 to 29 |
| Shape helpers | `drawRect`, `drawEllipse` | 31 to 55 |
| Sky | `drawSky`, `drawSun`, `drawCloud`, `drawCloudRow`, `drawBird`, `drawBirdRow` | 57 to 186 |
| Mountains | `drawMountain`, `drawMountains` | 188 to 246 |
| Ground | `drawGround`, `drawRock`, `drawCactus`, `drawSmallCactus`, `drawTumbleweed`, `drawSkull` | 248 to 474 |
| Assembly | `display`, `tick`, `keyboard`, `reshape`, `init`, `main` | 476 to 603 |

### Girl Module (`player.c`, `player.h`)

| Function | Responsibility |
|----------|----------------|
| `playerUpdate(dt)` | Advances the run-cycle phase and the jump height. Ignores `dt` of zero or less. |
| `playerJump()` | Starts a jump if she is on the ground. |
| `playerGroundOffset()` | Returns the height above the ground. |
| `playerIsAirborne()` | Returns non-zero while she is in the air. |
| `drawPlayer(x, y)` | Draws her standing on the point (`x`, `y`), with the jump applied. |

### Animated Platformer (`platformer_player.c`)

| Function | Responsibility |
|----------|----------------|
| `update(value)` | Moves four cloud positions on each timer tick and wraps them at 850 and -100. |
| `display()` | Draws the background, the clouds and the girl. |
| `drawPlayer(x, y)` | Draws a standing girl at (200, 92). This is a second copy of the module's drawing code. |

## Important interfaces

- `player.h` is the only interface between files. It declares `drawPlayer`, `playerUpdate`, `playerJump`, `playerGroundOffset` and `playerIsAirborne`.
- GLUT callbacks are the interface to the window system: `display`, `reshape`, `keyboard`, `tick` and `update`.

**Evidence:** `main.c`, `desert_scene.c`, `platformer_game.c`, `platformer_scene.c`, `platformer_player.c`, `player.c`, `player.h`, `.devcontainer/Dockerfile`
