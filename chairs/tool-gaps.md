---
type: Method
title: "Tool gaps by chair — tools a chair's own references name or its work implies that the library has no page for, and the visitor trained on each (User Researcher, Product Owner, Agile Facilitator)"
description: "A study, one chair at a time, of the tools the library does not yet page that a chair could gain, led by the visitors trained on them; the chairs read so far are the QA Engineer, whose references name two tools with no page (Pact, Chromatic), with a candidate and a neighbour's added from search, the Accessibility Specialist, whose three gaps have no vendor visitor, the Product Owner, whose gaps are methods served by community skills at scale, the Software Architect, whose only vendor server found is archived, the Content Designer, whose UX-copy gap is the one visitor found that a read-only visit can hold today, and the design pair, whose library is single-vendor and whose motion seam already has a visitor; each gap carries its visitor, address, publisher and form and what was read; a study that proposes nothing for the register and tiers nothing; ten of the twelve chairs read in all, the Reliability Engineer's vendor servers needing an instance the library does not know the estate runs"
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

Audited 2026-12-08 by User Researcher against https://github.com/pactflow/pactflow-agent-skills (**partial**: forty-four repositories were opened through the GitHub API, existence, owner, licence, last push and top-level folder names read; **everything else is a search result that was not opened**; no skill was installed, run or read for content; ten chairs of twelve).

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

## Product Owner

**What the seat already has.** Two tool pages, `jira` and `wekan`, a visitor in the directory shared with the Software Architect (`get-shit-done`, a tool-backed plugin, unvisited), and the Jira visit planned on the Workshop (`GE-Workshop#449`). **Its references name methods, not tools**: opportunity solution trees, outcomes over outputs, a North Star and OKRs, assumption mapping, RICE with outcome-driven innovation, jobs to be done. So this chair's gaps are mostly *methods with a visitor trained on them*, which is the case `method/when-to-call-a-visitor.md` was written for.

| Gap | Why it is a gap | Visitor trained on it | Address | Publisher | Form | Read |
|---|---|---|---|---|---|---|
| **RICE prioritisation** | Named in `chairs/product_owner_references.md`; the Library has a ranking method of its own (`method/ranking.md`) but no page on RICE | A `rice-prioritisation` skill, **in the repository that also holds `user-interview-synthesis`, the User Researcher's visitor that was scored *worth jamming with*** | https://github.com/mohitagw15856/pm-claude-skills | Community (an individual) | **bundles scripts** (a `scripts` and a `templates` folder beside `SKILL.md`) | **opened**: live, MIT, last push 2026-12-07; the repository lists **at least 1,000 skill folders** on every subject, which is the API's listing limit, so *how many* is not read |
| **Discovery and roadmap toolkits** (opportunity solution trees among the templates) | Named in the references; no page | Several community *product manager toolkit* skills, many copies of one idea | https://github.com/alirezarezvani/claude-skills | Community | not read | **opened (metadata)**: live, MIT, last push 2026-12-05; the toolkits are search only |
| **Linear** | **Not named by the chair's references and not an estate tool**: a candidate from search, and the ticket system one of the TypeScript projects' agent files names | Linear's own hosted server, with OAuth, covering issues, comments, projects, milestones and documents; its older community package says it is deprecated in favour of it | https://linear.app/docs/mcp | Vendor | tool-backed | **opened (status only)**: the documentation answers 200; the rest is search only |
| **Notion** | Same: a candidate, unclaimed | The official Notion MCP server | https://github.com/makenotion/notion-mcp-server | Vendor | tool-backed | **opened (metadata)**: live, MIT, last push **2026-10-29**, forty days idle |

### What the Product Owner's rows show

