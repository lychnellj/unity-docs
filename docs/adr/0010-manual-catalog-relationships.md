# ADR 0010 — Manual catalog relationships

F10 stores directed manual edges in Unity PostgreSQL. Both resource identities belong to the same organisation and project, and the database enforces that scope. An edge records its kind, cardinality, description and provenance. Resource endpoints are immutable. Recreating a source resource never moves an edge to the replacement identity.

Discover access, governance and current native visibility are required on both ends for listing. Creating, editing, removing and validating an edge also require Relationship.Write on both ends. Listing scans in batches, fills pages from visible edges, and exposes no hidden endpoint counts. If the ten-second verification budget expires, it returns a timeout. An edge grants no access. Audit entries omit resource identifiers in the project projection.

An edge can be resource-only or carry one ordered pair of field IDs. Structural validation verifies field ownership and compares conservative type families. It can warn about incompatible types while preserving a manual semantic association. Sampled MongoDB fields require normal Data.Read with full-content governance, and mapped field IDs are suppressed when the caller lacks that access. Access or native identity changes can make the edge unavailable. Validation makes no assertion about actual values or referential integrity.

The fallback records definitions without reading reference values or running cross-source joins. F13 adds graph presentation. Live resolution and composite native relationships remain extension work.
