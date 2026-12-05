# 1. Introduction and Goals

This section says what GLUT_RUN is, what it must do, and which qualities matter most.

## Purpose

GLUT_RUN is a set of small C programs that draw 2D scenes with OpenGL and GLUT. Five programs
have their own `main()`. Two of them animate: a desert scene with a sun, clouds, birds, cacti and
tumbleweeds (`main.c`), and an animated platformer scene with drifting clouds and a girl sprite
(`platformer_player.c`). The other three draw still scenes. A separate module (`player.c`,
`player.h`) holds a girl sprite with a run cycle and a jump. No program links it.

## Requirements overview

Key features, with their requirement IDs in the [RTM](../05-rtm/README.md):

- Animated desert scene with pause and reset keys (`main.c`). FR-01 to FR-04, FR-13.
- Static desert variant (`desert_scene.c`). FR-08.
- Static platformer background (`platformer_game.c`) and still platformer scene with platforms and crates (`platformer_scene.c`). FR-06, FR-07.
- Animated platformer scene with a drawn girl and drifting clouds (`platformer_player.c`). FR-05, FR-14.
- Reusable girl sprite with a run cycle and a jump arc (`player.c`, `player.h`). No program calls it yet. FR-09.
- A dev container that runs the GUI in a browser (`.devcontainer/`). FR-10, NFR-04.

The full list is in the [requirements traceability matrix](../05-rtm/README.md).

## Quality goals

The goals below are inferred from the code, the README and the guide in `plan.md`. The repo does
not state them. The NFR IDs link to the [RTM non-functional section](../05-rtm/README.md#non-functional-requirements).

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Portability (ISO 25010) (inferred): the programs build on Windows, macOS and Linux | Windows, macOS and Linux are named in the code and docs, but the include paths do not work the same everywhere. NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)). See [R3 and R4](11-risks-and-technical-debt.md). |
| 2 | Usability (ISO 25010) (inferred): a learner can build and run a program with one command in the dev container | The README gives one build line and the dev container sets up the display. FR-10 ([RTM](../05-rtm/README.md#functional-requirements)). |
| 3 | Maintainability (ISO 25010) (inferred): each program is readable on its own | Each program is one file, with comments that explain each shape. See [ADR-0005](../04-adr/0005-one-c-file-per-program.md). |
| 4 | Reproducibility (ISO 25010) (inferred): the same libraries on every host | The dev container gives one set of libraries. NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)). See [ADR-0004](../04-adr/0004-dev-container-with-novnc-display.md). |

## Stakeholders

| Role | Interest |
|------|----------|
| Learner | Builds and runs the demos, follows `plan.md`, changes the scenes |
| Instructor (inferred from `plan.md`) | Explains the code and checks that the steps in the guide work |
| Maintainer | Keeps the programs building and the docs in step with the code |

## Related

- [Requirements traceability matrix](../05-rtm/README.md)
- [C4 Level 1: System Context](../03-c4-model/01-system-context.md)
- [Glossary](12-glossary.md)

**Evidence:** `main.c`, `platformer_player.c`, `player.h`, `README.md`, `plan.md`, `.devcontainer/devcontainer.json`
