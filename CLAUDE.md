# Unity --- Claude Code Project Guide

> **Purpose:** This file is the working instruction set for Claude Code
> when assisting with the Unity project. It defines the product
> direction, architectural constraints, security expectations, delivery
> plan, and mandatory development workflow.
>
> **Project status:** Planning baseline. Architectural proposals marked
> *Proposed* must be reviewed and recorded in an ADR before
> implementation. Do not silently treat an unresolved proposal as an
> approved decision.

## 1. Working agreement

Follow `AGENTS.md` for planning, authorisation, delegation and integration. Inspect the relevant code, tests, root specifications and ADRs. Plan acceptance criteria, affected files, dependencies and API, persistence and security implications before coding.

A developer request to keep building covers the next in-scope delivery slice. Ask before material scope, contract, architecture, security or dependency changes. For new dependencies, explain their purpose, alternatives and maintenance cost. Record architectural decisions in ADRs and use full plan-first review for identity, tenancy, credentials, execution and network changes.

Keep changes focused. Verify the combined implementation against the backlog definition of done. Run tests, review permission and secret handling, update the relevant docs, and report actual results and limitations.

## 2. Product vision

### Name

The platform is named **Unity**.

Unity unifies access to multiple databases and data stores through one
self-hosted, multi-user platform.

### Product direction

Unity is a data-source management and exploration platform. Users should
be able to register different data systems, browse their available
resources, inspect metadata, and explore limited data previews from one
consistent interface.

The product should feel like a controlled interface into connected
systems, not like a data warehouse that copies all connected data into
itself.

### Core principles

1.  **Unified access:** One interface for different types of data
    systems.
2.  **Multi-user by design:** Multiple users and organisations can
    safely share selected sources.
3.  **Least privilege:** Users and Unity itself receive only the
    permissions needed for their tasks.
4.  **Read-only exploration initially:** Browsing and previewing are the
    initial product focus.
5.  **Live-feeling experience:** Open views refresh automatically, with
    user-adjustable refresh and preview limits.
6.  **Provider extensibility:** New integrations should fit explicit,
    capability-based contracts.
7.  **Self-hostable:** The initial deployment target is Docker Compose.
8.  **Understandable architecture:** Prefer clear boundaries and
    documented decisions over unnecessary patterns.

## 3. Data-source scope

Unity must support both databases and other data stores. Do not force
fundamentally different systems into one oversized relational
abstraction.

### Initial integration targets

  -----------------------------------------------------------------------
  Category                Provider                Scope
  ----------------------- ----------------------- -----------------------
  Relational database     PostgreSQL              Core

  Relational database     Microsoft SQL Server    Core

  Document database       MongoDB                 Core

  Object storage          S3-compatible storage   Core

  Object storage          AWS S3                  Through S3-compatible
  implementation                                  provider

  Object storage          MinIO                   Through S3-compatible
  implementation                                  provider

  Key-value store         Redis                   Stretch goal
  -----------------------------------------------------------------------

AWS S3 and MinIO should normally share one S3-compatible provider
implementation, configured with the appropriate endpoint, region,
addressing style, and authentication settings. Do not create duplicated
provider implementations unless a documented technical limitation
requires it.

### Provider-specific concepts

-   Relational databases: databases, schemas, tables, columns, rows.
-   Document databases: databases, collections, documents, fields.
-   Object storage: buckets, prefixes, objects, object metadata.
-   Key-value stores: key spaces, keys, values, and supported data
    types.

The frontend may present these through a common navigation experience,
but the backend contracts must preserve provider-specific semantics.

### Provider architecture

Use a small shared provider foundation and separate capability
interfaces. The exact names and signatures must be proposed and approved
in a provider-contract ADR before implementation.

Illustrative shape:

``` csharp
public interface IDataSourceProvider
{
    string ProviderType { get; }
    DataSourceCapabilities Capabilities { get; }
}

public interface IConnectionTester
{
    Task<ConnectionTestResult> TestConnectionAsync(
        DataSourceConnection connection,
        CancellationToken cancellationToken);
}

public interface IDataCatalogProvider
{
    Task<IReadOnlyList<DataContainer>> GetContainersAsync(
        DataSourceConnection connection,
        CancellationToken cancellationToken);

    Task<IReadOnlyList<DataResource>> GetResourcesAsync(
        DataSourceConnection connection,
        ResourceIdentifier parent,
        CancellationToken cancellationToken);
}

public interface IRecordPreviewProvider
{
    Task<DataPage> GetPreviewAsync(
        DataSourceConnection connection,
        ResourceIdentifier resource,
        DataPageRequest request,
        CancellationToken cancellationToken);
}
```

Additional capabilities may include schema/metadata inspection, object
listing, object metadata, and supported file previews. A provider
implements only the capabilities that make sense for its system.

Use dependency injection and an explicit provider registry. Do not
implement dynamic assembly/plugin loading in the initial release. Expose
provider metadata and capabilities through a minimal API endpoint so the
UI can build suitable connection forms, while the backend remains
authoritative for validation.

## 4. Unity metadata, data tagging, and traceability

Unity should maintain a metadata layer of its own, separate from the connected systems. Users must be able to classify and describe data in Unity without modifying the original database, collection, bucket, object, or record.

