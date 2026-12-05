# Architecture (arc42)

GLUT_RUN is a set of small C graphics programs built with OpenGL and GLUT. Five programs with their own `main()` draw 2D scenes in an 800 by 450 window. A girl sprite module is kept alongside them but is not used by any program yet. The repo has no build manifest and no tests. A dev container runs the programs in a browser-based display.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

The decision records are in [../adr/](../adr/README.md). The requirements are in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
