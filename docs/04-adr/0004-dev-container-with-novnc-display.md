---
status: accepted
date: 2026-06-21
decision-makers: project maintainers
---

# Run the GUI inside a Dev Container with a virtual display and noVNC

## Context and Problem Statement

GLUT programs need an X display to open a window. Learners use different host systems, and
`README.md` gives setup steps for macOS and Windows. How should the programs get one fixed set of
libraries and a display on every host?

## Considered Options

* Dev Container based on Ubuntu 24.04, with Xvfb, fluxbox, x11vnc and noVNC, viewed in a browser
* Install the toolkit natively on each host
* Use an X server on the host, such as XQuartz

## Decision Outcome

Chosen option: "Dev Container with a virtual display and noVNC", because one image gives the same
packages on every host, and the GUI opens in a browser tab with no X server on the host.

### Consequences

* Good, because the same packages are used on every host.
* Good, because the GUI works in a browser tab, with no X server on the host.
* Bad, because Docker Desktop is required, and the first image build takes a few minutes (`README.md`).
* Bad, because rendering is software only, because `.devcontainer/devcontainer.json` sets `LIBGL_ALWAYS_SOFTWARE`.
* Bad, because `.devcontainer/start-vnc.sh` runs x11vnc with `-nopw`, so the VNC server has no password. See [R5 in arc42 §11](../02-arc42/11-risks-and-technical-debt.md).
* Bad, because the `README.md` setup steps ask the reader to create `.devcontainer/` files that already exist, so a reader may overwrite them.

### Confirmation

`.devcontainer/devcontainer.json` builds from `.devcontainer/Dockerfile`, forwards port 6080 and
runs `.devcontainer/start-vnc.sh` as its `postStartCommand`. A change to the display stack needs a
new ADR.

## Pros and Cons of the Options

### Install the toolkit natively on each host

* Good, because no Docker is needed and the start is faster (inferred).
* Bad, because each host needs its own setup. `plan.md` already shows different build lines for macOS and the container (inferred).

### Use an X server on the host, such as XQuartz

* Good, because there is no browser step (inferred).
* Bad, because each host system needs its own setup (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `.devcontainer/start-vnc.sh` (all
first added in commit `d860492`, 2026-06-21), `README.md`. The original reasoning was not
recorded; points marked (inferred) are reconstructed.
