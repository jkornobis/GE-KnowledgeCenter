---
type: Tool
title: "Tool: Playwright"
description: "Cross-browser E2E on one API: what it verifies, 40 open issues on 2026-12-02 after a closing sweep (141 on 2026-08-23) and no bug label, and 3,501 Stack Overflow questions topped by something the API deliberately does not offer; and since October 2025 the agent layer the page did not cover: Agents, a CLI with skills and WebMCP, read from the vendor's pages and not run"
status: draft
serves: [QA Engineer, Accessibility Specialist, Design Engineer, UX Designer, Reliability Engineer]
generated: { by: human:jkornobis, at: 2026-08-23T00:26:29+02:00 }
sources:
  - resource: https://github.com/microsoft/playwright/issues/14813
    title: "#14813"
  - resource: https://github.com/microsoft/playwright/issues/20749
    title: "#20749"
  - resource: https://github.com/microsoft/playwright/issues/13037
    title: "#13037"
  - resource: https://github.com/microsoft/playwright/issues/1122
    title: "#1122"
  - resource: https://github.com/microsoft/playwright/issues/2497
    title: "#2497"
  - resource: https://github.com/microsoft/playwright/releases
    title: "Releases of microsoft/playwright, first-party: the address the audit of 2026-12-02 was made against"
  - resource: https://playwright.dev/docs/getting-started-mcp
    title: "Playwright MCP, first-party documentation, read 2026-12-03 through a fetch agent; the page shows no date or version"
  - resource: https://playwright.dev/docs/test-agents
    title: "Playwright Test Agents, first-party documentation, read 2026-12-03 through a fetch agent; no date or version"
  - resource: https://github.com/microsoft/playwright-cli
    title: "Playwright CLI with skills, first-party repository, read 2026-12-03; the first 39,948 of 53,549 characters verbatim, the rest through a model-written summary"
card: none
---

# Tool: Playwright

Audited 2026-12-02 by User Researcher against https://github.com/microsoft/playwright/releases (re-audit, partial: Context7 not re-read; first pass 2026-08-23). Library (test runner + browser automation); also available as an MCP connector (`@playwright/mcp`, a separate candidate in `register.md`). No auth for the library.

Re-audit: 40 days — **measured, feature-release cadence** (n=9 intervals between `x.y.0` releases of microsoft/playwright, GitHub release dates, median 40, read 2026-12-02: 29 · 33 · 42 · 39 · 35 · 40 · 68 · 59 · 50). Patch releases do not invalidate a page and are not counted; the earlier line counted every release (agile-watcher @ acaadb3, 2026-08-30).

**Chair:** QA Engineer — `Serves:` on the lever `reads-a-running-interface`, alongside Accessibility Specialist, Design Engineer, UX Designer and Reliability Engineer (`register.md`). Chair Review 2026-08-05 promoted that lever for **QA Engineer + Accessibility Specialist** as *required*; Playwright is one of several products that can satisfy it, not the requirement itself.
**Lineage:** the QA Engineer's leap — *xUnit*, SUnit (Beck, 1989) → JUnit (1997) → TDD named (2002), against an origin of manual test scripts. Current best-in-class in that row is *CI harnesses*, and this is one. Lag **20 years**. `project/tools_lineage_full.md`

## Re-audit 2026-12-02 (partial: Context7 not re-read)

**Partial, and dated as such.** Read live on 2026-12-02: the GitHub API (counts, issue states and their closing comments, releases), npm and the Stack Overflow API. **Not read: Context7**, unavailable in this session, so its figures stay those of 2026-08-23. The release notes of `v1.65.0` are 7,632 characters and **only the first 2,600 were read**.

| Claim of 2026-08-23 | Now, 2026-12-02 |
|---|---|
| 141 open issues, no `bug` label | **40 open**, still no `bug` label |
| #14813 (videos, reused page) open | **Closed 2026-10-31**, not planned, label `archive` |
| #20749 (`NS_BINDING_ABORTED`, Firefox) open | **Closed 2026-10-30** as completed; the bot's closing comment prepares a **documentation notice** and says browser behaviour is unchanged |
| #13037 (`clipboard-read` on WebKit) open | **Closed 2026-10-31**, label `archive` |
| #1122 (real mobile devices, 591 👍) open, `P3-collecting-feedback` | **Closed 2026-10-31**, not planned |
| #2497 (browser zoom, 149 👍) open | **Closed 2026-10-31**, not planned |
| 3,506 Stack Overflow questions | 3,501; the first four of the top five unchanged, the fifth now *Get current page url* (40 votes) |
| Current release | **`v1.65.2`** (2026-12-01); `v1.65.0` (2026-11-05) adds running the test runner under Bun |

