# Architecture Decision Records

This folder records the significant technical decisions of GLUT_RUN in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-c-with-opengl-and-glut.md) | Write the programs in C with OpenGL and GLUT | accepted | 2026-06-21 |
| [0003](0003-fixed-800x450-ortho-coordinates.md) | Use a fixed 800 by 450 orthographic 2D coordinate system | accepted | 2026-06-21 |
| [0004](0004-dev-container-with-novnc-display.md) | Run the GUI inside a Dev Container with a virtual display and noVNC | accepted | 2026-06-21 |
| [0005](0005-one-c-file-per-program.md) | One self-contained C file per program, with no build system | accepted | 2026-06-21 |

The dates are the first git evidence for each decision. ADRs 0002 to 0005 were backfilled from the
code on 2026-12-05 and converted to MADR on 2026-12-06. Their "More Information" sections name the
evidence.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
