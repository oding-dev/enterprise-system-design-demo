# Role & Permission Matrix

All permissions are denied by default. Scope must be checked on the server, not just by hiding UI controls.

| Capability | Employee | Manager | Coordinator | Technician | Auditor | Admin |
|---|---|---|---|---|---|---|
| Submit request | Yes | No | No | No | No | No |
| View requests and events | Own | Own dept | All | Assigned | All | No |
| View scoped dashboard | Own | Own dept | All | Assigned | All | No |
| Approve/reject pending request | No | Own dept | No | No | No | No |
| Cancel pending request | Own | No | No | No | No | No |
| Assign approved request | No | No | Yes | No | No | No |
| Start/resolve work | No | No | No | Assigned only | No | No |
| Close/reopen resolved request | Own | No | No | No | No | No |
| Maintain reference data | No | No | No | No | No | Yes |
| Read administrative change history | No | No | No | No | All (read-only) | No |

"Yes" still requires applicable lifecycle and validation rules. Manager cannot approve their own request. Requester scope is based on requester_id; manager scope compares current department_id with the request's stored department_id; assigned technician scope compares assignee_id with authenticated account ID.

## Reference-data dependency guards

| Change | Rule |
|---|---|
| Admin account creation, role, activation or recovery | Out of scope of ordinary administration API; separate controlled, audited provisioning process; protect last active administrator |
| Technician role or deactivation | Block while ASSIGNED, IN_PROGRESS or RESOLVED work exists |
| Requester role or deactivation | Block while any nonterminal request exists; requester must remain active EMPLOYEE |
| Manager role, deactivation or department transfer | Block if department would lose its eligible manager while PENDING_APPROVAL requests exist |
| Active department | Cannot deactivate while active accounts or nonterminal requests reference it |
| Reference history | No physical deletes; identifiers/codes immutable; names are current labels; preserve event snapshots |

A coordinated manager replacement is a separately controlled transaction consistent with the one-active-manager constraint. It is not exposed as an ordinary single-account edit in this baseline. Employee department transfers keep original request department and own-request access. Successful master-data changes append a sanitized ADMIN_EVENT transactionally; auditor can inspect those events. Denied privileged actions may be recorded in restricted security monitoring, separately from the change history.

Before any real deployment, validate identity provider, role provisioning approval, retention and access review with security stakeholders.
