# Task 1: Define Software Quality Validation Criteria

## Scenario: Digital Oral History Archive

The system stores recorded interviews, manages interview publication permissions, and makes approved interviews publicly available. The following measurable criteria address the quality problems described in the lab scenario.

| Quality attribute | Validation criterion | Expected result |
|---|---|---|
| Functional correctness | Attempt to publish an interview when the interviewee's permission has not been granted. | The system must block publication and display an appropriate permission error. |
| Functional correctness | Submit an interview record with required information missing, such as its title or interviewee details. | The system must reject the incomplete record and identify the missing required fields. |
| Security | Search for a private or unpublished interview using the public search feature. | Private and unpublished interviews must not appear in public search results. |
| Security | Attempt to access a private interview directly without the required authorization. | The system must deny access to unauthorized users. |
| Reliability | Repeat interview save, update, and retrieval operations under normal conditions. | Operations must complete without unexpected errors, data loss, or corrupted records. |
| Performance | Search a defined test dataset containing a large number of interviews. | Search results must be returned within the agreed performance target (for example, 2 seconds under the defined test conditions). |
| Maintainability | Run automated code-quality analysis on each submitted code change. | The code must satisfy the configured quality rules, with no new critical issues. |
| Usability | Submit a form with missing or invalid interview information. | The system must clearly identify the fields that need correction and provide understandable feedback. |

## Measurement Notes

- Performance should be measured using a fixed test dataset and documented test environment. The 2-second target is a proposed acceptance threshold and should be confirmed by the project team.
- Reliability checks should record the number of successful and failed operations.
- Security checks should verify both public search visibility and direct access permissions.
- Maintainability checks should use the quality rules configured in the project's static-analysis tool.
