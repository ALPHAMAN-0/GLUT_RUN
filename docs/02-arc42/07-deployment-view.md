# 7. Deployment View

This section shows how the programs get built and run. There is no server deployment: the programs
run as desktop windows, either on the learner's machine or inside a dev container.

## Dev container

The diagram is [C4 Deployment](../03-c4-model/05-deployment.md).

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
| Working directory | `/app` (`WORKDIR` in `.devcontainer/Dockerfile`) |
| Forwarded port | 6080, labelled "noVNC Display" (`.devcontainer/devcontainer.json`) |
| Environment variables | `DISPLAY` and `LIBGL_ALWAYS_SOFTWARE` (set in `.devcontainer/devcontainer.json`; values not copied here) |
| VS Code extension | `ms-vscode.cpptools` (`.devcontainer/devcontainer.json`) |
| Virtual screen | 1280 by 800, 24-bit (`.devcontainer/start-vnc.sh`) |
| VNC port | 5900, read by websockify (`.devcontainer/start-vnc.sh`) |

The Dockerfile has no `COPY` line for the source code. The repo files are therefore not in the
image itself. VS Code normally mounts the workspace into the container (inferred).

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Learner's machine, native | Compile with the platform's `gcc` and GLUT (`plan.md` macOS line). Not set up by the repo. |
| Dev container | Reopen the folder in the container in VS Code. The browser view is on port 6080. |

No production or preview environment is visible in the repo.

## Build and run

The build command in `README.md` is for `main.c` only:

```bash
gcc main.c -o app -lglut -lGLU -lGL && ./app
```

`plan.md` gives a macOS line with `-framework GLUT -framework OpenGL`, and a Linux line
`gcc main.c player.c -o app -lglut -lGLU -lGL` for the version that links the girl module. No build
line is documented for the other programs. Build status was not checked: this pass did not compile
anything.

The prebuilt binaries in the repo root (`main`, `desert_scene`, `platformer_app`,
`platformer_game`, `platformer_player`) were not produced in this pass and were not run.

## Configuration

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `DISPLAY` | Tells the X display where to draw (set in `.devcontainer/devcontainer.json`) | Yes, in the dev container |
| `LIBGL_ALWAYS_SOFTWARE` | Forces software rendering for OpenGL (set in `.devcontainer/devcontainer.json`) | Set by the dev container |

The C sources read no environment variables themselves.

## Logs

`.devcontainer/start-vnc.sh` writes its logs to files under `/tmp`, one each for Xvfb, fluxbox,
x11vnc and websockify.

## Related

- [Dev container decision](../04-adr/0004-dev-container-with-novnc-display.md)
- [Security risk on VNC](11-risks-and-technical-debt.md) (R5)

**Evidence:** `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `.devcontainer/start-vnc.sh`, `README.md`, `plan.md`, `main.c`
