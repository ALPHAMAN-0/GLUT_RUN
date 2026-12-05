# C4 Level 3: Component, the containers with internal structure

This page zooms into the three containers that have meaningful internal structure. The two other
still programs (Static Desert, Platformer Background and Platformer Scene) are one `display` function
and shape helpers each, so no component diagram is drawn for them.

## Desert Animation (main.c)

Scope: the parts inside `main.c`.

```mermaid
flowchart TB
    subgraph desertBoundary ["Desert Animation [Container: C, GLUT]"]
        clock["<b>Timer and Keyboard Handler</b><br/>[Component: GLUT callbacks]<br/>Advances gTime, toggles pause, resets time, exits on Esc"]
        wrap["<b>Scroll Helper</b><br/>[Component: C function]<br/>wrapX moves objects left and back in from the right"]
        shapes["<b>Shape Helpers</b><br/>[Component: C functions]<br/>drawRect and drawEllipse"]
        sky["<b>Sky Drawing</b><br/>[Component: C functions]<br/>Sky, sun, clouds and birds"]
        terrain["<b>Terrain Drawing</b><br/>[Component: C functions]<br/>Mountains and ground"]
        props["<b>Prop Drawing</b><br/>[Component: C functions]<br/>Rocks, cacti, skull and tumbleweeds"]
        scene["<b>Scene Assembly</b><br/>[Component: display, init, reshape, main]<br/>Draws the scene in order and sets up the window"]
    end
    gl["<b>OpenGL and GLUT Libraries</b><br/>[External System]"]

    clock -->|"Triggers redraw through<br/>[glutPostRedisplay]"| scene
    scene -->|"Positions objects with<br/>[wrapX]"| wrap
    scene -->|"Draws the sky with"| sky
    scene -->|"Draws the terrain with"| terrain
    scene -->|"Draws the props with"| props
    sky -->|"Uses"| shapes
    terrain -->|"Uses"| shapes
    props -->|"Uses"| shapes
    scene -->|"Draws through<br/>[OpenGL calls]"| gl

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class clock,wrap,shapes,sky,terrain,props,scene c4component
    class gl c4external
    style desertBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Timer and Keyboard Handler | Component | GLUT callbacks (`tick`, `keyboard`) | Advances `gTime` and `sunAngle` by 0.016 and 0.3 per tick, toggles pause on P, resets `gTime` on R, exits on Esc |
| Scroll Helper | Component | C function (`wrapX`) | Moves an object left and returns it from the right edge |
| Shape Helpers | Component | C functions (`drawRect`, `drawEllipse`) | Basic shapes used by all drawing functions |
| Sky Drawing | Component | `drawSky`, `drawSun`, `drawCloud`, `drawCloudRow`, `drawBird`, `drawBirdRow` | Sky, sun, cloud rows and bird rows |
| Terrain Drawing | Component | `drawMountain`, `drawMountains`, `drawGround` | Mountain range and ground band |
| Prop Drawing | Component | `drawRock`, `drawCactus`, `drawSmallCactus`, `drawSkull`, `drawTumbleweed` | Objects on the ground |
| Scene Assembly | Component | `display`, `init`, `reshape`, `main` | Draws the scene in order, sets the projection, creates the window and starts the loop |
| OpenGL and GLUT Libraries | External system | GL, GLU, GLUT | Drawing and window calls |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Timer and Keyboard Handler | Scene Assembly | Requests a redraw | `glutPostRedisplay` |
| Scene Assembly | Scroll Helper | Positions scrolling objects | C call |
| Scene Assembly | Sky Drawing | Draws the sky | C call |
| Scene Assembly | Terrain Drawing | Draws the terrain | C call |
| Scene Assembly | Prop Drawing | Draws the props | C call |
| Sky Drawing, Terrain Drawing, Prop Drawing | Shape Helpers | Draws each shape | C call |
| Scene Assembly | OpenGL and GLUT Libraries | Draws the scene | OpenGL calls |

**Evidence:** `main.c`

## Girl Module (player.c and player.h)

Scope: the parts of `player.c`, the API in `player.h`. No program links this module.

```mermaid
flowchart TB
    subgraph girlBoundary ["Girl Module [Container: C library]"]
        state["<b>Run and Jump State</b><br/>[Component: static variables]<br/>Run-cycle phase, height, vertical speed and airborne flag"]
        update["<b>Update</b><br/>[Component: playerUpdate and playerJump]<br/>Applies gravity and the jump arc, advances the run cycle"]
        draw["<b>Girl Drawing</b><br/>[Component: drawPlayer]<br/>Draws the girl with the swing from the run cycle"]
    end

    update -->|"Reads and writes"| state
    draw -->|"Reads"| state

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class state,update,draw c4component
    style girlBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Run and Jump State | Component | Static variables in `player.c` | `gPhase` (run cycle), `gLift` (height), `gVel` (vertical speed) and `gAir` (airborne flag) |
| Update | Component | `playerUpdate`, `playerJump` | Gravity of -1500 units per second squared, jump speed 470 units per second, run cadence 10 radians per second |
| Girl Drawing | Component | `drawPlayer` | Draws the girl standing at a point, with the swing and the jump pose |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Update | Run and Jump State | Reads and writes the state | C |
| Girl Drawing | Run and Jump State | Reads the phase and the jump state | C |

**Evidence:** `player.c`, `player.h`

## Animated Platformer (platformer_player.c)

Scope: the parts inside `platformer_player.c`.

```mermaid
flowchart TB
    subgraph platBoundary ["Animated Platformer [Container: C, GLUT]"]
        cloudTimer["<b>Cloud Timer</b><br/>[Component: update]<br/>Moves four clouds on each 16 ms tick and wraps them"]
        scene["<b>Scene Drawing</b><br/>[Component: display and background helpers]<br/>Sky, sun, mountains, trees, bushes, ground, box and clouds"]
        girlDraw["<b>Girl Drawing</b><br/>[Component: drawPlayer]<br/>Draws a standing girl at (200, 92)"]
    end
    gl["<b>OpenGL and GLUT Libraries</b><br/>[External System]"]

    cloudTimer -->|"Triggers redraw through<br/>[glutPostRedisplay]"| scene
    scene -->|"Draws the girl with"| girlDraw
    scene -->|"Draws through<br/>[OpenGL calls]"| gl

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class cloudTimer,scene,girlDraw c4component
    class gl c4external
    style platBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Cloud Timer | Component | `update` | Moves clouds 1 to 4 by 0.5, 0.7, 0.6 and 0.8 per tick, wraps them at 850 and -100 |
| Scene Drawing | Component | `display`, `drawSky`, `drawMountains`, `drawGround`, `drawBox` and others | Draws the background, the clouds and the girl |
| Girl Drawing | Component | `drawPlayer` | Draws a standing girl at (200, 92). This is a second copy of the girl drawing code in `player.c`. |
| OpenGL and GLUT Libraries | External system | GL, GLU, GLUT | Drawing and window calls |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Cloud Timer | Scene Drawing | Requests a redraw | `glutPostRedisplay` |
| Scene Drawing | Girl Drawing | Draws the girl | C call |
| Scene Drawing | OpenGL and GLUT Libraries | Draws the scene | OpenGL calls |

**Evidence:** `platformer_player.c`, `player.c`
