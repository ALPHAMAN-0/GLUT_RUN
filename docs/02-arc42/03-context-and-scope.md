# 3. Context and Scope

This section shows who uses the programs, which channels they use, and what is inside the system.

## Business context

| Actor | What it sends to the system | What it gets back |
|-------|-----------------------------|-------------------|
| Learner | Build commands, key presses (Esc, P, R in `main.c`) | Desert window, or a still scene window |
| Maintainer | Source changes to the C files and the dev container files | Changed programs and docs |

The programs are teaching and demo material. They show how to draw shapes, move them over time,
and respond to keys. The repo has no user accounts and no stored data.

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Keyboard | GLUT keyboard callback | Window input (`main.c` only) |
| Window | OpenGL drawing through GLUT | Local desktop window |
| Build | `gcc` command line | Terminal (`README.md`, `plan.md`) |
| Browser view | noVNC over WebSocket, port 6080 forwarded from the dev container | Browser tab (`.devcontainer/start-vnc.sh`) |
| Display server | X11 (Xvfb, x11vnc) inside the container, read by websockify | Local socket inside the container |

The programs do not use a network, a database or a web service. The only external parts are the
C compiler, the GLUT and OpenGL libraries, and (in the dev container) the X and VNC software that
shows the window.

Diagram: [C4 Level 1: System Context](../03-c4-model/01-system-context.md). Every element and
arrow there is backed by a repo file.

## Scope

In scope: the C programs at the repo root, the girl module, the dev container files, and the guide
in `plan.md`. Out of scope: any service, database or deployment.

**Evidence:** `main.c`, `README.md`, `plan.md`, `.devcontainer/devcontainer.json`, `.devcontainer/start-vnc.sh`