This is a core catalog capability and a foundation for future visualisation, reporting, data pipelines, and governance features.

### Separate tags from lineage/provenance

These concepts are related but not interchangeable:

- **Tags/classification:** What a data resource represents or how it should be categorised. Examples: `finance`, `customer-data`, `analytics`, `production`, `sensitive`, `marketing`, `source-of-truth`.
- **Business metadata:** Human-readable descriptions, ownership, responsible team, business meaning, data domain, and documentation links.
- **Lineage:** Relationships showing where data came from and how it relates to other resources or derived datasets.
- **Provenance:** Evidence about a particular retrieval or derived result, such as the source resource, retrieval time, operation, applied filters, transformation/version, and relevant parameters.

Do not treat a tag as proof of origin. Tags describe and classify; lineage and provenance provide traceability.

### Metadata ownership and attachment points

Metadata is stored and managed by Unity. It should be attachable to stable Unity representations of:

- A data source/connection.
- A database, schema, table, collection, bucket, or other provider container/resource.
- A table column or document field when the provider exposes suitable metadata.
- An object or file in object storage, where useful and practical.
- A future Unity-managed dataset, saved query, visualisation, or pipeline output.

Do not attempt to tag every individual row, document, or object in the MVP. Record-level tagging would create substantial scale, synchronisation, and identity challenges and should be considered only for a concrete use case.

### Proposed metadata model

Consider a flexible but constrained model such as:

- `CatalogItem` — Unity's stable representation of an external source/resource, including its organisation, project and provider identity.
- `Tag` — a reusable project-scoped tag with a name, optional description, and optional category/colour.
- `CatalogItemTag` — many-to-many association between catalog items and tags, including who assigned it and when.
- `CatalogMetadata` — optional structured descriptive metadata such as business description, owner/team, domain, classification, and documentation reference.
- `LineageRelation` — a directed relationship between catalog items or future derived assets, with a relationship type and provenance details where applicable.
- `Activity/Audit event` — records relevant metadata changes, including tag assignment/removal and description or ownership changes.

This is a conceptual model, not an instruction to create every entity immediately. During planning, compare a normalised relational model with a more flexible metadata representation. Keep tag names and categories governed enough to avoid uncontrolled duplicates, while allowing organisations to define their own vocabulary.

### Stable resource identity

External names and paths can change. Unity needs a stable internal identifier for each catalog item, separate from the provider's current display name or path.

Store enough provider-specific identity information to resolve the resource again, such as provider type, source ID, database/schema/table identifiers, collection name, bucket/key, and any provider-specific identifier. Treat names and paths as mutable attributes where the provider allows it.

When a resource is renamed, moved, deleted, or becomes inaccessible, Unity should not silently attach its metadata to a different resource that happens to reuse the same name. Define and test reconciliation behaviour. If identity cannot be established confidently, mark the catalog item as unresolved or stale and require reconciliation rather than guessing.

### Traceability for future visualisation

Design metadata and lineage so that a future visualisation can answer:

- Which organisation and source did this data come from?
- Which database/table, collection, bucket/object, or other resource was used?
- When was the data retrieved?
- Was it a live preview or a saved/derived dataset?
- Which filters, parameters, or transformations were applied?
- Which upstream resources contributed to the result?
- Which version of a transformation or pipeline produced it, if applicable?

For the MVP, establish resource identity, tags, descriptions/ownership metadata, and basic source-to-resource relationships. Do not build a full lineage engine, transformation runtime, or visual lineage graph within the six-week scope. Preserve the ability to add those capabilities later.

A live preview should at minimum be attributable to its source resource and retrieval time. If Unity later stores derived data or saved visualisation datasets, persist a provenance record with the derivation details needed to reproduce or explain the result. Avoid storing sensitive query parameters or raw data unnecessarily.

### Permissions and security

- Metadata and tags are project-scoped by default.
- Users must have permission to view the underlying catalog item before they can view its metadata or tags.
- Only authorised roles/users may create, edit, or delete tags and metadata.
- Tagging must not grant access to a source or bypass source-level permissions.
- Do not put secrets, credentials, personal data, or sensitive record contents into tag names or descriptions.
- Audit changes to tags, ownership, classification, and lineage where they affect governance or traceability.
- Descriptive tags never enforce access. Structured security labels are separate and must be enforced in governed mode as specified below.

### Initial user experience

The MVP should allow an authorised user to:

- Add and remove project-defined tags on a source or discovered resource.
- Search/filter the catalog by tag.
- Add or edit a resource description and, if included in scope, an owner/team field.
- View the resource's origin: connected source, provider type, and external resource path/identifier.
- See when Unity last discovered or refreshed the resource metadata.

Keep this workflow provider-neutral. The same Unity metadata controls should work for relational tables, MongoDB collections, and S3 buckets/objects where supported.

### Resource Relationship Graph — core MVP

Unity must visualise native and manually defined relationships between resources and fields, including across providers. Store graph metadata in Unity PostgreSQL; use React Flow for rendering. No graph database is required. Record the design rationale in an ADR before implementation.

- Native: discover declared PostgreSQL and SQL Server foreign keys, including composite keys as grouped mappings. Do not invent constraints for MongoDB or S3.
- Defined: authorised users create, edit and delete resource-level or field-level relationships across sources, e.g. PostgreSQL `customers.customer_id` to SQL Server `orders.customer_id`, MongoDB `customerId`, or S3 object metadata `order_id` where available.
- Inferred: suggestions and value-based validation are stretch goals; never present suggestions as confirmed facts.

