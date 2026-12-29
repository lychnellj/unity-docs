# Unity — demonstration script

About 15 minutes of demonstration, plus questions. It follows the order of `tests/e2e/demo.spec.ts` in the code repository, which rehearses every step against the same data and undoes its changes. If the rehearsal passes, every step below works. The brief requires a clean install and a recovery in the demonstration (F17); both are included.

Everything runs locally on one laptop: Docker Compose, synthetic data, no internet. Commands are run from the code repository root in PowerShell (`pwsh`).

## Before the demonstration

### The day before

- [ ] Pull `main` and check that CI is green on the last commit.
- [ ] Build everything so no download or long build happens live:
  ```powershell
  $env:UNITY_LOCAL_DB_PASSWORD = 'synthetic-local-only'
  docker compose -p unity-fixtures -f compose.yml -f compose.fixtures.yml build
  docker compose -f compose.prod.yml build
  ```
- [ ] Run the full suite on a fresh stack, then reset it (the suites change the sample state):
  ```powershell
  docker compose -p unity-fixtures -f compose.yml -f compose.fixtures.yml down -v
  docker compose -p unity-fixtures -f compose.yml -f compose.fixtures.yml up --build --wait
  ./tests/verify-foundation.ps1
  docker compose -p unity-fixtures -f compose.yml -f compose.fixtures.yml down -v
  ```
- [ ] Run `./tests/recovery.ps1` once and keep its output in a terminal tab as the fallback for part 8.
- [ ] Manual screen-reader pass with VoiceOver (macOS) or NVDA (Windows). Axe cannot check this, and it is the release check from F16. Cover:
  - sign-in;
  - the source tree;
  - a resource page with its relationships and suggestions;
  - the Add relationship dialog;
  - selecting a graph node and following the panel;
  - the theme choice in the settings menu.

  Note anything that is announced wrongly and fix it or mention it as a known limitation.
- [ ] Record a fallback video of the storyline:
  ```powershell
  cd tests/e2e
  npx playwright test demo.spec.ts --headed --video on
  ```
  The video is written under `tests/e2e/test-results/`. Copy it somewhere safe, because the next run replaces it.
- [ ] Trust the local certificate authority in the browser you will present with, so https://localhost:8443 opens without a warning. The certificates are in `.local-certs/`.

### Thirty minutes before

- [ ] Close other Docker projects that use ports 8443, 15432 or 27018.
- [ ] Start a fresh stack, which seeds the Playground project, then rehearse:
  ```powershell
  $env:UNITY_LOCAL_DB_PASSWORD = 'synthetic-local-only'
  docker compose -p unity-fixtures -f compose.yml -f compose.fixtures.yml down -v
  docker compose -p unity-fixtures -f compose.yml -f compose.fixtures.yml up --build --wait
  cd tests/e2e; npx playwright test demo.spec.ts; cd ../..
  ```
  The rehearsal takes about 6 seconds and leaves the data as it found it.
- [ ] Browser: one window, zoom 125 %, light theme, signed out, tabs open on https://localhost:8443 and on this script.
- [ ] Terminal: one tab in the repository root, font size large.
- [ ] Notifications off.

## Storyline

| # | Part | Minutes |
|---|---|---:|
| 1 | Clean install | 2 |
| 2 | Sign in and the Playground project | 1 |
| 3 | A PostgreSQL table, its preview and its foreign keys | 2 |
| 4 | The relationship graph | 2 |
| 5 | A MongoDB collection and suggested relationships | 2.5 |
| 6 | Search and tags | 1.5 |
| 7 | Access control and isolation | 2 |
| 8 | Accessibility, themes and recovery | 2 |

### 1. Clean install (2 min)

Say: Unity is self-hosted and starts with one Compose command. Production is HTTPS only, with secrets in files and a protected key ring.

- Show `compose.prod.yml` and the install section of `docs/OPERATIONS.md` briefly.
- Start the recovery test in the terminal: `./tests/recovery.ps1`. It installs production from nothing, signs in, registers a source, backs up, destroys every volume and restores. It runs in the background while you continue; you come back to it in part 8.
- The development stack with fixtures is already running (started before the demonstration).

### 2. Sign in and the Playground project (1 min)

- Sign in at https://localhost:8443 as `projectadmin` (password `projectadmin`).
- Pick **Playground** in the **Project** switcher at the top.
- Say: a project is an isolated workspace. This one holds a small web shop in three databases and a bucket: orders in PostgreSQL, support in MongoDB, billing in SQL Server and documents in S3-compatible storage.

### 3. A PostgreSQL table, its preview and its foreign keys (2 min)

- In the sidebar, expand **Playground shop** and open **orders**.
- Show the field list, then the **Records preview**: bounded, read-only, refreshing on its own.
- Scroll to **Relationships**. Say: these foreign keys were read from PostgreSQL when the catalog was refreshed. They are marked **Native**, show their columns (`customer_id → id`), and cannot be edited in Unity, because the database owns them.

