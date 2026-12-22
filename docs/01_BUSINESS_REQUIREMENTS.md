# Business Requirements Document (BRD)

**Version:** 1.1 draft | **Status:** Proposed case-study baseline

## 1. Context and problem statement

A fictional organization uses email and chat to receive internal IT service requests. Managers cannot easily track decisions; the service desk lacks a consistent queue; employees repeatedly ask for updates. There is no unified history to reconcile service ownership and completion performance.

## 2. Stakeholders

| Stakeholder | Needs |
|---|---|
| Employee / requester | Submit, track and confirm completion of own request |
| Department manager | Review pending requests from own department |
| IT coordinator | View IT queue, assign eligible technicians, monitor aging |
| IT technician | See assigned work, start work and record resolution |
| Auditor | Review request history without modifying data |
| Administrator | Maintain users, departments and categories; no operational approval or fulfillment rights |

## 3. Business requirements

| ID | Requirement |
|---|---|
| BR-01 | Centralize submission and tracking of internal IT requests. |
| BR-02 | Require a documented departmental decision before fulfillment. |
| BR-03 | Establish accountable assignment and resolution ownership. |
| BR-04 | Enable requester acceptance or return of unsatisfactory resolutions. |
| BR-05 | Show service target and aging information consistently. |
| BR-06 | Restrict access by role and record an auditable history. |
| BR-07 | Enable controlled maintenance of reference data. |

## 4. Scope

**In scope:** employee request form; department approval or rejection; cancellation before approval; IT queue; technician assignment, work start, resolution; requester close/reopen; request dashboard; target deadline computation; audited state changes; reference-data administration.

**Out of scope:** incident escalation automation, email/SMS, external customers, inventory, asset management, file attachments, SLA business calendars and holidays, multi-stage approvals, reassignment, change management, purchasing, production integrations and any public self-service portal.

## 5. Assumptions and decisions

- Each active account has exactly one role and belongs to one active department. A request stores the department at submission.
- A manager may review only requests submitted for their current department. The requester and manager cannot be the same actor. An operational request requires an eligible manager before submission.
- Design allows zero or one active manager per department; submission requires one. Removing or transferring a department's sole eligible manager is prohibited while its pending requests exist. A replacement must be provisioned through a coordinated, audited administrative transaction.
- Priority is requester-selected at submission: HIGH, NORMAL or LOW. It cannot change after submission in this baseline.
- The service target uses elapsed clock hours after approval: HIGH 8h, NORMAL 24h, LOW 72h. No holiday rules or pause intervals. These are fixed illustrative policy values for this baseline, not contractual commitments. Changing targets or recalculating existing deadlines is out of scope.
- An employee can cancel only their own pending request. Rejected, cancelled and closed are terminal.
- Reopening is allowed only from RESOLVED, by the original requester, and returns to IN_PROGRESS with the original technician and deadline. Reason is mandatory.
- Prevent account changes that strand nonterminal requests: a requester must remain an active employee, and an assigned technician must remain an active technician until closure. The original request department never changes. An employee department transfer is permitted if the employee remains active and retains access to their own requests.
- Application users, organizations and request examples are synthetic. No actual elicitation or sign-off occurred.

## 6. Proposed success criteria

- All submitted requests have a unique reference and a traceable lifecycle.
- Every approval/rejection records actor, decision and timestamp.
- Only approved requests can be assigned to eligible active technicians.
- Dashboard can distinguish active overdue requests from resolved/closed requests that met or missed target.
- Every planned must-have requirement has at least one acceptance or technical verification scenario.

## 7. Open decisions before real delivery

Validate priority policy, eligibility and visibility with actual stakeholders; decide requester departure, urgent reassignment, and manager replacement handling beyond these baseline restrictions; define service calendars and escalations; confirm privacy/retention requirements; assess identity integration, load and recovery targets.
