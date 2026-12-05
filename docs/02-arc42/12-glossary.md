# 12. Glossary

This section defines the domain terms and acronyms used in these docs, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture decision record. Short file in `docs/04-adr/`. |
| arc42 | The architecture documentation template used for the files in `docs/02-arc42/`. |
| C4 | The architecture diagram model (context, container, component, code), used in `docs/03-c4-model/`. |
| Dev container | A Docker-based development environment that VS Code opens, defined by `.devcontainer/`. |
| fluxbox | Small window manager, started by `.devcontainer/start-vnc.sh`. |
| freeglut | Open-source GLUT implementation, installed in the dev container. |
| gTime | Time value in `main.c`. The timer adds a fixed step to it on each tick. |
| GL, GLU | OpenGL core library and its utility library. Linked with `-lGL` and `-lGLU`. |
| GLUT | OpenGL Utility Toolkit. Provides the window, the input callbacks and the main loop. |
| Girl module | The `player.c` and `player.h` pair. Run cycle, jump and drawing for a side-view figure. |
| Immediate mode | Drawing style where each `glBegin` and `glVertex2f` call draws directly. Used in every program. |
| MADR | Markdown Architectural Decision Records, the ADR format used in `docs/04-adr/`. |
| Mermaid | Text notation for diagrams, used in these docs. Renders on GitHub. |
| noVNC | Browser-based VNC client. Serves the container display on port 6080. |
| Ortho projection | Flat 2D view set by `gluOrtho2D`. Maps the 800 by 450 scene to the window. |
| RTM | Requirements traceability matrix, in `docs/05-rtm/README.md`. |
| Tumbleweed | A moving shape in the desert scene (`drawTumbleweed` in `main.c`). |
| Wrap | Moving an object off one edge and back in at the other edge (`wrapX` in `main.c`). |
| x11vnc | VNC server that shares the Xvfb display. |
| Xvfb | Virtual X display server. Runs without a real screen. |
| websockify | Bridge from browser WebSocket to the VNC port. Serves the noVNC page. |

**Evidence:** `main.c`, `player.c`, `.devcontainer/start-vnc.sh`, `.devcontainer/Dockerfile`
