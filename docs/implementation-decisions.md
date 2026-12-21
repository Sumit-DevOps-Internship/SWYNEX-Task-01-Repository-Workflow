# Implementation Decision Log — SWYNEX Task 1

## Project: Set up Repository Workflow

This document records the technical decisions made during the implementation of the simulated delivery pipeline project.

| ID | Decision | Reason | Status |
|---|---|---|---|
| D001 | Use Git for version control | Track project changes and maintain history | Implemented |
| D002 | Initialize repository with `main` | Establish the initial release branch | Implemented |
| D003 | Separate documentation into `docs/` | Keep project documentation organized | Implemented |
| D004 | Separate original inputs and outputs | Preserve source data and distinguish generated files | Implemented |
| D005 | Maintain a dedicated `validation/` directory | Organize validation records and results | Implemented |
| D006 | Maintain an `evidence/` directory | Store genuine validation logs and screenshots | Directory created |
| D007 | Use `develop` as an integration branch | Separate integration from release | Planned |
| D008 | Use `feature/*` branches for development | Isolate individual changes | Planned |
| D009 | Protect the `main` release branch | Prevent unreviewed direct changes | Planned |
| D010 | Use pull requests for release changes | Enable review and validation before merging | Planned |
| D011 | Preserve original input files | Maintain traceability and reproducibility | Implemented |
| D012 | Record SHA-256 input checksums | Detect accidental changes to supplied inputs | Baseline recorded |

## Branching Strategy

The proposed workflow is:

1. Create feature branches from `develop`.
2. Implement and test changes on feature branches.
3. Open pull requests into `develop`.
4. Review and validate integration changes.
5. Open a release pull request from `develop` into `main`.
6. Merge only after required checks and approvals.

## Implementation Principles

- Preserve original source files.
- Document assumptions before modifying inputs.
- Keep implementation and validation evidence reproducible.
- Do not report unexecuted tests as successful.
- Verify actual GitHub protection settings rather than assuming they exist.

## Change Management

Any change to the proposed architecture, branching strategy, input handling, or validation approach must be recorded in this document with its reason and implementation status.

### D013 — Normalize working-copy line endings

- **Decision:** Normalize the working CSV to LF line endings.
- **Reason:** Git's staged whitespace check identified CRLF carriage-return characters as trailing whitespace.
- **Scope:** Applied only to `data/output/practice-data-working.csv`.
- **Original input:** `data/input/practice-data.csv` was preserved unchanged.
- **Validation:** The normalized working copy was re-staged, and `git diff --cached --check` completed without warnings.
- **Data impact:** No CSV field names or record values were intentionally changed.
