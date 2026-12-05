# ADR-0003: Use a fixed 800 by 450 orthographic 2D coordinate system

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is not visible in the repo without git history.

## Context

Every program opens an 800 by 450 window. Every program sets an orthographic projection with `gluOrtho2D` over the same range. Positions are hard-coded in scene units. Examples: the ground band in `main.c` ends at y 110, the sand band runs from 110 to 165, and the sky starts at 165. The sun in `platformer_player.c` is at x 690, y 380. The scenes are drawn by hand, so the layout only works at this size.

## Decision

We use an 800 by 450 coordinate space with the origin at the bottom left. Every scene places its shapes in these units. The window is created at 800 by 450.

## Alternatives Considered

### Alternative 1: Scale the scene to the window size
- **Pros**: Window resizing would keep the layout intact.
- **Cons**: Every coordinate would need a scale factor.
- **Why not**: Not stated in the repo. (inferred) The `reshape` callback in `main.c` keeps the 800 by 450 projection, so a resized window stretches the scene instead.

### Alternative 2: Use pixel coordinates for the real window size
- **Pros**: One unit equals one pixel.
- **Cons**: The layout depends on the window size, which the code does not check.
- **Why not**: Not stated in the repo. (inferred)

## Consequences

### Positive
- Scene positions are simple numbers that match the code and the screenshots in the repo.
- All programs share the same coordinate range, so the same helper shapes fit in each file.

### Negative
- Resizing the window stretches the picture. It does not reflow.
- Each new scene must fit the fixed range.

### Risks
- Changing the size in one file and not the others would make the programs disagree. Each program has its own constants, so this can happen.