Extend the existing `CatalogItem` model (also called DataResource in the degree plan), rather than duplicating resource identities. Add `ResourceField` (catalog item ID, provider field path, type, key metadata, last discovery time), `ResourceRelationship` (organisation, project, source/target catalog item IDs, origin type, cardinality or unknown, description, creator, timestamps, status), and field mappings with source/target field IDs. Optional mappings permit resource-only links; multiple mappings represent composite keys. Validate field ownership, tenant consistency and duplicates. Native relationships are read-only in Unity; refresh discovery and mark missing or changed endpoints stale. Manual links are assertions, not enforced foreign keys or proof of matching values. Relationship management must never modify external data or constraints.

Graph view: pan/zoom, move/select nodes, inspect metadata, filter by source/tag/type, expand bounded neighbours, navigate to live explorer, and manage manual edges. Provide a keyboard-accessible relationship list. Use narrow graph-read and relationship-management operations; enforce authorisation on both endpoints for every read, traversal and mutation. Do not reveal hidden nodes, edges, counts or search results. Bound traversal depth, node/edge counts and request rates. Audit manual changes. Test native/composite discovery, cross-source mappings, stale metadata, denied writes, cross-tenant access and hidden-neighbour leakage.

Relationships describe associations, not transformation lineage. Keep full lineage, federated joins and analytics execution outside MVP. Resource-level tagging remains core; record-level tagging remains future work unless stable identifiers and scope are approved.

## 5. Users, organisations, identities, and access control

### Distinguish Unity users from source identities

These are separate concepts and must not be conflated:

-   **Unity user:** A person who authenticates to the Unity application.
-   **Source identity:** Credentials Unity uses when connecting to an
    external data source.

The fallback uses restricted project-shared credentials. The expanded target supports personal project-member credentials alongside explicitly authorised shared bindings. External SSO/OIDC remains roadmap. Never conflate external credentials with Unity passwords.

## Project workspace boundary

Organisation is the administrative tenant; Project is the isolated workspace. A user has an OrganisationMember and a separate ProjectMember for each project, with ProjectAdmin, Member or Viewer role. Organisation Owner/Admin can administer projects and membership but receive no implicit project data access. ProjectAdmin manages sources and grants only within explicit delegation authority; governance authority remains separate. No self-grant or indirect escalation through membership or role changes. Bootstrap project management authority explicitly and audit it.

Every source registration, credential, catalog item, field, tag, relationship, grant, project policy, subject attribute and project audit event belongs to exactly one project. Enforce organisation/project consistency with composite foreign keys and scoped unique constraints. Organisation policy is a mandatory floor; project policies may tighten but never weaken it. Organisation-wide audit is administrative only and must not expose restricted project data. Project removal or organisation membership removal invalidates access; no cross-project joins, relationships, search or aggregate counts in MVP. Separate registrations may point to the same external database, with independent credentials and metadata; external changes can still affect both registrations.

Resolve project ownership server-side on every operation, verify organisation and project membership, project role ceiling, scoped grants, governance and capability. Organisation-level administration is a separate management path, not a bypass for data access. Grant subjects are ProjectMember IDs or project roles, never organisation roles. Scope tokens, client pools, cache keys, audit and preferences by project. On switch cancel outstanding requests and polls, discard late responses and clear previous previews and sensitive cache; load only authorised project data. Remember last accessible project per user and organisation; revalidate on return. No project ID supplied by the client is proof of access.

MVP: create/list/update/archive projects, manage existing members, project switcher, project-specific preferences and isolation tests. Archive disables data access and polling without deleting external data. Shared registrations, cross-project graphs and aggregation are roadmap; custom dashboards stretch.

## 6. Live exploration and refresh behaviour

Opening a source or resource should retrieve current information from
the external system. Unity should not require users to manually refresh
every view.

### Initial implementation

Use automatic polling for the MVP. This provides near-real-time updates
without requiring database-specific change streams or a persistent event
infrastructure.

Suggested controls:

  Setting            Initial options
  ------------------ -------------------------------------------------------
  Refresh interval   Off, 5s, 15s, 30s, 60s
  Preview limit      25, 50, 100, 250, 500
  Manual refresh     Refresh now
  Sorting            Supported columns/fields where the provider allows it

Defaults and maximums must be configurable. Users may choose
preferences, but the server must enforce safe upper bounds regardless of
client input.

### Behaviour and safeguards

-   Refresh only the resource currently being viewed, not every
    registered source.
-   Pause or reduce polling when the browser tab is inactive or the user
    navigates away.
-   Cancel obsolete requests when changing resources or leaving a view.
-   Use cancellation tokens, connection timeouts, and request limits.
-   Use pagination or bounded previews; never load an entire table,
    collection, bucket, or object by default.
-   Make unsupported sorting/filtering explicit rather than silently
    emulating it incorrectly.
-   Show last-updated time and useful loading/error states.
-   Avoid overlapping requests when a previous refresh has not
    completed.
-   Keep the initial exploration experience read-only.

Polling is near-real-time, not guaranteed instantaneous consistency.
WebSockets, database change streams, or provider-specific subscriptions
may be considered later if justified by measured requirements.

