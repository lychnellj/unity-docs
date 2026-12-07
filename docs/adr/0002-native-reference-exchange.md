# ADR 0002 — Native reference exchange

Status: proposed for review after the F1/F5 spike.

## Decision proposed

Keep relational rows, nested BSON and object metadata in their native payloads. Register provider capabilities independently. A producer supplies an explicitly encoded scalar and a consumer declares the exact semantics it can support. Grafana's data source plugins and Data Plane use explicit producer/consumer contracts. Unity applies that idea to the smaller reference boundary while keeping its native payload families. [Grafana Data Plane](https://grafana.com/developers/dataplane/) · [Grafana data source plugin guide](https://grafana.com/developers/plugin-tools/tutorials/build-a-data-source-plugin)

A resource-scoped selector has an opaque provider-issued ID, a versioned kind and a native type. Core validates the selector against the server-resolved resource. A reference value carries an encoding and a canonical scalar. The proposed first encoding, `string/utf8-exact-v1`, uses the original Unicode scalar sequence, valid UTF-8 and a 1,024-byte cap for the spike. No folding, normalization or coercion occurs. Numeric, identifier and other encodings need their own semantics and tests. Null, missing, truncated and unsupported values cannot be sent to lookup.

Core re-reads the source item under its authorized identity, extracts only the mapped scalar, and independently authorizes the target and its identity before dispatch. Credentials, payloads and native driver objects stay in their respective execution scopes. A target that cannot enforce exact equality rejects that mapping. A bounded result contains native locators. Recheck both endpoints before disclosure, with the same unavailable response for hidden or missing targets where needed. Fallback manual relationships remain valid independently of live lookup.

## Provider evidence

- PostgreSQL verified byte-exact `COLLATE "C"` against an ICU case-insensitive fixture, UUID keyset paging and bigint precision. The production PostgreSQL slice must check index compatibility and behavior under live changes.
- MongoDB verified simple collation and used a scalar type guard because ordinary query equality can match array elements. A literal expression preserves strings that start with a dollar sign. The production slice must verify indexed lookup behavior.
- MinIO resolved the exact Unicode key, rejected the case variant, denied invalid credentials, and returned 403 for both existing and missing private keys. One-object pages advanced through the native continuation token.

The combined `node spikes/verify-exchange.mjs` check passed against local Compose fixtures. Both the PostgreSQL text and the nested MongoDB field resolved through the restricted MinIO identity. The MinIO fixture builds on Linux amd64 with checksum-pinned upstream binaries because the registry image pulls failed.

## Open work

The spike uses native clients and fixed synthetic fixtures. Production item locators, authenticated continuation tokens, source/target authorization, version rechecks, safe error responses and bounded native result payloads still need implementation and tests. Compile-time adapter signatures and public DTOs remain subject to review. Retain the verified PostgreSQL-first implementation gate and bring personal credential visibility and live resolution to independent review before integration.
