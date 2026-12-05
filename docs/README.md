# GLUT_RUN documentation

GLUT_RUN is a set of small C graphics programs that use OpenGL and GLUT. These docs describe the architecture, the decisions behind it, and the requirements that the code meets.

## What is here

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture docs in 12 sections: goals, constraints, context, building blocks, runtime, deployment, concepts, decisions, quality, risks, glossary |
| [adr/](adr/README.md) | Architecture decision records. Index, template and five records. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements, their design, code, tests and status |

Older notes at the repo root (`../README.md`, `../ARCHITECTURE.md`, `../CLAUDE.md` and the `*.md` component notes) were written earlier. They are not replaced by this folder. Their open points are listed in [11-risks-and-technical-debt](architecture/11-risks-and-technical-debt.md).

## Docs as code

- Docs live in the repo next to the code. They are Markdown files, with Mermaid diagrams that render on GitHub.
- A change to the code and the docs that describe it goes in the same pull request.
- A new architectural decision gets a new ADR in [adr/](adr/README.md). An accepted ADR is never rewritten. Supersede it with a new one and update its status.
- Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
- Paths in backticks must be real repo paths. Mark anything that is inferred rather than read from the code as `(inferred)`.