## 7. Security requirements --- non-negotiable

Security is a primary architectural concern, not a final-week task.

### Least-privilege API design

Expose only endpoints and operations required by the product. Prefer
narrow, purpose-specific endpoints over generic proxy or execution
endpoints.

Initial API surface may include:

-   Authentication and current-user information.
-   Organisation listing and management.
-   Organisation member and invitation management.
-   Permitted source listing and source registration.
-   Source configuration and connection testing.
-   Provider capability discovery.
-   Resource/container discovery.
-   Bounded, read-only previews.
-   Audit history where authorised.

Illustrative endpoint names only; final routes and payloads require an
API ADR.

Do not expose in the MVP: - Unauthenticated private-resource
endpoints. - An arbitrary SQL execution endpoint. - A generic HTTP,
database, or network proxy. - Unrestricted object download or upload
operations. - Debug endpoints that reveal configuration, secrets, or
internal topology. - Provider operations that are not required by the
current user experience.

### External systems must also use least privilege

Unity's permissions can restrict access but must never elevate the
privileges of the external identity.

Use dedicated, restricted credentials: - PostgreSQL: read-only database
user restricted to required databases/schemas. - SQL Server: read-only
login and appropriate database permissions. - MongoDB: read-only role
scoped to required databases/collections. - S3/MinIO: list/read
permissions scoped to the required buckets and prefixes.

Document the required external permissions for every provider. Do not
require administrator/root credentials as the normal setup path.

### Credential and secret handling

-   Encrypt external credentials at rest using a documented
    key-management approach.
-   Keep encryption keys outside the application database and
    protect/persist them appropriately for deployment.
-   Never return secrets after initial submission.
-   Never log connection strings, passwords, access keys, secret keys,
    tokens, or unredacted provider errors.
-   Redact exception messages and connection diagnostics before
    returning them to clients.
-   Support credential replacement/rotation without exposing the
    previous value.
-   Keep application secrets out of source control and provide safe
    environment-variable or secret-file configuration.

### Network and request safety

-   Validate provider type and connection configuration server-side.
-   Apply strict connection and operation timeouts.
-   Restrict outbound network access where practical; account for SSRF
    risks when accepting hostnames or custom S3-compatible endpoints.
-   Do not allow arbitrary URL schemes, local file access, cloud
    metadata endpoint access, or unrestricted internal network probing.
-   Validate host/port/endpoint settings and document deployment-level
    egress controls.
-   Apply request-size limits, pagination limits, rate limits, and
    concurrency limits.
-   Use safe error responses that do not disclose internal hostnames,
    stack traces, credentials, or infrastructure details.
-   Use HTTPS in production deployments and secure cookie settings if
    cookie authentication is selected.

### Authentication

Use local ASP.NET Core Identity with HTTP-only cookies, Secure in production, appropriate SameSite, CSRF protection for mutations and HTTPS. No browser local-storage tokens. External SSO/OIDC and account linking are roadmap items.

## 8. Proposed technology and architecture baseline

These are planning defaults, subject to ADR approval:

-   Backend: ASP.NET Core / C# on a supported .NET release.
-   Frontend: React + TypeScript.
-   Frontend build: Vite.
-   Styling: Tailwind CSS and a consistent component system.
-   Server state: TanStack Query or an equivalent reviewed choice.
-   Routing: React Router or an equivalent reviewed choice.
-   Application persistence: PostgreSQL with EF Core.
-   Authentication: local ASP.NET Core Identity with secure cookies.
-   External providers: native provider drivers/SDKs.
-   API documentation: OpenAPI/Swagger.
-   Tests: xUnit, integration tests, and Testcontainers where
    appropriate.
-   Deployment: Docker Compose.
-   CI: GitHub Actions.

Prefer a **modular monolith** for the six-week project. Maintain clear
dependency boundaries so provider implementations and application
modules can evolve independently. Do not introduce microservices,
message brokers, distributed orchestration, CQRS/MediatR, or dynamic
plugin loading without a concrete requirement and approved ADR.

### Proposed backend boundaries

``` text
src/
├── Unity.Api/
├── Unity.Application/
│   ├── Abstractions/
│   ├── Features/
│   │   ├── Authentication/
│   │   ├── Organisations/
│   │   ├── Projects/
│   │   ├── Members/
│   │   ├── Permissions/
│   │   └── DataSources/
│   └── DTOs/
├── Unity.Domain/
│   ├── Entities/
│   ├── Enums/
│   └── ValueObjects/
├── Unity.Infrastructure/
│   ├── Identity/
│   ├── Persistence/
│   ├── Security/
│   └── Auditing/
└── Providers/
    ├── Unity.Providers.Abstractions/
    ├── Unity.Providers.PostgreSQL/
    ├── Unity.Providers.SqlServer/
    ├── Unity.Providers.MongoDB/
    └── Unity.Providers.S3/
```

The exact project structure can be adjusted after repository setup, but
dependency direction must remain intentional. Domain logic must not
depend on infrastructure or provider SDKs.

### Frontend typography

Use **JetBrains Mono** as the default font across the Unity frontend, with a monospace fallback.

### Frontend areas

