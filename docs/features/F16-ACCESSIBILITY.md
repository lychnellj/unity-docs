# F16 — Accessibility and usability

Status: implemented and verified locally on 2026-12-14:
- all twelve API suites;
- the seventeen Playwright tests, four of them new, on a fresh fixture stack.

CI has not run on this branch at the time of writing. Code repository: `tests/e2e/a11y.spec.ts` and ADR 0018.

## Target and sources

The target is WCAG 2.2 level AA for every screen. The requirements come from the project brief:
- keyboard-accessible core flows are an acceptance criterion;
- text contrast and focus indicators must be checked;
- hover, active, disabled, error, warning and focus states must be defined;
- loading and error states must be useful.

## Audit

- **Automated scan:** axe-core with WCAG 2.2 AA and best-practice rules, on every screen as a member, a project admin and an organisation owner.
- **Reflow:** a 320 px viewport.
- **Code review:** for what axe cannot judge.

| Finding | WCAG | Fix |
|---|---|---|
| Settings button's name did not contain its visible text | 2.5.3 | Name is "*user* settings" |
| Confirm remove, confirm revoke, confirm delete and refresh catalog buttons: name did not start with the visible text | 2.5.3 | Names start with the visible text |
| Tree expand arrows were 22 × 25 px | 2.5.8 | At least 24 px |
| Fields and preview page with a relationship scrolled sideways at 320 px | 1.4.10 | Tables scroll in their own positioned box; narrow column is `minmax(0, 1fr)` |
| Graph nodes took focus but Enter did not select them | 2.1.1 | Enter or Space selects; the panel follows and a status names the selection |
| Settings menu came before its button, so Tab skipped it | 2.4.3 | Menu follows its button; Escape returns focus |
| Client-side page changes were silent for screen readers | 4.1.3 | A polite live region announces the new page title; focus stays in place |
| Selection shown only by background or shadow | 1.4.11 (forced colours) | Outlines and borders in forced-colour mode |
| Graph zoom animation ignored reduced motion | 2.3.3 | Follows `prefers-reduced-motion` |
| On narrow screens the sidebar took up to half the screen (usability) | — | Folds behind a **Sources** button and closes after navigating |

Passed without changes:
- colour contrast on every screen;
- focus outlines;
- page titles;
- skip link;
- form labels;
- the relationship dialog, which is a modal that traps focus and closes on Escape;
- loading, empty and error states.

## Acceptance tests

`tests/e2e/a11y.spec.ts` runs in CI with every browser suite:

| Test | Covers |
|---|---|
| Every member screen passes the automated scan | Sign in, project overview, source, fields and preview, relationship dialog, graph, graph start, settings menu, not found |
| Every administration screen passes the automated scan | Members, Sources, Access, Labels, Organisation |
| The layout reflows at 320 px and the sidebar folds away | No sideways scrolling on the overview, fields and preview, and graph; the Sources button opens and closes the tree; a scan at 320 px |
| The graph, page changes and the settings menu work from the keyboard | Tree navigation keeps focus and is announced; Enter selects a graph node; the settings menu opens with Enter, Tab enters it and Escape returns focus |

The scans fail on serious or critical findings. Minor and moderate findings are recorded on the test without failing it.

## Limitations

- Automated tools find only part of real problems. A manual pass with VoiceOver and NVDA is still needed before the demonstration.
- The graph canvas is a supplementary view. The relationship table on the resource page stays the complete keyboard and screen-reader alternative (ADR 0013).
- Usability was reviewed by the developer only. No usability testing with other users has been done.
