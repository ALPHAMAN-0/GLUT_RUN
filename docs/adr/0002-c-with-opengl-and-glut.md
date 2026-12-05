# ADR-0002: Write the programs in C with OpenGL and GLUT

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is not visible in the repo without git history.

## Context

The repo is a set of small graphics demos. Each one draws a scene with immediate-mode calls such as `glBegin`, `glVertex2f` and `gluOrtho2D`. The window and input loop come from GLUT (`glutInit`, `glutDisplayFunc`, `glutTimerFunc`, `glutMainLoop`). `README.md` builds with `gcc` and links `-lglut -lGLU -lGL`. The dev container installs `freeglut3-dev` and `libglu1-mesa-dev`. `plan.md` gives a macOS build line with `-framework GLUT -framework OpenGL`.

## Decision

We write the programs in C. They use fixed-function OpenGL for drawing and GLUT for the window, the callbacks and the event loop.

## Alternatives Considered

### Alternative 1: C++ with the same OpenGL and GLUT calls
- **Pros**: Same libraries, more structure available.
- **Cons**: More setup in the build line and more to learn for the course-style material in `plan.md`.
- **Why not**: Not stated in the repo. (inferred) The plain C style suits the step-by-step guide.

### Alternative 2: A higher-level graphics library in another language
- **Pros**: Less boilerplate for shapes and windows.
- **Cons**: Different toolchain. The dev container and the `gcc` command would change.
- **Why not**: Not stated in the repo. (inferred)

## Consequences

### Positive
- One compiler command builds each program on Linux, and on macOS with the frameworks.
- The code matches the immediate-mode style taught in `plan.md`.

### Negative
- Fixed-function OpenGL is old API. New shader-based features are not available in this style.
- The include paths differ by platform, which causes build problems (see [11-risks-and-technical-debt](../architecture/11-risks-and-technical-debt.md)).

### Risks
- The GLUT library is in maintenance mode, and some systems ship only freeglut. (inferred)
