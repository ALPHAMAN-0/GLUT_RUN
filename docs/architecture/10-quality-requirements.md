# 10. Quality Requirements

No measurements exist in the repo. No automated tests, benchmarks or timing records were found. The scenarios below describe the intended behaviour from the code. Each one states how it would be checked by hand.

## Quality tree

```mermaid
flowchart TD
    Quality["Quality"] --> Usability["Usability"]
    Quality --> Maintainability["Maintainability"]
    Quality --> Portability["Portability"]
    Quality --> Reproducibility["Reproducibility"]
    Usability --> Q1["Build and run with one command"]
    Usability --> Q2["Keys pause and reset the scene"]
    Maintainability --> Q3["Each program readable alone"]
    Portability --> Q4["Builds on Linux, macOS and Windows"]
    Reproducibility --> Q5["Same dev container on every host"]
```

## Quality scenarios

| ID | Quality | Scenario | Check by hand | Status |
|----|---------|----------|---------------|--------|
| QS-01 | Usability | A learner runs the build line from the README in the dev container and sees the desert window. | Run the command in the container. | Unverified |
| QS-02 | Usability | The learner presses P, and the scene stops moving. Pressing P again resumes it. | Run `main.c`, press P twice. | Unverified by static reading; the code supports it |
| QS-03 | Usability | The learner presses R, and the clouds and birds jump back to their start positions. | Run `main.c`, press R. | Unverified by static reading; the code supports it |
| QS-04 | Maintainability | A learner reads `platformer_game.c` alone and understands each drawing step from the comments. | Read the file. | Met by design (inferred) |
| QS-05 | Portability | `main.c` builds on macOS with the frameworks in `plan.md`. | Run the macOS build line. | Unverified |
| QS-06 | Portability | `main.c` builds in the Linux dev container with the `README.md` line. | Run the line in the container. | At risk: the include path may not match (see R4) |
| QS-07 | Reproducibility | The dev container starts and shows a noVNC page on port 6080. | Reopen the folder in the container. | Unverified |

## Notes

- Status values come from reading the code. Nothing was compiled or run in this pass.
- Targets are not stated in the repo. None are added here.
