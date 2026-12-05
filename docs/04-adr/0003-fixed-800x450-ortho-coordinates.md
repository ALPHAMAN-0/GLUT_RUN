---
status: accepted
date: 2026-06-21
decision-makers: project maintainers
---

# Use a fixed 800 by 450 orthographic 2D coordinate system

## Context and Problem Statement

Every program opens an 800 by 450 window and sets an orthographic projection over the same range
with `gluOrtho2D`. Positions are hard-coded in scene units. For example, the ground band in
`main.c` ends at y 110, the sand band runs from 110 to 165, and the sky starts at 165. The sun in
`platformer_player.c` is at x 690, y 380. How should scene coordinates map to the window?

## Considered Options

* Fixed 800 by 450 orthographic coordinates, origin at the bottom left
* Scale the scene to the window size
* Use pixel coordinates for the real window size

## Decision Outcome

Chosen option: "Fixed 800 by 450 orthographic coordinates", because every scene is drawn by hand
with hard-coded positions, and the layout only works at this size.

### Consequences

* Good, because scene positions are simple numbers that match the code and the screenshots in the repo.
* Good, because all programs share the same coordinate range, so the same helper shapes fit in each file.
* Bad, because resizing the window stretches the picture. It does not reflow (`reshape` in `main.c` keeps the 800 by 450 projection).
* Bad, because each new scene must fit the fixed range.
* Bad, because each program has its own size constants, so changing the size in one file and not the others would make the programs disagree.

### Confirmation

`glutInitWindowSize(800, 450)` (or `WIDTH` and `HEIGHT` set to 800 and 450) appears in each of the
five program files, and `gluOrtho2D(0, 800, 0, 450)` or the same values through `WIDTH` and
`HEIGHT` in each `init` or `reshape`. A review of a new scene checks that its shapes fit the range.

## Pros and Cons of the Options

### Scale the scene to the window size

* Good, because resizing the window would keep the layout intact (inferred).
* Bad, because every coordinate would need a scale factor (inferred).

### Use pixel coordinates for the real window size

* Good, because one unit equals one pixel (inferred).
* Bad, because the layout depends on the window size, which the code does not check (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `main.c`
(first added in commit `d860492`, 2026-06-21), `desert_scene.c`, `platformer_game.c`,
`platformer_scene.c`, `platformer_player.c`. The original reasoning was not recorded; points marked
(inferred) are reconstructed.
