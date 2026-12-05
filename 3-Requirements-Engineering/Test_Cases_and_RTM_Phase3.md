# HOSTEL MANAGEMENT SYSTEM — UPDATED TEST CASES

## Test Cases and SRS Traceability Update

| Field | Value |
|---|---|
| Project | Hostel Management System |
| Document version | 2.0 |
| Update | Phase 3 test execution and sprint changes |
| Test framework | pytest |
| Test environment | Windows, Python 3.13.0 |
| Test execution | 60 automated tests passed |
| Original baseline | Test_Cases_and_RTM.pdf, Version 1.0 |

## 1. Purpose

This document updates the original test-case baseline following the implementation and testing activities completed during the project sprints.

The original test-case identifiers TP-01 to TP-14 are retained to preserve traceability with the Test Plan and requirements baseline.

Execution statuses are based on the available automated test results and documented performance measurements. A partially verified status is used where the available evidence does not establish every part of a requirement.

## 2. Test Execution Summary

| Metric | Result |
|---|---:|
| Automated tests collected | 60 |
| Tests passed | 60 |
| Tests failed | 0 |
| Test execution duration | 76.38 seconds |
| Overall result | Passed |

The automated test suite covers API, functional, integration, security, transaction-integrity, usability, availability, and architecture checks.

### Test files used

| Test file | Number of tests |
|---|---:|
| tests/test_system.py | 18 |
| tests/test_rooms_allocations.py | 21 |
| tests/test_nfr02_availability.py | 8 |
| tests/test_nfr03_atomicity.py | 5 |
| tests/test_nfr04_usability.py | 6 |
| tests/test_nfr05_architecture.py | 2 |
| **Total** | **60** |

## 3. Functional Test Cases

| ID | Requirement | Test case | Expected result | Actual result / evidence | Status |
|---|---|---|---|---|---|
| TP-01 | FR-01 | Valid authentication | Valid credentials establish an authenticated session and permit protected operations. | Browser login and end-to-end admin workflow passed. Authentication and unauthenticated-access checks passed. Evidence: `test_browser_login_and_end_to_end_admin_workflow`, `test_health_and_unauthenticated_access`. | Passed |
| TP-02 | FR-02 | Create/update student | A student record can be created, updated, and retrieved with the updated details. | Student CRUD, validation, and persistence tests passed. Evidence: `test_student_crud_and_exact_identifier_search`, `test_student_create_update_validation_and_persistence`. | Passed |
| TP-03 | FR-03 | Search student | Searching by student identifier returns the matching record without exposing unrelated records. | Exact-identifier search tests passed. Evidence: `test_student_search_matches_exact_identifier_only`, `test_student_crud_and_exact_identifier_search`. | Passed |
| TP-04 | FR-04 | Create/update room | A room can be created and updated; invalid or duplicate room details are rejected. | Room creation, duplicate prevention, capacity update, retrieval, and validation tests passed. Evidence: `test_fr04_create_room_returns_occupancy_fields`, `test_fr04_duplicate_room_is_rejected`, `test_fr04_update_room_capacity`. | Passed |
| TP-05 | FR-05 | Valid room allocation | An eligible student can be allocated to a room with available capacity, increasing occupancy. | Valid allocation and allocation-list tests passed. Evidence: `test_fr05_allocate_student_to_available_room`, `test_fr05_allocations_listed_with_student_and_room`. | Passed |
| TP-06 | FR-06 | Reject full-room allocation | Allocation to a full room is rejected without changing allocation or capacity state. | Full-room rejection and unchanged-state tests passed. Evidence: `test_fr06_full_room_is_rejected_and_state_is_unchanged`, `test_room_capacity_duplicate_allocation_and_atomic_deallocation`. | Passed |
| TP-07 | FR-06 | Reject duplicate student allocation | A student with an active allocation cannot receive another active allocation. | Duplicate active allocation prevention tests passed. Evidence: `test_fr06_student_cannot_hold_two_active_allocations`, `test_fr05_student_can_be_reallocated_after_deallocation`. | Passed |
| TP-08 | FR-07 | Modify/deallocate allocation | A valid active allocation can be modified or deallocated, and the previous room's capacity is released. | Allocation modification, movement, deallocation, and invalid allocation lifecycle tests passed. Evidence: `test_fr07_modify_allocation_through_web_form`, `test_fr06_move_to_room_with_space_succeeds_and_frees_old_room`, `test_fr06_cannot_modify_or_deallocate_inactive_or_unknown_allocation`. | Passed |
| TP-09 | FR-08 | Occupancy display | Displayed occupied and available room capacity reflects the allocation state. | Room occupancy fields and browser room-page display tests passed. Evidence: `test_fr04_create_room_returns_occupancy_fields`, `test_browser_rooms_page_displays_occupancy_and_availability`. | Passed |
| TP-10 | FR-09, SEC-02 | Student self-view and isolation | A student can access permitted personal data but cannot access another student's protected data or administrator functions. | Student data isolation and authorization tests passed. Evidence: `test_student_cannot_read_other_students_or_admin_functions`, `test_student_can_only_view_own_allocation`. | Passed |

