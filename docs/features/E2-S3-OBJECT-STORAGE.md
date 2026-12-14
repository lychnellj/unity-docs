# E2 — S3-compatible object storage

Status: implemented and verified locally on 2026-12-14 (results below). Code repository branch `feat/s3-provider`. ADR 0023.

## Requirements

From the delivery plan (E2, full-target addition, 3 SP): an S3/MinIO provider. CLAUDE.md lists S3-compatible storage as a must-have provider:
- AWS S3 and MinIO share one implementation.
- Buckets, prefixes and objects keep their own shape.
- Prefixes are virtual and keys exact.
- Previews are bounded, with no generic download and no HTML rendering.
- The external identity may only list and read.

Approved decisions:
- **Library:** `AWSSDK.S3`.
- **Model:** a source is one endpoint and one access key pair, and each bucket is a resource.
- **Browsing:** folders and objects are browsed, never catalogued.
- **Previews:** object details, plus at most 4 KB of text.
- **Fields:** fixed fields, so a column can link to the object key.
- **TLS:** with a configured CA.
- **Hosts:** AWS S3 by host name is deferred.
- **Fixture:** a MinIO fixture with the earlier spike's pinned binaries, or Chainguard's pinned images if the patched binary is unavailable. It was unavailable.

## What was built

| Area | Delivered |
|---|---|
| Spike | MinIO stopped publishing images and binaries in 2025, and the release with the fix for its last known flaw has no binary. Chainguard's free images run a September 2026 build natively on arm64 and x86-64. Under a restricted key, listing all buckets shows every name, a listing condition on a prefix alone denies the root, and writes are denied |
| Discovery and identity | Buckets the key can list, identified by name and creation time. A recreated bucket is a new resource; one the key can no longer list turns stale |
| Object browser | A bucket page lists folders and objects with size and time, folder by folder, with a path to go back, previous and next pages, auto-refresh and the preview limit. Focus moves to the folder heading on every move |
| Object details | Size, last modified, content type, entity tag, version and user metadata. Text types show their first 4 KB as plain text; images and other content are not fetched. HTML is shown as text |
| Keys | Exact: never trimmed, case-folded or normalised. Missing objects, case variants and denied objects or folders give the same answer |
| Fields and relationships | Fixed fields (`key`, `size`, `lastModified`, `contentType`, `etag`). A text column links to `key`; nothing else maps. Tags, labels, governance, search and the graph work for buckets as for other resources |
| Connections | Path-style requests to the registered IPv4 address only, TLS trusting `Sources:S3RootCertificate`. No redirects, proxies, retries, credential lookups or shared connections; the shared slot gate and safe error mapping |
| Fixture and playground | MinIO at `172.31.246.8`. Three test buckets, recreated each start and registered as **Test Files**: readable with odd keys and 150 invoices; readable except `internal/`; private. The playground's `shop-documents` (a receipt per order, product sheets by SKU) is registered as **Playground documents** with the same `unity_reader` and `playground_owner` accounts as the other playground databases |
| UI | S3-compatible storage in the provider list, with Region, Access key and Secret key labels. Buckets have their own icon and name in the sidebar and source page |
| Docs | ADR 0023, README (S3 section, playground table, sample sources), operations guide (setting, key policy, limits), provider guide, `unity.env.example` |

## Found and fixed

| Defect | Fix |
|---|---|
| `Microsoft.Bcl.Cryptography` 10.0.15, pulled in by SqlClient (E1), is affected by the .NET denial-of-service advisory CVE-2026-128145, published 10 December | Raised to 10.0.16 on its own branch, `fix/bcl-cryptography-advisory`. The runtime image is already 10.0.16 |
| Readers' source projection derived capabilities from a fixed list without `objects`, so S3 sources showed no preview capability | `objects` added; the provider contract checks it |
| Label candidates computed their kind from the schema, which called buckets collections | The stored kind is used |

## Acceptance tests

| Check | Result |
|---|---|
| `node tests/s3-catalog.mjs` (new, 9 checks): discovery under native permissions and search; fixed fields; exact folder listing; paging 150 objects with bound tokens; details, metadata and bounded text; denied and missing alike; key mappings; recreated and revoked buckets; wrong keys and untrusted certificates | Passed |
| `tests/provider-contract.mjs`: S3 added as a fourth provider; the shared checks run unchanged | 40 checks passed across postgresql, sqlserver, mongodb, s3 |
| `tests/security-isolation.mjs`: unsafe S3 targets refused (URLs, addressing and TLS options, bad regions, other hosts and ports, session tokens); the read key cannot upload, overwrite, delete, create or remove buckets, or change bucket policy | Passed |
| `tests/sample-sources.mjs`: Test Files browsable as seeded; Playground documents registers, tests and discovers; a wrong secret key fails the connection test | Passed |
| `tests/e2e/objects.spec.ts` (new): browsing, object details and text in the playground; paging, an unsupported image and HTML as text in the test bucket; a viewer sees the bucket but no objects; axe in light and dark | Passed |
| Unit tests: S3 credentials are bound to their purpose | Passed |
| Regression: the full suite (`tests/verify-foundation.ps1`, 29 browser tests) on a fresh stack, and again with the app limited to half a CPU | Passed |
