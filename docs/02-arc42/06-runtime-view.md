# 6. Runtime View

This section follows the three scenarios that matter most, plus the start-up path. Each one is
drawn from the code. None was run during this documentation pass.

## Scenario 1: one frame of the desert animation

GLUT calls `tick` every 16 ms. `tick` moves the time value forward, then asks GLUT to redraw.
`display` draws the whole scene again. Participants match [C4 Level 3](../03-c4-model/03-component.md#desert-animation-mainc).

```mermaid
sequenceDiagram
    participant GLUT
    participant Tick as tick
    participant Display as display
    GLUT->>Tick: timer fires after 16 ms
    alt not paused
        Tick->>Tick: gTime plus 0.016 and sunAngle plus 0.3
    end
    Tick->>GLUT: glutPostRedisplay
    Tick->>GLUT: glutTimerFunc 16 ms again
    GLUT->>Display: redisplay
    Display->>Display: draw sky, sun, clouds, birds, mountains, ground, cacti, tumbleweeds
    Display->>GLUT: glutSwapBuffers
```

## Scenario 2: keyboard input

`keyboard` handles three keys. Other keys do nothing.

```mermaid
sequenceDiagram
    participant User
    participant GLUT
    participant Keyboard as keyboard
    User->>GLUT: presses a key
    GLUT->>Keyboard: key code
    alt Esc
        Keyboard->>GLUT: exit 0
    else P
        Keyboard->>Keyboard: toggle gPaused
    else R
        Keyboard->>Keyboard: set gTime to 0
    end
```

Pause stops `gTime` and `sunAngle`, but the timer keeps redrawing. Reset sets `gTime` to 0. It does
not reset `sunAngle`. Source: `main.c`.

## Scenario 3: a jump in the girl module

This scenario describes the module only. No program calls `playerJump` or `playerUpdate` in the
repo, so this path does not run in any current program. The plan in `plan.md` would wire the space
bar to `playerJump`, but that step is not in the code (see [FR-11](../05-rtm/README.md#functional-requirements)).

```mermaid
sequenceDiagram
    participant Caller as calling program
    participant Girl as player.c
    Caller->>Girl: playerJump
    alt not airborne
        Girl->>Girl: set upward velocity 470 and airborne flag
    end
    loop each frame with dt in seconds
        Caller->>Girl: playerUpdate dt
        Girl->>Girl: apply gravity minus 1500 and update height
        alt height reaches 0
            Girl->>Girl: clear airborne flag
        end
    end
    Caller->>Girl: drawPlayer x y
```

## Startup (all programs)

Each program calls `glutInit`, sets the display mode and window size, creates a window, runs `init`
to set the projection, registers its callbacks, and calls `glutMainLoop`. `main.c` registers
`keyboard` and starts its timer in `main`. `platformer_player.c` starts its cloud timer
(`glutTimerFunc(0, update, 0)`) before the main loop.

## Related

- [Building blocks](05-building-block-view.md)
- [Deployment view: dev container start-up](07-deployment-view.md)

**Evidence:** `main.c`, `player.c`, `platformer_player.c`, `plan.md`