### 4. The relationship graph (2 min)

- Click **Open graph**. Orders sits in the middle, linked to tables in PostgreSQL, invoices in SQL Server, reviews in MongoDB and the document bucket in S3. Foreign keys are native; the links between databases are manual.
- Click **customers**, then **Expand neighbours**. Payments appears, along with the links customers shares with the resources already shown.
- Point out the source and kind filters, and that the panel on the right lists the same relationships for keyboard users.
- Say: every node and edge is checked against the viewer's access on both ends. Hidden neighbours leave no trace.

### 5. A MongoDB collection and suggested relationships (2.5 min)

- In the sidebar, expand **Playground support** and open **support_tickets**. Show the **Documents preview**: nested documents, kept as documents.
- Scroll to **Suggested relationships**. Say: MongoDB declares no references, so Unity suggests them from field names and types (`order_id` names `orders` and has the type of its key). It says why, and that values are not compared. Nothing is stored until a person accepts.
- **Accept** `support_tickets.order_id → orders.id`. It becomes an ordinary manual relationship from MongoDB to PostgreSQL.
- **Open graph**: the accepted link is solid, the remaining suggestions are dashed. The other cross-database links were saved when the stack first started; support tickets were left for this step.
- Optional, if time allows: expand **Playground documents**, open **shop-documents**, then **receipts** and **1001.txt**. Say: object storage is browsed folder by folder, with keys exactly as stored; a text object shows its first 4 KB as text, and nothing is downloaded.

### 6. Search and tags (1.5 min)

- In the sidebar search, type `customer` and press Enter. Tables match by name and by field (orders has `customer_id`).
- Open **customers**, add the tag `Personal data`, and click the tag: the search now finds it by tag.
- Say: tags describe data; they never grant or restrict access. Security labels do that, in governed mode.

### 7. Access control and isolation (2 min)

- Open a private window and sign in as `viewer`. In the Playground, **orders** shows the native relationships but no suggestions and no edit actions: the viewer can discover but not change relationships.
- Sign in as `user2` (a member of Sample project B only). The Playground does not appear in the project switcher, and its address answers "not found or not available", the same as for a project that does not exist.
- Optional, if time allows: Sample project A runs in governed mode, where a security label and matching member attributes are required before rows are shown.

### 8. Accessibility, themes and recovery (2 min)

- Open the settings menu (cog, bottom left) with the keyboard, choose **Dark** with the arrow keys and press Escape. Say: the choice follows the account, and both themes pass the same automated WCAG 2.2 AA scans.
- Back in the terminal, show the recovery test's result: install, backup, destroy, restore, rotation and the wrong-certificate case all passed.
- Close: what is done (53 SP minimum, SQL Server and S3-compatible storage from E1 and E2, and native keys and suggestions from E4) and what is not (AWS S3 by host name, configurable policies, value-based validation).

## Contingency

| Problem | Do this |
|---|---|
| The stack does not start or the app is unhealthy | `docker compose -p unity-fixtures -f compose.yml -f compose.fixtures.yml logs app`. If it cannot be fixed within a minute, play the fallback video. |
| The browser warns about the certificate | Continue past the warning for localhost; afterwards trust the CA in `.local-certs/`. |
| A port is already in use | Stop the other Docker project (`docker ps`), then `up --wait` again. |
| The Playground project is missing or has the old tables | The playground volumes predate the current data: `down -v` and `up --wait`. Startup creates the project again. |
| Sign-in shows **Choose an organisation** instead of the switcher | The account belongs to more than one organisation, which happens after running the test suites. Choose **Unity sample organisation**, then **Playground**; reset the stack before the next run. |
| No Native relationships on orders | Signed in as someone without access, or the catalog was not refreshed. As `projectadmin`: **Manage project → Sources → Playground shop → Refresh catalog**. |
| No suggestions | Only people who can edit relationships see them, and MongoDB needs Data.Read. Use `projectadmin`. A suggestion accepted or dismissed in an earlier run is gone: run `demo.spec.ts`, or reset the stack. |
| The graph is cramped or off-screen | Use the fit-view button at the bottom left of the canvas. |
| Search or tags show leftovers from a rehearsal | They do not affect the storyline. Remove a tag with its × button. |
| The recovery test fails or is too slow | Show the output kept from the day before, or the last green `recovery` job in GitHub Actions. |
| No time left | Skip part 6 and the optional governed-mode step in part 7. |
| Something else breaks live | Say what was expected, show the passing rehearsal (`demo.spec.ts`) or the video, and move on. |

## After the demonstration

- `docker compose -p unity-fixtures -f compose.yml -f compose.fixtures.yml down -v` removes everything the demonstration created.
- Remove the production stack from the recovery test if it is still running: `docker compose -p unity-recovery -f compose.prod.yml down -v`.
