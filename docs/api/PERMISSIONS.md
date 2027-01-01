# Unity permissions — initial policy specification

## Evaluation

Default deny. Authenticate, resolve verified organisation and project membership and target, check role ceiling, effective scoped grant, governance and capability, then execute with least-privilege credentials. For external writes additionally require source opt-in and separate restricted writer credentials. Provider enforces its own permissions; Unity cannot elevate them. Recheck before returning data and on each poll. No implicit data access for Owner/Admin. Management authority is separate from data access.

AccessGrant fields: Id, OrganisationId, ProjectId, ProjectMemberId XOR ProjectRole, SourceId, optional ResourceId, Permission, GrantedBy, GrantedAt; expiry stretch. Enforce same-tenant references, source ownership, unique grant tuple and transactional audit. Role and individual allows combine; source grants inherit to descendants; resource grants apply only to that resource. No explicit deny overrides initially; to exclude a child, replace broad grant with narrower grants. Revocation removes only that grant. Membership removal invalidates all its grants. No sibling access or relationship-derived access.

Runtime.Read shows which services use a resource, as seen in imported traces (Unity ADR 0027). It is granted on a source or resource like the data permissions, and also needs Resource.Discover. No other permission implies it. Importing traces and setting host aliases are operator commands, not API operations; both are audited (`runtime.tracesImported`, `source.hostAliasesSet`).

| Operation | Viewer ceiling | Member ceiling | ProjectAdmin ceiling |
|---|---|---|---|
| Resource.Discover, Data.Read | Yes | Yes | Yes |
| Runtime.Read | Yes | Yes | Yes |
| Metadata.Write, Tag.Write, Relationship.Write | No | Yes | Yes |
| Data.Insert, Data.Update, Data.Delete (reserved) | No | Yes | Yes |
| Source.Manage, Access.Manage | No | No | Yes, scoped authority |
| Governance.Manage, Audit.Read | No | No | Explicit separate authority |

Ceilings are not grants. Owner alone deletes organisation; owner transfer and last-owner protection require transactional checks. Bootstrap initial management/delegation authority explicitly, audit it. No self-grant, no delegation beyond explicit operation and scope authority, no escalation via role changes or attribute changes. Grant management does not grant data access to anyone but ProjectAdmins, who hold every permission in their own project (ADR 0017). Separate policy/label/attribute administration permissions under Governance.Manage; prevent unauthorised downgrade. Standard mode retains all ordinary access controls; governed mode additionally requires valid labels, attributes and need-to-know/release rules. No admin bypass of governance: admins hold all grants, not labels or attributes. Unlabelled is not public.

## Endpoint permission matrix

All paths relative to /api/v1; authenticated unless login; all project/resource operations require verified organisation and project membership; organisation administration is separately authorised. Read responses filter restricted metadata, names, counts and edges. Management endpoints expose only necessary safe configuration, never underlying data by implication.

