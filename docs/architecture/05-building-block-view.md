# 5. Building Block View

## Level 1: whole repo

```mermaid
flowchart TD
    DevContainer["Dev container .devcontainer"] -->|"runs display and VNC"| Display["Virtual display"]
    Desert["main.c desert animation"] -->|"uses shapes only"| Shapes["Shape helpers in each file"]
    DesertStatic["desert_scene.c static desert"] -->|"uses shapes only"| Shapes
    PlatGame["platformer_game.c static background"] -->|"uses shapes only"| Shapes
    PlatScene["platformer_scene.c static scene"] -->|"uses shapes only"| Shapes
    PlatPlayer["platformer_player.c animated scene"] -->|"uses shapes only"| Shapes
    PlatPlayer -->|"own copy of girl drawing"| GirlCopy["drawPlayer inside the file"]
    PlayerModule["player.c and player.h girl module"] -.->|"not linked by any program"| PlatPlayer
    Binaries["Prebuilt binaries at repo root"] -.->|"built from the sources, no build file"| Desert
```

The dotted lines show a link that the code does not use. `player.c` is not linked by any program. `drawPlayer` exists twice: once in `player.c` and once in `platformer_player.c`.

## Level 1 table

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Desert animation | Draws and animates the desert. Handles Esc, P and R keys. | `main.c` |
| Static desert | Draws one frame of a desert scene. No animation. | `desert_scene.c` |
| Static platformer background | Draws sky, sun, clouds, mountains, trees, bushes, ground and a box. No animation. | `platformer_game.c` |
| Static platformer scene | Draws a scene with floating platforms and crates. No animation. | `platformer_scene.c` |
| Animated platformer | Draws the platformer background, moves clouds on a timer, and draws the girl. | `platformer_player.c` |
| Girl module | Run cycle, jump arc and girl drawing, behind the API in `player.h`. | `player.c`, `player.h` |
| Dev container | Ubuntu image with compilers and display tools, and the start script. | `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `.devcontainer/start-vnc.sh` |
| Prebuilt binaries | Compiled programs in the repo root. `platformer_app` has no source file. | `main`, `desert_scene`, `platformer_app`, `platformer_game`, `platformer_player` |

## Level 2: `main.c` (desert animation)

Level 2 is given only for `main.c`, because it is the largest file and the only one with keyboard input. The other programs also use shape helpers and one `display` function, but their sections differ and were not mapped in detail.

```mermaid
flowchart TD
    Clock["Timer tick and time value"] --> Wrap["wrapX scrolling helper"]
    Wrap --> Sky["Sky, sun and cloud rows"]
    Sky --> Birds["Bird rows"]
    Birds --> Mount["Mountains"]
    Mount --> Ground["Ground, rocks and small cacti"]
    Ground --> Cacti["Big cacti and skull"]
    Cacti --> Tumble["Tumbleweeds"]
    Keys["Keyboard Esc P R"] --> Clock
```

| Section of `main.c` | Responsibility | Lines (approx.) |
|---------------------|----------------|-----------------|
| Time and wrap | `gTime`, `wrapX` scrolls objects left and back in from the right | 12 to 29 |
| Shape helpers | `drawRect`, `drawEllipse` | 31 to 55 |
| Sky | `drawSky`, `drawSun`, `drawCloud`, `drawCloudRow`, `drawBird`, `drawBirdRow` | 57 to 186 |
| Mountains | `drawMountain`, `drawMountains` | 188 to 246 |
| Ground | `drawGround`, `drawRock`, `drawCactus`, `drawSmallCactus`, `drawTumbleweed`, `drawSkull` | 248 to 474 |
| Assembly | `display`, `tick`, `keyboard`, `reshape`, `init`, `main` | 476 to 603 |

## Related

- Runtime behaviour: [06-runtime-view](06-runtime-view.md)
- Why one file per program: [ADR-0005](../adr/0005-one-c-file-per-program.md)
