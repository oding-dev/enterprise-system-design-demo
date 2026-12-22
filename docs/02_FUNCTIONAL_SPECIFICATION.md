# Functional Specification Document (FSD)

**Version:** 1.1 draft. All requirements are proposed must-haves for this case study.

| ID | BR | Functional requirement | Acceptance criterion |
|---|---|---|---|
| FR-01 | BR-01 | Submit request with title, description, category and priority. System derives requester/department from authenticated identity. | Active employee with eligible manager submits valid data; unique request is created as PENDING_APPROVAL. Blank or overlength fields, invalid priority/category, or absence of an eligible manager are rejected. |
| FR-02 | BR-01 | List and read requests within actor's authorization scope. | Employee sees own requests only; manager sees requests for their current department; technician sees assigned requests only; coordinator and auditor see all. Admin cannot read requests. Detail and history follow the same scope. |
| FR-03 | BR-02 | Manager approves or rejects pending request in own department. | Approval sets APPROVED and target deadline; rejection sets REJECTED and requires reason. Self-approval, wrong department and repeat decisions are rejected. |
| FR-04 | BR-01 | Requester can cancel own pending request. | A valid cancel creates CANCELLED; cancellation after approval or by another employee is denied. |
| FR-05 | BR-03 | IT coordinator assigns approved request to active technician. | Valid assignment sets ASSIGNED and assignee; inactive/non-technician target and assigning non-approved request fail. |
| FR-06 | BR-03 | Assigned technician starts work and resolves with resolution note. | ASSIGNED becomes IN_PROGRESS, then RESOLVED; only assignee may perform either operation; blank resolution is rejected. |
| FR-07 | BR-04 | Original requester accepts resolution or reopens with reason. | Close sets CLOSED; reopen sets IN_PROGRESS, preserves assignee and deadline, clears current resolution timestamp; history retains past resolution. |
| FR-08 | BR-05 | Calculate deadline and report target compliance. | Approved_at + 8h/24h/72h for HIGH/NORMAL/LOW. Active request is overdue only if now > due_at. Current resolved/closed request is late if resolved_at > due_at. |
| FR-09 | BR-05 | Provide scoped list/dashboard filters, status totals and overdue counts. | Filter by allowed status, category and priority; counts reflect same scope and filters as list; results use deterministic created_at descending then ID descending ordering, with documented offset pagination behavior. Inactive categories remain filterable for historical records. |
| FR-10 | BR-06 | Apply server-side role and object-level authorization. | Every endpoint enforces role and object scope. Missing/invalid authentication returns 401; valid identity without an active authorized account or disallowed role returns 403; an out-of-scope request ID returns 404 after general role checks. |
| FR-11 | BR-06 | Store append-only request history and a separate audit trail for administrative reference changes. | Each request event records actor and role/department at action time, timestamps, old/new status and relevant note/assignment; state and event commit atomically. Successful master-data changes record sanitized before/after values in a separate audit event visible to the auditor; denied actions cannot change request/master data. |
| FR-12 | BR-07 | Administrator maintains user, department and category reference data. | Validate unique identifiers, active departments, allowed non-admin role changes, manager uniqueness and all dependency guards in the role matrix; prevent stranded work and destructive deletion. Administrator provisioning is outside the normal API. |
| FR-13 | BR-06 | Prevent stale or duplicated existing-request lifecycle actions. | Mutation supplies current version; simultaneous competing commands result in one success and one 409 conflict; no duplicate success event. Create-request idempotency is outside scope; UI disables duplicate submits and does not automatically retry ambiguous create failures. |

## Field validation

| Field | Rule |
|---|---|
| title | Trimmed, 1–120 characters |
| description | Trimmed, 1–2,000 characters |
| categoryId | Existing, active category |
| priority | HIGH, NORMAL or LOW |
| rejection/reopen reason | Trimmed, 1–1,000 characters when required |
| resolution note | Trimmed, 1–2,000 characters |

System-generated IDs, department, requester, timestamps, deadline, status and version are never trusted from create payloads. Subsequent commands validate both role and current lifecycle state. Error messages must be readable without disclosing other users' data.
