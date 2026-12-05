# C4 Level 4: Code

Not applicable: GLUT_RUN has no domain model. It has no ORM models, schema, migrations or domain
classes. The only state is a few static variables in `main.c` (`gTime`, `gPaused`, `sunAngle`) and
in `player.c` (`gPhase`, `gLift`, `gVel`, `gAir`). Those are described in
[C4 Level 3](03-component.md#girl-module-playerc-and-playerh) and in
[arc42 §8](../02-arc42/08-crosscutting-concepts.md#time-and-animation).

**Evidence:** `main.c`, `player.c`
