# System Validation Report

## Project
Hostel Management System

## Objective
To validate the functional and non-functional behaviour of the Hostel Management System against the implemented requirements and test plan.

## Test Execution Summary

| Metric | Result |
|---|---:|
| Automated tests collected | 60 |
| Automated tests passed | 60 |
| Automated tests failed | 0 |
| Overall result | PASS |

## Functional Validation

| Area | Validation performed | Test file |
|---|---|---|
| Application and authentication | Health checks, login, logout and authentication restrictions | test_system.py |
| Student management | Student creation, update, search and validation | test_system.py |
| Room management | Room creation, update, listing, capacity and access restrictions | test_rooms_allocations.py |
| Room allocation | Allocation, modification, deallocation and capacity validation | test_rooms_allocations.py |
| Access control | Student/admin access restrictions and ownership checks | test_system.py |
| Input security | Hostile identifiers, injection-like searches and unauthorized access | test_system.py |

## Non-Functional Validation

| Requirement | Validation performed | Test file or evidence |
|---|---|---|
| NFR-01 Performance | 50 authenticated users and 500 read requests | performance-test-results.md |
| NFR-02 Availability | Service hours, downtime and maintenance calculations | test_nfr02_availability.py |
| NFR-03 Atomicity | Rollback, rejected allocation and concurrent allocation checks | test_nfr03_atomicity.py |
| NFR-04 Usability | Allocation steps, room dropdown and user-friendly messages | test_nfr04_usability.py |
| NFR-05 Architecture | Web-layer database separation and repository-layer access | test_nfr05_architecture.py |

## Performance Validation

The recorded NFR-01 benchmark used 50 authenticated users and 500 read requests.

- Successful requests: 500
- Failed requests: 0
- P95 latency: 1,544.93 ms
- Requests completed under 2 seconds: 97.6%
- Required threshold: 95%

The performance target was met in this local test run.

## Overall Result

All 60 automated tests passed in the recorded test run. The NFR-01 benchmark also met its stated response-time target.

## Limitations

The automated test results represent the local development environment. They do not establish production readiness or guarantee performance under production workloads.

The original test plan's individual test-case execution records and any manual test evidence should be reviewed alongside this report before final submission.

## Execution Date Qualification

The 60-test automated run is believed to have been performed during the formal testing window of 2–6 November 2026. The exact execution timestamp was not retained, so the date is recorded as approximate.

The NFR-01 performance benchmark dated 29 October 2026 is preliminary evidence from before the formal testing window and is reported separately.
