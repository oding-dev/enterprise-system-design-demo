# Screen Specification (Low-Fidelity)

Proposed interface requirements, not implemented screens. Navigation and actions are filtered by role; server remains authoritative.

| Screen | Roles | Main content | Primary actions |
|---|---|---|---|
| My Requests | Employee | Reference, title, category, status, due, last update | New request, details |
| Create Request | Employee | Title, description, active category, priority; submission guidance | Submit |
| Approval Queue | Manager | Pending department requests; age, priority, requester, detail | Approve, reject with reason |
| Service Desk Queue | IT coordinator | Approved/assigned/in-progress/resolved and other statuses, overdue marker | Assign approved request |
| My Work | Technician | Assigned requests, due and overdue; detail and event history | Start, resolve with note |
| Request Detail | Authorized readers | Status, request fields, assignee, target, chronological history | Only role/state-permitted actions |
| Dashboard | Authorized readers | Scoped status totals, active overdue and resolved on-time/late totals | Filter, open detail |
| Administration | Admin | Non-admin accounts, departments, categories and active state | Create, edit, disable with validation |
| Administrative Audit | Auditor | Sanitized admin change events, actor, target, timestamp and before/after values | Read only |

## Example: Request detail

```text
SR-000001   Request access to reporting sandbox
Status: RESOLVED            Priority: NORMAL
Category: ACCESS            Department: FIN
Target: 05 Jan 2027 01:00 UTC
Resolved: 04 Jan 2027 09:00 UTC
Target result: MET

Activity timeline:
  Request submitted           Employee
  Request approved            Department manager
  Technician assigned         IT coordinator
  Work started                Assigned technician
  Resolution recorded         Assigned technician

[Close request]    [Reopen request]
```

The buttons above are shown to the original requester only. Reopen opens a mandatory reason input. Reject and resolve likewise request a reason or resolution note. Display UTC or an explicitly labeled local timezone consistently.

## Common behavior

Loading, empty results, success and error states are required. Disable duplicate submission while processing; if create returns an ambiguous network failure, reload My Requests before retrying. If 409 occurs, reload details and let the user retry only after reviewing the latest state. Do not expose out-of-scope records in search/autocomplete/filter totals. Include inactive categories for historical filtering but exclude them from new-request options. Distinguish paging totals from current page count. Show accessible labels and visible keyboard focus.
