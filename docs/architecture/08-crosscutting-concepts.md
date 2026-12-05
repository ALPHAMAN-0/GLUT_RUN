# 8. Crosscutting Concepts

## Authentication and authorisation

Not applicable: the programs have no users, accounts or network access. The VNC server in the dev container has no password (`-nopw` in `.devcontainer/start-vnc.sh`). See [11-risks-and-technical-debt](11-risks-and-technical-debt.md).

## Input handling and validation

- `main.c` reads three keys: Esc (exit), P (toggle pause) and R (reset the time value). Other keys are ignored.
- No other program reads the keyboard or mouse.
- Command-line arguments are passed to `glutInit` and otherwise not read.
- No input is validated because no external input is processed.

## Time and animation

- `main.c` keeps a time value `gTime`. Each timer tick adds 0.016. The sun angle adds 0.3 degrees per tick and wraps at 360.
- Objects move by `wrapX`, which uses the time value and wraps objects at the screen edge.
- `platformer_player.c` moves four cloud positions by a fixed step on each timer tick. It wraps them at 850 and -100.
- `player.c` keeps a run-cycle phase and a jump state. It advances them by the `dt` value passed in by the caller.
- Animation speed depends on the timer rate, not on elapsed wall-clock time. See risk R6 in [11-risks-and-technical-debt](11-risks-and-technical-debt.md).

## Rendering conventions

- Each scene is drawn from back to front in one `display` function. Later calls cover earlier ones.
- `glPushMatrix` and `glPopMatrix` wrap any transform, so a rotation or move does not leak into the next shape.
- Colours are set with `glColor3f` before each shape.
- Circles are 40-sided polygons (`drawCircle`) or 20- or 28-sided polygons in some helpers.
- Blending is on in `main.c` (`GL_SRC_ALPHA`, `GL_ONE_MINUS_SRC_ALPHA`), for the translucent tumbleweed shadow.

## Error handling and logging

- No error checks. The code does not test the return values of `glutCreateWindow`, `glutInit` or the build step.
- No logging in the programs. The start script writes its own logs to files under /tmp.
- Errors show up as the program failing to build or to open a window.

## Persistence

Not applicable: the programs keep no data after they exit. Nothing is saved, and no files are read at run time.

## Configuration

- Scene sizes and positions are constants in the source files.
- The dev container reads two environment variables: `DISPLAY` and `LIBGL_ALWAYS_SOFTWARE`. Names only are documented here.
- No config files, env files or secrets are used.

## Platform handling

- Several files choose the GLUT header by platform (`#ifdef _WIN32`, and `#ifdef __APPLE__` in some files). The branches differ between files. See risk R4 in [11-risks-and-technical-debt](11-risks-and-technical-debt.md).

## Internationalisation

Not applicable: the only user-facing text is the window title in English.

## Related

- [Architecture constraints](02-architecture-constraints.md)
- [Decision records](09-architecture-decisions.md)
