# C4 Level 2: Container, GLUT_RUN

This diagram zooms into GLUT_RUN. It shows the five programs, the girl module and the dev
container. Each program is a separate runnable file. The girl module is a library that no program
links. The repo has no data store.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    browser["<b>Web Browser</b><br/>[External System]"]
    gl["<b>OpenGL and GLUT Libraries</b><br/>[External System]"]
    subgraph boundary ["GLUT_RUN [Software System]"]
        desert["<b>Desert Animation</b><br/>[Container: C, GLUT program]<br/>Animated desert scene with keys P, R and Esc"]
        static_desert["<b>Static Desert</b><br/>[Container: C, GLUT program]<br/>One still desert frame"]
        plat_bg["<b>Platformer Background</b><br/>[Container: C, GLUT program]<br/>One still platformer background"]
        plat_scene["<b>Platformer Scene</b><br/>[Container: C, GLUT program]<br/>One still scene with platforms and crates"]
        plat_anim["<b>Animated Platformer</b><br/>[Container: C, GLUT program]<br/>Platformer scene with drifting clouds and a girl"]
        girl["<b>Girl Module</b><br/>[Container: C library]<br/>Run cycle, jump and drawing. No program links it."]
        devc["<b>Dev Container</b><br/>[Container: Ubuntu 24.04 image]<br/>Runs the display stack and the browser view"]
    end

    learner -->|"Builds and runs the programs in<br/>[terminal]"| devc
    devc -->|"Shows the X display to<br/>[noVNC over HTTP, port 6080]"| browser
    learner -->|"Views the programs in<br/>[browser tab]"| browser
    desert -->|"Draws with<br/>[OpenGL and GLUT calls]"| gl
    static_desert -->|"Draws with<br/>[OpenGL and GLUT calls]"| gl
    plat_bg -->|"Draws with<br/>[OpenGL and GLUT calls]"| gl
    plat_scene -->|"Draws with<br/>[OpenGL and GLUT calls]"| gl
    plat_anim -->|"Draws with<br/>[OpenGL and GLUT calls]"| gl

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class desert,static_desert,plat_bg,plat_scene,plat_anim,girl,devc c4container
    class browser,gl c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Desert Animation | Container | C, GLUT (`main.c`) | Animated desert scene. Handles Esc, P and R. |
| Static Desert | Container | C, GLUT (`desert_scene.c`) | One still desert frame with waves, hills, rocks and cacti |
| Platformer Background | Container | C, GLUT (`platformer_game.c`) | One still platformer background with sky, sun, mountains, trees, bushes, ground and a box |
| Platformer Scene | Container | C, GLUT (`platformer_scene.c`) | One still scene with floating platforms and crates |
| Animated Platformer | Container | C, GLUT (`platformer_player.c`) | Platformer scene with clouds that move on a timer and a standing girl |
| Girl Module | Container | C library (`player.c`, `player.h`) | Run cycle, jump arc and drawing of the girl. No program links it. |
| Dev Container | Container | Ubuntu 24.04, Xvfb, fluxbox, x11vnc, noVNC (`.devcontainer/`) | Provides the compilers, the virtual display and the browser view |
| Learner | Person | Not applicable | Builds and runs the programs |
| Web Browser | External system | noVNC client | Shows the display |
| OpenGL and GLUT Libraries | External system | GL, GLU, GLUT | Drawing and window calls |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Dev Container | Builds and runs the programs | Terminal |
| Dev Container | Web Browser | Shows the X display | noVNC over HTTP, port 6080 |
| Learner | Web Browser | Views the programs | Browser tab |
| Desert Animation | OpenGL and GLUT Libraries | Draws the scene | OpenGL and GLUT calls |
| Static Desert | OpenGL and GLUT Libraries | Draws the scene | OpenGL and GLUT calls |
| Platformer Background | OpenGL and GLUT Libraries | Draws the scene | OpenGL and GLUT calls |
| Platformer Scene | OpenGL and GLUT Libraries | Draws the scene | OpenGL and GLUT calls |
| Animated Platformer | OpenGL and GLUT Libraries | Draws the scene | OpenGL and GLUT calls |

The Girl Module has no relationship in this diagram because no program calls it (see [FR-09](../05-rtm/README.md#functional-requirements)).

**Evidence:** `main.c`, `desert_scene.c`, `platformer_game.c`, `platformer_scene.c`, `platformer_player.c`, `player.c`, `player.h`, `.devcontainer/devcontainer.json`, `.devcontainer/start-vnc.sh`
