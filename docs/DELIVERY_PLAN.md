# Unity — fallback-first delivery plan

Status: fallback-first sequencing for 53/70/85 SP delivery targets. One codebase, one architecture, no fallback branch. The minimum is a complete product, not a prototype. Estimates include agent coordination, human review and verification; recalibrate after week one.

## Minimum backlog (53 SP)

| ID | Work package | SP | Depends on |
|---|---|---:|---|
| F1 | Repository, CI, Compose, contracts and ADRs | 3 | — |
| F2 | Identity, organisations, projects and memberships | 5 | F1 |
| F3 | Central access grants, delegation, audit and fixed governance profile | 4 | F2 |
| F4 | Source management, encrypted credentials and bounded execution | 3 | F3 |
| F5 | Provider contract and PostgreSQL discovery/preview | 5 | F4 |
| F6 | Foundation security and integration verification | 3 | F2–F5 |
| F7 | MongoDB adapter | 3 | F5 |
| F8 | Catalog, fields, basic refresh and filtered search | 2 | F5 |
| F9 | Tags, provenance, structured labels | 1 | F3, F8 |
| F10 | Manual relationships, simple field mapping and existence checks | 1 | F8 |
| F10.5 | [Reader source navigation and governed label onboarding](features/F10.5-BROWSE-AND-LABEL-ONBOARDING.md), with API regression gate. Done; ADR 0011 | 2 | F7–F10 |
| F11 | [Workspace switcher, dashboard, explorer and polling](features/F11-WORKSPACE-EXPLORER.md), with JetBrains Mono as the default UI font. Verify project-to-preview browsing without search. Done; ADR 0012 | 5 | F2–F5, F10.5 |
| F12 | [Provider integration verification](features/F12-PROVIDER-VERIFICATION.md), including F10.5 browse/search parity and governed onboarding. Done; shared contract suite | 2 | F7–F11, F10.5 |
| F13 | [Basic interactive graph and manual editing](features/F13-RELATIONSHIP-GRAPH.md). Done; ADR 0013 | 2 | F10 |
| F14 | [Membership, grants and basic label administration UI. Verify candidate-to-label workflow](features/F14-ADMINISTRATION.md). Done; ADR 0014 | 2 | F3, F9, F10.5 |
| F15 | [End-to-end security and isolation verification, including browser browse and label workflows](features/F15-SECURITY-VERIFICATION.md). Done; ADR 0015 | 5 | F6–F14, F10.5 |
| F16 | [Accessibility and usability](features/F16-ACCESSIBILITY.md): WCAG 2.2 AA, automated scan and keyboard checks in CI. Done; ADR 0018 | 1 | F11, F13, F14 |
| F17 | [Deployment, recovery and documentation](features/F17-DEPLOYMENT-AND-RECOVERY.md): production Compose, backup and restore, recovery test in CI, operations guide. Done; ADR 0019 | 2 | F15 |
| F18 | [Bug fixes, demo and contingency](features/F18-DEMO-READINESS.md): catalog search and tag UI gaps closed, light and dark themes, a linked playground web shop, the [demonstration script](DEMO.md) with contingency, a demo rehearsal test and a clean-install rehearsal. Done; ADR 0021. With approval it also delivered part of E4 (ADR 0020) | 2 | F15–F17 |
| | Total | 53 | |

Sprint allocation: F1–F6 = 23; F7–F12 including F10.5 = 16; F13–F18 = 14. F10.5 was estimated at 2 SP after implementation (2026-12-08), raising the minimum from 51 SP. Start F11 shell and F14 components earlier against approved contracts; integrate as soon as their dependencies are ready. Estimates are aggressive, especially governance, graph and administration; do not treat them as time guarantees. Accessibility acceptance criteria and final security checks are unchanged.

## Full-target additions (17 SP)

