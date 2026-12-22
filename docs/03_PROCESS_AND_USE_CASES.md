# Business Process & Use Case Design

## State machine

```mermaid
stateDiagram-v2
  [*] --> PENDING_APPROVAL: submit
  PENDING_APPROVAL --> APPROVED: approve
  PENDING_APPROVAL --> REJECTED: reject
  PENDING_APPROVAL --> CANCELLED: cancel
  APPROVED --> ASSIGNED: assign
  ASSIGNED --> IN_PROGRESS: start
  IN_PROGRESS --> RESOLVED: resolve
  RESOLVED --> CLOSED: accept
  RESOLVED --> IN_PROGRESS: reopen
  REJECTED --> [*]
  CANCELLED --> [*]
  CLOSED --> [*]
```

| Current state | Action / authorized actor | Next state | Guard and result |
|---|---|---|---|
| None | Submit / employee | PENDING_APPROVAL | Active category and manager; record department |
| PENDING_APPROVAL | Approve / department manager | APPROVED | Same department, not requester; record decision and due_at |
| PENDING_APPROVAL | Reject / department manager | REJECTED | Same department, not requester; reason required |
| PENDING_APPROVAL | Cancel / requester | CANCELLED | Request owner |
| APPROVED | Assign / IT coordinator | ASSIGNED | Active technician; set assignee |
| ASSIGNED | Start / assigned technician | IN_PROGRESS | Actor is assignee |
| IN_PROGRESS | Resolve / assigned technician | RESOLVED | Resolution note; set resolved_at |
| RESOLVED | Close / requester | CLOSED | Request owner; set closed_at |
| RESOLVED | Reopen / requester | IN_PROGRESS | Mandatory reason; preserve original deadline and assignee; clear resolved_at |

Reopening resumes IN_PROGRESS directly; it does not invoke the start command again, require renewed approval, or permit reassignment. No other transitions are permitted. Every successful transition increments version and records an event in one transaction. Terminal states cannot be modified.

## UC-01 Submit and approve (FR-01, FR-03, FR-04, FR-08, FR-11, FR-13)

**Actors:** Employee, departmental manager. **Preconditions:** Active accounts, active category, eligible manager.

1. Employee fills and submits form.
2. System validates input and creates PENDING_APPROVAL.
3. Manager opens own department queue and reviews details.
4. Manager selects Approve.
5. System computes due_at and moves request into APPROVED IT queue.

**Alternates:** Missing data is rejected; manager can reject with reason; requester may cancel before decision; stale decision is rejected with conflict and current status must be reloaded.

## UC-02 Assign and fulfill (FR-05, FR-06, FR-11)

**Actors:** IT coordinator, technician. **Precondition:** APPROVED request exists.

1. Coordinator selects active technician.
2. System assigns request; technician sees it in their work queue.
3. Technician starts work, then saves resolution note.
4. Request becomes RESOLVED; requester can review historical activity and resolution.

**Alternates:** Ineligible assignee, invalid state or wrong technician is denied without a transition event.

## UC-03 Acceptance and reopen (FR-07, FR-08, FR-11)

**Actor:** Original requester. **Precondition:** RESOLVED request.

1. Requester reads resolution and chooses Close.
2. System records CLOSED with closure timestamp.
3. Alternatively, requester chooses Reopen and provides a reason.
4. System moves the request to IN_PROGRESS for the same assignee. Previous resolution is retained in event history; the original target remains unchanged.

## UC-04 Monitoring and audit (FR-02, FR-09, FR-10, FR-11)

Authorized actor opens a scoped queue/dashboard, applies filters, views a request and its event timeline. Auditor is read-only and can inspect all requests and administrative change events. Authorization applies to lists, detail endpoints and history.

## UC-05 Maintain reference data (FR-12, FR-11, FR-10)

**Actor:** Administrator. **Precondition:** Active administrator authorized for master data.

1. Administrator selects an account, department or category.
2. System validates allowed fields, uniqueness, role and dependency guards.
3. System commits the permitted change and sanitized administrative audit event together.
4. Auditor can inspect the administrative change history but cannot modify reference data.

**Alternates:** Invalid data is rejected with validation error; dependency conflicts are rejected without state change; privileged administrator provisioning and recovery require the separate controlled process.
