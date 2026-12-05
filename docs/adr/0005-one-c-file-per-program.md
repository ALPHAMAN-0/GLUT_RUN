# ADR-0005: One self-contained C file per program, with no build system

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is not visible in the repo without git history.

## Context

The repo root holds five C programs with their own `main()`: `main.c`, `desert_scene.c`, `platformer_game.c`, `platformer_scene.c` and `platformer_player.c`. Each program repeats small helpers such as `drawRect` and `drawCircle`. The only shared code is `player.c` with `player.h`, and no program includes it. There is no Makefile, CMake file or manifest. `README.md` documents one build command, for `main.c` only.

## Decision

Each program is one flat `.c` file at the repo root. Each file compiles on its own. Shared code is kept in a separate module (`player.c` and `player.h`), and a program uses it only when its build line links that module.

## Alternatives Considered

### Alternative 1: A shared source folder with a Makefile
- **Pros**: No duplicated helpers. One command builds every program.
- **Cons**: More files and more setup for a reader who opens one demo.
- **Why not**: Not stated in the repo. (inferred) `plan.md` asks learners to keep each step in `main.c`, so a single file is easier to explain.

### Alternative 2: One program that switches scenes
- **Pros**: One window and one build.
- **Cons**: Each scene's `main()` and callbacks would have to share one loop.
- **Why not**: Not stated in the repo. (inferred)

## Consequences

### Positive
- Each file can be read and explained on its own.
- A new demo is a new file, with no change to shared build files.

### Negative
- The helpers are copied into several files. `drawPlayer` exists in `player.c` and again in `platformer_player.c`. Fixes must be applied in each copy.
- No single command builds all programs. Only `main.c` has a build line in `README.md`.

### Risks
- The copies drift apart. The `player.c` module is not linked by any program in the repo, so its changes do not reach the programs.
