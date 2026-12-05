# Architecture (arc42)

GLUT_RUN is a set of small C graphics programs built with OpenGL and GLUT. Five programs with their
own `main()` draw 2D scenes in an 800 by 450 window. A girl sprite module is kept alongside them but
is not used by any program yet. The repo has no build manifest and no tests. A dev container runs
the programs in a browser-based display.

| § | Section | Summary |
|---|---------|---------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Five demo programs, two of them animated, and the quality goals inferred from the code |
| 2 | [Architecture constraints](02-architecture-constraints.md) | C, OpenGL and GLUT, 800 by 450 window, Ubuntu 24.04 dev container, no build manifest |
| 3 | [Context and scope](03-context-and-scope.md) | A learner builds and views the programs; no network, no data, no service |
| 4 | [Solution strategy](04-solution-strategy.md) | Immediate-mode OpenGL, one file per program, dev container for the display |
| 5 | [Building block view](05-building-block-view.md) | The five programs, the girl module, the dev container and the prebuilt binaries |
| 6 | [Runtime view](06-runtime-view.md) | The 16 ms timer frame, keyboard input, and the girl's jump (module only) |
| 7 | [Deployment view](07-deployment-view.md) | Desktop run or dev container with Xvfb, x11vnc and noVNC on port 6080 |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Timer-based animation, rendering conventions, no input validation, no persistence |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Links to the five ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality scenarios with a hand-check for each |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Duplicated helpers, unused girl module, include-path risk, VNC without password |
| 12 | [Glossary](12-glossary.md) | GLUT, GLU, freeglut, noVNC, Xvfb and the project terms |

## Quick tour

Read §1, §3, §4 and §5 for a ten-minute overview. Then open the [C4 Level 2 container diagram](../03-c4-model/02-container.md).

**Evidence:** `main.c`, `player.c`, `.devcontainer/devcontainer.json`, `README.md`
