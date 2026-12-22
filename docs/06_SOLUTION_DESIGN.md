# Proposed Solution Design

**Status:** Conceptual architecture and API contract; not an implemented or deployed application.

## Architecture

```mermaid
flowchart LR
  U["Authorized internal user"] --> W["Browser UI"]
  W --> API["ASP.NET Core REST API"]
  API --> AUTH["Enterprise identity and authorization"]
  API --> APP["Request commands / queries"]
  APP --> RULES["Workflow, scope and SLA rules"]
  APP --> DB[("PostgreSQL")]
  APP --> AUD["Administrative change audit"]
  AUD --> DB
```

A modular monolith is proposed to keep scope and transaction boundaries manageable. Browser UI never connects to the database directly. Identity validates the authenticated subject and the API resolves its active account before enforcing role and object scope. For a real deployment, architecture and identity choice require stakeholder and security approval.

## API specification

Base path: `/api/v1`. JSON; authenticated access required. All mutations of existing requests require current positive integer `version`; successful responses include the updated request and version. List pagination uses page >= 1 and pageSize 1–100 (default 20). Ordering is created_at DESC, id DESC; offset pagination can shift if data changes between calls. No consistent multi-page snapshot is promised. Dashboard counts use full filtered scope, not just a page.

| Method and path | Purpose | Authorized role |
|---|---|---|
| POST /requests | Submit; title, description, categoryId, priority | Employee |
| GET /requests | Scoped listing; status, categoryId, priority, page, pageSize | Request-reading roles |
| GET /requests/{id} | Scoped details | Request-reading roles |
| GET /requests/{id}/events | Scoped event history | Request-reading roles |
| POST /requests/{id}/approve | version | Department manager |
| POST /requests/{id}/reject | version, reason | Department manager |
| POST /requests/{id}/cancel | version | Requester |
| POST /requests/{id}/assign | version, technicianId | IT coordinator |
| POST /requests/{id}/start | version | Assigned technician |
| POST /requests/{id}/resolve | version, resolutionNote | Assigned technician |
| POST /requests/{id}/close | version | Requester |
| POST /requests/{id}/reopen | version, reason | Requester |
| GET /dashboard | Scoped status totals, overdue and on-time/late counts; same filters as list | Request-reading roles |
| GET /categories?active=true | Active options for submission; active omitted returns all category options for historical filters | Request-reading roles |
| GET /technicians?active=true | Eligible assignment options | IT coordinator |
| GET, POST /admin/{resource}; PATCH /admin/{resource}/{id} | List, create and update/disable: non-admin accounts, departments, categories; allowlisted fields only | Admin |
| GET /audit/admin-events | Paginated administrative change history, sanitized fields only | Auditor |

Proposed create response: HTTP 201 and Location; lifecycle action 200; read 200. Validation precedence: (1) missing/invalid authentication 401; (2) no active account, endpoint role denied, or forbidden privileged account operation 403; (3) nonexistent/out-of-scope request 404; (4) invalid body, fields or assignee 400; (5) invalid state, stale version, uniqueness or dependency conflict 409. No physical delete endpoints. Use structured error codes and non-sensitive messages. Missing eligible manager at submission is a 400 validation failure.

Example request body:

```json
{
  "title": "Request access to reporting sandbox",
  "description": "Need access for a fictional monthly reporting task.",
  "categoryId": "11111111-1111-4111-8111-111111111111",
  "priority": "NORMAL"
}
```

Example approve body: `{"version":1}`. The proposed API calculates UTC approved_at and due_at; clients cannot set either.

## Concurrency and audit

Within one transaction: load current row, enforce role/scope/state/version, compute next state, update conditionally on version, append event, commit. A failed conditional update returns 409. If event insert fails, roll back the update. Reference-data changes and ADMIN_EVENT insert use one transaction. Re-check actor and relevant account eligibility under concurrency controls, including manager and technician eligibility, to serialize conflicting lifecycle and master-data changes. Reject inactive account sessions on each API call. Existing-request version checks prevent stale successful transitions; create-request idempotency keys are not part of this baseline. Do not automatically retry ambiguous create errors; reload own requests first. Use a tested database concurrency strategy in implementation.

## SLA computation

Deadline = approved_at + fixed illustrative policy hours (HIGH 8, NORMAL 24, LOW 72). Active overdue includes APPROVED, ASSIGNED and IN_PROGRESS where now > due_at; use the same UTC instant for a dashboard query. RESOLVED/CLOSED target compliance compares current resolved_at <= due_at; reopened work is measured against original deadline. PENDING_APPROVAL, REJECTED and CANCELLED are excluded from SLA compliance counts. No automated escalation is promised.

## Non-functional targets (proposed, not measured)

| ID | Target / design direction | Verification approach |
|---|---|---|
| NFR-01 | Authenticated TLS connections, least privilege, server-side validation, parameterized queries, no secrets in source | Security review + negative tests |
| NFR-02 | p95 list response <= 2s at 50 concurrent users and 10,000 requests in a defined synthetic test environment | Repeatable load test with environment and dataset recorded |
| NFR-03 | Illustrative RPO <= 24h, RTO <= 4h; encrypted backup and tested restoration | Restore drill and measured elapsed time |
| NFR-04 | Traceable request events, no secrets in logs, restricted audit access; proposed retention 1 year subject to stakeholder policy and legal review | Review log samples, test permissions and approved retention |
| NFR-05 | Usable keyboard navigation and clear errors; aim for WCAG 2.2 AA as an implementation target | Accessibility review, keyboard tests and contrast checks |

Implementation sequencing proposal: identity/reference data; submission and approval; assignment and resolution; acceptance/reopen; dashboard and audit; security, performance and recovery testing.
