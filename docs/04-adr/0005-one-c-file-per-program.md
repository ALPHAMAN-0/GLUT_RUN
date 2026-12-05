---
status: accepted
date: 2026-06-21
decision-makers: project maintainers
---

# One self-contained C file per program, with no build system

## Context and Problem Statement

The repo root holds five C programs with their own `main()`: `main.c`, `desert_scene.c`,
`platformer_game.c`, `platformer_scene.c` and `platformer_player.c`. Each repeats small helpers
such as `drawRect` and `drawCircle`. The only shared code is `player.c` with `player.h`, and no
program includes it. How should the programs be organised and built?

## Considered Options

* One flat, self-contained `.c` file per program, with no build system
* A shared source folder with a Makefile
* One program that switches between scenes

## Decision Outcome

Chosen option: "One flat, self-contained `.c` file per program", because each file can be read and
explained on its own, which suits the step-by-step material in `plan.md`. Shared code is kept in a
separate module (`player.c` and `player.h`), and a program uses it only when its build line links
that module.

### Consequences

* Good, because each file can be read and explained on its own.
* Good, because a new demo is a new file, with no change to shared build files.
* Bad, because the helpers are copied into several files. `drawPlayer` exists in `player.c` and again in `platformer_player.c`. Fixes must be applied in each copy.
* Bad, because no single command builds all programs. Only `main.c` has a build line in `README.md`.
* Bad, because the copies drift apart, and `player.c` is not linked by any program, so its changes do not reach the programs.

### Confirmation

Each of the five program files at the repo root defines its own `main()`, and no `Makefile`,
CMake file or manifest exists at the root (`git ls-files`). A change that adds a build system or a
shared source folder needs a new ADR.

## Pros and Cons of the Options

### A shared source folder with a Makefile

* Good, because no helper is duplicated and one command builds every program (inferred).
* Bad, because it adds more files and setup for a reader who opens one demo (inferred).

### One program that switches between scenes

* Good, because there is one window and one build (inferred).
* Bad, because each scene's `main()` and callbacks would have to share one loop (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`main.c` (first added in commit `d860492`, 2026-06-21). The second program, `desert_scene.c`, arrived
on 2026-08-17 (commit `d216120`), so the pattern was visible only from that date. `plan.md` asks
learners to keep each step in `main.c`. The original reasoning was not recorded; points marked
(inferred) are reconstructed.