1. **The gaps are methods, and the visitors for methods are community skills at scale.** The one repository found holds a thousand skill folders; its visited skill won, and its next-door RICE skill is a different form (it bundles scripts), so the visit's result **does not carry over** to it. **Vetting one skill out of a thousand is the work, not finding it.**
2. **The tool-backed gaps need a sign-in.** Linear's and Notion's servers use OAuth; a non-interactive session cannot run it, the same wall as the Figma connector (`GE-KnowledgeCenter#286`). **They are gaps only if the Composer's estate adopts the tools**, which nothing here says.
3. **The chair already has a ranking method.** By his rule a family with an acting method and one to expose results is not a place to call a visitor; the Product Owner's gap is therefore **narrower than the table suggests** and the first case to test is the Jira plan, not a RICE skill.

## Software Architect

**What the seat already has.** `sigstore-cosign` as its tool page, five directory visitors (`mcp-builder`, `adr-skill`, `documentation-and-adrs`, `architecture-decision-records`, and `get-shit-done`, shared), one visited and judged *not needed where the family has a method*. **Its references name practices more than products** (DORA, trunk-based development, supply-chain integrity with SLSA and SBOM, MADR, the EU Cyber Resilience Act, SemVer with Conventional Commits automation) and one of them, *governance for AI-generated code*, points to the agent file format that `method/agent-rules-per-language.md` studies.

| Gap | Why it is a gap | Visitor trained on it | Address | Publisher | Form | Read |
|---|---|---|---|---|---|---|
| **SBOM and vulnerability scanning** (Syft, Grype, Trivy) | The references name SBOMs as an operational duty under the Cyber Resilience Act; the library pages no scanner | **Anchore's own MCP server for Grype exists and is archived** (last push 2025-08-29). For Syft, one community skill covers Syft and Trivy commands; Trivy's organisation shows no server or skill by name | https://github.com/anchore/grype-mcp | Vendor (archived); community for the skills | tool-backed | **opened**: archived, licence not asserted, last push 2025-08-29; Syft, Trivy repositories live (last pushes 2026-12-04 and 2026-12-08); the skill is search only |
| **Release versioning** (Changesets, release-please) | *SemVer plus Conventional Commits automation* is in the references; the Software Architect's own references list Changesets | **None from either project found.** Several community skills for each; one lists a third-party scanner rating, another a flag for prompt injection from reading a project folder | https://github.com/changesets/changesets | Community | instructions | **opened (metadata)**: live, MIT, last push 2026-12-07; release-please live, Apache-2.0, last push 2026-12-04; the skills are search only |
| **Supply-chain provenance** (SLSA) | Named *Critical* in the references; the library pages cosign, which signs, and no tool that reads a provenance claim | **None found** | https://github.com/slsa-framework/slsa | The framework's own | none | **opened (metadata)**: live, last push 2026-12-07 |
| **Architecture diagrams as code** (C4 with Structurizr) | **Not named by the references**: a candidate from search | Community skills and servers only; **no Structurizr server or skill by name in its organisation**; one popular skill repository was last pushed 2026-03-05 | https://github.com/structurizr/structurizr | Community | instructions and tool-backed | **opened (metadata)**: Structurizr live, Apache-2.0, last push 2026-12-07; `softaworks/agent-toolkit` live, MIT, last push **2026-03-05**, nine months idle; the rest search only |

### What the Software Architect's rows show

1. **The only vendor MCP server found for this seat is archived**, which is the first row of the study where *vendor-published* does not mean *maintained*. The address list says *vendor* and *live* separately for the same reason.
2. **Three of the four gaps have no vendor visitor at all.** The seat's skills come from individuals, and one of the search results carries a flag for prompt injection on a release skill, which is exactly what his *accuracy is never trusted* ruling is for.
3. **The chair's references already point to the thing the study just measured**: *governance for AI-generated code* links the agent file format. A project's own rules file is this chair's artifact as much as the Software Engineer's, so the handoff on `GE-Workshop#450` serves this seat too.

## Content Designer

**What the seat already has.** `i18next` as its tool page (the FR/EN parity engine) and two directory visitors: `internal-comms` (visited, *not needed where the family has a method*, since the family holds his rules for what reaches him) and `brand-guidelines` (unvisited). **Its references name** plain language (ISO 24495), cognitive accessibility, inclusive terminology, a governed termbase, localization engineering and voice and tone with measurable readability.