| Endpoint family | Required authority | Audit |
|---|---|---|
| auth/login, logout, me | Valid login/session as applicable | Security events |
| organisations GET/POST | Own membership list / authenticated creation policy | Create |
| organisations/{id} GET/PATCH/DELETE | Membership / scoped admin / Owner | Changes |
| members GET/POST/PATCH/DELETE | Scoped membership administration; no escalation | Changes |
| organisation projects GET/POST | Accessible projects / explicit organisation project administration | Create |
| projects GET/PATCH | Project membership or scoped administrative projection / project management authority | Changes |
| project members GET/POST/PATCH/DELETE | Scoped project membership authority; no escalation | Changes |
| project preferences GET/PATCH | Own project membership | No |
| providers GET | Authenticated | No |
| sources list GET | Current authorised discovery on at least one resource, including resource-only grants, or scoped Source.Manage. Reader projection excludes configuration | No |
| sources create/update/delete, credentials PUT, test POST | Source.Manage within scope; approved network targets | Yes |
| sources/{id} GET | Same scope and projection rules as source listing. Conceal inaccessible IDs | No |
| grants GET/POST/DELETE | Access.Manage plus explicit delegation scope and operation ceiling | Changes |
| permissions/me GET | Authorised resource discovery, own effective permissions only | No |
| resources list/detail/children/fields, catalog search | Resource.Discover per returned item; governance | No |
| discover POST | Source.Manage or explicitly delegated discovery; filter results | Security-relevant changes |
| preview GET | Resource.Discover + Data.Read; label covers all returned content | No routine poll audit |
| tags GET | Filter by authorised resources; no hidden counts | No |
| tags create/update/delete | Tag.Write within affected scope; shared tag changes require authority over every affected assignment or scoped admin | Yes |
| resource tag PUT/DELETE | Resource.Discover + Tag.Write | Yes |
| relationships/graph GET | Resource.Discover on both endpoints and edge policy; services seen in traces only for nodes with Runtime.Read | No |
| resources/{id}/usage GET | Resource.Discover + Runtime.Read; governance. Any refusal answers the same concealed 404 | No |
| relationships create/update/delete/validate | Relationship.Write on both endpoints; governance; native immutable (409 to a writer, 404 to others) | Changes |
| credentials/me (GET, PUT, DELETE, test), credential-selection/me | A member of the project; the policy must allow personal credentials; an administrator-disabled binding cannot be replaced, removed or enabled by its owner. A credential grants no Unity access and Unity grants give no native access; outsiders get the same 404 | Yes (`credential.personalSet`, `personalRemoved`, `selectionChanged`), never a secret |
| credential-policy PUT, credentials GET, credentials/{id}/disable and enable | ManageSources authority in the project; metadata only, never a secret | Yes (`credential.policyChanged`, `personalDisabled`, `personalEnabled`) |
| relationships/{id}/resolve POST | Resource.Discover and Data.Read on both endpoints, each with its own credential; governance; both rechecked before anything is returned. Any refusal answers the same concealed 404; an invalid or expired item locator answers 400 after authorisation | Audited as `reference.resolved`, `reference.unmatched` or `reference.noValue`, never the value |
| relationship-suggestions GET | Resource.Discover on the resource (else 404); Relationship.Write on both ends for any suggestion to appear, plus Data.Read on MongoDB collections, whose field names come from documents. Otherwise an empty list | No |
| relationship-suggestion dismissal POST | Relationship.Write on both endpoints | Yes |
| catalog refresh (native foreign keys) | As discover POST; keys are recorded only between tables the source's read identity can see | Part of `source.discovered` |
| governance GET | Resource.Discover plus applicable metadata policy | No |
| governance PATCH | Metadata.Write plus governance policy | Yes |
| label-candidates GET | Active project membership, explicit scoped label authority and verified current native identity and visibility. Minimal management projection | No routine read audit |
| security-label PUT | Explicit scoped label authority, recheck native identity and visibility, no unauthorised downgrade | Yes |
| policies GET/POST, mode PUT | Explicit policy authority; mode downgrade controlled | Yes changes |
| member attributes PUT | Explicit attribute authority, no self-escalation | Yes |
| audit GET | Audit.Read; tenant and event sensitivity filters | Access where policy requires |
| preferences GET/PATCH | Own user only | No |
| records POST/PATCH (stretch) | Discover + Data.Insert/Data.Update, governance, enabled capability, writer credentials | Yes |
| records DELETE (roadmap, absent) | Reserved Data.Delete plus all applicable checks | Yes when implemented |

Label-candidate visibility supports onboarding unlabelled resources. It grants no ordinary catalog or preview access. Verify both privileges independently in the [F10.5 regression gate](../features/F10.5-BROWSE-AND-LABEL-ONBOARDING.md).

## Required negative tests