-   Authentication.
-   Organisation and project switcher, project-specific preferences and settings.
-   Organisation members and roles.
-   Data-source overview.
-   Add/edit/test source flows.
-   Resource explorer adapted to provider capabilities.
-   Data preview with refresh and limit controls.
-   Permission-aware navigation and empty/denied states.

The frontend must never be treated as the security boundary.

## 9. Visual identity and UI direction

The selected Unity palette is:

  -----------------------------------------------------------------------
  Colour                  Hex                     Role
  ----------------------- ----------------------- -----------------------
  Deep navy               `#172D46`               Primary foundation,
                                                  navigation, strong
                                                  surfaces

  Muted eucalyptus        `#78958A`               Secondary colour,
                                                  selected states,
                                                  restrained status
                                                  accents

  Warm orange             `#F28C45`               Contrasting action
                                                  accent for essential
                                                  actions
  -----------------------------------------------------------------------

### Usage rules

-   Deep navy is the primary brand/foundation colour.
-   Muted eucalyptus is the confirmed secondary colour. Keep it calm and
    restrained; do not replace it with a bright saturated teal.
-   Warm orange is reserved for high-value actions such as **Add
    source**, **Create organisation**, and **Invite member**.
-   Do not use orange indiscriminately for navigation, decoration, or
    ordinary status labels.
-   Use neutral backgrounds and restrained borders to keep the interface
    professional and comfortable to look at.
-   Check text/background contrast and focus indicators for
    accessibility. Do not assume the selected brand colours are suitable
    for every text pairing.
-   Define hover, active, disabled, error, warning, and focus states as
    part of the design system.
-   Prefer consistent reusable components over one-off styling.

The intended feel is a polished, understated enterprise data tool: navy
structure, soft eucalyptus accents, and a distinctive orange for
important actions.

## 10. Testing strategy

Testing must cover behaviour and security boundaries, not just happy
paths.

### Unit tests

-   Domain invariants and validation.
-   Permission evaluation.
-   Provider capability mapping and configuration validation.
-   Preview limit and refresh policy validation.
-   Credential redaction and safe error mapping.

### Integration tests

-   Authentication and organisation membership.
-   Organisation/source CRUD.
-   Provider connection and discovery flows.
-   Persistence and migrations.
-   Credential encryption/decryption boundaries.
-   Audit logging.

### Security-focused tests

-   Cross-organisation and cross-project isolation, switching races and IDOR attempts.
-   User without source permission cannot discover or preview it.
-   Lower-privilege user cannot perform admin operations.
-   Revoked membership/permission takes effect.
-   Secrets never appear in API responses or logs.
-   Invalid provider configuration and unsafe endpoints are rejected.
-   Pagination, preview limits, timeouts, and rate limits are enforced
    server-side.

### Provider tests

Use containerised dependencies where practical. Test each provider's
real capabilities and ensure unsupported capabilities are reported
rather than faked.

## 11. Architecture Decision Records

Create and maintain `/docs/adr/`. An ADR should include:

-   Context.
-   Options considered.
-   Decision.
-   Rationale.
-   Trade-offs and consequences.
-   Security implications.
-   Status (proposed, accepted, superseded).

Initial ADR backlog:

1.  Modular monolith versus microservices.
2.  React + TypeScript frontend.
3.  ASP.NET Core backend.
4.  Organisation and project-based multi-tenancy.
5.  Unity user identity versus external source identity.
6.  Authentication mechanism and session strategy.
7.  Project RBAC plus individual and role grants at source/resource scope.
8.  Individual grants, inheritance and delegation; groups deferred.
9.  Capability-based provider contracts.
10. Separate relational, document, object-storage, and key-value
    capabilities.
11. S3-compatible AWS S3/MinIO integration.
12. PostgreSQL application persistence and EF Core.
13. External credential encryption and key management.
14. Read-only exploration in the MVP.
15. Polling-based refresh and server-enforced limits.
16. Least-privilege API and external connection model.
17. Docker Compose deployment.
18. Integration testing and Testcontainers.
19. API versioning, validation, and error response conventions.
20. Unity-managed catalog metadata and tagging model.
21. Stable external resource identity and reconciliation.
22. Lineage/provenance model and MVP boundaries.

Do not create ADRs merely to justify decisions after the fact. Record
the reasoning before implementation where possible, and update an ADR
when evidence changes the decision.

## 12. Six-week delivery plan

Follow docs/DELIVERY_PLAN.md for the fallback-first sequence, weekly gates and 51 SP minimum / 68 SP original target / 83 SP expanded target. Build a verified PostgreSQL vertical slice, then MongoDB and the complete minimum workspace, metadata and manual graph workflow before integrating optional extensions. The scope priorities below describe the full target; delivery priority is governed by DELIVERY_PLAN.md. Security requirements apply at every level.

### Scope priorities

**Must have** - Authentication. - Organisations and memberships. - Role
and source-level authorization. - PostgreSQL, SQL Server, MongoDB, and
S3-compatible AWS S3/MinIO integration. - Data-source management and
connection testing. - Resource discovery and bounded read-only
previews. - Credential protection. - Least-privilege API and external
identities. - Automatic refresh with server-enforced limits. -
Organisation and project isolation tests. - Docker Compose deployment. - Structured governance metadata, enforced labels and basic attribute-based policy checks in governed mode; governance audit and negative tests.
- Resource tagging, basic provenance, native foreign-key discovery, manual cross-source relationships and interactive graph.

