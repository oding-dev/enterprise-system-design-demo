# Design Review — v1.1

**Review scope:** Internal consistency review of the original eight-document fictional case study. No external stakeholder review, production implementation, or executed UAT is claimed.

| ID | Finding in v1.0 | Decision in v1.1 | Status |
|---|---|---|---|
| DR-01 | README reopen arrow appeared to repeat technician start action | Reopen returns directly to IN_PROGRESS; state machine and API agree | Addressed |
| DR-02 | Account role/department changes could strand nonterminal requests | Explicit dependency guards; controlled manager replacement; no privileged admin provisioning through ordinary API | Addressed |
| DR-03 | Administrative auditing was described but not modeled or exposed | Separate ADMIN_EVENT entity, atomic append, sanitized values and auditor-only read contract | Addressed |
| DR-04 | Pagination stability implied stronger guarantees than offset pagination provides | Deterministic ordering, page bounds and explicit no multi-page snapshot guarantee; full filtered dashboard counts | Addressed |
| DR-05 | Inactive category filters and access errors needed clarification | Separate new-request category options from historical filters; define 401/403/404/400/409 precedence | Addressed |
| DR-06 | Concurrent lifecycle commands and submission retries were conflated | Version guard applies to existing requests; create idempotency remains a future decision | Addressed |
| DR-07 | Business acceptance and technical verification were mixed | Classify acceptance vs integration/security checks; add targeted scenarios for dependency guards, admin audit and historical filters | Addressed |

## Review outcome

- Business requirements: 7
- Functional requirements: 13
- Planned verification scenarios: 20 (17 business/functional; 3 technical)
- Scope: unchanged; administrative audit design added to make the existing requirement implementable.
- Requirements coverage: all BRs mapped to FRs; all FRs mapped to one or more planned scenarios.
- Local document checks: relative links, Markdown code-fence balance, ID uniqueness and traceability checked. Mermaid rendering on GitHub remains a publication review step.

## Remaining decisions and validation

Obtain real stakeholder approval if adapted to an actual organization; finalize identity and provisioning; validate business calendar and escalation policy; decide urgent reassignment, requester departure, and safe create-request idempotency. Implement and test authorization, concurrency, recovery, accessibility and performance. None of these is represented as completed.

**BiangKOding — Analyze. Design. Develop.**
