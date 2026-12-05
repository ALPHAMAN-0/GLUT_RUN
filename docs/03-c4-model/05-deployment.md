# C4 Deployment: dev container on the learner's machine

This supplementary diagram shows where the containers run when the programs are used in the dev
container. The repo has no server deployment. The Native option is shown only for the build line in
`plan.md`.

```mermaid
flowchart TB
    subgraph host ["Learner's machine [Deployment node: Docker Desktop and VS Code]"]
        subgraph devcontainer ["Dev Container [Deployment node: Ubuntu 24.04 image]"]
            desertI["<b>Desert Animation</b><br/>[Container: C, GLUT program]"]
            platI["<b>Animated Platformer</b><br/>[Container: C, GLUT program]"]
            display["<b>Virtual display and VNC</b><br/>[Container: Xvfb, fluxbox, x11vnc]<br/>Hosts the windows of the programs"]
            web["<b>noVNC web server</b><br/>[Container: websockify]<br/>Serves the browser view on port 6080"]
        end
        browserI["<b>Web Browser</b><br/>[External System: noVNC client]"]
    end

    desertI -->|"Draws into<br/>[X11 display :0]"| display
    platI -->|"Draws into<br/>[X11 display :0]"| display
    display -->|"Read by<br/>[VNC on port 5900]"| web
    web -->|"Serves the page to<br/>[HTTP, forwarded port 6080]"| browserI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class desertI,platI,display,web c4container
    class browserI c4external
    style host fill:none,stroke:#444444
    style devcontainer fill:none,stroke:#444444
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner's machine | Deployment node | Docker Desktop, VS Code | Runs the container and the browser |
| Dev Container | Deployment node | Ubuntu 24.04 image built from `.devcontainer/Dockerfile` | Holds the compilers, the programs and the display stack |
| Desert Animation, Animated Platformer | Container | C, GLUT | Programs that draw into the virtual display |
| Virtual display and VNC | Container | Xvfb, fluxbox, x11vnc | Virtual screen 1280 by 800 and the VNC server (`.devcontainer/start-vnc.sh`) |
| noVNC web server | Container | websockify, noVNC | Serves the browser page on the forwarded port 6080 |
| Web Browser | External system | noVNC client | Shows the display |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Desert Animation | Virtual display and VNC | Draws the window | X11 display `:0` |
| Animated Platformer | Virtual display and VNC | Draws the window | X11 display `:0` |
| Virtual display and VNC | noVNC web server | Shares the display | VNC on port 5900 |
| noVNC web server | Web Browser | Serves the browser page | HTTP, forwarded port 6080 |

## Notes

- The built binaries are not shown as a separate node. `README.md` builds them in the container terminal, and the repo tracks some prebuilt binaries at its root (see [R8](../02-arc42/11-risks-and-technical-debt.md)).
- Production hosting is not applicable: the programs are not deployed to any server.

**Evidence:** `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `.devcontainer/start-vnc.sh`, `README.md`
