# 4. Solution Strategy

This section gives the main technology choices and how the top quality goals are approached.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Language and drawing | C, fixed-function OpenGL in immediate mode (`glBegin` and `glVertex2f` calls) | [ADR-0002](../04-adr/0002-c-with-opengl-and-glut.md) |
| Window and loop | GLUT callbacks and `glutMainLoop`, from `main()` in each program | [ADR-0002](../04-adr/0002-c-with-opengl-and-glut.md) |
| Coordinates | 800 by 450 orthographic 2D space (`gluOrtho2D(0, 800, 0, 450)`) | [ADR-0003](../04-adr/0003-fixed-800x450-ortho-coordinates.md) |
| Animation | Time value advanced by a fixed 16 ms timer (`glutTimerFunc(16, ...)` in `main.c` and `platformer_player.c`) | Not applicable: no ADR. Simple code choice. |
| Program layout | One flat `.c` file per program, no build system | [ADR-0005](../04-adr/0005-one-c-file-per-program.md) |
| Shared code | Girl module in `player.c` and `player.h`. The header lists the API. No program includes it. | [ADR-0005](../04-adr/0005-one-c-file-per-program.md) |
| Dev environment | Dev container with Xvfb, fluxbox, x11vnc and noVNC | [ADR-0004](../04-adr/0004-dev-container-with-novnc-display.md) |
| Documentation | Records in `docs/04-adr/`, arc42 and C4 in `docs/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

## How the quality goals are met

- **Portability:** the programs use one GLUT include block per file, with platform branches. This is only partly met (see [R3 and R4](11-risks-and-technical-debt.md)).
- **Usability:** one build line in `README.md`, and one dev container that starts the display and the browser view.
- **Maintainability:** each program stands alone, so a learner can read one file. The cost is duplicated helpers.
- **Reproducibility:** the dev container pins Ubuntu 24.04 and its packages.

## Notes

- Shape helpers are copied into each program, not shared. This keeps each file standalone. The cost is duplicated code. See [R1](11-risks-and-technical-debt.md).
- The timer step is fixed. Animation speed therefore depends on how often the timer fires (see [R6](11-risks-and-technical-debt.md)).

**Evidence:** `main.c`, `platformer_player.c`, `desert_scene.c`, `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`
