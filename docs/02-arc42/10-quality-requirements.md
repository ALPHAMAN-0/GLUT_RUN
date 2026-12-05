# 10. Quality Requirements

This section lists the quality scenarios that the code implies. The repo states no measurements,
targets or automated tests, so each scenario says how it can be checked by hand.

## Quality tree

```mermaid
flowchart TD
    Quality["Quality"] --> Usability["Usability"]
    Quality --> Maintainability["Maintainability"]
    Quality --> Portability["Portability"]
    Quality --> Reproducibility["Reproducibility"]
    Usability --> Q1["QS-01 Build and run with one command"]
    Usability --> Q2["QS-02 and QS-03 Keys pause and reset the scene"]
    Maintainability --> Q3["QS-04 Each program readable alone"]
    Portability --> Q4["QS-05 and QS-06 Builds on macOS and Linux"]
    Reproducibility --> Q5["QS-07 Same dev container on every host"]
```

## Quality scenarios

| ID | Quality | Scenario | Check by hand | Status | Related requirement |
|----|---------|----------|---------------|--------|---------------------|
| QS-01 | Usability | A learner runs the build line from the README in the dev container and sees the desert window. | Run the command in the container. | Unverified | [FR-10](../05-rtm/README.md#functional-requirements) |
| QS-02 | Usability | The learner presses P, and the scene stops moving. Pressing P again resumes it. | Run `main.c`, press P twice. | Unverified by static reading; the code supports it | [FR-02](../05-rtm/README.md#functional-requirements) |
| QS-03 | Usability | The learner presses R, and the clouds and birds jump back to their start positions. | Run `main.c`, press R. | Unverified by static reading; the code supports it | [FR-03](../05-rtm/README.md#functional-requirements) |
| QS-04 | Maintainability | A learner reads `platformer_game.c` alone and understands each drawing step from the comments. | Read the file. | Met by design (inferred) | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-05 | Portability | `main.c` builds on macOS with the frameworks in `plan.md`. | Run the macOS build line. | Unverified | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-06 | Portability | `main.c` builds in the Linux dev container with the `README.md` line. | Run the line in the container. | At risk: the GLUT include path may not match (see [R3](11-risks-and-technical-debt.md)) | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-07 | Reproducibility | The dev container starts and shows a noVNC page on port 6080. | Reopen the folder in the container. | Unverified | [NFR-04](../05-rtm/README.md#non-functional-requirements) |

## Notes

- Status values come from reading the code. Nothing was compiled or run in this pass.
- Targets are not stated in the repo. None are added here.

**Evidence:** `main.c`, `platformer_game.c`, `platformer_player.c`, `README.md`, `plan.md`, `.devcontainer/devcontainer.json`
