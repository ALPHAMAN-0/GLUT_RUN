# ADR-0004: Run the GUI inside a Dev Container with a virtual display and noVNC

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is not visible in the repo without git history.

## Context

GLUT programs need an X display to open a window. Learners use different host systems, and `README.md` gives setup steps for macOS and Windows. A container gives one fixed set of libraries. The files in `.devcontainer/` set that up: `.devcontainer/Dockerfile` installs the packages, `.devcontainer/devcontainer.json` builds the image, and `.devcontainer/start-vnc.sh` starts a virtual display.

## Decision

We build and run the programs inside a Dev Container based on Ubuntu 24.04. The container starts an Xvfb display, a window manager (fluxbox), an x11vnc server, and websockify with noVNC. Port 6080 is forwarded to the host so the desktop opens in a browser.

## Alternatives Considered

### Alternative 1: Install the toolkit natively on each host
- **Pros**: No Docker needed. Faster start.
- **Cons**: Each host needs its own setup. `plan.md` already shows different build lines for macOS and for the container.
- **Why not**: Not stated in the repo. (inferred)

### Alternative 2: Use an X server on the host, such as XQuartz
- **Pros**: No browser step.
- **Cons**: A different setup on each host system.
- **Why not**: Not stated in the repo. (inferred)

## Consequences

### Positive
- The same packages are used on every host.
- The GUI works in a browser tab, with no X server on the host.

### Negative
- Docker Desktop is required. The first image build takes a few minutes, as `README.md` says.
- Rendering is software only, because `.devcontainer/devcontainer.json` sets `LIBGL_ALWAYS_SOFTWARE`.
- `.devcontainer/start-vnc.sh` runs x11vnc with `-nopw`, so the VNC server has no password. See [11-risks-and-technical-debt](../architecture/11-risks-and-technical-debt.md).

### Risks
- The `README.md` setup steps ask the reader to create `.devcontainer/` files that already exist. A reader may overwrite them.
