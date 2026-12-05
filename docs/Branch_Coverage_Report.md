# Branch Coverage Report

## Project
Hostel Management System

## Objective
To measure whether the different decision outcomes and conditional execution paths in the application were exercised by the automated test suite.

## Coverage Configuration

Branch coverage was measured using pytest-cov and Coverage.py with the `--cov-branch` option enabled.

## Results

| Metric | Result |
|---|---:|
| Total branches measured | 238 |
| Partially covered branches | 49 |
| Branch coverage | 59.24% |

## Observations

The results indicate that some conditional paths have not been fully exercised.

Areas with lower overall coverage in the terminal report include:
- `hms/cli.py`
- `hms/web.py`
- `hms/availability/monitor.py`

Additional tests should cover alternate outcomes, invalid inputs, error-handling paths and boundary conditions.

## Conclusion

The measured branch coverage is 59.24%.

Although the automated test suite passed, the branch coverage result indicates that further testing is needed to exercise more conditional paths.

The generated HTML and XML coverage reports can be used to locate specific uncovered branches.
