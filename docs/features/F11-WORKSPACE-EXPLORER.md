# F11 — Workspace switcher, dashboard, explorer and polling

Status: implemented and verified on 2026-12-08 (ADR 0012 in the code repository; CI run #10 passed the browser and API tests with the full foundation suite). Browser tests: `tests/e2e/explorer.spec.ts` (Playwright) and `tests/user-preferences.mjs`, run by `tests/verify-foundation.ps1` in CI.

## Scope delivered

- **Sign-in.** Cookie session plus the antiforgery header. There is no registration link, per ADR 0003. An expired session returns to sign-in and drops all cached data.
- **Workspace switcher.** On first sign-in, a single splash card asks for an organisation and then a project. The header picker appears only once a project is open, for moving away from it. The last project is restored through `GET`/`PUT /api/v1/users/me/preferences`, which re-checks visibility on every read.
- **Project dashboard.** The project role, the number of sources the user can browse, the preview settings, and source cards from the verified reader projection (F10.5).
- **Explorer.** Browsing goes project → source → resources (paged) → resource → fields → records or documents preview. Concealed and missing targets share one "not found or not available" state. When a list reports `complete: false`, a generic notice appears.
- **Polling.** Only the open preview is polled. Refresh can be Off/5/15/30/60 s and the limit 25–500; both come from project preferences, and `refreshSeconds: 0` means Off. Polls never overlap and pause while the tab is hidden. Polling stops after an error, and "Refresh now" retries. A project switch cancels and drops the previous project's queries and previews.
- **Visual identity.** JetBrains Mono is self-hosted as the default font. The palette is navy, eucalyptus and orange, with orange reserved for high-value actions. Focus is visible and there is a skip link.

## Verified by the browser tests

- A member goes from the project chooser to PostgreSQL records and MongoDB documents without search.
- Polling runs at 5 s, stops while the tab is hidden and when set to Off, and the settings persist across reloads.
- The last project is restored. A project switch removes the preview, and no further requests go to the old resource.
- Keyboard-only navigation works with visible focus.
- A discover-only viewer sees fields but no preview. Unknown resources and foreign projects read as unavailable. Signing out ends the session.

## Left for later features

- Preview paging beyond the first page (the view says when more rows exist).
- Source management and administration UI (F13, F14).
- A full accessibility audit (F16).
