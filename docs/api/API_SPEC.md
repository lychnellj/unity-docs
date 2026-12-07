# Unity API — initial contract

Approved direction; route and DTO details are proposed implementation baselines, subject to ADR review. Base path `/api/v1`. Same-origin HTTPS, Identity cookies, CSRF token on unsafe methods (including login/logout), JSON, OpenAPI generated from implemented endpoints. No arbitrary SQL, proxy, unrestricted export or credentials in responses. All IDs are opaque Unity UUIDs unless otherwise specified. Resolve tenant ownership server-side. See PERMISSIONS.md.

## Endpoint catalog

Paths relative to base. M = mandatory, S = stretch, R = roadmap. Collection responses use `{items, continuationToken, hasMore}` with bounded limits. GET is non-mutating; discovery refresh is explicit POST.

| Method | Path | Purpose | Scope |
|---|---|---|---|
| POST | /auth/login | Authenticate | M |
| POST | /auth/logout | End session | M |
| GET | /auth/me | Current user | M |
| GET | /organisations | Accessible organisations | M |
| POST | /organisations | Create organisation | M |
| GET/PATCH/DELETE | /organisations/{orgId} | Read/update/delete organisation | M |
| GET/POST | /organisations/{orgId}/members | List/add existing member | M |
| PATCH/DELETE | /organisations/{orgId}/members/{memberId} | Change/remove member | M |
| GET/POST | /organisations/{orgId}/projects | List accessible/create project | M |
| GET/PATCH | /projects/{projectId} | Read/update/archive project | M |
| GET/POST | /projects/{projectId}/members | List/add existing organisation member | M |
| PATCH/DELETE | /projects/{projectId}/members/{memberId} | Change/remove project member | M |
| GET/PATCH | /projects/{projectId}/preferences/me | Own project preferences | M |
| GET/POST | /organisations/{orgId}/governance/policies | Organisation policy floor | M |
| GET | /organisations/{orgId}/audit | Administrative audit only | M |
| GET | /providers | Supported capabilities | M |
| GET/POST | /projects/{projectId}/sources | List sources with reader or management projection / register source | M |
| GET/PATCH/DELETE | /sources/{id} | Read authorised source summary / update or remove as source manager | M |
| POST | /sources/{id}/test | Connection test | M |
| PUT | /sources/{id}/credentials | Replace credentials | M |
| GET/POST | /sources/{id}/grants | List/create source grants | M |
| GET/POST | /resources/{id}/grants | List/create resource grants | M |
| DELETE | /grants/{id} | Revoke grant | M |
| GET | /resources/{id}/permissions/me | Effective permissions and supported operations | M |
| GET | /sources/{id}/resources | Catalog roots | M |
| POST | /sources/{id}/discover | Bounded discovery refresh | M |
| GET | /resources/{id} | Resource metadata | M |
| GET | /resources/{id}/children | Catalog children | M |
| GET | /resources/{id}/fields | Field descriptors | M |
| GET | /resources/{id}/records | Bounded relational preview | M |
| GET | /resources/{id}/documents | Bounded document preview | M |
| GET | /resources/{id}/objects | Bounded object listing | E2 |
| GET | /resources/{id}/content-preview | Bounded object content | E2 |
| GET | /projects/{projectId}/catalog/search | Filtered search | M |
| GET/POST | /projects/{projectId}/tags | List/create tags | M |
| PATCH/DELETE | /tags/{id} | Edit/remove tag | M |
| PUT/DELETE | /resources/{id}/tags/{tagId} | Assign/remove tag | M |
| GET | /resources/{id}/relationships | Visible relationships | M |
| GET | /resources/{id}/graph | Bounded graph | M |
| POST | /projects/{projectId}/relationships | Create manual relationship | M |
| PATCH/DELETE | /relationships/{id} | Edit/remove manual relationship | M |
| POST | /relationships/{id}/validate | Structural validation | M |
| GET/PATCH | /resources/{id}/governance | Read/edit descriptive governance metadata | M |
| GET | /projects/{projectId}/governance/label-candidates | Bounded candidate list for authorised label managers | M |
| PUT | /resources/{id}/security-label | Assign label | M |
| GET/POST | /projects/{projectId}/governance/policies | List/create policy version | M |
| PUT | /projects/{projectId}/members/{memberId}/attributes | Manage attributes | M |
| PUT | /projects/{projectId}/governance/mode | Change mode | M |
| GET | /projects/{projectId}/audit | Filtered audit | M |
| GET/PATCH | /users/me/preferences | Own preferences | M |
| POST | /resources/{id}/records | Insert record | S |
| PATCH | /resources/{id}/records/{recordId} | Update record | S |
| DELETE | /resources/{id}/records/{recordId} | Delete record | R |

