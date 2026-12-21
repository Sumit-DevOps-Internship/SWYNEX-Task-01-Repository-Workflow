# SWYNEX Task 1 — Repository Workflow

## Project Overview

This repository contains the technical implementation for SWYNEX DevOps Internship Task 1: **Set up Repository Workflow**.

The project demonstrates a structured Git branching and release workflow, CSV input validation, reproducible test cases, and documented implementation decisions using the supplied practice dataset.

This is a learning and demonstration project. It uses practice data and synthetic test inputs; it does not interact with production systems.

## Objectives

- Establish a structured Git branching strategy.
- Document a protected release path through pull requests.
- Preserve the supplied practice dataset and create a separate working copy.
- Implement CSV validation using Python.
- Test normal, empty, and constraint-violation inputs.
- Maintain validation evidence and implementation documentation.

## Repository Structure

```text
.
├── data/
│   ├── input/
│   │   ├── data-dictionary.csv
│   │   ├── mock-input.json
│   │   ├── practice-data.csv
│   │   └── validation-template.csv
│   └── output/
│       └── practice-data-working.csv
├── docs/
│   ├── assumptions.md
│   ├── implementation-decisions.md
│   └── workflow-diagram.md
├── evidence/
│   ├── T01-normal-input.log
│   ├── T02-empty-input.log
│   └── T03-constraint-violation.log
├── validation/
│   ├── test-inputs/
│   │   ├── empty.csv
│   │   └── invalid-duration.csv
│   ├── validate_data.py
│   └── validation-results.csv
├── README.md
└── .gitignore

```

## Prerequisites

- Git
- Python 3
- A terminal or command-line environment

The validator uses Python standard-library modules only. No third-party Python packages are required.

Check your installed versions:

```bash
git --version
python3 --version
```

## CSV Validation

The validation script is:

```text
validation/validate_data.py
```

### Usage

```bash
python3 validation/validate_data.py <input-file.csv>
```

### Expected CSV fields

The validator expects these exact headers and their order:

```text
run_id,stage,status,duration_seconds,version
```

### Validation rules

The implementation checks:

1. The input file exists and can be read.
2. The CSV contains the expected headers.
3. At least one data record exists.
4. Required fields are not empty.
5. `duration_seconds` contains an integer.
6. `duration_seconds` is not negative.

The non-negative duration rule is an implementation assumption documented in `docs/assumptions.md`.

### Run the validation cases

**T01 — Normal input**

```bash
python3 validation/validate_data.py data/input/practice-data.csv
```

Expected: PASS, with 24 records checked.

**T02 — Empty input**

```bash
python3 validation/validate_data.py validation/test-inputs/empty.csv
```

Expected: FAIL because the input has no header or records.

**T03 — Constraint violation**

```bash
python3 validation/validate_data.py validation/test-inputs/invalid-duration.csv
```

Expected: FAIL because the test input contains a negative duration.

The validator returns exit code `0` for successful validation and `1` for failed validation.

### Validation evidence

The observed outputs are stored in:

```text
evidence/
```

The test summary is maintained in:

```text
validation/validation-results.csv
```

A test case marked PASS means the validator behaved as expected. For negative test cases, this means the invalid input was correctly rejected.

## Git Branching and Release Workflow

The repository uses three branch levels:

| Branch | Purpose |
|---|---|
| `main` | Protected release branch |
| `develop` | Integration branch |
| `feature/*` and `docs/*` | Individual development work |

### Workflow

1. Create a feature or documentation branch from `develop`.
2. Make and test changes locally.
3. Commit changes with descriptive messages.
4. Push the branch to GitHub.
5. Open a pull request into `develop`.
6. Review and merge the pull request.
7. Open a release pull request from `develop` into `main`.
8. Merge the release pull request after review.

The `main` branch has a GitHub ruleset named `Protect main`, configured to require pull requests and prevent deletion and force pushes.

See `docs/workflow-diagram.md` for the workflow diagram.

## Documentation

| File | Description |
|---|---|
| `docs/assumptions.md` | Data assumptions, constraints and limitations |
| `docs/implementation-decisions.md` | Recorded implementation decisions |
| `docs/workflow-diagram.md` | Git branching and release workflow |
| `validation/validation-results.csv` | Expected and observed validation results |
| `evidence/` | Saved validation command outputs |

## Scope and Limitations

- This is a simulated internship practice implementation.
- Supplied practice data is retained separately from the working copy.
- Synthetic test inputs are used for negative validation cases.
- The validator checks CSV structure and selected field constraints; it does not establish broader business correctness.
- No production deployment or production-system integration is included.
- No GitHub Actions CI pipeline is claimed as implemented or executed.

## Author

**Sumit Shidole**

GitHub: [ItSUMIT-789](https://github.com/ItSUMIT-789)

Organization: [Sumit-DevOps-Internship](https://github.com/Sumit-DevOps-Internship)
