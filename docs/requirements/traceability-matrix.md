# Requirements Traceability Matrix

**Scope**: GLUT_RUN, the C programs at the repo root, the girl module, and the dev container.
**Backfilled**: 2026-12-05, from `README.md`, `plan.md` and the code. The repo has no requirements document or issue list.

## Where the requirements came from

- **Inferred from code**: most functional requirements describe what the code does today.
- **`README.md`**: the build and run steps, and the dev container setup.
- **`plan.md`**: the guide describes features that the code does not have yet. These are listed as not implemented.

## Status legend

| Status | Meaning |
|--------|---------|
| `Implemented` | The code does what the requirement says, as far as static reading shows. |
| `Partial` | Some of the requirement is in the code. Part is missing or not reachable. |
| `Not implemented` | Described in the docs but missing in the code. |
| `Unverified` | Cannot tell from static reading. Needs a build or a run. |

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | The desert program shows an animated desert scene with sky, sun, clouds, birds, mountains, cacti and tumbleweeds. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-c-with-opengl-and-glut.md) | `main.c` | None (no automated test) | Implemented |
| FR-02 | Pressing P pauses and resumes the desert animation. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `main.c` | None (no automated test) | Implemented |
| FR-03 | Pressing R resets the desert time value to zero. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `main.c` | None (no automated test) | Implemented |
| FR-04 | Pressing Esc closes the desert program. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `main.c` | None (no automated test) | Implemented |
| FR-05 | The animated platformer program draws the platformer background with drifting clouds and a girl sprite. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-one-c-file-per-program.md) | `platformer_player.c` | None (no automated test) | Implemented |
| FR-06 | The platformer background program draws a still platformer scene with sky, sun, clouds, mountains, trees, bushes, ground and a box. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `platformer_game.c` | None (no automated test) | Implemented |
| FR-07 | The platformer scene program draws a still scene with floating platforms and crates. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `platformer_scene.c` | None (no automated test) | Implemented |
| FR-08 | The desert variant program draws a still desert scene with waves, hills, rocks and cacti. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `desert_scene.c` | None (no automated test) | Implemented |
| FR-09 | A girl sprite module provides a run cycle, a jump arc, and drawing, through the API in `player.h`. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-one-c-file-per-program.md) | `player.c`, `player.h` | None (no automated test) | Partial: the module is not linked by any program, and its jump has no input path |
| FR-10 | A learner builds and runs the desert program with one `gcc` command in the dev container. | `README.md` | [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-dev-container-with-novnc-display.md) | `main.c`, `.devcontainer/Dockerfile` | None (no automated test) | Unverified: the include path may fail on Linux (see [R3](../architecture/11-risks-and-technical-debt.md)) |
| FR-11 | Pressing the space bar makes the girl jump in the desert scene. | `plan.md` | [§6](../architecture/06-runtime-view.md) | Not found in `main.c`, `player.c` or `platformer_player.c` | None (no automated test) | Not implemented |
| FR-12 | The girl is drawn in the desert scene, and she runs. | `plan.md` | [§5](../architecture/05-building-block-view.md) | Not found in `main.c` (the guide says the code was removed) | None (no automated test) | Not implemented |
| NFR-01 | The window and scene use a fixed 800 by 450 size and a 2D orthographic projection. | Inferred from code | [§4](../architecture/04-solution-strategy.md), [ADR-0003](../adr/0003-fixed-800x450-ortho-coordinates.md) | `main.c`, `desert_scene.c`, `platformer_game.c`, `platformer_scene.c`, `platformer_player.c` | None (no automated test) | Implemented |
| NFR-02 | The desert and platformer animations advance on a 16 ms timer. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `main.c`, `platformer_player.c` | None (no automated test) | Implemented |
| NFR-03 | The programs build on Windows, macOS and Linux. | `README.md`, `plan.md` | [§2](../architecture/02-architecture-constraints.md), [ADR-0002](../adr/0002-c-with-opengl-and-glut.md) | `main.c`, `platformer_scene.c`, `platformer_player.c`, `desert_scene.c`, `platformer_game.c` | None (no automated test) | Partial: include blocks differ between files (see [R4](../architecture/11-risks-and-technical-debt.md)) |
| NFR-04 | A dev container gives the same libraries and a browser view of the display on any host. | `README.md` | [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-dev-container-with-novnc-display.md) | `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `.devcontainer/start-vnc.sh` | None (no automated test) | Unverified: config is present but was not run |

## Coverage summary

- Requirements: 16 in total, 12 functional (FR) and 4 non-functional (NFR).
- Automated tests: 0 of 16 have an automated test. The repo has no test code.
- Status: 10 implemented, 2 partial (FR-09, NFR-03), 2 not implemented (FR-11, FR-12), 2 unverified (FR-10, NFR-04).

## Gaps

### Requirements without tests
- All 16 requirements have no automated test (`None (no automated test)`).

### Documented features missing from the code
- FR-11: space bar jump is described in `plan.md` and not in the code.
- FR-12: the girl in the desert scene is described in `plan.md` and was removed from `main.c`.

### Partial or unreachable features
- FR-09: the girl module is present but no program links it. Its jump cannot be triggered from input.
- NFR-03: include paths differ between files, so some programs may not build on every platform.

### Build paths that are documented or missing
- Only `main.c` has a documented build line in `README.md`. The four other programs and the girl module have none.
- `platformer_app` is a prebuilt binary with no matching source file in the repo.
