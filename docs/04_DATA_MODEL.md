# Logical Data Model & ERD

Proposed relational model; no migrations or database implementation are included.

```mermaid
erDiagram
  DEPARTMENT ||--o{ ACCOUNT : contains
  DEPARTMENT ||--o{ SERVICE_REQUEST : owns
  ACCOUNT ||--o{ SERVICE_REQUEST : submits
  ACCOUNT o|--o{ SERVICE_REQUEST : assigned_to
  CATEGORY ||--o{ SERVICE_REQUEST : classifies
  SERVICE_REQUEST ||--|{ REQUEST_EVENT : records
  ACCOUNT ||--o{ REQUEST_EVENT : performs
  DEPARTMENT ||--o{ REQUEST_EVENT : actor_department_snapshot
  ACCOUNT o|--o{ REQUEST_EVENT : assignment_target
  ACCOUNT ||--o{ ADMIN_EVENT : performs
  DEPARTMENT {
    uuid id PK
    string code UK
    string name
    boolean active
  }
  ACCOUNT {
    uuid id PK
    string subject UK
    uuid department_id FK
    string role
    boolean active
  }
  CATEGORY {
    uuid id PK
    string code UK
    string name
    boolean active
  }
  SERVICE_REQUEST {
    uuid id PK
    string reference UK
    uuid department_id FK
    uuid requester_id FK
    uuid category_id FK
    uuid assignee_id FK
    string title
    string description
    string priority
    string status
    datetime created_at
    datetime approved_at
    datetime due_at
    datetime resolved_at
    datetime closed_at
    int version
  }
  ADMIN_EVENT {
    uuid id PK
    uuid actor_id FK
    string actor_role
    string resource_type
    uuid resource_id
    string action
    json before_values
    json after_values
    datetime occurred_at
  }
  REQUEST_EVENT {
    uuid id PK
    uuid request_id FK
    uuid actor_id FK
    string actor_role
    uuid actor_department_id FK
    int request_version
    string action
    string from_status
    string to_status
    string note
    uuid assignee_id FK
    datetime occurred_at
  }
```

## Constraints and semantics

- Account.subject is a unique stable external identity (not a credential). Subject, department code and category code are immutable after creation. Display names may change; request history keeps original event IDs and explicitly identifies current display labels. Role values: EMPLOYEE, MANAGER, IT_COORDINATOR, TECHNICIAN, AUDITOR, ADMIN.
- Each active department has at most one active manager. Submission requires exactly one active manager for its department; enforce eligibility at application/transaction boundary. Departments cannot be deactivated while active accounts or nonterminal requests reference them.
- Request statuses and priorities are constrained to the values in the FSD and state diagram. Version starts at 1 and increases with each successful transition. Reference is unique and system-generated (example SR-000001); UUID is the API identifier.
- Request department is a submission-time snapshot. assignee_id is nullable until assigned; approved_at and due_at are null until approved, resolved_at is null until resolved and cleared on reopen, closed_at is null until closed.
- Event uniqueness: (request_id, request_version). Creation event has null from_status and to_status PENDING_APPROVAL. Resolution/rejection/reopen notes are saved on relevant events. Assignment event stores assignee_id. Actor role/department are snapshots at action time; actor_department_id references the retained department. Timestamp fields use UTC timestamp with time zone.
- ADMIN_EVENT records successful master-data changes in the same transaction, with resource_type limited to account, department or category; resource_id is a polymorphic logical reference to a retained record (no cross-table FK). Before/after values are allowlisted audit fields, never tokens, credentials or raw request descriptions. Auditor can read the administrative event history. Separate security monitoring may record denied privileged actions without sensitive payloads; it is not an operational workflow event.
- The role/state guards and restricted account/category changes are checked server-side in transactions. Foreign keys restrict destructive deletion; inactive reference records remain for history. Account role, department, and active-state updates must obey the dependency guards in the role matrix. Validate an action and relevant account eligibility transactionally to prevent races with account deactivation.
- Index candidates: (department_id, status, created_at), (requester_id, created_at), (assignee_id, status), (status, due_at), and unique (request_id, request_version) on events. Review actual query plans before implementation.

## Synthetic example

| Field | Value |
|---|---|
| reference | SR-000001 |
| department | FIN (fictional Finance) |
| category | ACCESS |
| priority | NORMAL |
| title | Request access to reporting sandbox |
| approved_at | 2027-01-04 01:00 UTC |
| due_at | 2027-01-05 01:00 UTC |
| resolved_at | 2027-01-04 09:00 UTC |
| status | RESOLVED |
| target compliance | Met |

Illustrative values only; no real account or customer data.
