# ADR 0005 — Source registration and credential protection

Status: implemented for F4.

## Source management

A registration belongs to one project and shares its ID with the existing source authorization scope. An active ProjectAdmin needs explicit `ManageSources` authority, bootstrapped with the existing operator command. The source management list and detail are available to that authority. Consumer source discovery and native visibility are part of F5. The provider endpoint exposes PostgreSQL connection testing as the verified capability.

Registration takes a canonical IPv4 host, port and database, plus a shared read-only PostgreSQL username and password. Changing the target requires a new registration so existing resource identities, grants, or credentials cannot follow a different database. A strong ETag combines configuration and credential versions. PATCH and credential replacement require `If-Match`. Deleting a registration removes its scope, binding and dependent authorization references in Unity.

## Credentials and connection tests

PostgreSQL stores the encrypted payload and binding version. A separate ASP.NET Core Data Protection application and purpose bind ciphertext to organisation, project, source, credential binding and version. The persistent key ring is protected with a separately provisioned RSA PFX and is writable only by the app process in the fixture. The app needs the original certificate and key ring to recover existing ciphertext. Store backups of the database and protected key material separately. Automated certificate rollover is future operational work.

Operators configure `Sources:AllowedEndpoints` as exact IPv4 and port entries, `Sources:PostgresRootCertificate` as the trusted PostgreSQL CA, and the credential key ring with `Sources:KeyRingPath`, `Sources:KeyCertificatePath` and `Sources:KeyCertificatePassword`. The app fails closed on missing credential key protection. Deployments should enforce the same allowlist at network egress. The local fixture runs a restricted PostgreSQL account on an internal Docker network.

Connection tests verify PostgreSQL TLS chain and IP, require password authentication, and use an unpooled native connection with a five-second deadline and at most five simultaneous tests per source per app process. The test only opens the connection. Bounded shared PostgreSQL row locks allow existing tests to finish before conflicting credential, source, project or membership changes take effect. Authority and the current binding are resolved under those locks before the credential is decrypted. Connection test audit records indicate success or failure without target details in the audit projection.

F5 adds the provider contract and native discovery and previews. These operations need the planned capability checks, native visibility, and fresh authorization before work and before disclosure.
