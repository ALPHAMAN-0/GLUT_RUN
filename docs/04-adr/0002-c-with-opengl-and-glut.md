---
status: accepted
date: 2026-06-21
decision-makers: project maintainers
---

# Write the programs in C with OpenGL and GLUT

## Context and Problem Statement

The repo is a set of small graphics demos. Each one draws a scene with immediate-mode calls such
as `glBegin`, `glVertex2f` and `gluOrtho2D`. The window and input loop come from GLUT (`glutInit`,
`glutDisplayFunc`, `glutTimerFunc`, `glutMainLoop`). Which language and graphics libraries should
the demos use?

## Considered Options

* C with fixed-function OpenGL and GLUT
* C++ with the same OpenGL and GLUT calls
* A higher-level graphics library in another language

## Decision Outcome

Chosen option: "C with fixed-function OpenGL and GLUT", because the sources are plain C, the
build line is one `gcc` command (`README.md`), and the code matches the immediate-mode style
taught in `plan.md`.

### Consequences

* Good, because one compiler command builds each program on Linux, and on macOS with the frameworks.
* Good, because the code matches the immediate-mode style taught in `plan.md`.
* Bad, because fixed-function OpenGL is an old API. Shader-based features are not available in this style.
* Bad, because the include paths differ by platform, which causes build problems (see [R3 and R4 in arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because GLUT is in maintenance mode, and some systems ship only freeglut (inferred).

### Confirmation

Every program file is `.c` or `.h` (`git ls-files`). Each program calls `glutInit` and
`glutMainLoop` (for example `main.c` and `desert_scene.c`). A program in another language or
toolkit would need a new ADR.

## Pros and Cons of the Options

### C++ with the same OpenGL and GLUT calls

* Good, because the same libraries are used, with more structure available.
* Bad, because the build line gets longer and the course-style material in `plan.md` is written in C (inferred).

### A higher-level graphics library in another language

* Good, because it needs less boilerplate for shapes and windows (inferred).
* Bad, because it changes the toolchain, so `README.md` and the dev container would change (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `main.c`
and `.devcontainer/Dockerfile` (first added in commit `d860492`, 2026-06-21), `README.md`,
`plan.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
