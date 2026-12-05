# 3. Context and Scope

## Business context

The programs are teaching and demo material. They show how to draw shapes, move them over time, and respond to keys. The repo has no users, no accounts and no data.

## Technical context

The programs run as local desktop windows. They do not use a network, a database or a web service. The only external parts are the host compiler, the GLUT and OpenGL libraries, and (in the dev container) the X and VNC software that shows the window.

```mermaid
flowchart LR
    Learner["Learner"] -->|"edits and runs"| VSCode["VS Code with Dev Containers"]
    VSCode -->|"builds and starts"| Container["Dev container from .devcontainer"]
    Container -->|"gcc build of C programs"| Programs["C programs at repo root"]
    Programs -->|"OpenGL calls through GLUT"| Display["Virtual display Xvfb"]
    Display -->|"VNC over port 6080"| Browser["Browser noVNC page"]
    Learner -->|"reads the page"| Browser
```

## Channels

| Channel | Direction | Details |
|---------|-----------|---------|
| Keyboard | In | Esc, P and R in `main.c`. Other programs have no key handling. |
| Window | Out | OpenGL drawing into an 800 by 450 GLUT window |
| Browser view | Out | noVNC page on forwarded port 6080, set up by `.devcontainer/start-vnc.sh` |
| Build | In | `gcc` command documented in `README.md` |

## Scope

In scope: the C programs at the repo root, the girl module, the dev container files, and the guide in `plan.md`. Out of scope: any service, database or deployment.