**Should have** - Persistent user preferences and advanced administration polish. Audit security-relevant changes in the core scope.

**Stretch** - Automatic relationship inference and value validation. - Redis. - More advanced group management. -
Provider-specific subscriptions/change streams. - Advanced filtering and
sorting where safely supported.

**Future, not MVP** - External SSO/OIDC, invitations and group grants. - Federated cross-source joins and full lineage engine. - Arbitrary SQL execution. - External deletion, schema changes and object writes; PostgreSQL insert/update are stretch only. - Data synchronization and transformation pipelines. -
Dynamic plugin loading/third-party plugin SDK. - Microservices or
distributed execution.

## 13. Approved evolutionary architecture baseline

These decisions supersede conflicting earlier proposals. Record the approved baseline in ADRs; exact implementation remains revisable. Prefer the simplest working solution. If evidence shows a limitation, explain alternatives and trade-offs, obtain approval, supersede the ADR, implement and verify. Rewrites are acceptable when justified; never weaken security or integrity.

### Provider interoperability and native representation (initial C# shape)

```csharp
public sealed record ResourceDescriptor(string ExternalId, string Name,
    string? ParentExternalId, ResourceKind Kind,
    IReadOnlyList<ResourceCapability> Capabilities,
    IReadOnlyDictionary<string, JsonElement> Attributes);
public sealed record FieldDescriptor(string ExternalId, string Name,
    string Path, DataKind Kind, string NativeType,
    bool? IsNullable, bool IsPrimaryKey, bool IsInferred);
public enum ResourceKind { Database, Schema, Table, View, Collection,
    Bucket, Prefix, Object, Unknown }
public enum DataKind { Boolean, Integer, Decimal, FloatingPoint, String,
    Date, Time, DateTime, Identifier, Binary, Object, Array, Unknown }
public enum ResourceCapability { DiscoverChildren, InspectFields,
    PreviewRecords, DiscoverRelationships, ListObjects, PreviewObject,
    InspectMetadata }
public sealed record PreviewRequest(int Limit, string? ContinuationToken);
public sealed record RelationalPreviewResult(IReadOnlyList<FieldDescriptor> Fields,
    IReadOnlyList<JsonElement> Items, string? ContinuationToken,
    DateTimeOffset RetrievedAt, bool HasMore);
```

Keep native types and provider-specific attributes; categories do not imply join compatibility. Mark sampled MongoDB fields inferred; preserve nested paths, numeric precision, timestamps, identifiers and binary representation. S3 prefixes are virtual; use separate object capabilities. Bind opaque continuation tokens to source/resource and authorised request context. Never trust client-supplied identifiers as executable SQL. Test the contract against all four providers before stabilising it.

### Catalog reconciliation and relationships

Internal UUIDs identify catalog resources; provider identifiers are scoped to a registered source. Discover on opening a source and on manual refresh. Upsert discovered entries; mark Active, Stale or Missing. Only successful complete discovery of the relevant scope can establish absence; failures or partial pages cannot. Preserve tags and relationships; do not automatically match renames or reused names when identity is uncertain. Allow administrator reconciliation. Scheduled discovery is deferred.

Separate RelationshipOrigin (Native, Manual, Inferred), RelationshipKind (ForeignKey, References, EquivalentIdentifier, RelatedTo, Contains), cardinality (OneToOne, OneToMany, ManyToMany, Unknown) and status (Unverified, StructurallyValid, Stale, Invalid). Store ordered field mappings (SourceFieldId, TargetFieldId, Position) for composite keys; allow resource-level edges without mappings. Validate existence and type compatibility separately from optional on-demand instance resolution; resolution is not proof of global referential integrity. Warn on conversion or incompatible types; manual semantic links may remain. Missing fields invalidate links; failed discovery makes them stale. Preserve definitions. Native constraints are read-only and rediscovered. Inference and bulk value validation are deferred; bounded exact reference resolution is an expanded-target feature.

### Provider execution and operational defaults

Central execution service uses native driver pools and reuses clients only within compatible source/credential contexts; invalidate on credential rotation. Enforce cancellation, timeouts, bounded concurrency and safe errors; back off after repeated failures. Initial configurable defaults: connect 5s, preview 15s, discovery 30s; 50 records default, 500 maximum, 2 MB response maximum; refresh 15s default, 5s minimum; 5 concurrent operations per source; no automatic preview retries. Measure and revise. Pause inactive views and prevent overlapping polls.

### Search, observability and deployment

Basic permission-filtered PostgreSQL catalog search covers names, fields, tags, descriptions, source/provider/resource types; no external search engine. Use parameterised queries and indexes as needed. Structured ILogger logs, correlation IDs, health checks, last successful source operation and operation durations; audit membership, permissions, source and credential changes, tags and relationships, not every poll. Never log secrets or preview contents. OpenTelemetry and advanced dashboards are stretch goals.

Trusted self-hosted internal deployment, not public SaaS. Use administrator-approved network allowlists and deployment egress restrictions; validate resolved destinations, redirects and DNS changes, block cloud metadata and unauthorised destinations while allowing approved private sources. Use ASP.NET Core Data Protection with separate credential purpose and persistent protected key ring outside the database. Document database/key backups, restoration, volumes and rotation; verify recovery. No Kubernetes or additional secret infrastructure required.

