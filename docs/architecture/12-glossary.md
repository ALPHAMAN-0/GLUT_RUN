# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| arc42 | The architecture documentation template used for the files in this folder. |
| ADR | Architecture decision record. Short file in `docs/adr/`. |
| Dev container | A Docker-based development environment that VS Code opens, defined by `.devcontainer/`. |
| freeglut | Open-source GLUT implementation, installed in the dev container. |
| GL, GLU | OpenGL core library and its utility library. Linked with `-lGL` and `-lGLU`. |
| GLUT | OpenGL Utility Toolkit. Provides the window, the input callbacks and the main loop. |
| Immediate mode | Drawing style where each `glBegin` and `glVertex2f` call draws directly. Used in every program. |
| gTime | Time value in `main.c`. The timer adds a fixed step to it on each tick. |
| Girl module | The `player.c` and `player.h` pair. Run cycle, jump and drawing for a side-view figure. |
| Ortho projection | Flat 2D view set by `gluOrtho2D`. Maps the 800 by 450 scene to the window. |
| noVNC | Browser-based VNC client. Serves the container display on port 6080. |
| Xvfb | Virtual X display server. Runs without a real screen. |
| x11vnc | VNC server that shares the Xvfb display. |
| fluxbox | Small window manager, started by `.devcontainer/start-vnc.sh`. |
| websockify | Bridge from browser WebSocket to the VNC port. Serves the noVNC page. |
| Tumbleweed | A moving shape in the desert scene (`drawTumbleweed` in `main.c`). |
| Wrap | Moving an object off one edge and back in at the other edge (`wrapX` in `main.c`). |
| Mermaid | Text notation for diagrams, used in these docs. Renders on GitHub. |