## F10.5 browse and label workflow

The reader source projection carries only the source ID, name, provider and safe browsing capabilities. It must include a source with a currently discoverable resource even when the caller's grant is resource-only. Keep management configuration scoped to source managers. The label-candidate route returns minimal label-onboarding metadata under explicit label authority. See [F10.5](../features/F10.5-BROWSE-AND-LABEL-ONBOARDING.md) for disclosure, pagination, revalidation and acceptance rules.

## Initial DTO conventions

- Login: `{email,password}`; response safe user summary, cookie set. Account provisioning via explicitly authorised bootstrap/admin workflow; public registration decision requires ADR.
- Source create: `{name,provider,configuration,credentials}`; provider-specific allowlisted typed configuration, no raw connection strings. Response `{id,name,provider,capabilities,status}`; credentials write-only. Source PATCH excludes credentials. Connection test returns safe status and duration.
- Grant create: `{projectMemberId,role,permission}` exactly one subject; scope from route, never trust body tenant/source IDs. Response includes grant ID, scope, subject, permission, grantor and timestamp. Duplicate grant 409. Expiry stretch. Effective permission response distinguishes granted permissions from currently supported operations; no information about concealed resources.
- Resource descriptor: `{id,sourceId,parentId,name,kind,capabilities,attributes}`; fields include ID, path, common/native type, nullable/key/inferred flags. Filter provider attributes for sensitivity.
- Preview: `?limit=50&continuationToken=...`; capability-specific payload (relational columns/rows, native documents, or object entries) with resourceId, retrievedAt and pagination metadata. Preserve native type semantics; opaque expiring tokens bound to user, project, resource, query and current authorisation. No persistent preview cache; Cache-Control: no-store. Object previews separately bounded by capability; no generic object download.
- Search: `?q=...&limit=...&continuationToken=...`; permission-filter before counts/pagination. Graph: bounded depth/node/edge limits; return only authorised nodes and edges. Relationship create: `{sourceResourceId,targetResourceId,kind,cardinality,description,fieldMappings:[{sourceFieldId,targetFieldId,position}]}`; server controls origin and status. Native links immutable.
- Tags: `{name,description}`; governance metadata: `{title,description,owner,originator,language,retentionUntil}`; label: `{policyIdentifier,policyVersion,classification,categories}`. Policy and subject attribute DTOs use allowlisted schema, version and concurrency checks; never accept arbitrary executable policy. Governance changes audited.
- PATCH uses explicitly allowed fields, rejects unknown/immutable fields; distinguish omitted from null. Use concurrency tokens/If-Match for sensitive configuration and policy updates. Never bind persistence entities directly.
- Stretch writes: PostgreSQL only initially, `{values}` insert and `{changes}` update, stable opaque record identifier, required concurrency precondition for update, validated writable fields, parameterised commands and transaction. Separate write credential and explicit source opt-in; no bulk writes. Do not expose routes until verified. No automatic mutation retries; document uncertain outcomes.

## Responses and operational limits

200 read/update, 201 creation with Location where applicable, 204 deletion/logout, 400 invalid input, 401 unauthenticated, 403 forbidden, 404 missing/concealed, 409 conflict, 412 failed precondition, 428 required precondition missing, 429 throttled (Retry-After where applicable), 502 provider failure, 503 unavailable, 504 provider timeout. RFC 9457 ProblemDetails with safe title/status/code/trace ID; no raw provider errors. Unsupported capabilities return a safe conflict only after access is established; unimplemented routes absent.

Initial defaults: 50 preview records, max 500, 2 MB response, 5/15/30s connection/preview/discovery timeouts, five concurrent operations per source, refresh default 15s/min 5s. Cancellation, rate limits and no overlapping polls. Set explicit bounded catalog/graph limits in ADR before implementation. Audit security changes and mutations, not every poll. Recheck access on every request.

