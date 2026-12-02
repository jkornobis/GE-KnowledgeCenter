---
type: Tool
title: "Tool: Storybook"
description: "The component workbench where a variant becomes a runnable story: 1,130 of 1,572 open issues carrying the bug label on 2026-12-02, three sampled and all three still open, and friction that is all build pipeline rather than authoring"
status: draft
serves: [Design Engineer, Software Engineer, QA Engineer]
generated: { by: human:jkornobis, at: 2026-08-23T00:26:29+02:00 }
sources:
  - resource: https://github.com/storybookjs/storybook/issues/11933
    title: "#11933"
  - resource: https://github.com/storybookjs/storybook/issues/15946
    title: "#15946"
  - resource: https://github.com/storybookjs/storybook/issues/24238
    title: "#24238"
  - resource: https://github.com/storybookjs/storybook/releases
    title: "Releases of storybookjs/storybook, first-party: the address the audit of 2026-12-02 was made against"
card: none
---

# Tool: Storybook

Audited 2026-12-02 by User Researcher against https://github.com/storybookjs/storybook/releases (re-audit, partial: Context7 not re-read; earlier passes 2026-09-24 and 2026-08-23). Library (dev server + build tool), not MCP-mediated. No auth; runs against a project's own build pipeline.

Re-audit: 57 days — **measured, feature-release cadence** (n=9 intervals between `x.y.0` releases of storybookjs/storybook, GitHub release dates, median 57, read 2026-12-02: 90 · 54 · 57 · 57 · 56 · 56 · 29 · 89 · 64). Patch releases do not invalidate a page and are not counted; the earlier line counted every release (agile-watcher @ acaadb3, 2026-08-30).

**Re-audited 2026-09-24 ahead of the clock**, under the upkeep ratio (`protocols/library-conventions.md`). As the most overdue of seven tied pages, none of which any instance had read in 19 days, it went first. **What moved since 2026-08-23:** the bug count (1,102 → 1,098), Context7's numbers (below), and the release state. **The latest stable is `v10.6.0` (2026-09-02), with none since, while `v11.0.0-alpha.1` shipped 2026-09-19.** Stable releases came 2–7 days apart in July and August, then 13 days, then 22 days and counting. **The next event that can invalidate this page is v11, not the calendar.** Every issue, question and Critical fact below was re-read live on 2026-09-24.

**Chair:** Design Engineer — `Serves:` the design↔code seam; also Software Engineer (the component workbench) and QA Engineer (`@storybook/addon-a11y` runs axe checks per story; Chromatic adds a visual-regression gate on the same stories). No lever in `register.md` names it directly.
**Lineage:** it sits **under** the Design Engineer's row without being its leap. That row runs hand-written CSS (1996) → *design tokens* (2014) → Figma Variables + Code Connect, lag **15 years**. Storybook is not the token crossing; it is **where the crossing is checked** — the surface on which a component's variants and states become runnable, and therefore testable. Recorded as a mismatch rather than forced into the row: not every instrument is the leap of the chair it serves. `project/tools_lineage_full.md`

## Re-audit 2026-12-02 (partial: Context7 not re-read)

**Partial, and dated as such.** Read live on 2026-12-02: the GitHub API (counts, issue states, releases), npm (`npm view`) and the Stack Overflow API. **Not read: Context7**, which was not available in this session, so its figures below stay those of 2026-09-24. The release notes of `v11.0.0` run to 77,942 characters and **only the first 2,600 were read**: the rest of that window is not seen.

**The forecast of 2026-09-24 resolved.** *The next event that can invalidate this page is v11, not the calendar.* **`v11.0.0` shipped 2026-12-01**, and `v10.6.10` the same day; `npm view storybook version` answers 11.0.0.

| Claim of 2026-09-24 | Now, 2026-12-02 |
|---|---|
| Latest stable `v10.6.0` | **`v11.0.0`** (2026-12-01), a new major |
| 1,571 open issues, 1,098 with `bug` | 1,572 open, **1,130** with `bug` |
| The three sampled issues open with `has workaround` | All three **still open**: #11933 (27 comments), #15946 (29), #24238 (21) |
| `@storybook/addon-a11y` depends on `axe-core ^4.2.0` | `@storybook/addon-a11y@11.0.0` still depends on `axe-core ^4.2.0` |
| 2,133 Stack Overflow questions, one top five | 2,133, **the same top five** |

**What v11 changes that this page holds is not known.** The headline reads agent-ready setup and upgrade, docgen, typesafe stories and component testing, and the page's pin-the-major advice now applies across a v10 to v11 boundary; whether Context7 exposes v11 ids is unread.

## Context7

| Field | Value |
|---|---|
| Library ID | `/storybookjs/storybook` — resolved 2026-08-23, re-resolved 2026-09-24, **not recalled** |
| Snippets · trust · benchmark | 6,862 · 8.8 · **84.18** (2026-09-24) — was 8,423 · High · 80.56 on 2026-08-23 |