### Acceptance and early experiments

Exercise PostgreSQL fields, nested MongoDB fields, MinIO browsing, composite foreign keys, manual cross-provider links and restricted graph nodes early. Reusable provider contract tests, tenant isolation, no credential leakage, bounded polling, safe reconciliation, permission-filtered search, persistent tags/relationships, clean Compose deployment and keyboard-accessible core flows are acceptance criteria. Document reproducible concurrent-user workload and results before setting latency targets. Provide a short provider development guide. Keep saved views/bookmarks, SSO, invitations, scheduled discovery, inference, value validation, record-level tagging, federated joins, visualisations and dynamic plugins on the roadmap. Rebalance sprint work rather than silently expanding capacity.

## 14. Data governance and safe handling — approved MVP baseline

Governance is cross-cutting, provider-neutral and evolutionary. Public interoperability principles, including NCMS (STANAG 5636), confidentiality labelling (4774) and metadata binding (4778), inform the design; do not brand Unity as NATO-compliant or claim conformance. Use synthetic, non-classified test data only. No classified processing or accreditation is in scope.

### Metadata and policy contracts

Initial internal contracts (not normative schemas):

```csharp
public sealed record GovernanceMetadata(Guid ResourceId, long Version,
    string? Title, string? Description, string? Originator, string? Owner,
    string? Language, DateTimeOffset? CreatedAt, DateTimeOffset? ModifiedAt,
    DateTimeOffset? RetentionUntil, SecurityLabel? Label);
public sealed record SecurityLabel(string PolicyIdentifier, string PolicyVersion,
    string Classification, IReadOnlyList<SecurityCategory> Categories);
public sealed record SecurityCategory(string Type, IReadOnlyList<string> Values);
```

Persist organisation policy floors and project-scoped policy versions, resource metadata versions, label categories and subject attributes with tenant-consistent references. Record source of metadata, assignment actor/time and validation state; distinguish imported, manually assigned and unverified metadata. Retention dates are advisory in MVP, never delete external data. Keep descriptive tags separate from security labels. Start with one synthetic policy profile and explicit permitted label/category combinations; no general-purpose policy language or SPIF parser. Policy identifiers and values are configurable, not hardcoded NATO ranks. Validate unknown policy versions, categories and values as denied in governed mode.

### Enforcement and lifecycle

- Standard mode retains RBAC and source grants for ordinary data; governed mode additionally requires valid, current labels and matching subject attributes. Unlabelled never means public. Mode changes require authorised governance administration and audit; no user-controlled bypass.
- Central policy evaluation combines authentication, tenant, operation, effective role/individual source/resource grants, external credential capability and applicable label/need-to-know/release restrictions. All required checks must pass. Owner/Admin roles do not bypass governed checks. Subject attributes are synthetic local authorisations, not verified clearances. Separate permission to manage policies, attributes and labels; prevent self-grant and unauthorised downgrade. Bootstrap governance authority explicitly in deployment and audit changes.
- Governed resources are denied on missing, conflicting, stale, invalid or unverifiable required labels. Import recognised provider metadata where supported; otherwise require authorised assignment. Preserve metadata on discovery failure, but deny affected governed access until revalidated. Do not silently downgrade, infer public status or transfer labels to uncertain identities. For heterogeneous resource contents, require an approved conservative resource-level label covering all previewed content; otherwise deny previews. No record-level enforcement claim.
- Apply policy before provider execution and before returning catalog, fields, tags, previews, graph endpoints/edges, counts or search results. Edges may themselves be sensitive; require both endpoints and applicable edge policy, deny if uncertain. No derived dataset or aggregation classification engine in MVP. Recheck access on each poll; invalidate cached authorisation and clear UI previews on revocation. No persistent preview cache, raw payload logging, exports or replication in MVP. Use no-store responses for sensitive previews, HTTPS and protected backups; do not promise control of screenshots or copies after delivery.
- Audit policy, mode, label, attribute and access-grant changes and denied governed operations with minimal identifiers, actor, time, outcome and policy version; protect audit access, avoid secrets and raw contents, define retention and avoid unbounded poll logging. Keep audit and operational logs separate.
- Test denied access for missing/invalid/stale/conflicting labels, mismatched attributes, admin bypass, self-grant, downgrade, cross-tenant policy references, revocation during polling and hidden graph/search metadata. Test positive access and audited changes. Use synthetic fixtures only.

### Interoperability and future scope

Keep adapters for external metadata formats separate from internal contracts. NCMS XML mapping and object-specific SHA-256 binding prototypes are stretch only after core security passes. A digest covers exact finite snapshot bytes and associated metadata version, not a mutable live table; it is not authenticity or formal binding conformance. Export, signing/trust infrastructure, formal schema/business-rule validation, SPIF import, external identity federation and accreditation are future work. Document applicable standards editions and obtain authoritative specifications before claiming conformance.

### Delivery and ADRs

Weeks 1–2: policy/label model, governance authority and central access checks; weeks 3–4: catalog metadata, label assignment and enforcement across providers, search and graph; weeks 5–6: adversarial tests, audit and deployment documentation. Add ADRs for governance boundaries, metadata mapping, label policy, combined RBAC/ABAC and binding. Keep security mandatory; defer optional UI polish, inference and prototypes first. Governance effort is included in the consolidated 68 SP baseline; see docs/BACKLOG.md.

