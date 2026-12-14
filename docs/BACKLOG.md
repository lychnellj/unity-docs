# Unity — consolidated backlog

**Delivery order:** docs/DELIVERY_PLAN.md is the controlling execution backlog (53 SP minimum + 17 SP original-target additions + 15 SP expanded-target additions). The historical 68 SP allocation below is retained for traceability, not execution order. Do not sum both backlogs.

Historical original-target baseline: 68 SP across six weeks; current expanded target is 85 SP with 5 SP theoretical reserve. Estimates are provisional and reflect agent-assisted development and human review. Reassess after week one. Assuming 30 working days at approximately 3 SP/day, 22 SP remains unallocated; this is a planning approximation, not measured velocity.

## Sprint 1

| ID | Task | SP |
|---|---|---:|
| S1-01 | Repository, CI, Docker, API contracts and ADRs | 3 |
| S1-02 | Identity, organisations and project memberships | 5 |
| S1-03 | Central authorisation, access grants and governance | 5 |
| S1-04 | Source management, credentials and execution service | 3 |
| S1-05 | Provider contracts and PostgreSQL integration | 5 |
| S1-06 | Security verification and integration | 3 |
| — | Total | 24 |

## Sprint 2

| ID | Task | SP |
|---|---|---:|
| S2-01 | SQL Server integration (done as E1, ADR 0022) | 3 |
| S2-02 | MongoDB integration | 3 |
| S2-03 | S3/MinIO integration (done as E2, ADR 0023) | 3 |
| S2-04 | Catalog, field discovery, reconciliation and search | 3 |
| S2-05 | Tags, provenance and governance metadata | 2 |
| S2-06 | Relationship model, native keys and validation API (manual model in F10; PostgreSQL native keys in F18, ADR 0020; SQL Server native keys in E1, ADR 0022) | 3 |
| S2-07 | Project switcher, dashboard, explorer and polling (done as F11, ADR 0012) | 5 |
| S2-08 | Provider integration verification | 2 |
| — | Total | 24 |

## Sprint 3

| ID | Task | SP |
|---|---|---:|
| S3-01 | Interactive graph and relationship editing (implemented as F13, ADR 0013) | 3 |
| S3-02 | Membership, permission and governance administration UI (delivered as F14; authority delegation and policy configuration stay in E3/E9) | 3 |
| S3-03 | End-to-end security and isolation verification (delivered as F15; traceability matrix in features/F15-SECURITY-VERIFICATION.md) | 5 |
| S3-04 | Accessibility and usability (delivered as F16; audit and tests in features/F16-ACCESSIBILITY.md) | 2 |
| S3-05 | Deployment, recovery and documentation (delivered as F17; recovery test and scope in features/F17-DEPLOYMENT-AND-RECOVERY.md) | 2 |
| S3-06 | Bug fixes, demonstration and contingency (delivered as F18; script in DEMO.md, scope in features/F18-DEMO-READINESS.md) | 5 |
| — | Total | 20 |

## Dependencies and delegation

- Establish shared API, domain, permission and provider contracts before parallel implementation. Identity and project membership precede scoped access grants; grants and execution controls precede external data access.
- After PostgreSQL validates the provider contract, SQL Server, MongoDB and S3/MinIO adapters can proceed independently. Catalog discovery feeds relationship mappings and graph UI. Frontend shell may proceed against approved contracts with synthetic fixtures.
- Administration UI depends on membership and grant APIs. Final integration tests run against the combined system; deployment and recovery verification precede the demonstration.
- Main agent coordinates work packages under AGENTS.md; human approval of the integrated plan is required before mutations. Single ownership of shared contracts and migrations.

## Stretch backlog (not included in 85 SP)

| Feature | SP |
|---|---:|
| PostgreSQL record insertion | 3 |
| PostgreSQL record updates and concurrency | 5 |
| Temporary access grants | 2 |
| Saved views and bookmarks | 3 |
| Redis provider | 3 |
| Relationship inference | 5 |
| Customisable project dashboards | 3 |

Prioritise PostgreSQL insertion and updates only after core security verification; no deletion or schema modification. Do not commit all unallocated capacity to stretch work.

## Definition of done

- Approved acceptance criteria and architecture satisfied; no unrelated changes.
- Unit and applicable integration tests actually run and pass; allowed and denied paths verified, including organisation/project isolation and governance.
- Input validation, safe errors, execution limits and secret protection verified as applicable.
- API documentation and ADRs updated where relevant; changes reviewed and approved; CI passes.
- Report blockers, assumptions, actual test results and remaining work. Main agent verifies integrated changes; no self-approval by subagents.


## Current execution priorities
DELIVERY_PLAN.md controls F1–F18 and E1–E12. Run [F10.5](features/F10.5-BROWSE-AND-LABEL-ONBOARDING.md) after F10 and before the live explorer and label UI. It is done and estimated at 2 SP (ADR 0011). Do not sum historical sprint tables with them. Native-first exploration and the local broker are included in fallback foundation tasks. Personal credential workflows and visibility controls, plus on-demand reference resolution, are 15 SP incremental work. Verify identity-scoped discovery before enabling personal identities; verify both endpoints before following references. Re-estimate after the two-day spike and week-one gate.


## Reference contract acceptance refinement
F1/F5: spike and ADR for minimal reference exchange; F10: validated selector mappings; E8–E11: bounded typed extraction, explicit equality, native lookup and linked navigation. Include incompatible types, case/collation, denied endpoints and unusual object keys in verification. No extra SP assumed; review after spike.