`brain/engineer_references.md`, `brain/qa_engineer_references.md` and `brain/accessibility_specialist_references.md` all record **83.53**, from the 2026-07-20 pass. Third tool in a row whose carried benchmark has moved.

Versions are pinnable here (`v10.2.9`, `v9.0.15`, `v8_6_14`, `v6_5_9`, the same four on 2026-09-24, so the current `v10.6` is **not** a pinnable id), which matters more than usual — see the defects below, where the standing bugs are version- and framework-specific.

## Critical (verified this session)

- **Design Engineer** — the contract sentence this estate already uses: *every variant and state is a runnable story, and that is the contract between design and code* (`brain/design_engineer_references.md`). A story is the executable form of a Figma variant.
- **QA Engineer** — `@storybook/addon-a11y` runs axe-core against every story (re-verified 2026-09-24: `10.6.0` on npm depends on `axe-core ^4.2.0`), which shifts WCAG left into the component library rather than an end-of-line audit. Everything on `axe-core.md` — the ~30–40% ceiling, the false-positive base rate, the composited-colour trap — applies here unchanged, because it is the same engine.
- **Software Engineer** — it is a **build-pipeline participant**, not a standalone viewer. That single fact predicts the friction below better than any feature list.

## Known issues — defects and friction, from two records

**Re-read 2026-12-02: see the re-audit section above.** The issue states, counts and questions below are unchanged except the bug count (now 1,130).

### Defects — the project's tracker, read 2026-08-23 and re-read 2026-09-24 via the GitHub API

**1,571 open issues, of which 1,098 carry the `bug` label** (2026-09-24; 1,102 on 2026-08-23) — and unlike Playwright, this project *does* label bugs, so the query means what it says. That is a real standing defect load, and it is the honest counterweight to a tool this widely adopted.

**Read the `has workaround` label as the useful signal.** All three below carry it: the defect is known, survivable, and has been open for years. That combination is a maintenance posture, not neglect — but it means a team meets these and works around them rather than waiting.

| Issue | State | What it costs the chair | Source |
|---|---|---|---|
| `addon-docs` does not show all props for styled-components | open, 2020-08-12, 27 comments, `has workaround` | the generated prop table — the thing that makes a story *documentation* — is incomplete for a common styling approach. The design↔code contract is readable but not trustworthy at the props layer | [#11933](https://github.com/storybookjs/storybook/issues/11933) |
| `build-storybook` watch mode not working | open (reopened), 2021-08-30, 29 comments, `has workaround`, `good first issue` | the static build cannot watch, so a docs site rebuilds whole. Open five years with `good first issue` on it, which says something about where attention goes | [#15946](https://github.com/storybookjs/storybook/issues/15946) |
| Vue + TypeScript generic component not working in CSF3 | open, 2023-09-20, 21 comments, `has workaround`, `sev:S3` | a typed generic component cannot be expressed in the current story format. The contract holds for simple components and breaks at the type boundary | [#24238](https://github.com/storybookjs/storybook/issues/24238) |

### Friction — Stack Overflow, read through the Browser pane 2026-08-23, re-read through its API 2026-09-24

**2,133 questions**, the same count a month later with the same top five, so the tag is quiet. Their shape is different from Playwright's in a way that matters to whoever adopts it.

| Question | Votes · views | What it really says |
|---|---|---|
| How to add Tailwind to Storybook | 87 · 66k | |
| How to troubleshoot Storybook not loading stories | 57 · 102k | |
| `react-router` — *You should not use `<Link>` outside a `<Router>`* | 56 · 43k | a component in isolation still needs its providers; isolation is not free |
| Panels not visible | 46 · 31k | |
| `this.getOptions is not a function` for `style-loader` | 43 · 48k | a webpack-version mismatch surfacing inside Storybook |

**Not one of the top five is about building a component.** Every one is about **making the build work** — bundler config, framework providers, loader versions. Where Playwright's top questions expose a gap between the user's mental model and the API, Storybook's expose the cost of being a second build pipeline beside the application's own.

**The practical consequence for a chair:** budget the adoption cost against the *pipeline*, not the component authoring. That is where the hours go, and 2,133 questions say so.

## Limits — where this instrument stops

- **It is a second build of your application**, with its own bundler config, and it inherits every version conflict the main build has. This is the root of the friction table above rather than a separate defect.
- **The a11y addon's ceiling is axe-core's ceiling** — ~30–40% of WCAG, machine-checkable. A story that passes the addon is not a conformant component.
- **The prop table is only as good as the docgen** — #11933 is the standing case; a styling approach the docgen cannot read produces documentation that looks complete and is not.

All three are **tool limits**, not reasoning limits.

## Recommended (Composer to accept/decline)

- **Design Engineer** — pin the Storybook major in any component-library work; the standing defects are version- and framework-specific and Context7 exposes versioned ids for exactly this. — status: proposed
- **QA Engineer** — if the a11y addon is adopted, adopt `axe-core.md`'s triage posture with it: a non-zero count per story is a queue, not a gate. — status: proposed
