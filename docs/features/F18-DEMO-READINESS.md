# F18 — Bug fixes, demonstration and contingency

Status: done. Verified locally on 2026-12-14 (results below); CI passed on every branch and all four are merged into `main`, in this order:
1. `feat/catalog-search-and-tags`
2. `feat/dark-mode`
3. `feat/automatic-relationships`
4. `feat/f18-demo-readiness`

ADRs 0020 and 0021.

## Requirements

From the delivery plan (F18, S3-06): fix defects, prepare the demonstration and a contingency plan, and rehearse a clean install. The demonstration must include a clean install and a recovery (F17).

Added by the developer during F18 planning, approved as scope:
- **Dark mode** for the whole platform.
- **Automatic relationships:** discover relationships between sources where possible. This is part of E4, so the fallback gate (F15–F17) had to be verified first. It was.
- **Sample data with known relationships,** so the graph shows them.

## What was built

| Area | Delivered |
|---|---|
| Catalog search | A results page (`/projects/{id}/search?q=`) and a search box in the sidebar. The search API existed since F8 but had no screen |
| Tags | A Tags section on every resource page: add a new or existing tag, remove one, and follow a tag to its search results. `GET /resources/{id}/tags` says whether the caller may assign and create tags |
| Themes | Light and dark themes from semantic colour tokens. System, Light or Dark per account in the settings menu, stored server-side and applied before first paint. The graph follows the theme (ADR 0021) |
| Native relationships | A PostgreSQL catalog refresh records validated foreign keys as read-only native links with their column names, composite and self-referencing keys included. Keys that disappear are marked stale, not deleted (ADR 0020) |
| Suggested relationships | Field names and types that look like a reference to another resource's key, within and across sources, each with its reason. Accept saves a manual link and Dismiss is remembered per project. Only people who can edit relationships see them; MongoDB needs Data.Read. Drawn dashed in the graph |
| Playground | A Nordic web shop: 11 PostgreSQL tables joined by 14 foreign keys, and 4 MongoDB collections whose reference fields all resolve. Registered at startup in a **Playground** project |
| Demonstration | [DEMO.md](../DEMO.md): checklist, timed storyline, contingency table. `tests/e2e/demo.spec.ts` rehearses the storyline and undoes its changes |

## Defects found and fixed

| Defect | Fix |
|---|---|
| The graph's fit-to-view had no margin: React Flow 13 reads a bare `padding` number as pixels, so `0.3` became 0 | Padding given as a percentage |
| The graph fitted itself before newly added nodes were measured, so expansions and suggestions could land off-screen | Fit waits until React Flow has measured every node |
| The search results heading used `role="status"`, which hides its heading role from assistive technology | Live region attributes on the heading instead |
| The truncated sidebar search placeholder and a near-black graph canvas in dark mode | Shorter placeholder; canvas colour from the theme |
| `GET /resources/{id}/tags` and the new suggestion routes were missing from the cross-tenant concealment probes | Added; 60 routes are probed |
| The README's verification steps assumed the browser test dependencies were installed; a fresh clone has none | `npm ci` and the Chromium install added to the README, as CI already does |

Found by CI. The runners are slower than a laptop, so timing faults that never appear locally show up there. Each one was reproduced locally first, by capping the app at half or a quarter of a CPU or by firing simultaneous requests, before it was fixed:

| Defect | Fix |
|---|---|
| One resource page sends several requests that use the source at once: fields, tags, the graph, suggestions and the preview. Each source allows five operations at a time and refused the sixth at once, so on CI the preview failed with "Provider operation limit reached". Locally, 8 simultaneous previews gave 3 refusals | An operation waits up to two seconds for a free slot before it is refused. The limit of five is unchanged, and optional reads such as suggestions never wait and leave two slots free (ADR 0005). Now 20 of 20 simultaneous previews succeed |
| The graph ignored React Flow's node size reports. Each rebuilt node list therefore arrived unmeasured, and React Flow hid the nodes for 15–30 ms. A focused node lost keyboard focus, so Enter selected nothing (5 of 15 attempts locally) | Measured sizes are kept and passed back; 0 of 15 attempts failed afterwards |
| The theme and the last project share one row and are saved in a serializable transaction. Two saves at once (a page change and a theme choice, or two tabs) made one fail with 409; locally, up to 19 of 20 simultaneous saves failed | A person's own preferences are last-write-wins, so a conflict is retried up to three times; 20 of 20 succeed |
| Failed CI runs kept only the log, so a browser failure showed no page | CI uploads Playwright's screenshots, page snapshots and traces when the browser tests fail |

## Acceptance tests

| Check | Result |
|---|---|
| `node tests/relationship-discovery.mjs` (new): discovery with columns and a self-reference, read-only native links, stale and revived keys, suggestions from both ends, who sees them, accept and dismiss | Passed |
| `tests/e2e/relationships.spec.ts` (new): the Playground in the browser, scanned with axe in light and dark | Passed |
| `tests/e2e/demo.spec.ts` (new): the demonstration storyline, about 6 s | Passed, repeatedly |
| `tests/e2e/theme.spec.ts`, `tags.spec.ts` (new); the a11y scans now in both themes | Passed |
| Clean-install rehearsal: fresh clone, README steps, `verify-foundation.ps1` | Passed after three test and README fixes, below |
| Full `verify-foundation.ps1` on a fresh stack | Passed: all API checks, 26 of 26 browser tests |

### Clean-install rehearsal

A fresh clone, followed by the README steps "Try it locally" and "Seed users and verify the foundation", in a container with only Docker, PowerShell 7, .NET 10 and Node.

| Step | Result |
|---|---|
| Certificates (`New-FixtureCertificates.ps1`) | Generated |
| `docker compose … up --build --wait` | Healthy. 8 s with the image layers already cached; a cold build takes several minutes, so the demonstration checklist builds the day before |
| `verify-foundation.ps1` | 24 of 26 browser tests passed, 283 s in all |

What the rehearsal found, all fixed:

- **README:** the README did not install the browser test dependencies. A fresh clone has none, so `verify-foundation.ps1` could not have run. It now installs them as CI does.
- **Demo rehearsal:** it assumed the presenter account was in a single organisation. Earlier suites add it to others, after which sign-in shows an organisation chooser. It now opens the Playground by address, and DEMO.md has a contingency row for the chooser.
- **Content-security test:** it expected one node in a graph that now also shows the fixture's native foreign keys.

After the fixes, both specs passed against the stack the full suite had left behind. The whole suite then ran again on a fresh stack: every API check passed and 26 of 26 browser tests passed (1.7 min).

## Limitations

- Suggestions match names and types only. They can miss references that follow no naming convention and can propose wrong ones, so a person must accept them. Value-based evidence waits for profiling (E8/E9).
- MongoDB gets suggestions only, and only for top-level fields; it declares no references.
- SQL Server foreign keys wait for the SQL Server provider (E1).
- Stale native links stay until someone looks at them; there is no purge or reconciliation screen.
- The manual screen-reader pass is a pre-demonstration checklist item ([DEMO.md](../DEMO.md)), not automated.