**Why the issues closed, from the closing comments.** On 2026-10-31 the project closed **all `P3-collecting-feedback` issues and retired the label** (its #43813, not read), and said this "doesn't mean the request is wrong" and to open a new issue against the latest version. **So "a polite standing no" is now a closed, not-planned issue.** That explains the five issues followed here; **whether it explains the fall from 141 to 40 open is not shown**, since the drop is larger than the five.

**The two Limits below are claims about the product, not re-read in its documentation.** Closing the issues that asked for real devices and zoom is not a change of capability.

## The agent layer, read 2026-12-03 (not run)

**The page of 2026-08-23 and its re-audit of 2026-12-02 treated Playwright as a library and a separate MCP connector. The vendor has shipped three agent surfaces since October 2025**, and this section reads them from the first-party pages. **Read, not run: nothing was installed, and none of the three documentation pages shows a date or a Playwright version.**

| Surface | Shipped | What the vendor says it is | What it asks of the client |
|---|---|---|---|
| **Playwright MCP** | before this page | An MCP server giving a model the page as *"structured accessibility snapshots"*, *"not pixels"*; screenshots are one tool among many; browsers `chrome`, `firefox`, `webkit`, `msedge` | Node.js 20 or newer; `npx @playwright/mcp@latest`; headed by default |
| **Playwright Agents** | 1.56, 2025-10-06 | Three agent definitions: a **planner** that explores the app and writes a Markdown test plan, a **generator** that turns the plan into test files, a **healer** that runs the suite and repairs failing tests, or skips one if it believes the functionality is broken | `npx playwright init-agents --loop=` for VS Code, Claude Code, Codex or OpenCode; a seed test; **definitions regenerated whenever Playwright is updated** |
| **Playwright CLI with skills** | 1.58, 2026-01-23 | A CLI that coding agents use through skills, because *"CLI invocations are more token-efficient"* and avoid *"verbose accessibility trees"* in the model's context; MCP *"remains relevant"* for persistent state and rich introspection | `npm install -g @playwright/cli@latest`; `playwright-cli install --skills` writes into `.claude/skills` by default |

**WebMCP**, from 1.64 (2026-10-07), is a fourth thing: pages can register tools through an experimental browser API, and Playwright MCP offers them as `webmcp_<tool>`. **The documentation calls them untrusted input**, which is this estate's own rule for ingested content (invariant 6). **`browser_run_code_unsafe` is, in the vendor's words, RCE-equivalent**, to be enabled only for trusted MCP clients.

**What this does to the page.** The line *the MCP variant feeds accessibility-tree snapshots rather than screenshots* is **still what the vendor's MCP page says**. But the accessibility tree is the MCP's way and the CLI is the vendor's stated preference for coding agents, so the page's lineage claim covers one of the three surfaces. **Nothing was tested**: whether the CLI gives an agent the same material in a smaller form is the vendor's claim.

**What this does to the Library.** The directory lists `lackeyjb/playwright-skill` as Critical for the QA Engineer (`chairs/skill-directory.md`), with a last commit of 2026-08-14. **The vendor's own skills, from January, were never compared with it**, and neither has been visited. Whether a visit is wanted is the Composer's.

**Not read:** the skills' own content (the CLI repository's README was truncated and its skill description came through a model-written summary), the release notes of 1.59 to 1.62 beyond their headings, and Context7.

## Context7

| Field | Value |
|---|---|
| Library ID | `/microsoft/playwright` — resolved 2026-08-23, **not recalled** |
| Snippets · reputation · benchmark | 6,780 · High · **80.87** |

**Two things the resolution says that a copied id would not.** `brain/qa_engineer_references.md` and `brain/engineer_references.md` both record **84.22**; today the same library returns **80.87**. And a *mirror scores higher than the source*: `/websites/devdocs_io_playwright` benchmarks **82.85** on 3,353 snippets. The repo id remains the right default — more coverage, first-party — but "prefer `/org/project` over `/websites/*`" is a rule of thumb, not a measurement, and here the measurement disagrees with it.

Related, and a distinct candidate: `/microsoft/playwright-mcp` — 585 snippets, High, **87.57**, the highest-benchmarked of the five.

## Critical (verified this session)

