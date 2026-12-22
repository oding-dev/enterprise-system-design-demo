# IT Service Request & Approval System

**Enterprise System Analysis & Solution Design | BiangKOding**

An independent portfolio case study for a fictional organization transitioning from scattered email/chat requests to an auditable IT service workflow.

This repository demonstrates business requirements analysis, functional specification, process modeling, data modeling, role-based access, proposed API design, and requirement-to-test traceability. All examples and business assumptions are synthetic.

**Status:** Reviewed design baseline (v1.1 draft, internal consistency review only). No application has been implemented, no stakeholder sign-off is claimed, and UAT has not been executed.

## Business objectives

- Consolidate internal IT service requests into a single queue.
- Record department-level approval decisions and assignment ownership.
- Track target completion times and request status.
- Retain an auditable history of actions and decisions.

## Proposed workflow

```mermaid
flowchart TD
  A["Employee submits request"] --> B["Pending approval"]
  B --> C{"Department manager decision"}
  C -->|Reject with reason| D["Rejected"]
  C -->|Approve| E["Approved / IT queue"]
  B -->|Requester cancels| X["Cancelled"]
  E --> F["Coordinator assigns technician"]
  F -->|Start work| G["In progress"]
  G -->|Record resolution| H["Resolved"]
  H --> I{"Requester verifies outcome"}
  I -->|Accept| J["Closed"]
  I -->|Reopen with reason| G
```

## Documentation

| Document | Purpose |
|---|---|
| [01 Business requirements](docs/01_BUSINESS_REQUIREMENTS.md) | Scope, stakeholders, assumptions and business rules |
| [02 Functional specification](docs/02_FUNCTIONAL_SPECIFICATION.md) | Requirements and observable acceptance criteria |
| [03 Process and use cases](docs/03_PROCESS_AND_USE_CASES.md) | Lifecycle, permitted transitions and alternate flows |
| [04 Data model](docs/04_DATA_MODEL.md) | Logical ERD, constraints and sample record |
| [05 Role and permission matrix](docs/05_ROLE_PERMISSION_MATRIX.md) | Access boundaries and separation of duties |
| [06 Solution design](docs/06_SOLUTION_DESIGN.md) | Proposed architecture, API contract and non-functional targets |
| [07 Screen specification](docs/07_SCREEN_SPECIFICATION.md) | Information architecture and proposed UI behavior |
| [08 UAT and traceability](docs/08_UAT_AND_TRACEABILITY.md) | Planned acceptance and technical verification scenarios; requirement coverage |
| [09 Design review](docs/09_DESIGN_REVIEW.md) | Review findings, decisions and remaining validation |

## Proposed technology

ASP.NET Core REST API, PostgreSQL, browser-based UI and enterprise identity integration. Technology selection is a design proposal, not evidence of an implemented system.

**BiangKOding — Analyze. Design. Develop.**
