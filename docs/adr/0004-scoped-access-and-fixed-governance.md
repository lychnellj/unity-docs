# ADR 0004 — Scoped access and fixed governance

Status: implemented for F3. The root delivery plan and permissions matrix remain the source of scope and policy.

Organisation and project membership are resolved on the server. An active project role sets a ceiling. Individual and role grants combine. A source grant covers its resources, and a resource grant covers one resource only. Composite PostgreSQL keys bind the source, resource and grant subject to the same project. Reserved external write grants cannot activate a write operation.

Grant management requires both a separate ProjectAdmin authority and an explicit delegation for the operation and its scope. A manager cannot grant to themselves or their own role. Assigning a project role that already carries data grants is rejected because membership management alone cannot convey that access. Demotion removes incompatible individual grants and management authorities transactionally. Project and organisation audit reads have separate scopes and explicit action allowlists. Audit lists omit grant and label targets.

The fixed `unity.synthetic` policy version 1 uses General, Controlled and Restricted classifications, conjunctive release and need-to-know categories, and verified labels. A governed organisation sets a floor for all its projects. An authorised project actor can tighten project mode. Label, subject attribute and mode authority are separate, and the attribute administrator cannot assign their own attributes. Label replacement preserves classification and category restrictions. Preview checks require an explicit full-content label. Unknown, stale and conflicting labels deny governed data access.

An operator can bootstrap authority using the application process with its configured metadata connection. The following commands record an audit event. The empty actor UUID denotes an operator process.

```text
dotnet Unity.Api.dll bootstrap-project-authority PROJECT_MEMBER_ID AUTHORITY
dotnet Unity.Api.dll bootstrap-delegation PROJECT_MEMBER_ID PERMISSION SOURCE_ID [RESOURCE_ID]
dotnet Unity.Api.dll enforce-organisation-floor ORGANISATION_ID
```

Authority names are `ManageGrants`, `ManageLabels`, `ManageAttributes`, `ManageGovernanceMode` and `AuditRead`. The delegation command uses C# permission names such as `DataRead`. The API uses names such as `Data.Read`.

Resource authorization is an internal, fresh database snapshot. Provider execution must invoke it before work and repeat it before disclosure, then apply capability, native credential and visibility controls. F4 and F5 supply registered sources and discovered resources, operational credentials and verified capabilities. F3 exposes no data preview or external write route. The optional local fixture provides synthetic source and resource IDs for administrative API testing.