| ID | Addition | SP | Prerequisite |
|---|---|---:|---|
| E1 | [SQL Server](features/E1-SQL-SERVER.md): discovery, typed previews, search, relationships and native foreign keys through the shared relational endpoints, pinned TLS, a SELECT-only login, and a fixture and playground database. Done; ADR 0022 | 3 | F5, F12 |
| E2 | [S3/MinIO](features/E2-S3-OBJECT-STORAGE.md): buckets as resources, an object browser with folders, paging, object details and bounded text previews, a list-and-read key, TLS with a configured CA, and a fixture and playground bucket. Done; ADR 0023. AWS S3 by host name deferred | 3 | F5, F12 |
| E3 | Configurable policy versions, categories and administration | 5 | F3, F9, F14 |
| E4 | Native/composite relationships, reconciliation, richer graph and validation. Partly done in F18 (ADR 0020): PostgreSQL foreign keys, composite and self-referencing, as read-only native links with stale marking; name-and-type suggestions with accept and dismiss; suggestions in the graph. SQL Server foreign keys added with E1 (ADR 0022). Open: value-based validation (E8/E9), administrator reconciliation of stale links | 6 | F8, F10, F13 |
| | Total | 17 | |

Full target 70 SP. The 17 SP is a provisional incremental allocation, including feature-specific verification; it replaces the previous sprint allocation, not an additional 17 SP on top of 70. PostgreSQL insert/update remain separate stretch items (3/5 SP). No external deletion or schema modification. The 90 SP capacity approximation assumes 30 working days; reserve unused capacity for review and defects rather than automatically scheduling extensions.

## Build sequence and gates

1. Week 1: timebox parallel native-provider spikes to two days within F1/F5; approve contracts, establish CI and persistent storage, identity and project membership. Implement scoped authorization and negative tests before any external data access. Gate: two projects, two users, guessed IDs and revocation tests; no implicit admin data access.
2. Week 2: complete one vertical slice from sign-in/project selection through source registration, secure connection, PostgreSQL discovery and bounded preview. Include credential protection, governance checks, audit, cancellation and safe errors. Gate: real Compose-backed workflow and denied-path tests; UI may be minimal but functional.
3. Week 3: add MongoDB using the same contracts; integrate workspace switcher and polling. Build catalog, tags and basic governance administration against actual APIs. Gate: both providers pass contract tests and F10.5 passes before live explorer integration. A reader reaches a preview from the project without search. Switching cancels requests and discards late results without cross-project disclosure.
4. Week 4: finish manual links and graph, permission administration and accessible list alternative. Gate: complete fallback workflows integrated, tested and deployable. Verify a label manager can find and label a governed candidate and that ordinary readers stay subject to governance. Run security/recovery checks early, not only at the end. No extension may become a dependency of this gate.
5. Week 5: finish fallback verification, accessibility, backup/restore and demo rehearsal. Extensions may be integrated only after the fallback gate is verified and human approves capacity and scope; independently developed extensions may remain unmerged. Freeze feature work by end of week 5.
6. Week 6: regression, fixes, documentation, presentation and clean installation. No new features. Demonstrate the last verified integrated release.

## Fallback invariants

Keep project isolation, granular read/write grants (unsupported writes remain unavailable), role ceilings, delegation restrictions, no self-grant, audit, encryption, safe network targets, bounded execution, no persistent preview data and all applicable negative tests. Fixed synthetic governance profile uses explicit label/category/attribute rules and a mandatory organisation floor; deny missing, stale, invalid or conflicting metadata, never bypass governance for admins (admins hold all grants in their projects, ADR 0017). No policy editing endpoint is needed for fixed policy; authorised label/attribute assignment remains functional and audited. Do not equate tags with labels. Basic refresh preserves identity and metadata on incomplete discovery, marks unverifiable resources/links stale and denies governed access; no automatic rename/rebind. Manual relationships require same project, both endpoints authorised, existence checks and bounded graph/list. No composite/native support required until E4. Do not expose unsupported providers or routes; capabilities describe actual verified functionality. No schema or contract fork for fallback; use additive migrations and capability interfaces, not speculative implementation of deferred features.

