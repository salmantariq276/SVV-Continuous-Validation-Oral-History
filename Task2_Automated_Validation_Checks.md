# Task 2: Develop Automated Validation Checks

## Scenario: Digital Oral History Archive

The following checks are designed to run automatically in the CI pipeline whenever developers submit code changes. The actual result and Pass/Fail status must be filled from a real pipeline execution.

| Quality attribute | Automated validation check | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|
| Functional correctness | Automated test attempts to publish an interview without interviewee permission. | Publication is blocked and an appropriate error is returned. | Pending CI execution | Not run |
| Functional correctness | Automated form-validation test submits an interview without required fields. | The record is rejected and missing fields are reported. | Pending CI execution | Not run |
| Security | Automated public-search test searches for a private or unpublished interview. | The private interview is not included in public results. | Pending CI execution | Not run |
| Security | Automated authorization test requests a private interview as an unauthorized user. | Access is denied. | Pending CI execution | Not run |
| Reliability | Automated test repeatedly saves, updates, and retrieves interview records. | All operations complete without unexpected errors or data loss. | Pending CI execution | Not run |
| Performance | Automated load or response-time test searches a large, predefined interview dataset. | Search response time meets the proposed target of 2 seconds under documented test conditions. | Pending CI execution | Not run |
| Maintainability | CI runs a static code-analysis tool on the submitted code. | No new critical code-quality issues are reported. | Pending CI execution | Not run |
| Usability | Automated form test submits invalid data and checks the validation feedback. | Clear validation messages identify the fields that need correction. | Pending CI execution | Not run |

## How These Checks Fit into CI

1. The pipeline starts when a developer pushes code or creates/updates a pull request.
2. The pipeline checks out the code and installs dependencies.
3. Automated functional, security, reliability, and usability tests execute.
4. Performance tests run against the configured test dataset and environment.
5. Static code analysis checks maintainability.
6. The pipeline records actual outcomes and assigns Pass or Fail to each executed check.
7. Test failures are reported and the pipeline status is updated.

## Result Recording

- **Pass:** The automated check ran and its actual result matched the expected result.
- **Fail:** The automated check ran but its actual result did not match the expected result.
- **Not run:** The check has not yet been executed in a CI pipeline.

**Note:** The actual results above are intentionally marked Pending CI execution because the lab provides a scenario, not an implemented application or pipeline run. Replace these fields with real test output after implementation.
