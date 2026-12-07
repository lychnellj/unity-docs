# ADR 0008 — Catalog search and sampled fields

Search uses `GET /api/v1/projects/{id}/catalog/search` with optional `q`, `sourceId`, `limit` and `continuationToken`. It matches resource name, kind, schema, source name, provider and PostgreSQL column names. It verifies active project membership, grants, governance, source and credential versions, and native visibility before paging. Cursors bind the project membership, role, user, query, page size and source filter. Each page verifies access with the current source credentials. The result has no unfiltered total.

Project-wide search checks up to 12 grant-scoped sources within a ten-second native verification budget. Unverified results are omitted. Use `sourceId` to target a registration directly. Search uses read-only native metadata and parameterized PostgreSQL field matching. It searches names and descriptors without indexing external row or document contents.

MongoDB `/fields` requires Data.Read because it infers names and types from live BSON. It samples up to 25 bounded documents and describes up to 64 fields with exact path segments, observed types and counts for present, null and missing. Arrays are described as arrays, and truncated documents are excluded from the sample. Inferred field names are available on the collection's field endpoint. PostgreSQL fields use native column metadata.

Explicit discovery remains the refresh mechanism. Search consumes current catalog identities and excludes stale or unverifiable entries. Tag and description search follows the metadata package.