## Main-agent control

Main agent maintains dependency graph, verified SP, actual review/integration time, remaining work and gate evidence. Delegate independent packages only after shared contracts are approved; single owner for migrations and shared contracts. Use isolated worktrees; merge only reviewed, tested increments. Keep extension branches independent and never let core import extension code. At each weekly gate report pass/fail, forecast, blockers and recommendation. If a gate slips or remaining core work plus review/verification exceeds remaining capacity before freeze, stop starting extensions, park incomplete extension branches, and request human approval of revised scope. Never silently weaken controls or switch targets. If fallback itself is threatened, escalate immediately with a smaller coherent scope proposal; no automatic security cuts. Record decisions and actual tests in backlog/ADRs. Tag verified milestones locally where approved; no push/deploy without authority.

## Acceptance demonstration

Two users with different project memberships switch between at least two projects; register PostgreSQL and MongoDB with restricted credentials; grant and revoke individual read/write permissions; browse from project to source, resource and bounded preview without search; refresh and search/tag resources; use the governed candidate list to assign labels and show denied access; manually link resources across providers within a project and view graph/list; demonstrate denied cross-project access, unsupported writes and revocation; clean Compose install and recovery. Synthetic data only. Full-target features demonstrated only if verified.


## Expanded target additions (15 SP)
| ID | Addition | SP | Prerequisite |
|---|---|---:|---|
| E5 | Personal credential bindings and ownership. Done; ADR 0025 | 2 | F4 |
| E6 | Explicit selection policy and management UI (My credentials, policy and binding administration). Done; ADR 0025. Off unless `Unity:PersonalCredentials:Enabled` | 2 | E5, F14 |
| E7 | Credential isolation, rotation and revocation tests, including backup, restore and certificate rotation. Done; ADR 0025 | 2 | E5, E6 |
| E8 | Reference resolver capability and safe execution. Done; ADR 0024 | 2 | F10, F12 |
| E9 | PostgreSQL/MongoDB exact lookup. Done; ADR 0024. SQL Server as a lookup target and S3 as a source deferred | 2 | E8 |
| E10 | S3 exact object-key lookup. Done; ADR 0024 | 1 | E2, E8 |
| E11 | Linked-value navigation: a Follow button on preview rows and documents. Done; ADR 0024 | 2 | E9, F11 |
| E12 | Identity-scoped discovery, catalog/graph filtering and adversarial tests. Done; ADR 0025 | 2 | E5, F8, F13 |
| | Total | 15 | |
Expanded target = 53 + 17 + 15 = 85 SP; 5 SP theoretical unallocated capacity. This adds 2 SP to the earlier 81 SP proposal for identity-scoped discovery; aggressive provisional estimate, reassess after spikes. E5/E6/E7/E12 must ship as one verified increment; no personal credentials enabled before all visibility controls pass. E8/E9/E11 may ship independently of S3; E10 requires E2. Prioritise personal identities and reference exploration over optional richer graph/policy UI where dependencies permit. Prepare independent extensions in parallel only after contract approval and without delaying fallback. Integrate after fallback gate and approval, freeze end of week five. If forecast exceeds capacity, retain 51 SP minimum and select coherent extensions. No security cuts. Native-first contracts and local Data Protection broker are refinements of F1/F4/F5/F11, not extra scope; design binding ownership and capability boundaries early without implementing deferred workflows. No OpenBao. See four new specifications.


## Interoperability refinement (no additional SP)
F1/F5 spike includes minimal selector/value exchange and equality tests; F10 persists validated manual mappings without requiring live lookup. E8 owns shared extraction/lookup capability and contract tests; E9/E10 implement native lookup, E11 renders linked navigation. Prototype cross-source lookups within the existing timebox, not as a prerequisite to fallback delivery. Re-estimate if evidence shows the existing allocation is insufficient. No new services or Grafana dependency; 53/70/85 SP targets unchanged.
