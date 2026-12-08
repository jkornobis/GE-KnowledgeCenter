---
type: Method
title: "Tool gaps by chair — tools a chair's own references name or its work implies that the library has no page for, and the visitor trained on each (User Researcher, Product Owner, Agile Facilitator)"
description: "A study, one chair at a time, of the tools the library does not yet page that a chair could gain, led by the visitors trained on them; the chairs read so far are the QA Engineer, whose references name two tools with no page (Pact, Chromatic), with a candidate and a neighbour's added from search, and the Accessibility Specialist, whose three gaps have no vendor visitor; each gap carries its visitor, address, publisher and form and what was read; a study that proposes nothing for the register and tiers nothing"
status: draft
card: none
serves: [User Researcher, Product Owner, Agile Facilitator, QA Engineer]
generated: { by: agent:ge-knowledgecenter, at: 2026-12-08T11:30:00+01:00 }
sources:
  - resource: https://github.com/pactflow/pactflow-agent-skills
    title: "PactFlow's agent skills, read through the GitHub API on 2026-12-08"
  - resource: https://github.com/grafana/mcp-k6
    title: "Grafana's k6 MCP server, read through the GitHub API on 2026-12-08"
---

# Tool gaps by chair

Audited 2026-12-08 by User Researcher against https://github.com/pactflow/pactflow-agent-skills (**partial**: thirteen repositories were opened through the GitHub API, existence, owner, licence, last push and top-level folder names read; **everything else is a search result that was not opened**; no skill was installed, run or read for content; two chairs of twelve).

Re-audit: 30 days — measured, the same fast clock as `chairs/tool-visitor-address-list.md`

Written 2026-12-08 on the Composer's order: *a new study on what chair tool not already in the library we can add, visitor can help with that because I suspect skill to be trained for specific tool* (Composer, 2026-12-08, untraced). **It proposes nothing for the register and tiers nothing**: a gap here is a tool worth a Tool Discovery pass, which is his to open. The tools the library already pages, and their visitors, are in `chairs/tool-visitor-address-list.md`.

## How it is read

A **gap** is a tool that the chair's field references name, or that its work implies, and that has no page under `tools/`. **The references are the chair's own claim to know it; the visitor is the lead on how it is used.** Per his ruling the page writes no theory of the tool: it says where the visitor lives and what was seen there. **Form** and **Read** are as in the address list. One chair is read at a time, and each section is added with it.

## QA Engineer

**What the seat already has.** The lever it requires is `reads-a-running-interface`; the library pages Playwright, Vitest and Storybook for it, and the directory lists two unvisited visitors, `webapp-testing` and `playwright-skill`, both code-backed (`chairs/chair-tools-and-visitors.md`).

| Gap | Why it is a gap | Visitor trained on it | Address | Publisher | Form | Read |
|---|---|---|---|---|---|---|
| **Pact**, consumer-driven contract testing | Named *Important* in `chairs/qa_engineer_references.md`; no `tools/` page | **PactFlow's agent skills**, which the Pact documentation lists, with a Claude Code plugin that bundles the SmartBear MCP server; they work against the open-source broker as well as the hosted one | https://github.com/pactflow/pactflow-agent-skills | Vendor (PactFlow, owned by SmartBear) | bundles scripts, tool-backed | **opened**: live, MIT, last push 2026-12-07, folders `plugins`, `scripts`, `powers`, `.agents` and `.claude-plugin` |
| **Chromatic**, visual regression on Storybook stories | Named in the same references, tied to Storybook; no page | **None found from Chromatic.** Chromatic's documentation says it supports Storybook's MCP server and hosts it with access control; a registry lists third-party Chromatic skills; one blog says Storybook 11 adds official test and review skills, **not confirmed** | https://github.com/chromaui/chromatic-cli | Vendor for the program; the skills are community | tool-backed | **opened (metadata)**: live, MIT, last push 2026-12-08; Storybook's repository shows `.agents` and `agent-eval` folders, not opened further |
| **Mutation testing** (Stryker) | **Not named by the references**: a candidate from this search, so the chair has not claimed it | Community skills only; no vendor skill from Stryker, Cypress or Selenium found | https://github.com/stryker-mutator/stryker-js | Community | instructions | **opened (metadata)**: live, Apache-2.0, last push 2026-12-07; the skills are search only |
| **Load testing** (k6) | **Another chair's**: the Reliability Engineer's references name load testing (Chair Review, 2026-07-04). Listed here because Grafana's skills include a converter from Playwright tests | **Grafana's k6 skills and MCP server**: `k6-test-planner`, `k6-load-test`, `k6-playwright-converter`, written by one bootstrap command into the editor's folders | https://github.com/grafana/mcp-k6 | Vendor | bundles scripts, tool-backed | **opened**: live, AGPL-3.0, last push 2026-11-26; the skill names are from Grafana's documentation, search only |

