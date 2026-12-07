# ADR 0007 — MongoDB native documents

F7 uses the official MongoDB .NET driver 3.14.1. MongoDB-specific execution, UUID checks and BSON encoding stay in the MongoDB adapter. Unity shares tenant authorization, credential rotation and the catalog resource envelope with PostgreSQL. MongoDB credentials have a distinct encryption purpose, and existing PostgreSQL registrations and ciphertext retain their original semantics.

A source specifies one operator-allowlisted IPv4 endpoint and a database. Direct TLS connections verify the configured MongoDB CA and the literal IP; the client uses SCRAM credentials from the registered database. Configure deployment egress to enforce the allowlist. That includes certificate-chain fetching by the platform TLS stack. Unity's explicit CA check does not fetch certificates. The local fixture runs on an internal network.

Discovery lists ordinary collections, checks native read access and stores the native collection UUID alongside Unity's ID. A changed or removed identity becomes stale. Refresh returns an empty success response. The document endpoint verifies the native collection and privileges before and after the read, and sends the expected collection UUID with the fixed aggregation command. It conceals hidden and replaced collections. Source, binding and grants are checked before dispatch and disclosure.

Documents use typed nodes and ordered key/value entries. Missing fields are absent. BSON null, unsupported values and truncation have separate kinds. Precision-preserving integers and decimals use strings. The adapter limits native BSON documents to 16 KiB, limits nesting to 16, caps the emitted row data at 1.5 MB and uses a protected, expiring cursor scoped to user, source, resource, configuration and credential version. Pagination sorts by the native `_id` with simple collation. The cursor carries a bounded offset and each page makes a fresh query.

Initial support is for directly addressed MongoDB 8 databases. Replica-set discovery, views, time-series collections, write operations and live cross-source resolution are outside this slice.
