# F12 — Provider integration verification

Status: implemented and verified on 2026-12-09 (CI run #16 passed the contract suite with the full foundation suite on PostgreSQL and MongoDB 8.2). Code repository: `tests/provider-contract.mjs` and `docs/PROVIDERS.md`, run by `tests/verify-foundation.ps1` in CI.

## Scope delivered

A single provider-neutral contract suite runs unchanged against the PostgreSQL and MongoDB fixtures. Each provider declares only its fixture names and two capability rules: its preview kind, and whether reading fields needs data access. The suite checks, for each provider:

- **Projections.** Management responses carry no credential secrets. The reader projection matches the provider descriptor exactly.
- **Discovery.** Resources use the common envelope. Paging is complete, without overlaps, and bounded. Natively denied objects are hidden.
- **Fields.** Descriptors have stable IDs and paths. The access rule depends on the provider: PostgreSQL columns need discovery, while MongoDB's sampled fields need data access.
- **Previews.** Pages are bounded (1–500), carry `retrievedAt`, and are sent `no-store`. Continuation tokens reject tampering and reuse by another user, limit or resource.
- **Concealment.** An unsupported capability, a missing grant or an outsider gets a response identical to an unknown ID.
- **Search and browse parity.** In both directions, for full readers and for discover-only viewers.
- **Safe errors.** With broken credentials, preview, discovery and connection-test errors contain no host, account, driver or exception text. Replacing the credential recovers.
- **Governed onboarding.** The resource is a label candidate. Once labelled, only readers with matching attributes can browse and preview it; grants alone are not enough, and unlabelled siblings stay concealed.

The F10.5 browse and label regressions (`tests/browse-labels.mjs`) and the provider-specific suites still run alongside.

## Fixes found by the verification

- The reader projection advertised capabilities from a hard-coded rule ("MongoDB has documents, everything else has records"). It now derives them from the provider descriptor, so a future provider cannot inherit the wrong preview kind.
- The MongoDB fixture moved to `mongo:8.2`. `mongo:8.0` refuses Linux kernels 6.19.0–7.0.13 (MongoDB issue SERVER-121912), which Docker Desktop shipped.

## Provider development guide

The code repository's `docs/PROVIDERS.md` covers what a provider owns, where it plugs in, the status vocabulary and how to add a provider to the shared suite. This meets the "short provider development guide" acceptance criterion. SQL Server (E1) and S3/MinIO (E2) should be added to the suite when they are built.
