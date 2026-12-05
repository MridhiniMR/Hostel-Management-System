# Code Coverage Report

## Project
Hostel Management System

## Objective
To measure the extent of application source code executed by the automated test suite.

## Coverage Configuration

Coverage was measured for the `hms` application package using pytest-cov and Coverage.py, with branch tracking enabled.

The generated reports include:
- HTML: docs/coverage_html/
- XML: docs/coverage.xml

## Overall Results

| Metric | Result |
|---|---:|
| Statements measured | 1,159 |
| Statements missed | 239 |
| Line coverage | 79.38% |
| Combined coverage (Coverage.py terminal summary) | 76% |

## Areas Requiring Additional Testing

| Module | Coverage shown in terminal report |
|---|---:|
| hms/cli.py | 0% |
| hms/web.py | 56% |
| hms/availability/monitor.py | 59% |
| hms/database.py | 71% |
| hms/services.py | 83% |
| hms/security.py | 85% |
| hms/schemas.py | 92% |
| hms/repositories.py | 94% |
| hms/main.py | 96% |
| hms/api.py | 98% |

## Observations

The API, main application, repository and model modules have relatively high measured coverage.

The command-line module has no measured coverage. The web and availability-monitor modules also have significant unexecuted code paths.

## Conclusion

The measured line coverage is 79.38%. Additional tests are recommended for uncovered statements, particularly in the command-line, web and availability-monitor modules.

The HTML report provides line-level details for identifying uncovered code.
