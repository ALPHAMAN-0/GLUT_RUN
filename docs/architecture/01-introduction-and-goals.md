# 1. Introduction and Goals

## Purpose

GLUT_RUN is a set of small C programs that draw 2D scenes with OpenGL and GLUT. Five programs have their own `main()`. Two of them animate: a desert scene with a sun, clouds, birds, cacti and tumbleweeds, and a platformer scene with drifting clouds and a girl sprite. The other three draw still scenes. A separate module holds a girl sprite with a run cycle and a jump.

## Key features

- Desert scene with animation, pause and reset keys (`main.c`).
- Static desert variant (`desert_scene.c`).
- Static platformer background (`platformer_game.c`) and platformer scene with platforms and crates (`platformer_scene.c`).
- Animated platformer scene with a drawn girl (`platformer_player.c`).
- Reusable girl sprite with a run cycle and a jump arc (`player.c`, `player.h`). No program in the repo calls it yet.
- A dev container that runs the GUI in a browser (`.devcontainer/`).

## Quality goals

The goals below are inferred from the code, the README and the guide in `plan.md`. The repo does not state them.

1. **Easy to run (inferred)**: a learner can build and run a program with one command in the dev container.
2. **Easy to read (inferred)**: each program is one file, with comments that explain each shape. See [ADR-0005](../adr/0005-one-c-file-per-program.md).
3. **Same setup on every host (inferred)**: the dev container gives one set of libraries. See [ADR-0004](../adr/0004-dev-container-with-novnc-display.md).
4. **Portable builds (partly met)**: Windows, macOS and Linux are named in the code and docs, but the include paths do not work the same everywhere. See [11-risks-and-technical-debt](11-risks-and-technical-debt.md).

## Stakeholders

| Role | Interest |
|------|----------|
| Learners who build the programs | Build and run the demos, follow `plan.md`, change the scenes |
| Instructors (inferred from `plan.md`) | Explain the code, check that the steps in the guide work |
| Repo maintainers | Keep the programs building and the docs in step with the code |

## Related

- [Requirements traceability matrix](../requirements/traceability-matrix.md)
- [Glossary](12-glossary.md)
