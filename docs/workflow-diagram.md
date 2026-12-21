# Git Branching and Release Workflow

## Overview

This diagram describes the proposed Git branching strategy for the SWYNEX simulated delivery pipeline project.

```mermaid
flowchart TD
    A["main - Protected Release Branch"]
    B["develop - Integration Branch"]
    C["feature/task-1-workflow"]
    D["Feature Development"]
    E["Local Validation"]
    F["Pull Request to develop"]
    G{"Review and Checks"}
    H["Merge into develop"]
    I["Release Pull Request"]
    J{"Release Approval"}
    K["Merge into main"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -->|Approved| H
    G -->|Changes requested| D
    H --> I
    I --> J
    J -->|Approved| K
    J -->|Rejected| H
```

## Branch Responsibilities

| Branch | Purpose |
|---|---|
| main | Protected release branch |
| develop | Integration branch |
| feature/* | Isolated feature development |

## Release Protection

The proposed release path requires:

1. No direct commits to `main`.
2. Changes must arrive through a pull request.
3. Required validation checks must pass.
4. Review and approval must happen before merging.

## Important Implementation Note

This diagram represents the intended workflow. GitHub branch protection settings and pull-request enforcement must be configured and verified separately.

The diagram does not claim that these protections are already active.
