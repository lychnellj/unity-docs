# ADR 0009 — Tags and resource provenance

Tag definitions belong to a project. An explicit `ManageTags` administrator manages the vocabulary. Names are unique after normalization; a dictionary administrator can receive a name conflict. Editing or deleting a shared tag additionally requires Tag.Write and current native visibility for every assignment. This check is bounded to 32 assignments. Tag listing pages only definitions attached to resources the caller can currently discover.

Assignment requires Resource.Discover and Tag.Write on the target. An unassigned tag may be attached with its ID. An already assigned tag requires an existing visible assignment, so attaching a guessed hidden tag ID cannot reveal its definition. Removing an absent assignment is idempotent. Scope, assignments and authority are rechecked transactionally.

Descriptive governance records title, description, owner, originator, language and advisory retention date in Unity. PATCH requires Metadata.Write and preserves omitted fields. Explicit null clears a field. Reads require Resource.Discover and current native visibility. Provenance identifies the registered source and the manual editor and timestamp. Tags and descriptive metadata grant no access. Formal security labels and fixed-policy enforcement use their existing routes.

Project search matches authorized resource descriptions, titles, and assigned tag names and descriptions. Tag and metadata mutations are audited without returning the values or resource identifiers in the project audit projection. No operation changes external data.
