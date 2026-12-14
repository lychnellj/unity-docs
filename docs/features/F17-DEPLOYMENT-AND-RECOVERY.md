# F17 — Deployment, recovery and documentation

Status: implemented and verified locally on 2026-12-14:
- the recovery test;
- all twelve API suites;
- the Playwright suite on a fresh fixture stack.

CI has not run on this branch at the time of writing. Code repository: `compose.prod.yml`, `deploy/`, `tests/recovery.ps1`, `docs/OPERATIONS.md` and ADR 0019.

## Requirements

From the project brief:
- a clean Docker Compose deployment;
- HTTPS and Secure cookies in production;
- ASP.NET Core Data Protection with a separate purpose for credentials, and a persistent, protected key ring outside the database;
- documented database and key backups, restoration, volumes and rotation, with recovery verified;
- a short provider development guide;
- the demonstration includes a clean install and a recovery.

## What was built

| Area | Delivered |
|---|---|
| Production stack | `compose.prod.yml`: Production environment, HTTPS only with the operator's certificate, no fixture data, restart policies, an app health check, and the `metadata` and `keys` volumes |
| Secrets | Compose secret files read by setting name, never environment variables; `deploy/New-DeploymentSecrets.ps1` creates them without overwriting |
| Sign-in keys | Persisted in the `keys` volume under their own application name, encrypted with the key certificate; sessions survive restarts |
| Rotation | An optional previous key certificate is used for reading only, so the certificate can be replaced without re-entering credentials |
| First run | `create-organisation NAME OWNER` CLI; a **Create project** form for organisation owners and admins |
| Backup and restore | `deploy/Backup-Unity.ps1` writes a `pg_dump` file, a key ring archive and a manifest with hashes; `deploy/Restore-Unity.ps1` restores into a running or empty stack |
| Dependencies | ASP.NET Core packages raised to 10.0.16, which fixes a moderate advisory in Identity (GHSA-47j5-f64q-w7xc) |
| Documentation | `docs/OPERATIONS.md`: install, configuration reference, TLS, secrets, egress, backup, restore, rotation, upgrades, logs and health. ADR 0019 and a README section. The provider development guide is `docs/PROVIDERS.md`, from F13 |

## Acceptance test

`tests/recovery.ps1` runs as its own CI job against the production Compose file with generated secrets and a TLS PostgreSQL source.

| Stage | Checks |
|---|---|
| Clean install | The app answers over HTTPS and only HTTPS is published. `provision-user` and `create-organisation` work. The owner signs in, creates a project and registers a source whose connection test passes. A session survives an app restart |
| Backup, destroy, restore | The backup holds a dump and a key archive. Every volume is removed. After the restore, the old session is valid, a fresh sign-in works, the project is back and the connection test passes |
| Certificate rotation | With a new certificate and the old one as previous, sessions and credentials keep working |
| Wrong certificate | Restoring under a different certificate fails closed: old sessions are rejected, sign-in still works, source tests return `credentials_unavailable`, and no credential appears in any response |

## Limitations

- Recovery is tested on one host with Docker volumes. Off-host storage, scheduling and retention of backups are left to the operator.
- TLS certificate renewal and metadata password changes are documented manual steps and are not covered by the test.
- Upgrades migrate forward only; a rollback restores the backup taken before the upgrade.
