# 11. Risks and Technical Debt

Each risk comes from reading the code and config. None was reproduced: this pass compiled and ran nothing. Items marked (inferred) follow from the code but were not tested.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R1 | Shape helpers are copied into each program. | `drawRect` and `drawCircle` appear in `platformer_game.c`, `platformer_scene.c` and `platformer_player.c`. `drawPlayer` exists in `player.c` and again in `platformer_player.c`. | Move shared helpers into one header, after checking that each file still builds alone. See [ADR-0005](../adr/0005-one-c-file-per-program.md). |
| R2 | The girl module is not used. | `player.c` and `player.h` exist, but no program includes or links them. `plan.md` describes the steps to add them to `main.c`. | Either add the link to the build line and wire the jump key, or remove the module from the tree after review. |
| R3 | Desert build command may fail on Linux (inferred). | `main.c` and `player.c` select the macOS-style GLUT header for every platform except Windows. The dev container installs freeglut, which provides the Linux-style GL header. The documented build line uses `main.c`. | Use the same `__APPLE__` include block as `platformer_scene.c` and `platformer_player.c`. Check by building in the container. |
| R4 | GLUT include blocks differ between files. | `desert_scene.c` and `platformer_game.c` include the Linux-style GL header with no macOS branch. `platformer_scene.c` and `platformer_player.c` use `__APPLE__`. `main.c` and `player.c` use `_WIN32` only. | Use one include block for all files. |
| R5 | VNC server has no password. | `.devcontainer/start-vnc.sh` runs `x11vnc` with `-nopw`. Port 5900 is read by websockify inside the container. Exposure beyond the container is (inferred) limited to what the dev container forwards. | Add a VNC password, or bind x11vnc to localhost, if the container may be reached from other machines. |
| R6 | Animation speed depends on the timer rate. | `tick` in `main.c` adds a fixed 0.016 per call, not elapsed time. | Use elapsed wall-clock time for `gTime` if constant speed matters. |
| R7 | No build file, no tests, no CI. | No Makefile, manifest, test folder or CI config at the repo root. `README.md` documents one build line. | Add a build script and a short build check. Tests are not feasible for graphics output without extra tooling (inferred). |
| R8 | Prebuilt binaries sit in the repo root, and `platformer_app` has no source file. | `main`, `desert_scene`, `platformer_app`, `platformer_game`, `platformer_player` are at the root. `.gitignore` lists only `node_modules`. Whether these files are tracked by git was not checked (no git access in this pass). | Rebuild from source, and add build output names to `.gitignore` if they are not meant to be tracked. Find the source of `platformer_app`. |
| R9 | Root notes may be out of date. | `ARCHITECTURE.md`, `CLAUDE.md` and the root `*.md` component notes were written by an earlier pass. They say several files were not read and list links marked "TODO: verify". | Review and update, or remove, after the maintainers decide. This docs set does not edit them. |
| R10 | Setup steps in `README.md` assume the dev container files do not exist. | `README.md` tells the reader to create the files. The files already exist in `.devcontainer/`. | Rewrite the setup steps to open the existing files. See [ADR-0004](../adr/0004-dev-container-with-novnc-display.md). |
| R11 | No error checks. | Window creation and build steps are not checked. | Add checks where it helps learners, or accept the risk for demo code. |

## Related

- [Quality scenario QS-06](10-quality-requirements.md)
- [Requirements gaps](../requirements/traceability-matrix.md#gaps)