- **QA Engineer** — cross-browser on one API: Chromium, Firefox, WebKit. This is the property that separates it from the Chrome-only debugging tools in the same lever (`register.md`), and the reason the register calls those two *complementary rather than competing*.
- **Accessibility Specialist** — the MCP variant feeds **accessibility-tree snapshots** rather than screenshots, which is what makes it *true material* under the lineage question: the tree is what a screen reader reads.
- **QA Engineer** — it is CI-able and unattended, which is the **deferred reading surface** `agents/tools/README.md` argues for: a run nobody watched still leaves an artifact a human can read afterwards.

## Known issues — defects and friction, from two records

**Superseded 2026-12-02, see the re-audit section above:** every issue below is now closed, and the open count is 40.

### Defects — the project's tracker, read 2026-08-23 via the GitHub API

**First, a fact about the instrument, because it would otherwise be read as a fact about the tool.** A query for `is:open label:bug` returns **0**, and that number means nothing: **this project has no `bug` label.** Bugs are marked `[BUG]` in the *title*, and labels are area-based (`browser-firefox`, `feature-video`). Reporting "zero open bugs" would have been a statement about labelling convention dressed as a health signal.

What is true: **141 open issues in total**, which is a remarkably small standing queue for a project this size, and the top of it by reactions is *feature requests*, not breakage.

| Issue | State | What it costs the chair | Source |
|---|---|---|---|
| Videos are not generated when reusing a single page between tests | open, 2022-06-12, 76 comments | the evidence disappears exactly when tests are optimised for speed. A suite that shares a page to run faster silently loses its video artifact — the deferred reading surface, gone without an error | [#14813](https://github.com/microsoft/playwright/issues/14813) |
| `NS_BINDING_ABORTED` in Firefox | open, 2023-02-08, 40 comments | a cross-browser suite fails on one engine for a reason that is not the application's. The cross-browser promise is the reason to choose this tool, and this is where it costs | [#20749](https://github.com/microsoft/playwright/issues/20749) |
| `Unknown permission: clipboard-read` on WebKit | open, 2022-03-24, 36 comments | permissions are not uniform across engines, so a test that grants a permission passes on two browsers and throws on the third | [#13037](https://github.com/microsoft/playwright/issues/13037) |

**All three are cross-engine or artifact issues, not rule errors** — which is the shape you would predict for a tool whose whole claim is one API over three engines.

### Friction — Stack Overflow, read through the Browser pane 2026-08-23

**3,506 questions** — and the contrast with `axe-core.md`'s four is the finding, not the number. Where a tag is this large, the top-voted questions stop being a defect list and become something more useful.

| Question | Votes · views | What it really says |
|---|---|---|
| How to check if an element exists | 58 · 179k | **The most-asked question is for something the API deliberately does not offer.** Playwright's web-first assertions auto-wait; an existence check invites the race the design removes. The votes measure the gap between the mental model people arrive with and the one the tool requires |
| How to assert an element is **not** on the page | 58 · 96k | the negative case of the same gap |
| Getting the value of an input | 51 · 117k | |
| How to select an element by id | 41 · 96k | a CSS-selector habit meeting a locator-first API |
| Wait until there is no animation on the page | 40 · 132k | auto-waiting covers the DOM, not the paint |

**Read together, the top of a mature tag is the lever index the vendor did not write.** Every row is *I want X* → *the obvious way is wrong here* → *the tool's way*, which is exactly the three-column shape of `tools/yang/`. **A tag with thousands of questions and no defects at the top is a documentation finding, not a quality finding.**

## Limits — where this instrument stops

- **Real mobile devices are not supported** — emulation only. The most-reacted open issue in the project ([#1122](https://github.com/microsoft/playwright/issues/1122), 591 👍, open since 2020) asks for it and carries `P3-collecting-feedback`, which is a polite standing no.
- **Browser zoom is not controllable** ([#2497](https://github.com/microsoft/playwright/issues/2497), 149 👍) — relevant to the Accessibility Specialist, since zoom-to-400% is a WCAG reflow criterion and cannot be exercised here.

Both are **tool limits**, so neither is admissible evidence for a dedicated subagent request under `agents/tools/yang/README.md`.

## Recommended (Composer to accept/decline)

- **QA Engineer** — when a suite is optimised to reuse a page, check #14813 before trusting the video artifact. — status: proposed
- **Accessibility Specialist** — the reflow criterion needs a route that is not this tool; note it before scoping an audit around Playwright alone. — status: proposed
