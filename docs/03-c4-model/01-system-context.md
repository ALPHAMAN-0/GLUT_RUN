# C4 Level 1: System Context, GLUT_RUN

This diagram shows GLUT_RUN as one box, the two people who use it and the external systems it
depends on. It is for everyone, including people who have never opened the code.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Builds, runs and changes the demo programs"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Keeps the programs and docs in step"])
    glut["<b>GLUT_RUN</b><br/>[Software System]<br/>Five 2D OpenGL demo programs and a dev container"]
    vscode["<b>VS Code with Dev Containers</b><br/>[External System]<br/>Opens and starts the dev container"]
    browser["<b>Web Browser</b><br/>[External System]<br/>Shows the noVNC display of the programs"]
    gl["<b>OpenGL and GLUT Libraries</b><br/>[External System]<br/>Provide the window, input and drawing calls"]
    gcc["<b>GCC Compiler</b><br/>[External System]<br/>Builds each program from its C source"]

    learner -->|"Opens and edits the project using<br/>[VS Code]"| vscode
    maintainer -->|"Edits sources and docs in<br/>[Git]"| glut
    vscode -->|"Starts the container from<br/>[.devcontainer files]"| glut
    learner -->|"Views the desert window in<br/>[HTTP, port 6080]"| browser
    glut -->|"Draws windows through<br/>[OpenGL and GLUT calls]"| gl
    glut -->|"Compiled by<br/>[gcc command line]"| gcc

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class glut c4system
    class vscode,browser,gl,gcc c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Not applicable | Builds, runs and changes the demo programs |
| Maintainer | Person | Not applicable | Keeps the programs and docs in step |
| GLUT_RUN | Software system | C, OpenGL, GLUT | Five 2D demo programs, a girl module and a dev container |
| VS Code with Dev Containers | External system | VS Code, Dev Containers extension | Opens the folder and starts the dev container (`README.md`) |
| Web Browser | External system | noVNC client | Shows the display served on port 6080 (`.devcontainer/start-vnc.sh`) |
| OpenGL and GLUT Libraries | External system | GL, GLU, GLUT or freeglut | Window, input and drawing calls used by every program |
| GCC Compiler | External system | gcc | Compiles the C sources (`README.md` build line) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | VS Code with Dev Containers | Opens and edits the project | VS Code |
| Maintainer | GLUT_RUN | Edits the sources and docs | Git |
| VS Code with Dev Containers | GLUT_RUN | Starts the container from the files in `.devcontainer/` | Dev Containers |
| Learner | Web Browser | Views the desert window | HTTP, port 6080 |
| GLUT_RUN | OpenGL and GLUT Libraries | Draws windows through the library calls | OpenGL and GLUT calls |
| GLUT_RUN | GCC Compiler | Compiles each program | gcc command line |

**Evidence:** `README.md`, `plan.md`, `.devcontainer/devcontainer.json`, `.devcontainer/start-vnc.sh`, `main.c`
