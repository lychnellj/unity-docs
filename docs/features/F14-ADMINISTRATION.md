# F14 — Membership, grants and basic label administration UI

Status: implemented and verified locally on 2026-12-09 (all API suites, the .NET unit tests, and the eight Playwright tests twice in a row on a fresh fixture stack). Code repository: `src/Unity.Api/Workspaces/AdministrationEndpoints.cs`, `web/src/admin/` and ADR 0014.

## Scope delivered

- **Manage area.** `/projects/{id}/manage` is reached from **Manage project** on the dashboard. It has four sections, each shown only when the caller can act in it:
  - Members: organisation admins, and `ManageAttributes` holders
  - Access: callers with grant delegations
  - Labels: `ManageLabels` or `ManageGovernanceMode` holders
  - Organisation: organisation admins

  Direct links to a hidden section show a plain notice. The API still enforces every write.
- **Members.** Organisation admins add organisation members to the project, change roles and remove members, with in-place confirmation. A role change strips grants and authorities the new role cannot hold, as in F4. Attribute managers set clearance, need-to-know and release groups for other members, within the policy's group limit.
- **Access.** Pick a source on which the caller holds grant delegation. The section lists source-level grants by member name or role, grants only the permissions the caller may delegate, and revokes after confirmation.
- **Labels.** The governance-mode switch is one-way and asks for confirmation. The candidate list (missing or invalid labels) can be filtered by source. The label dialog is built from the fixed policy and explains invalid choices before sending. Recent administration events appear for `AuditRead` holders. Labelling never grants access.
- **Organisation.** Add an account by exact username or email, change roles between Member and Admin, and remove members. Owners and the caller's own membership cannot be changed here.
- **API additions:**
  - `GET /projects/{id}/administration` (capabilities)
  - `GET /projects/{id}/administration/members` (directory)
  - `GET /governance/policy`
  - exact account lookup when adding organisation members, rate limited to 30 lookups a minute per administrator

## Verification

- `tests/administration.mjs` checks:
  - the policy matches validation;
  - exact username and email lookup: case-insensitive and trimmed; prefixes, partial emails and wildcards are concealed; a duplicate returns 409; ordinary members get 403 and outsiders 404;
  - capabilities for owner, project admin, member and viewer, with outsiders concealed exactly like an unknown project;
  - every offered permission can be granted, an unoffered one is refused, and an undelegated source is concealed;
  - directory visibility, paging and scope-bound continuation tokens, and attribute visibility;
  - demotion removes every capability at once;
  - the lookup rate limit.
- `tests/e2e/admin.spec.ts` runs on a fresh project per test:
  - **Labels workflow.** The project admin grants a reader access, and the reader previews. After the switch to governed mode, the reader is denied. The candidate is listed. A Restricted label without groups is explained and not sent, and a valid Controlled label is assigned. The reader is still denied with General clearance, then can preview with Controlled. The label manager, who has no data grant, cannot preview. Revoking Read data removes the reader's preview.
  - **Membership.** An organisation admin adds, promotes and removes a project member. An unknown account is reported without detail, and a member is added and removed by exact email.
  - **No rights.** A member without administration rights sees no Manage entry.

## Not covered

- Delegating authorities and source delegations remain bootstrap-only (E9).
- Per-resource grants in the UI, label history and a full audit browser are deferred.
- Configurable policies stay in E3.
- CI has not yet run on this branch at the time of writing.
