# Local sources: browsable fixtures, source management UI and playground databases

Implemented in Unity on `feat/local-sources` (ADR 0016). Supports F14, F16 and F17 demonstrations. It adds no story points.

## Problem

Starting the fixture stack left nothing to browse. The sample sources were registered only by a test script, and no reader had grants. Source registration was API-only, and the only databases to register were test fixtures.

## Scope

| Item | Behaviour | Verification |
| --- | --- | --- |
| Startup seed | Fixture configuration only (`Unity:SampleSources`). Registers Test Inventory, Test Operations and Test Documents in Sample project A through the normal registration path, then discovers them as projectadmin. Gives user1 Discover and Read, and viewer Discover (the role ceiling drops Read). Admins need nothing (ADR 0017). Audited and idempotent by name. | `tests/sample-sources.mjs`: user1, owner and projectadmin preview every source; viewer lists but gets 404 on preview; one registration per name. |
| Sources tab | `ManageSources` holders can register PostgreSQL or MongoDB sources, test, refresh the catalog, replace credentials (`If-Match`) and remove. The endpoint is chosen from the allow-list. Passwords are write-only and cleared after submit. Provider failures get specific messages. | `tests/e2e/sources.spec.ts` |
| Allow-list disclosure | `GET /projects/{id}/administration` returns `sourceEndpoints` to ManageSources holders only. | API test: projectadmin sees the four endpoints; user1 gets `[]`. |
| Admin access | ProjectAdmins hold every permission in their project; organisation Owners and Admins are ProjectAdmins of every project (ADR 0017). No delegation step. | Browser test: the admin browses the new source, then grants user1. |
| Playground databases | PostgreSQL (shop orders) and MongoDB (support tickets, reviews). TLS required, named volumes, read-only `unity_reader`, writable `playground_owner`. Loopback ports 15432 and 27018. Allow-listed at 172.31.246.5 and .6, not pre-registered. | API test registers, tests and discovers both. It refuses an unlisted address and loopback, and returns 502 for a wrong password. |

## Security notes

- The seed uses the existing validation, credential protection, audit and refresh checks. It adds no bypass, and it is inert without the fixture configuration.
- Registering a source gives nothing extra: its registrar is a ProjectAdmin, who already holds everything in the project. Governance still applies to admins.
- Readers never learn the allow-list. Unity's target rules still refuse loopback, so the published playground ports exist only for the user's own tools.
