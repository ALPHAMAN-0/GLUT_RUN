# 7. Deployment View

There is no server deployment. The programs run as desktop windows inside a dev container on the learner's machine.

## Dev container

```mermaid
flowchart TD
    Host["Host with Docker Desktop and VS Code"] --> Image["Image built from .devcontainer/Dockerfile"]
    Image --> Start["postStartCommand runs .devcontainer/start-vnc.sh"]
    Start --> Xvfb["Xvfb display 0"]
    Start --> WM["fluxbox window manager"]
    Start --> VNC["x11vnc on the display"]
    Start --> Web["websockify serves noVNC on port 6080"]
    Web --> Browser["Browser tab on forwarded port 6080"]
```

| Item | Value (source) |
|------|----------------|
| Base image | `ubuntu:24.04` (`.devcontainer/Dockerfile`) |
| Packages | build-essential, gdb, freeglut3-dev, libglu1-mesa-dev, mesa-utils, xvfb, x11vnc, fluxbox, novnc, websockify |
| Working directory | /app (WORKDIR in .devcontainer/Dockerfile) |
| Forwarded port | 6080, labelled "noVNC Display" (`.devcontainer/devcontainer.json`) |
| Environment variables | `DISPLAY` and `LIBGL_ALWAYS_SOFTWARE` (set in `.devcontainer/devcontainer.json`; values not copied here) |
| VS Code extension | ms-vscode.cpptools (.devcontainer/devcontainer.json) |
| Virtual screen | 1280 by 800, 24-bit (`.devcontainer/start-vnc.sh`) |
| VNC port | 5900 inside the container, read by websockify (`.devcontainer/start-vnc.sh`) |

The Dockerfile has no `COPY` line for the source code. The repo files are therefore not in the image itself. VS Code normally mounts the workspace into the container (inferred).

## Build and run

The build command in `README.md` is for `main.c` only:

```bash
gcc main.c -o app -lglut -lGLU -lGL && ./app
```

The guide in `plan.md` gives a macOS build line with `-framework GLUT -framework OpenGL`. No build line is documented for the other programs. Build status was not checked: this pass did not compile anything.

## Logs

`.devcontainer/start-vnc.sh` writes its logs to files under the /tmp folder, one each for Xvfb, fluxbox, x11vnc and websockify.

## Related

- [Dev container decision](../adr/0004-dev-container-with-novnc-display.md)
- [Security risk on VNC](11-risks-and-technical-debt.md)