| Gap | Why it is a gap | Visitor trained on it | Address | Publisher | Form | Read |
|---|---|---|---|---|---|---|
| **UX copy**: microcopy, error messages, empty states, voice and tone | Named in the references; **the library holds no page on product microcopy**, only his rules for messages to him | A `ux-copy` skill in the same repository as the Accessibility Specialist's visited `accessibility-review`; a community `ux-writing-skill` by a named content designer | https://github.com/anthropics/knowledge-work-plugins | Vendor (the model's own maker); community for the second | **instructions only** (the folder holds one file) | **opened**: live, Apache-2.0, last push 2026-12-08, the skill folder holds one `SKILL.md` and nothing else; the community one live, MIT, last push **2026-05-26**, six months idle |
| **Prose linting** (Vale) | The references name voice, terminology and readability as things to *validate*; no linter is paged | **Vale's own organisation publishes agent tools**: skills, a linting hook and a hosted MCP server, **the server being part of a paid product** (without a subscription its calls answer 401, per the repository); a community MCP server for Vale is **archived** | https://github.com/vale-cli/agent-tools | Vendor | bundles scripts, tool-backed | **opened**: live, MIT, last push 2026-12-05; the engine live, MIT, last push 2026-12-05; the community server archived (last push 2025-10-29) |
| **Translation management** (Crowdin, Lokalise, Phrase) | *Terminology management* and *localization engineering* are named; no platform is paged | **All three document an official hosted MCP server** with a sign-in (a token for one, OAuth for another, regional endpoints for the third); community servers also exist | the vendors' own documentation, not a repository | Vendor, each | tool-backed | **search only**; two guessed repository names answered *not found*, so the vendors' documentation is the address |

### What the Content Designer's rows show

