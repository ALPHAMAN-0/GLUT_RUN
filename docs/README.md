# GLUT_RUN: documentation

GLUT_RUN is a set of small C graphics programs that use OpenGL and GLUT, for learners who build
and run them in a dev container. The main technology is C with GLUT and fixed-function OpenGL.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/`. This documentation does not replace them, and they were not edited.

- [README.md](../README.md): the project's own build and dev container notes.
- [ARCHITECTURE.md](../ARCHITECTURE.md), [CLAUDE.md](../CLAUDE.md): notes written by an earlier pass. Some points are still to verify (see [R9](02-arc42/11-risks-and-technical-debt.md)).
- [plan.md](../plan.md): a step-by-step guide for putting the girl back into `main.c`.
- [Instruction.md](../Instruction.md): an earlier prompt for writing the root notes.
- Root component notes: [MainEntry.md](../MainEntry.md), [DesertSceneVariant.md](../DesertSceneVariant.md), [PlatformerGame.md](../PlatformerGame.md), [PlatformerPlayer.md](../PlatformerPlayer.md), [PlatformerScene.md](../PlatformerScene.md), [PlayerModule.md](../PlayerModule.md), [DevContainer.md](../DevContainer.md).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `e44cbe1` | Whole repository. Migrated from the 2026-12-05 layout: facts re-checked against the code, ADRs converted to MADR, C4 model added, RTM extended. |
