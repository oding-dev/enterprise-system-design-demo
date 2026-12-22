# UAT & Technical Verification Scenarios / Requirements Traceability

**Status: Planned / not executed.** This is a design case study, not evidence of real stakeholder acceptance or test execution.

## Test data and setup

Use synthetic accounts: E1 employee FIN, E2 employee OPS, M1 manager FIN, M2 manager OPS, C1 coordinator, T1/T2 active technicians, T3 inactive technician, A1 auditor, AD1 admin. Each department used for normal submission has its active manager; negative eligibility scenarios use an explicitly modified synthetic setup. Use active category ACCESS and inactive category OLD. Unless stated, each scenario starts with a fresh request in the required state and the latest version. Date/time inputs use a controlled UTC clock.

| ID | FR | Scenario / action | Expected result |
|---|---|---|---|
| UAT-01 | FR-01, FR-11 | E1 submits valid NORMAL request | 201; unique reference, PENDING_APPROVAL, correct owner/department; one creation event |
| UAT-02 | FR-01 | E1 submits blank title, inactive category, invalid priority, or department without eligible manager (separate variants) | 400; no request created |
| UAT-03 | FR-02, FR-10 | E2 attempts to view E1 request via list/detail/history; anonymous tries list | E1 request absent from E2 list; detail/history 404; anonymous 401 |
| UAT-04 | FR-03, FR-08, FR-11 | M1 approves E1 at 2027-01-04 01:00 UTC with NORMAL priority | APPROVED; due 2027-01-05 01:00 UTC; decision event |
| UAT-05 | FR-03, FR-10 | M2 tries approving E1; M1 attempts rejection without reason; M1 rejects with reason | First denied 404, second 400, valid rejection REJECTED with event |
| UAT-06 | FR-04, FR-10 | E1 cancels pending own request; attempts cancel on separately approved request | CANCELLED on first; 409 on second; unchanged state |
| UAT-07 | FR-05, FR-11 | C1 assigns APPROVED request to T1 | ASSIGNED; T1 visible assignee; event records assignee |
| UAT-08 | FR-05, FR-10 | C1 attempts assign to T3, non-technician, and non-approved request | Invalid assignee 400; invalid state 409; no transition |
| UAT-09 | FR-06, FR-10 | T2 attempts T1 work; T1 starts, submits blank resolution, then valid resolution | Wrong technician denied 404; IN_PROGRESS; blank 400; valid RESOLVED |
| UAT-10 | FR-07, FR-11 | E1 closes own RESOLVED request; subsequently attempts reopen | CLOSED; closure timestamp/event; further mutation 409 |
| UAT-11 | FR-07, FR-08, FR-11 | E1 reopens a separate RESOLVED request after due_at with reason | IN_PROGRESS; assignee/deadline unchanged; resolved_at cleared; previous note remains; overdue |
| UAT-12 | FR-08, FR-09 | Check HIGH/NORMAL/LOW deadlines and exact boundary, then one second later; verify late vs met resolution and excluded states | 8/24/72h; exactly due not overdue; after due overdue; resolution classification correct; pending/rejected/cancelled excluded |
| UAT-13 | FR-02, FR-09, FR-10 | Compare list/dashboard scopes for E1, M1, T1, C1, A1 using same filters | Counts and accessible list agree; no out-of-scope request; auditor cannot mutate |
| UAT-14 | FR-12 | AD1 creates category, repeats code, disables category, tries disabling protected active technician/manager; employee attempts admin mutation | Create/disable valid category; invalid conflicts rejected; historical data retained; employee 403 |
| UAT-15 | FR-13, FR-11 | Two M1 commands race on same pending version (approve vs reject) | Exactly one success; other 409; one new event; final row/event agrees |
| UAT-16 | FR-11 | Simulate failure inserting event after conditional state update | Transaction rolls back; request/version unchanged; no partial state |
| UAT-17 | FR-10, FR-12 | Deactivated actor uses previously valid authenticated session; AD1 attempts self-role change | Both denied 403; no master-data changes; restricted security monitoring may record denied attempts |
| UAT-18 | FR-12 | Try changing active requester role with nonterminal request, transferring last manager with pending requests, and deactivating technician with RESOLVED work; then transfer requester department without changing role | Protected changes return 409; valid transfer preserves requester own access and original department snapshot |
| UAT-19 | FR-11, FR-12, FR-10 | AD1 changes category display name; A1 reads admin change events; E1 attempts same audit endpoint | Master-data change and one sanitized ADMIN_EVENT commit together; auditor sees before/after; employee denied 403; request event history unchanged |
| UAT-20 | FR-02, FR-09 | Filter by inactive category that has historical requests; inspect pagination ordering and filtered dashboard counts | Historical category filter works; results ordered created_at DESC, id DESC; full filtered count matches dashboard total for unchanged dataset; inactive category absent from create options |

All scenarios are **Not Run**. NFR tests must be scheduled separately; approach listed in solution design.

## Verification classification

UAT-01 through UAT-14, UAT-18, UAT-19 and UAT-20 are planned business/functional acceptance scenarios. UAT-15 and UAT-16 are planned integration checks (concurrency and rollback); UAT-17 is a security integration check. Identifiers are retained for traceability; the UAT prefix does not imply that technical checks are business acceptance tests. None has been executed.

## Traceability matrix

| BR | FR | UAT |
|---|---|---|
| BR-01 | FR-01 | UAT-01, UAT-02 |
| BR-01 | FR-02 | UAT-03, UAT-13, UAT-20 |
| BR-01 | FR-04 | UAT-06 |
| BR-02 | FR-03 | UAT-04, UAT-05 |
| BR-03 | FR-05 | UAT-07, UAT-08 |
| BR-03 | FR-06 | UAT-09 |
| BR-04 | FR-07 | UAT-10, UAT-11 |
| BR-05 | FR-08 | UAT-04, UAT-11, UAT-12 |
| BR-05 | FR-09 | UAT-12, UAT-13, UAT-20 |
| BR-06 | FR-10 | UAT-03, UAT-05, UAT-06, UAT-08, UAT-09, UAT-13, UAT-17, UAT-19 |
| BR-06 | FR-11 | UAT-01, UAT-04, UAT-07, UAT-10, UAT-11, UAT-15, UAT-16, UAT-19 |
| BR-07 | FR-12 | UAT-14, UAT-17, UAT-18, UAT-19 |
| BR-06 | FR-13 | UAT-15 |

Coverage: 7/7 business requirements linked to 13/13 functional requirements; all 13 have at least one planned acceptance or technical verification scenario. Coverage indicates traceability, not execution or proof that every edge case is tested.

## Proposed exit criteria

All agreed must-have acceptance scenarios and technical verification checks executed with expected outcomes; no open critical/high defects; stakeholders review outstanding lower-severity issues and approve go-live. No sign-off is claimed here.