**Visited since, 2026-12-09 (`GE-Workshop#451`):** the `ux-copy` skill was **preferred over GE alone**, 1 and 1 against 1 and 0; the prediction held on structure and failed on accuracy (the visitor's draft was the more accurate), and **both drafts dropped the only working route**, which the fact read caught. Row in `chairs/skill-directory.md`.

1. **This was the one chair, of five read, whose gap could be visited at once.** The `ux-copy` skill is **instructions only**, which the read-only box can hold, and the library has no page on microcopy, which is his rule's case. It needs no code-running box, so **it is the cheapest first visit found in the whole study**, and it would be the first for a visitor from a repository the directory has already visited once.
2. **His rule also predicts a limit.** The family already holds a method for messages to him, and `internal-comms` lost to it. A visit on microcopy for a *product* tests a different seat of the same chair; **a win there would not contradict the earlier loss**, and the page should not claim it would.
3. **Two of the three gaps need a sign-in or a subscription** (Vale's hosted server, the translation platforms), the same wall as the Figma connector and Linear's server. **The Vale engine itself is free**; only the hosted server is paid.

## UX Designer and Design Engineer

**Read together, as the Composer's key pairs them** (the Design Engineer never plays alone). Neither has a field-references file in this library, so **the basis here is the lever register's *seams* and the tool pages, not the chair's own claim**. **What the seats already have:** four Figma pages for the UX Designer, `style-dictionary`, `tokens-studio` and `storybook` for the Design Engineer, and the visitors `frontend-design` (visited, *worth jamming with, for visual design*) and `web-artifacts-builder` (bundles scripts, unvisited).

| Gap | Why it is a gap | Visitor trained on it | Address | Publisher | Form | Read |
|---|---|---|---|---|---|---|
| **Penpot**, the open-source design tool | **Not mentioned anywhere in this library** (a search of every page finds nothing); every design-tool page here is one vendor's. A candidate, not a claim by either chair | **An official MCP server lives in the project's own repository** (a folder at its root); it runs as a plugin inside Penpot, needs a key from the integrations panel, and is described as free and open. Community servers exist; one was archived and folded into the main repository | https://github.com/penpot/penpot | Vendor | tool-backed | **opened**: live, MPL-2.0, last push 2026-12-08, a folder named for the server at its root; the setup steps are search only |
| **Motion as data** (the register's seam) | The register says this seam *exists*, with a transition crossing as parameters and not as a subject | **Already covered by a visitor, on the Figma side**: the vendor's repository holds skills named for using and implementing motion, among eighteen skill folders | https://github.com/figma/mcp-server-guide | Vendor | instructions for a tool-backed server | **opened**: the eighteen folder names read; needs the connector that the Library's session cannot sign in to (`GE-KnowledgeCenter#286`) |
| **A component library served to agents** | The Design Engineer's seam between design and code | Storybook's own addon (on the address list); a design-system server for one component kit and a registry server are **community** only | https://github.com/storybookjs/storybook | Vendor for the first; community for the rest | tool-backed | **opened (metadata)** for Storybook, as on the address list; the others are search only |

### What the design pair's rows show

1. **The library's design side is single-vendor.** Four of its design-tool pages are one product's, and a free, open alternative with an **official** server, live and pushed today, is not named once. **Whether the estate wants a second design tool is the Composer's direction and taste call**, not a finding; the study only shows it is a gap in what the library knows.
2. **The motion seam is the rare one where the visitor already exists**, which is why it is not listed as a gap. Its wall is the same sign-in as every Figma row.
3. **No visitor for these two chairs is code-running-box ready**: both vendors' servers are tool-backed, so the chair that can run a visit today is still the Content Designer, not either design seat.

### Showing information: the UX Designer's own plus-value

**The Composer's point (2026-12-08, untraced):** the UX Designer holds the tools that *represent information the most effective way*, which is GE's plus-value, and *with fewer words GE says more*. His example was a reply that drew three wireframes side by side, said which one it recommends in three short lines, and asked one question. **So the gap worth naming here is not a tool for building product but the tools GE draws with**, and the visitors trained on them.

| Gap | Visitor trained on it | Address | Publisher | Form | Read |
|---|---|---|---|---|---|
| **Diagrams and wireframes as files** (draw.io) | The maintainers' own MCP server, which its README says ships a skill file | https://github.com/jgraph/drawio-mcp | Vendor | tool-backed | **opened**: live, Apache-2.0, last push 2026-12-05; the skill file is search only |
| **Hand-drawn style boards** (Excalidraw) | **An MCP server in Excalidraw's own organisation**, last push 2026-03-24, no licence asserted; a community server that bundles an agent skill, live, MIT, last push 2026-11-28 | https://github.com/excalidraw/excalidraw-mcp | Vendor; community for the second | tool-backed | **opened (metadata)** for both |
| **Diagrams as text** (Mermaid) and **a canvas** (tldraw) | **None from either project found**, though both repositories are live (last pushes 2026-12-08) | https://github.com/mermaid-js/mermaid | Community | none | **opened (metadata)** for both |
| **Charts** (Vega-Lite, a charting server) | Declarative-chart skills published by one assistant vendor (search only); a Vega-Lite server idle since 2025-05-16; a charting server with 27 tools, MIT, last push 2026-08-27 | https://github.com/antvis/mcp-server-chart | Community | tool-backed | **opened (metadata)**; the skills are search only |

**What this adds.** (1) **Most of these visual tools are already on the surface this session runs on**: a published-page tool, a chart connector, and diagram guidance in Figma's own skills. The gap for GE is therefore less a missing tool than **a missing page on when to draw**: nothing in the library says *a layout, proportion or comparison is drawn, not described*. That is his Score Key's *show, don't tell* with no method behind it. (2) **For the files that last, the vendor visitors are the two diagram tools**, not the chart ones. (3) **Whether to write that page is his**; the study proposes nothing.

## Software Engineer, Reliability Engineer and User Researcher

**What the seats already have.** Software Engineer: `git`, `zod`, `vitest`, `storybook` and two tool-backed directory visitors (`superpowers`, Trail of Bits). Reliability Engineer: `opentelemetry` and `postmortem-writing` (visited, preferred, the less accurate draft). User Researcher: `web-research`, `pdf-reading`, `context7` and `user-interview-synthesis` (worth jamming with). **The Software Engineer's linter and formatter gap is read in `method/agent-rules-per-language.md`**, not repeated here.

| Chair | Gap | Visitor trained on it | Address | Publisher | Form | Read |
|---|---|---|---|---|---|---|
| Software Engineer | **tRPC**, named in the chair's references, no page | **The project's own agent skills**, which its documentation page lists and which a package-manager command loads; community skills also exist | https://github.com/trpc/trpc | Vendor | instructions, loaded by a command | **opened**: live, MIT, last push 2026-12-08; the documentation page answers 200; the loading command is search only |
| Reliability Engineer | **Grafana, with Prometheus and Loki queries** | **Grafana Labs' own MCP server**, which runs queries against the datasources of an instance | https://github.com/grafana/mcp-grafana | Vendor | tool-backed | **opened**: live, Apache-2.0, last push 2026-12-08 |
| Reliability Engineer | **Sentry** (errors) | A hosted remote server with OAuth, from the vendor; the repository address answers *moved permanently* and was not followed | the vendor's documentation, not a repository | Vendor | tool-backed | **search only** |
| Reliability Engineer | **Kubernetes**, named *Critical* in the chair's references | **No Kubernetes-project server found.** Community servers by an organisation and by an individual, both live | https://github.com/containers/kubernetes-mcp-server | Community | tool-backed | **opened (metadata)**: live, Apache-2.0, last push 2026-12-08; the second live, MIT, 2026-12-07 |
| User Researcher | **Literature search and reference management** (Zotero, arXiv, OpenAlex) | **No official server found from any of them**; community servers only | https://github.com/54yyyu/zotero-mcp | Community | tool-backed | **opened (metadata)**: live, MIT, last push 2026-12-02; the rest search only |

### What the three rows show

1. **The Reliability Engineer has the most vendor servers of any chair read** (Grafana, Sentry), and **both need a running instance** to call. **Whether the estate runs Grafana or Sentry is not in this library**, so neither is a gap yet: it is a candidate that waits on a fact about the estate.
2. **The Software Engineer's one new gap, tRPC, is instructions loaded by a command**, which makes it a candidate for a read-only visit once the command is understood, but **the chair's references name it and no estate repository was found to use it** (the four local clones were not searched for it, which would settle it).
3. **The User Researcher's literature tools are community work throughout**, the same state as the Forgejo and Wekan rows of the address list: nothing from the projects themselves, so the vetting is the work.
4. **Ten of the twelve chairs are now read.** The Agile Facilitator's tools are the harness itself (`tools/mcp-and-subagents.md`), and the Agile Auditor's seat is read in `chairs/chair-tools-and-visitors.md` and waits on the Workshop (`GE-Workshop#448`), so neither gets a gap table here.

## Read against one machine

**On 2026-12-08 the candidates that waited on a fact about the estate were checked against what one estate's machine runs and its dependency lists** (a read-only listing of names; no configuration, no credential): **none of Grafana, Sentry, tRPC, Penpot or Vale is present, so they are dropped as gaps** and stay on this page only as the record of why. **The table of what that machine does run, against this library's pages, is not kept here**: this library carries nothing about an estate, so it is filed with its owner. **The method is the finding**: start a gap study from what runs, and use a chair's references to say what it should know, not what it uses.

## What this does not do

It does not add a row to the register, create a tool page or tier a skill. It does not say any of these visitors is right: a visitor's accuracy is never trusted (`method/when-to-call-a-visitor.md`). **A claim of absence, such as *no vendor skill found*, means not found in one standard search**, not that none exists. Two chairs are not tabled here (the Agile Facilitator and the Agile Auditor, for the reasons in the last section).

## What would test it

Run the Tool Discovery method on one gap, with its visitor as the lead source, and see whether the visitor's own pages answer the six questions of `tools/register.md` faster than the vendor's documentation alone.