## 15. Definition of done

A task is not complete merely because code has been written.

Before declaring a task complete: - The approved acceptance criteria are
met. - Relevant tests have been added or updated and run. -
Authorization and tenant boundaries are verified. - Secrets and
sensitive errors are handled safely. - No unrelated changes have slipped
into the diff. - Documentation and ADRs are updated where necessary. -
Any limitations or uncompleted work are reported clearly.

For a feature that touches an API endpoint, verify both the allowed path
and denied/unauthorised paths.

For a feature that touches a provider, verify its real supported
capabilities and least-privilege external permissions.

For a feature that touches multi-tenancy, verify cross-organisation
isolation.

------------------------------------------------------------------------

Follow the working agreement in section 1 and resolve conflicting requirements with the developer.

## Approved API and access-grant extension

This section supersedes conflicting role-only or read-only scope statements. Read-only external exploration remains mandatory; PostgreSQL insert/update is optional stretch, never a prerequisite for completion. See `docs/api/API_SPEC.md` and `docs/api/PERMISSIONS.md` for the initial contract; inspect and approve ADRs before implementation. Do not expose planned mutation routes until implemented and verified.

- AccessGrant: organisation and project IDs, exactly one project member ID or project role, source ID, optional resource ID, operation, grantor, creation timestamp; optional expiry is stretch. Enforce tenant-consistent foreign keys, resource/source ownership and uniqueness.
- Default deny for every role. Role ceilings intersect with additive role and individual grants; source grants inherit to descendants, resource grants apply only to that resource. No implicit sibling access. No explicit deny overrides in MVP. Revocation removes only the selected grant; re-evaluate subsequent requests and cancel/clear affected previews.
- Delegation is a separately authorised, scoped operation; no self-grant, no grant beyond delegation authority, no privilege escalation through role or attribute changes. Bootstrap authority explicitly and audit it. Grant management does not imply data access.
- Keep Data.Read, Data.Insert, Data.Update, Data.Delete, Resource.Discover, Metadata.Write, Tag.Write, Relationship.Write, Source.Manage, Access.Manage, Governance.Manage and Audit.Read distinct. Reserve future write permissions without enabling operations.
- Enforce governance, capability, source write opt-in and external credential restrictions independently. Use separate least-privilege writer credentials for stretch writes; no arbitrary SQL, bulk writes, schema changes or deletion. Parameterise commands, validate writable fields, require stable keys and concurrency preconditions, use transactions and audit outcomes without raw record contents.
- Sprint 1: API ADR, grants and delegation; Sprint 2: provider capability enforcement and access UI; Sprint 3: negative tests and optional PostgreSQL writes only after core verification. Current consolidated estimates: 24/24/20 SP (68 total); see docs/BACKLOG.md.

## Project delivery additions

Sprint 1: project entities, membership, isolation and policy scope. Sprint 2: project switcher, scoped queries and preferences. Sprint 3: verify cross-project access, stale responses, revocation and same-source registrations within the consolidated security test allocation. See docs/BACKLOG.md for the 68 SP baseline. See docs/api/API_SPEC.md and PERMISSIONS.md.

## Delivery sequencing and scope control

Read docs/DELIVERY_PLAN.md before planning any implementation. Its delivery tiers and gate order supersede older scheduling and MVP priority statements in this file, not security requirements. The main agent must keep the fallback independently deployable and request human approval before switching delivery targets or integrating extensions.


## Native-first implementation baseline
Unity unifies access, management, exploration and relationships, not data models. The four specifications below refine earlier illustrative interfaces; use them for implementation and obtain approval for concrete contracts after spikes. Never force MongoDB documents into rows or S3 objects into tables. Provider-specific failures should be solved locally first; shared changes require a demonstrated cross-provider need, compatibility review and human approval. Use separate relational, document and object explorers, sharing only appropriate shell/components. Core owns policies, metadata and execution; providers own native types, authentication configuration, hierarchy, operations and reference lookup. Personal identities require credential-scoped visibility in every metadata surface, not merely preview access. No external secret manager in scope.
- docs/architecture/PROVIDER_CONTRACTS.md
- docs/architecture/PROVIDER_EXECUTION.md
- docs/security/CREDENTIAL_MANAGEMENT.md
- docs/architecture/RELATIONSHIP_RESOLUTION.md
Delivery: 51 SP fallback, 68 SP original target, 83 SP expanded target (15 incremental SP including visibility verification). See DELIVERY_PLAN.md; estimates provisional. Earlier 68 SP references describe original scope only.


## Minimal reference interoperability
Follow the refined PROVIDER_CONTRACTS.md and RELATIONSHIP_RESOLUTION.md. Take inspiration from Grafana's independent plugins and explicit producer/consumer contracts, not its tabular Data Frame representation. Share only resource identity, capabilities, metadata and bounded typed reference values; preserve native payloads. Core orchestrates extraction and lookup, adapters never call each other. No implicit coercion or unverified equality semantics. No Grafana dependency, generic join engine or new service. Main agent owns the shared contract ADR and golden tests; defer unsupported mappings rather than compromising native fidelity or security.
