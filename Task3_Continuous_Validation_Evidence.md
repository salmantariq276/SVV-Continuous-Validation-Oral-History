# Task 3: Generate Continuous Validation Evidence

## Scenario: Digital Oral History Archive

Whenever the CI pipeline executes, it should generate and preserve the following evidence. This information helps the development team verify software quality, investigate failures, and track changes between builds.

| Evidence required | Information to be recorded |
|---|---|
| Validation test results | Total number of tests executed, passed, failed, and skipped. Include test names and individual outcomes. |
| Quality check outcomes | Each quality attribute checked, the validation criterion, the expected result, and whether the criterion was satisfied. |
| Failed validation conditions | Name of the failed check, expected and actual result, error message, relevant log output, and failure details. |
| Software version | Git commit identifier (commit SHA), branch name, and build or version identifier. |
| Pipeline execution status | Pipeline run identifier, execution date and time, duration, and final status (successful or failed). |
| Validation report | Overall summary of the pipeline run, quality checks performed, test totals, failures, and final validation status. |

## Evidence Storage and Retention

- Store automated test reports and pipeline logs as CI artifacts.
- Associate every evidence package with its Git commit identifier and pipeline run.
- Preserve failure details so developers can reproduce and investigate problems.
- Keep validation reports available according to the project's artifact-retention policy.
- Do not include passwords, access tokens, or private interview data in logs or reports.

## Example Validation Report Structure

| Report field | Example information |
|---|---|
| Project | Digital Oral History Archive |
| Commit ID | Git commit SHA generated for the submitted change |
| Pipeline status | Successful or Failed |
| Tests executed | Total number of executed tests |
| Tests passed | Number of successful tests |
| Tests failed | Number of unsuccessful tests |
| Quality checks | Functional correctness, reliability, performance, security, maintainability, and usability |
| Failed conditions | Names and details of unsuccessful checks, if any |
| Overall summary | Short summary of the validation results |

## Conclusion

Continuous validation allows the organization to identify software quality problems whenever code changes are submitted. Preserving test results, quality outcomes, failure details, software versions, pipeline status, and validation reports provides traceable evidence of the software's quality throughout development.
