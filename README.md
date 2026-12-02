# SVV – Continuous Validation Evidence in CI Pipelines

## Project Scenario: Digital Oral History Archive

This repository contains the completed tasks for the lab **Continuous Validation Evidence in CI Pipelines**. The scenario is a Digital Oral History Archive used to preserve recorded interviews and make approved interviews available to the public.

## Objectives

- Define measurable software quality validation criteria.
- Design automated checks for the selected quality criteria.
- Identify the evidence that should be generated and preserved during each CI pipeline execution.

## Repository Contents

| File | Description |
|---|---|
| `Task1_Validation_Criteria.md` | Measurable software quality criteria and expected results |
| `Task2_Automated_Validation_Checks.md` | Automated validation checks, expected outcomes, and execution-result fields |
| `Task3_Continuous_Validation_Evidence.md` | Evidence to retain from each CI pipeline run |

## Main Quality Areas

The validation plan covers functional correctness, reliability, performance, security, maintainability, and usability.

## CI Pipeline Overview

Whenever a developer submits a code change, the CI pipeline should:

1. Check out the submitted code.
2. Install the required dependencies.
3. Run automated functional and validation tests.
4. Run security and code-quality checks.
5. Run performance checks where configured.
6. Collect test results, logs, and reports.
7. Mark the pipeline as successful or failed and preserve the evidence.

## Important Note

The automated checks in Task 2 are proposed test designs. No application source code or CI execution results were supplied with the lab task, so actual results are marked **Pending CI execution** rather than being presented as tests that have already run.
