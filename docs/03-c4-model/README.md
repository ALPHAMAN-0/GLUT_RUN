# C4 model

The C4 model (https://c4model.com) shows the architecture as maps at different zoom levels, like a
map app: from the whole system, down to the parts inside one container. These pages are the only
copy of the diagrams. The [arc42 pages](../02-arc42/README.md) link here instead of repeating them.

| Level | Page | Shows |
|-------|------|-------|
| 1 | [System Context](01-system-context.md) | GLUT_RUN as one box, its people and the external systems it uses |
| 2 | [Container](02-container.md) | The runnable parts: five programs, the girl module and the dev container |
| 3 | [Component](03-component.md) | The main parts inside the desert program, the girl module and the animated platformer |
| 4 | [Code](04-code.md) | Not applicable: no domain model |
| + | [Deployment](05-deployment.md) | Where the dev container runs and how the browser view is reached |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

The legend shows the shapes used in the other pages. The repo has no data store, so the database
shape is only in the legend.

## Notation rules

1. **Every element** shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. **Every arrow** has a label: what it does (a verb phrase) plus the protocol or technology.
3. **Every diagram** has a heading that says its level and scope.
4. **At most about 15 to 20 elements** per diagram. Larger areas are split.
5. **Same names everywhere:** in all levels, in arc42, in the ADRs and in the RTM. The names are: Learner, Maintainer, GLUT_RUN, Desert Animation, Static Desert, Platformer Background, Platformer Scene, Animated Platformer, Girl Module, Dev Container, VS Code with Dev Containers, Web Browser, OpenGL and GLUT Libraries, GCC Compiler.
6. **Only what exists.** Every element and arrow is backed by code or config. Platform behaviour is marked `(inferred)`.

## Project kind

GLUT_RUN is a collection of C programs (a "collection of exercises" and demos). Its containers are
single programs, not services. The dev container is the only long-running part, and it exists only
to show the programs in a browser.

**Evidence:** `main.c`, `desert_scene.c`, `platformer_game.c`, `platformer_scene.c`, `platformer_player.c`, `player.c`, `.devcontainer/devcontainer.json`