OpenAPI YAML is deferred until exact DTOs and routes are approved; generate and validate against implementation rather than publishing a misleading complete contract now.

## Project workspace boundary

Organisation is the administrative tenant; Project is the isolated workspace. A user has an OrganisationMember and a separate ProjectMember for each project, with ProjectAdmin, Member or Viewer role. Organisation Owner/Admin can administer projects and membership but receive no implicit project data access. ProjectAdmin manages sources and grants only within explicit delegation authority; governance authority remains separate. No self-grant or indirect escalation through membership or role changes. Bootstrap project management authority explicitly and audit it.

Every source registration, credential, catalog item, field, tag, relationship, grant, project policy, subject attribute and project audit event belongs to exactly one project. Enforce organisation/project consistency with composite foreign keys and scoped unique constraints. Organisation policy is a mandatory floor; project policies may tighten but never weaken it. Organisation-wide audit is administrative only and must not expose restricted project data. Project removal or organisation membership removal invalidates access; no cross-project joins, relationships, search or aggregate counts in MVP. Separate registrations may point to the same external database, with independent credentials and metadata; external changes can still affect both registrations.

Resolve project ownership server-side on every operation, verify organisation and project membership, project role ceiling, scoped grants, governance and capability. Organisation-level administration is a separate management path, not a bypass for data access. Grant subjects are ProjectMember IDs or project roles, never organisation roles. Scope tokens, client pools, cache keys, audit and preferences by project. On switch cancel outstanding requests and polls, discard late responses and clear previous previews and sensitive cache; load only authorised project data. Remember last accessible project per user and organisation; revalidate on return. No project ID supplied by the client is proof of access.

MVP: create/list/update/archive projects, manage existing members, project switcher, project-specific preferences and isolation tests. Archive disables data access and polling without deleting external data. Shared registrations, cross-project graphs and aggregation are roadmap; custom dashboards stretch.

Project create: `{name,description}`; project membership create: `{organisationMemberId,role}`; PATCH project accepts name, description and archive state only. Last active project is an own-user preference, validated on use. All child IDs must resolve to the same project, including tag assignments and relationship mappings.

## Delivery tiers

See docs/DELIVERY_PLAN.md for minimum and full delivery scope. Mandatory endpoint families describe the full target; configurable policy administration, native/composite relationships and additional providers are deferred in the minimum tier. Expose only implemented and verified operations. Fixed governance policy enforcement, authorised label/attribute assignment, project isolation, granular grants, delegation, audit and all applicable negative tests remain mandatory. No weaker authorization path is permitted.


## Native exploration and identity extensions
Routes are proposed, not implemented. Existing generic preview route is superseded by capability-specific routes above. Shared metadata endpoints remain common. See PROVIDER_CONTRACTS.md for payload rules. Expanded target: GET/PUT/DELETE `/sources/{id}/credentials/me` (own binding metadata, replace, remove); PUT `/sources/{id}/credential-policy` (delegated admin); PUT `/sources/{id}/credential-selection/me` (explicit allowed identity selection); existing credential PUT manages shared bindings only. GET never returns secrets. Source creation may omit credentials for personal-only sources; no discovery until usable identity exists. Selection changes cancel polling and clear identity-scoped UI state. All unsafe requests require CSRF. Bind tokens to credential binding/version and configuration version as well as existing scope. POST `/relationships/{id}/resolve` accepts a bounded opaque source-item reference, not arbitrary target key/query; re-read authorized source value, resolve approved mapping, check both endpoints and selected identities, return bounded native target locator/preview. No hidden target existence leak. No arbitrary URL, bucket, query or credential override. See CREDENTIAL_MANAGEMENT.md and RELATIONSHIP_RESOLUTION.md. No routes exposed until verified.


## Reference interoperability refinement
Relationship creation accepts validated provider-issued selector identifiers and explicit match semantics; server resolves resource ownership and validates selectors and supported encodings. Resource-only links need no selector. Resolve request remains an opaque source-item locator; never accept a client-supplied reference value or target query. Response is a bounded capability-specific target locator/preview, not a unified joined dataset. Concrete DTOs and equality rules require spike ADR approval. See PROVIDER_CONTRACTS.md and RELATIONSHIP_RESOLUTION.md.
