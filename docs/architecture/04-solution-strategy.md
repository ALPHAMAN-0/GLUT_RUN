# 4. Solution Strategy

| Area | Choice | Why (source) | ADR |
|------|--------|--------------|-----|
| Language | C | All sources are C | [ADR-0002](../adr/0002-c-with-opengl-and-glut.md) |
| Drawing | Fixed-function OpenGL, immediate mode | `glBegin` and `glVertex2f` calls | [ADR-0002](../adr/0002-c-with-opengl-and-glut.md) |
| Window and loop | GLUT callbacks and `glutMainLoop` | `main()` in each program | [ADR-0002](../adr/0002-c-with-opengl-and-glut.md) |
| Coordinates | 800 by 450 orthographic 2D space | `gluOrtho2D(0, 800, 0, 450)` in each program | [ADR-0003](../adr/0003-fixed-800x450-ortho-coordinates.md) |
| Animation | Time value advanced by a 16 ms timer | `glutTimerFunc(16, ...)` in `main.c` and `platformer_player.c` | Not applicable: no ADR. Simple code choice. |
| Program layout | One flat `.c` file per program, no build system | Five `main()` files at the root, no Makefile | [ADR-0005](../adr/0005-one-c-file-per-program.md) |
| Shared code | Girl module in `player.c` and `player.h` | Header lists the API. No program includes it. | [ADR-0005](../adr/0005-one-c-file-per-program.md) |
| Dev environment | Dev container with Xvfb, fluxbox, x11vnc and noVNC | `.devcontainer/` files | [ADR-0004](../adr/0004-dev-container-with-novnc-display.md) |
| Documentation | Records in `docs/adr/` | This docs set | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## Notes

- Shape helpers are copied into each program, not shared. This keeps each file standalone. The cost is duplicated code. See [11-risks-and-technical-debt](11-risks-and-technical-debt.md).
- The timer step is fixed. Animation speed therefore depends on how often the timer fires (see risk R6 in section 11).