## What the QA Engineer's row shows

1. **Two of the four gaps have a vendor visitor** (Pact, k6); Chromatic has a vendor program and no vendor skill found; mutation testing has only community work.
2. **Every one is code-backed or tool-backed.** None can be visited in the read-only box as it stands, which is the same wall as the chair's two directory visitors. **The code-running box asked for on `GE-Workshop#440` is therefore the common key** for this chair, not a Playwright matter.
3. **The Pact visitor is the nearest fit to his rule.** The chair has no method for contract testing and no page; the visitor is vendor-published and recently pushed. It is a candidate for the first visit of this chair, and **the Composer picks.**
4. **The k6 row crosses a chair boundary on purpose.** A Playwright-to-load-test converter links the QA seat's tool to the Reliability Engineer's, which the Reliability Engineer's own pass will read again.

## Accessibility Specialist

**What the seat already has.** The same required lever as the QA Engineer's, `reads-a-running-interface`; the library pages `axe-core` for it (a `Serves:` page, with its 30 to 40 per cent coverage ceiling) and the directory lists three visitors: `accessibility-review` (visited, not needed where the family has a method) and two code-backed ones, unvisited. The address list adds Deque's axe MCP Server and plugin.

| Gap | Why it is a gap | Visitor trained on it | Address | Publisher | Form | Read |
|---|---|---|---|---|---|---|
| **A real screen reader, driven by a program** (Guidepup; NVDA and VoiceOver) | The references name ARIA-AT, *test with a screen reader* made a shared baseline, and name no tool that does it; the library pages none | **None from Guidepup.** Two community MCP servers drive a screen reader: one for NVDA, one for VoiceOver with a virtual reader as default | https://github.com/guidepup/guidepup | Community (a library, and two servers by individuals) | tool-backed, and needs the screen reader installed on the machine | **opened (metadata)**: live, MIT, last push 2026-12-04; the NVDA server is GPL-2.0, last push 2026-08-04; the VoiceOver one is search only |
| **Pa11y** | The references list it among the ACT-rule tools; no page | **None from Pa11y found.** Community MCP servers wrap it with axe-core and Lighthouse | https://github.com/pa11y/pa11y | Community | tool-backed | **opened (metadata)**: live, LGPL-3.0, last push 2026-11-16 |
| **Lighthouse accessibility audit** | Not named by the references; a candidate from search, so unclaimed by the chair | **None from Google found.** One community server runs axe-core, Pa11y and Lighthouse together | https://github.com/GoogleChrome/lighthouse | Community for the servers | tool-backed | **opened (metadata)**: live, Apache-2.0, last push 2026-12-08; the combined server (`drzkn/AccessibilityHub`) live, MIT, last push **2026-02-25**, so ten months idle |

### What the Accessibility Specialist's rows show

1. **No vendor visitor for any of the three gaps.** The only vendor-trained agent surface for this seat is Deque's, already on the address list. **The chair's new tools would come from individuals**, which is the unvetted case his accuracy ruling is about.
2. **The screen-reader gap is the one the references call a baseline and the library does not hold.** Every route to it needs a screen reader installed on a machine, so it belongs with the code-running box and a machine decision, not with a skill.
3. **Both chairs that break without a tool, the QA Engineer and this one, read the same way**: their gaps are tool-backed, and the vendor visitors are for their neighbours (Pact, k6, Deque). The code-running box on `GE-Workshop#440` is the common key for both, confirmed by two chairs, not one.

## What this does not do

It does not add a row to the register, create a tool page or tier a skill. It does not say any of these visitors is right: a visitor's accuracy is never trusted (`method/when-to-call-a-visitor.md`). **A claim of absence, such as *no vendor skill found*, means not found in one standard search**, not that none exists. Ten chairs are not read.

## What would test it

Run the Tool Discovery method on one gap, with its visitor as the lead source, and see whether the visitor's own pages answer the six questions of `tools/register.md` faster than the vendor's documentation alone.
