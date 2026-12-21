# Input Assumptions — SWYNEX Task 1

## 1. Project Context

This project is a simulated delivery pipeline exercise provided as part of the SWYNEX DevOps Internship. The supplied inputs represent a fictional practice case and are not real client data.

## 2. Supplied Input Files

| File | Description |
|---|---|
| practice-data.csv | Original practice dataset containing 24 records |
| data-dictionary.csv | Field definitions and example values |
| mock-input.json | JSON input containing 24 records |
| validation-template.csv | Template for recording validation tests |

## 3. Input Schema

The supplied dataset contains five fields:

| Field | Assumption |
|---|---|
| run_id | Synthetic identifier; preserve as text |
| stage | Fictional pipeline stage |
| status | Fictional run status |
| duration_seconds | Duration measured in seconds |
| version | Version identifier; preserve supplied representation |

## 4. Data Handling Assumptions

- Original input files must remain unchanged.
- Field names must be preserved.
- `run_id` must be treated as text.
- Duration values must retain their seconds unit.
- Missing values must not be silently replaced.
- Any additional test inputs must be clearly labelled synthetic.
- Original and working output files must remain distinguishable.

## 5. Validation Assumptions

Three validation scenarios will be performed:

1. Normal input case.
2. Empty or missing-input case.
3. Constraint-violation case.

Expected and observed results will be recorded separately. A test will only be marked as passed when supported by actual execution evidence.

## 6. Git Workflow Assumptions

The proposed branch structure is:

- `main`: Protected release branch.
- `develop`: Integration branch.
- `feature/*`: Feature development branches.

Changes intended for the release branch will go through pull requests and required validation checks.

Actual branch protection settings will be verified after configuring the remote GitHub repository.

## 7. Limitations

- The dataset is synthetic and does not represent a real production pipeline.
- No real customer records or production credentials are involved.
- GitHub branch protection cannot be demonstrated through local Git alone.
- Validation results will depend on actual executed tests.

## 8. Integrity

SHA-256 checksums of the four supplied input files were recorded before implementation to provide an integrity baseline.

## 9. Additional Validation Constraint

The validator applies an additional implementation-level constraint:

- `duration_seconds` must be a non-negative integer.
- Negative duration values are rejected.

This constraint was introduced to demonstrate constraint-violation handling in T03. It is an implementation assumption and is not explicitly specified as a numeric restriction in the supplied SWYNEX data dictionary.

## 10. Original-to-Output Workflow

The supplied `practice-data.csv` file is preserved in `data/input/`.

A separate working copy was created at:

`data/output/practice-data-working.csv`

The `cmp` command was used to compare the original and working copy. It returned exit code `0`, confirming that both files were byte-for-byte identical at the time of verification.

After the initial comparison, the working copy's line endings were normalized from CRLF to LF to satisfy Git's whitespace checks. This change was limited to line endings; no CSV field names or record values were intentionally modified. The original input was not modified.

No data transformations were applied to the working copy. Only line-ending normalization was performed. No transformations were applied during the initial copy. The working copy provides a separate file for subsequent processing while preserving the supplied source data.

The original input must not be overwritten during validation or processing.