Cross-tenant IDs; no grants for new member/admin; role ceiling blocks Viewer writes; resource grant cannot expose siblings; inherited source grant and individual grant combine; revoking one preserves another; revocation blocks next request and clears previews; grantor cannot exceed delegation or self-grant; role/attribute changes cannot escalate; restricted graph/search/counts concealed; missing/stale/conflicting labels deny; unsupported write grant cannot execute; read-only credentials cannot mutate; write opt-in disabled; concurrent update conflict; no secrets or raw record data in audit/logs. Test every implemented endpoint family with allowed and denied cases. Stretch tests mandatory before enabling writes.

## Project workspace boundary

Organisation is the administrative tenant; Project is the isolated workspace. A user has an OrganisationMember and a separate ProjectMember for each project, with ProjectAdmin, Member or Viewer role. Organisation Owner/Admin are ProjectAdmins of every project in the organisation, through memberships that follow the organisation role and end with it. ProjectAdmin holds every project authority, may manage grants on every source of the project and holds every grantable permission there without a grant (ADR 0017, decided by the product owner on 2026-12-09); governance still applies to them. No self-grant or indirect escalation through membership or role changes. Bootstrap project management authority explicitly and audit it.

Every source registration, credential, catalog item, field, tag, relationship, grant, project policy, subject attribute and project audit event belongs to exactly one project. Enforce organisation/project consistency with composite foreign keys and scoped unique constraints. Organisation policy is a mandatory floor; project policies may tighten but never weaken it. Organisation-wide audit is administrative only and must not expose restricted project data. Project removal or organisation membership removal invalidates access; no cross-project joins, relationships, search or aggregate counts in MVP. Separate registrations may point to the same external database, with independent credentials and metadata; external changes can still affect both registrations.

Resolve project ownership server-side on every operation, verify organisation and project membership, project role ceiling, scoped grants, governance and capability. Organisation-level administration reaches project data only through the ProjectAdmin memberships it implies, so every project check still applies. Grant subjects are ProjectMember IDs or project roles, never organisation roles. Scope tokens, client pools, cache keys, audit and preferences by project. On switch cancel outstanding requests and polls, discard late responses and clear previous previews and sensitive cache; load only authorised project data. Remember last accessible project per user and organisation; revalidate on return. No project ID supplied by the client is proof of access.

MVP: create/list/update/archive projects, manage existing members, project switcher, project-specific preferences and isolation tests. Archive disables data access and polling without deleting external data. Shared registrations, cross-project graphs and aggregation are roadmap; custom dashboards stretch.

Required additional tests: member of A cannot access B by guessed IDs, role grants never cross projects, same external database registrations stay isolated, mixed-project relationship/tag/grant references rejected, project policy cannot weaken organisation floor, archive and membership removal deny subsequent polls, switching drops late responses and prior cache, last-project preference cannot restore revoked access.

## Delivery tiers

See [API_SPEC.md](API_SPEC.md#delivery-tiers) and docs/DELIVERY_PLAN.md.


## External identity and reference access
Fallback uses shared restricted read bindings; expanded target supports personal-only, shared-only and explicit mixed selection. Unity grants never imply native permission. Personal binding owner alone can use/replace/remove it; delegated admins may disable but never retrieve or impersonate it. Shared binding use requires explicit policy/grant; no silent fallback to shared or writer. Discovery visibility is scoped to selected credential identity/version; filter catalog, graph, tags, search, counts, errors and relationship resolution by both Unity policy and current native visibility. Unknown or stale visibility denies disclosure; a missing resource under one identity is not globally deleted. Revalidate native access before retrieval and invalidate visibility/cache/tokens on identity changes or revocation; no cross-identity reuse. Resolve links only within project, checking source and target access, governance and native visibility before lookup and response. Use a generic unavailable result for hidden/nonexistent targets where distinction leaks information. Audit credential management and selection without secrets or raw values. See CREDENTIAL_MANAGEMENT.md.


## Reference exchange
A reference selector or value never grants access. Authorize both endpoints and their selected external identities before extraction/lookup and recheck before disclosure. Do not expose hidden selectors, target existence or raw reference values in logs. Target lookup uses its own authorized credential, never the source credential. No cross-project mappings.