## 4. Non-Functional and Security Test Cases

| ID | Requirement | Test case | Expected result | Actual result / evidence | Status |
|---|---|---|---|---|---|
| TP-11 | NFR-01 | Performance threshold | At least 95% of normal read requests complete within two seconds for 50 concurrent authenticated users. | Preliminary benchmark on 29 October 2026: 97.6% of 500 requests completed within two seconds; P95 latency was 1,544.93 ms. Evidence: `docs/performance-test-results.md`. | Target met (preliminary; outside formal window) |
| TP-12 | NFR-03 | Allocation transaction integrity | Allocation and capacity changes commit together or roll back completely; no partial state remains. | Forced-failure rollback, rejected-allocation state, and concurrent-capacity tests passed. Evidence: `tests/test_nfr03_atomicity.py` (5 tests). | Passed |
| TP-13 | NFR-04 | Allocation workflow usability | A trained administrator completes a valid allocation in no more than five primary data-entry steps after login. | Allocation workflow step-count and usability checks passed. Evidence: `test_tp13_valid_allocation_needs_at_most_five_data_entry_steps`, `tests/test_nfr04_usability.py`. | Passed |
| TP-14 | SEC-01 to SEC-06 | Security control validation | Authentication, authorization, password protection, secure transport, input validation, and security event logging are enforced. | Automated checks passed for authentication, role restrictions, password hashing, hostile-input handling, HTTPS redirect enforcement, and audit events. The available evidence does not independently establish deployed TLS certificate validity or explicitly document every salted-hashing property. | Partially verified |

## 5. Additional Sprint Verification

The following tests were added or expanded during later sprint work. They supplement the original TP-01 to TP-14 baseline.

### 5.1 NFR-02 — Availability

| Test | Verification | Result |
|---|---|---|
| `test_service_hours_are_17_hours_per_day` | Scheduled service hours are calculated correctly. | Passed |
| `test_availability_is_100_percent_without_incidents` | Availability is 100% when there are no incidents. | Passed |
| `test_downtime_reduces_availability` | Incident downtime reduces availability. | Passed |
| `test_maintenance_is_excluded_from_availability` | Announced planned maintenance is excluded. | Passed |
| `test_overlapping_maintenance_is_not_double_counted` | Overlapping maintenance periods are not counted twice. | Passed |
| `test_overlapping_incidents_are_not_double_counted` | Overlapping incidents are not counted twice. | Passed |
| `test_late_announced_maintenance_counts_as_downtime` | Late-announced maintenance is counted as downtime. | Passed |
| `test_outage_overlapping_maintenance_counts_only_uncovered_time` | Only outage time not covered by maintenance is counted. | Passed |

**Note:** These automated checks validate availability calculation logic. They do not establish actual monthly production availability.

### 5.2 NFR-05 — Separation of Concerns

