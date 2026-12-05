# 2. Architecture Constraints

## Technical constraints

| Constraint | Evidence |
|------------|----------|
| Language is C | All program and module files are `.c` or `.h` |
| Graphics API is OpenGL fixed-function with GLUT for windows | `glBegin`, `glVertex2f`, `gluOrtho2D`, `glutMainLoop` in `main.c` and the other programs |
| Window and scene size is 800 by 450 | `glutInitWindowSize(800, 450)` in `main.c`; `WIDTH` and `HEIGHT` in the other programs |
| Libraries are GLUT, GLU and GL | `README.md` build line `-lglut -lGLU -lGL` |
| Dev container is Ubuntu 24.04 | `.devcontainer/Dockerfile` (`FROM ubuntu:24.04`) |
| Display is software rendered | `LIBGL_ALWAYS_SOFTWARE` in `.devcontainer/devcontainer.json` |
| No package manager or build manifest | No Makefile, CMake file, package.json or similar at the repo root |

## Organisational constraints

- The repo is flat. There is no src folder, as `ARCHITECTURE.md` also notes.
- The step-by-step guide in `plan.md` is written for a learner who edits `main.c` by hand.
- There is no CI configuration in the repo. No .github folder was found.

## Conventions

- Each program has one `main()`, and one set of callbacks: `display`, `init`, and sometimes `tick`, `update` or `keyboard`.
- Shape helpers are named `drawRect`, `drawCircle`, `drawEllipse`, and `drawX` for each object (`main.c`).
- Animation uses a time value and timer callbacks, not threads. See [08-crosscutting-concepts](08-crosscutting-concepts.md).
- Comments are written as plain-language explanations of each shape.

## Related

- [ADR-0002](../adr/0002-c-with-opengl-and-glut.md), [ADR-0003](../adr/0003-fixed-800x450-ortho-coordinates.md), [ADR-0005](../adr/0005-one-c-file-per-program.md)
