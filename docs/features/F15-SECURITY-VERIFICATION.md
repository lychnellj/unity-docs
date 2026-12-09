# F15 — End-to-end security and isolation verification

Status: implemented and verified locally on 2026-12-09:
- all eleven API suites, including the new security suite;
- the 60 .NET unit assertions;
- the twelve Playwright tests, twice in a row, on a fresh fixture stack.

CI has not run on this branch at the time of writing. Code repository: `tests/security-isolation.mjs`, `tests/e2e/security.spec.ts`, `src/Unity.Api/Auth/SecurityHeaders.cs` and ADR 0015.

## Product changes found by the verification

- **Browser hardening headers were missing.**
  - Every response now carries a strict CSP (`'self'` only, with no `unsafe-inline`, `unsafe-eval` or `data:`) and `frame-ancestors 'none'`.
  - It also carries `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, a `Permissions-Policy`, and same-origin opener and resource policies, plus HSTS outside loopback.
  - The `Server` header is removed.
  - The CSP check then found that Vite inlined a font subset as a `data:` URI, which the policy blocked. Assets are now always emitted as files.
- **Concurrent writes returned 500 instead of 409.** Npgsql wraps serialization failures in an `InvalidOperationException`, which the conflict handlers did not recognise. Conflict detection now searches the whole inner-exception chain.
- **SQL command logging was lowered to Warning.** It dominated the application log: about 186,000 lines for one test run, now about 7,700.
- **Test client fix.** The fixture HTTP client now sends `Content-Length` for request bodies. Node omitted it for DELETE, which corrupted the next request on the same connection.

## Traceability matrix

Requirements come from [PERMISSIONS.md](../api/PERMISSIONS.md), under "Required negative tests" and the project workspace tests. Abbreviations:
- **SEC** = `tests/security-isolation.mjs`, with its section names
- **E2E-SEC** = `tests/e2e/security.spec.ts`
- **UT** = `tests/Unity.Access.Tests`
- the other files are the earlier feature suites

| # | Requirement | Verified by |
|---|---|---|
| 1 | Cross-tenant IDs | SEC "cross-tenant concealment": 57 routes across organisations, projects, members, preferences, administration, audit, search, candidates, sources, grants, resources, previews, governance, graph, relationships, labels and tags. Each answers 404 byte-identical to an unknown ID, with `no-store`, and changes nothing. Also workspaces, relationship-graph and provider-contract. |
| 2 | No implicit grants for new members or admins | browse-labels (membership shows nothing; organisation Owner denied), administration (owner capabilities), SEC "role ceilings" (organisation Admin has no project data), UT |
| 3 | Viewer role ceiling | SEC "role ceilings": every write permission refused to a Viewer, individually, by role and per resource; demotion strips write grants and keeps read grants. postgres-catalog, relationship-graph, graph.spec |
| 4 | Resource grant exposes no siblings | SEC "resource-only grants": catalog, graph, relationships, search, sibling and validation. browse-labels, postgres-catalog |
| 5 | Source and individual grants combine; revoking one keeps the other | SEC "grants combine and revoke independently", UT |
| 6 | Revocation blocks the next request and clears previews | postgres-catalog, mongo-catalog (in-flight tokens), relationship-graph, E2E-SEC "polling preview disappears" (no reload), admin.spec |
| 7 | No exceeding delegation, no self-grant | workspaces, administration, UT |
| 8 | Role and attribute changes cannot escalate | SEC "role ceilings": no moving into a role that holds grants; project admins can't change membership; nobody changes their own; organisation admins can't touch the Owner or promote to Owner or Admin. workspaces (self-assigned attributes), administration (demotion) |
| 9 | Restricted graph, search and counts concealed | relationship-graph, postgres-catalog, mongo-catalog, browse-labels, SEC "resource-only grants" |
| 10 | Missing, stale, invalid or conflicting labels deny | browse-labels, provider-contract, admin.spec, SEC "organisation floor" and "replaced labelled resources", UT (stale, conflicting, incomplete coverage). Stale and conflicting labels are never stored (ADR 0015); staleness is enforced by resource identity. |
| 11 | Unsupported write grants cannot execute | SEC "unsupported write grants": insert, update and delete grants are held, and no method on any resource or records route executes them. UT |
| 12 | Read-only native credentials cannot mutate | `tests/source-fixture/verify.sh` (PostgreSQL), SEC "MongoDB read credential cannot write" (insert, update, delete, drop, create refused) |
| 13 | Concurrent update conflict | SEC "concurrent updates": 24 parallel writes, every answer 200 or 409 and at least one 409. workspaces (If-Match 412/428). UT (wrapped conflicts) |
| 14 | No secrets or record values in audit or logs | SEC "no secrets": source and database passwords, the live session cookie and fetched record values are absent from every audit page and the full application log. provider-contract (error bodies) |
| 15 | Project A member cannot reach B by guessed IDs | SEC "cross-project isolation", postgres-catalog, browse-labels, workspaces |
| 16 | Role grants stay in their project | SEC "cross-project isolation" (a Viewer role grant in P gives nothing in Q), UT |
| 17 | Same external database in two projects stays isolated | SEC "cross-project isolation" (distinct IDs, grants and labels), browse-labels |
| 18 | Mixed-project references rejected | SEC "cross-project isolation" (tag, relationships in both directions, grants, attributes), mongo-catalog, postgres-catalog |
| 19 | Project policy cannot weaken the organisation floor | SEC "organisation floor": enforcing it governs a Standard project for every member, and re-asserting Standard changes nothing. workspaces (downgrade refused), UT |
| 20 | Archive and membership removal deny later requests | workspaces, browse-labels, user-preferences, postgres-catalog, E2E-SEC "stored last project" |
| 21 | Project switch drops late responses and prior cache | explorer.spec (preview dropped, polling stops), E2E-SEC "slow response dropped" (a delayed response is never rendered) |
| 22 | Last-project preference cannot restore revoked access | user-preferences (API), E2E-SEC "stored last project" (archived and removed) |
| 23 | Session, CSRF and HTTP hardening | workspaces (login and logout CSRF, session revocation), SEC "CSRF on data routes" (missing, forged and other user's token; `__Host-` cookie, SameSite, path, no domain; plain HTTP refused; headers), E2E-SEC "content security policy", UT (login rate limit only raisable on fixtures), fixture client (every cookie Secure and HttpOnly) |
| 24 | Safe network targets | UT (address classes), workspaces (metadata address), SEC "unsafe source targets": connection strings, extra options, credential-side hosts, private, Docker and loopback hosts, wrong port, MongoDB URI, metadata address |
| 25 | Continuation tokens bound to scope and user | postgres-catalog, mongo-catalog, provider-contract, browse-labels, administration, workspaces |

## Not covered

- Identity-scoped discovery and personal-credential adversarial tests belong to E7 and E12.
- Graph truncation bounds are still covered by review rather than by a test, because the fixtures are too small (F13).
- The login rate limit is verified at unit level only, since the fixture stack raises it on purpose.