| Test | Verification | Result |
|---|---|---|
| `test_web_layer_does_not_execute_database_queries` | Presentation/web layer does not directly execute database queries. | Passed |
| `test_repository_layer_contains_database_access` | Database access is located in the repository layer. | Passed |

Both architecture checks passed, supporting separation of presentation, application-service, and data-access responsibilities.

## 6. Updated Requirements Traceability Matrix

| Requirement | Test / verification reference | Verification result |
|---|---|---|
| FR-01 | TP-01, TP-14 | Passed for automated authentication checks |
| FR-02 | TP-02 | Passed |
| FR-03 | TP-03 | Passed |
| FR-04 | TP-04 | Passed |
| FR-05 | TP-05 | Passed |
| FR-06 | TP-06, TP-07 | Passed |
| FR-07 | TP-08 | Passed |
| FR-08 | TP-09 | Passed |
| FR-09 | TP-10 | Passed |
| NFR-01 | TP-11 | Target met in preliminary benchmark (29 October 2026) |
| NFR-02 | Additional availability tests | Calculation logic passed; production availability not established |
| NFR-03 | TP-12 | Passed |
| NFR-04 | TP-13 | Passed |
| NFR-05 | Architecture inspection and `tests/test_nfr05_architecture.py` | Passed |
| SEC-01 | TP-10, TP-14 | Passed for automated checks |
| SEC-02 | TP-10, TP-14 | Passed |
| SEC-03 | TP-14 | Password hashing checked; salt property requires separate confirmation |
| SEC-04 | TP-14 | HTTP redirect enforcement checked; deployed TLS certificate not verified |
| SEC-05 | TP-14 | Input validation and injection-related checks passed |
| SEC-06 | TP-14 | Security event logging checks passed |

## 7. Test Coverage Summary

Coverage was generated using pytest-cov with branch coverage enabled.

| Metric | Result |
|---|---:|
| Statements | 1,159 |
| Missed statements | 239 |
| Line coverage | 79.38% |
| Branches | 238 |
| Partially covered branches | 49 |
| Branch coverage | 59.24% |
| Combined Coverage.py summary | 76% |

Detailed reports are available in:

- `docs/Code_Coverage_Report.md`
- `docs/Branch_Coverage_Report.md`
- `docs/coverage.xml`

The HTML coverage report is generated locally under `docs/coverage_html/`.

## 8. Execution Evidence and Limitations

The following project artifacts provide supporting evidence:

- `docs/Unit_Test_Report.md`
- `docs/System_Validation_Report.md`
- `docs/Code_Coverage_Report.md`
- `docs/Branch_Coverage_Report.md`
- `docs/performance-test-results.md`
- `docs/coverage.xml`
- `tests/`

The performance result was measured in a local development environment. It should not be interpreted as a production performance guarantee.

Automated HTTPS redirect checks do not replace verification of a deployed TLS certificate. Similarly, automated availability calculations do not replace continuous production monitoring.

## 9. Final Execution Record

| Item | Result |
|---|---|
| Automated tests | 60 passed |
| Automated test failures | 0 |
| TP-01 to TP-10, TP-12 and TP-13 | Passed based on available automated evidence |
| TP-11 | Performance target met in preliminary benchmark; not executed in the formal testing window |
| TP-14 | Partially verified |
| NFR-02 calculation tests | Passed |
| NFR-05 architecture tests | Passed |
| Code coverage report | Generated |
| Branch coverage report | Generated |

**Overall conclusion:** The automated test suite passed all 60 tests. The functional, performance, transaction-integrity, usability, availability-calculation, and architecture checks have supporting automated evidence. Security validation remains partially verified for deployment-level TLS and explicit salted-password verification.

## References

1. Original Test Cases and SRS Traceability Document, Version 1.0.
2. Requirements Engineering and RTM, `RE_FR_NFR_RTM.md`.
3. Test Plan, `2-Test-Planning/Test_Plan.pdf`.
4. Software Engineering Mini-Project Deliverables Part 3.
5. ISO/IEC/IEEE 29119-3:2021, Software and systems engineering — Software testing — Part 3: Test documentation.
