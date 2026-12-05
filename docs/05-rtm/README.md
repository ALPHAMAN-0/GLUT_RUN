# Requirements Traceability Matrix

The requirements come from `README.md` (build and run steps, dev container), `plan.md` (the guide,
which describes some features the code no longer has) and the code itself. The repo has no
requirements document and no issue list, so most functional requirements are inferred from code.
They were traced against the code at commit `e44cbe1` (2026-12-05), and re-checked on 2026-12-06
during the conversion to this layout. Design links point to the [arc42](../02-arc42/README.md)
sections, the [C4 model](../03-c4-model/README.md) and the [ADRs](../04-adr/README.md).

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The desert program shows an animated desert scene with sky, sun, clouds, birds, mountains, cacti and tumbleweeds. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 Level 3](../03-c4-model/03-component.md#desert-animation-mainc), [ADR-0002](../04-adr/0002-c-with-opengl-and-glut.md) | `main.c` | None (no automated test) | Implemented |
| FR-02 | Pressing P pauses and resumes the desert animation. | Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-2-keyboard-input) | `main.c` | None (no automated test) | Implemented |
| FR-03 | Pressing R resets the desert time value to zero. | Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-2-keyboard-input) | `main.c` | None (no automated test) | Implemented |
| FR-04 | Pressing Esc closes the desert program. | Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-2-keyboard-input) | `main.c` | None (no automated test) | Implemented |
| FR-05 | The animated platformer program draws the platformer background with drifting clouds and a girl sprite. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 Level 2](../03-c4-model/02-container.md), [ADR-0005](../04-adr/0005-one-c-file-per-program.md) | `platformer_player.c` | None (no automated test) | Implemented |
| FR-06 | The platformer background program draws a still platformer scene with sky, sun, clouds, mountains, trees, bushes, ground and a box. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 Level 2](../03-c4-model/02-container.md) | `platformer_game.c` | None (no automated test) | Implemented |
| FR-07 | The platformer scene program draws a still scene with floating platforms and crates. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 Level 2](../03-c4-model/02-container.md) | `platformer_scene.c` | None (no automated test) | Implemented |
| FR-08 | The desert variant program draws a still desert scene with waves, hills, rocks and cacti. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 Level 2](../03-c4-model/02-container.md) | `desert_scene.c` | None (no automated test) | Implemented |
| FR-09 | A girl sprite module provides a run cycle, a jump arc, and drawing, through the API in `player.h`. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 Level 3](../03-c4-model/03-component.md#girl-module-playerc-and-playerh), [ADR-0005](../04-adr/0005-one-c-file-per-program.md) | `player.c`, `player.h` | None (no automated test) | Partial |
| FR-10 | A learner builds and runs the desert program with one `gcc` command in the dev container. | `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-dev-container-with-novnc-display.md) | `main.c`, `.devcontainer/Dockerfile` | None (no automated test) | Unverified |
| FR-11 | Pressing the space bar makes the girl jump in the desert scene. | `plan.md` | [§6](../02-arc42/06-runtime-view.md#scenario-3-a-jump-in-the-girl-module) | Not found in `main.c`, `player.c` or `platformer_player.c` | None (no automated test) | Not implemented |
| FR-12 | The girl is drawn in the desert scene, and she runs. | `plan.md` | [§5](../02-arc42/05-building-block-view.md) | Not found in `main.c` (the guide describes steps that were later removed) | None (no automated test) | Not implemented |
| FR-13 | Desert objects (clouds, birds, cacti, rocks, skull and tumbleweeds) leave on the left and come back in from the right. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#time-and-animation), [C4 Level 3](../03-c4-model/03-component.md#desert-animation-mainc) | `main.c` | None (no automated test) | Implemented |
| FR-14 | In the animated platformer, the clouds drift to the right and wrap back to the left edge. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#time-and-animation), [C4 Level 3](../03-c4-model/03-component.md#animated-platformer-platformer_playerc) | `platformer_player.c` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The window and scene use a fixed 800 by 450 size and a 2D orthographic projection. | Inferred from code | [§4](../02-arc42/04-solution-strategy.md), [ADR-0003](../04-adr/0003-fixed-800x450-ortho-coordinates.md) | `main.c`, `desert_scene.c`, `platformer_game.c`, `platformer_scene.c`, `platformer_player.c` | None (no automated test) | Implemented |
| NFR-02 | The desert and platformer animations advance on a 16 ms timer. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#time-and-animation) | `main.c`, `platformer_player.c` | None (no automated test) | Implemented |
| NFR-03 | The programs build on Windows, macOS and Linux. | `README.md`, `plan.md` | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0002](../04-adr/0002-c-with-opengl-and-glut.md) | `main.c`, `platformer_scene.c`, `platformer_player.c`, `desert_scene.c`, `platformer_game.c` | None (no automated test) | Partial |
| NFR-04 | A dev container gives the same libraries and a browser view of the display on any host. | `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-dev-container-with-novnc-display.md) | `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `.devcontainer/start-vnc.sh` | None (no automated test) | Unverified |
| NFR-05 | The programs read no files, environment variables or network data themselves at run time (static reading finds no file, environment or socket calls in the C sources; GLUT and X read `DISPLAY` internally). | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-authorisation), [§3](../02-arc42/03-context-and-scope.md) | `main.c`, `desert_scene.c`, `platformer_game.c`, `platformer_scene.c`, `platformer_player.c`, `player.c` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 19 (14 FR, 5 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 13 / 2 / 2 / 2 / 0 |

New rows in this version: FR-13, FR-14 and NFR-05. No existing ID was renumbered or reused.

## Gaps

- **No automated test:** all 19 requirements. The repo has no test code and no test command.
- **Stated but not implemented:** FR-11 (space bar jump, described in `plan.md`) and FR-12 (the girl in the desert scene, described in `plan.md`; the code that drew her was removed).
- **Partial:** FR-09 (the girl module is present but no program links it, so its jump cannot be triggered from input) and NFR-03 (include paths differ between files, so some programs may not build on every platform).
- **Unverified:** FR-10 (the documented `main.c` build line uses an include that the Linux dev container may not provide, inferred from the headers; not compiled) and NFR-04 (the container config was not run).
- **Build lines:** only `main.c` has a build line in `README.md`. `plan.md` gives a macOS line and a Linux line for `main.c` with `player.c`. The other four programs have no documented build line. `platformer_app` is a prebuilt binary with no matching source file.
