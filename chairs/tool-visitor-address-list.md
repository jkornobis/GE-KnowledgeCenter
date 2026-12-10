---
type: Method
title: "The address list — for each tool the library pages, which visitor to call and where it lives (User Researcher, Product Owner, Agile Facilitator)"
description: "A list keyed by tool, not by chair: for the tools the library already pages, the skill or server trained on that tool, its address, who publishes it, its form and what was read at the address; written to hold only what GE needs to call a visitor and nothing of how the tool works, since the visitor holds that; with the finding that eight of the eighteen rows have a vendor-published agent surface, that the Jira one carries sixteen skills, and that the rest are community work to be read before use"
status: draft
card: none
serves: [User Researcher, Product Owner, Agile Facilitator, Software Architect]
generated: { by: agent:ge-knowledgecenter, at: 2026-12-08T10:10:00+01:00 }
sources:
  - resource: https://github.com/atlassian/atlassian-mcp-server
    title: "Atlassian's repository for its Rovo MCP server, with a skills folder, read through the GitHub API on 2026-12-08"
  - resource: https://github.com/figma/mcp-server-guide
    title: "Figma's repository of agent skills for its MCP server, read through the GitHub API on 2026-12-08"
  - resource: https://github.com/microsoft/playwright-cli
    title: "Playwright's command line with a skill, read through the GitHub API on 2026-12-08"
  - resource: https://github.com/i18next/i18next-cli
    title: "i18next's command line with a skill, read through the GitHub API on 2026-12-08"
---

# The address list

Audited 2026-12-08 by User Researcher against https://github.com/atlassian/atlassian-mcp-server (**partial**: nineteen repositories and one documentation address were opened through the GitHub API or a status call, their existence, owner type, licence, last push and folder names read; **every claim not marked opened rests on a web search result that was not opened, and says so in its last column**; no skill was installed, run or read for its content).

Re-audit: 30 days — measured, the skills ecosystem moved faster than this library's other pages (a repository archived in September, Playwright's own pages restructured in the autumn)

Written 2026-12-08 and completed the same day on the Composer's order, in his words: *"Jam with visitor, and write only the musical theory needed to GE works with them"* (Composer, 2026-12-08, untraced). **So this page is an address book and not a manual.** It says which visitor to call for a tool and where it lives; how the tool works is the visitor's to hold, and `chairs/skill-directory.md` is where a visit's result goes.

## How to read a row

- **Publisher.** *Vendor* means the organisation behind the tool owns the repository (read from the repository's owner for the four opened rows; from search results for the rest). *Community* means anyone else. **A vendor row is still unvetted instructions**: nothing here says a visitor is correct or safe (`method/when-to-call-a-visitor.md`).
- **Form** is the directory's: *instructions only*, *bundles scripts*, or *tool-backed* (a server or program that must run). Only the first can be visited in the read-only box as it stands.
- **Read** says what was seen: **opened** (the repository's metadata and folder listing, 2026-12-08) or **search only** (a result's summary, the address not opened).

## The list

| Tool (library page) | Chair | Visitor to call | Address | Publisher | Form | Read |
|---|---|---|---|---|---|---|
| Jira (`tools/jira.md`) | Product Owner | Atlassian Rovo MCP server, with **sixteen skill folders** (among them `triage-issue`, `spec-to-backlog`, `generate-status-report`, `jira-sprint-dashboard`, `capture-tasks-from-meeting-notes`) | https://github.com/atlassian/atlassian-mcp-server | Vendor | tool-backed, hosted server with skills | **opened**: live, Apache-2.0, last push 2026-12-01; `triage-issue` **visited 2026-12-10 and lost** to the family alone (`chairs/skill-directory.md`) |
| Figma (`tools/figma-*.md`) | UX Designer | Figma's skills for its MCP server, **eighteen folders** (`figma-use`, `figma-generate-design`, `figma-code-connect`, `figma-generate-library` and more) | https://github.com/figma/mcp-server-guide | Vendor | instructions for a tool-backed server | **opened**: live, no licence shown, last push 2026-12-03 |
| Playwright (`tools/playwright.md`) | QA Engineer | Playwright CLI with its skill; the MCP server is the older route | https://github.com/microsoft/playwright-cli | Vendor | tool-backed (a program that must run) | **opened**: live, Apache-2.0, last push 2026-12-07 |
| i18next (`tools/i18next.md`) | Content Designer | `i18next-localization`, in the project's own CLI repository | https://github.com/i18next/i18next-cli | Vendor | bundles a CLI | **opened**: live, MIT, last push 2026-12-08 |
| axe-core (`tools/axe-core.md`) | Accessibility Specialist | Deque's axe MCP Server and a Claude Code plugin named axe Accessibility; a free tier exists | https://github.com/dequelabs/axe-mcp-server-public | Vendor of axe-core | tool-backed | **opened (metadata only)**: live, licence not asserted, last push 2026-12-03 |
| Storybook (`tools/storybook.md`) | Design Engineer | The `@storybook/addon-mcp` addon, served inside the dev server | Storybook's documentation, AI section; **its former repository `storybookjs/mcp` is archived (2026-09-07)**, so the live home is not settled here | Vendor | tool-backed | **opened (the old repository)**; the addon is search only |
| Forgejo (`tools/forgejo.md`) | Software Engineer | **No vendor visitor found.** Community servers: `raohwork/forgejo-mcp` (last push 2025-10-28), `goern/forgejo-mcp` (last push 2026-12-08) | https://github.com/goern/forgejo-mcp | Community | tool-backed | **opened (metadata)** for both |
| Wekan (`tools/wekan.md`) | Product Owner | **No vendor visitor found.** Community: an MCP server listed on mcp.so, an n8n workflow, a ClawHub skill whose own audit warns it can create, move and archive on a live board | the directory listings, not a repository | Community | tool-backed | search only |
| OpenTelemetry (`tools/opentelemetry.md`) | Reliability Engineer | **No project visitor found.** Honeycomb's agent skills cover migrating to OpenTelemetry; a registry skill exists for watching coding agents through it | https://github.com/honeycombio/agent-skills | A vendor of a product that uses OpenTelemetry | instructions | **opened (metadata)**: live, MIT, last push 2026-12-04 |
| Vitest (`tools/vitest.md`) | Software Engineer | **No project visitor found.** A skill by one maintainer's own repository, generated from the project's docs | https://github.com/antfu/skills | Community (an individual) | instructions | **opened (metadata)**: live, MIT, last push 2026-12-04 |
| Style Dictionary and Tokens Studio (`tools/style-dictionary.md`, `tools/tokens-studio.md`) | Design Engineer | **No vendor visitor found.** Community: a Style Dictionary skill, a token-build skill, an MCP server for Tokens Studio files and a bridge plugin | https://github.com/dylantarre/design-system-skills | Community | instructions and tool-backed | **opened (metadata)** for the first: last push 2025-12-30 |
| Sigstore cosign (`tools/sigstore-cosign.md`) | Software Architect | **No project visitor found.** Chainguard signs the skills it publishes with Sigstore and documents how to verify one; community cosign skills exist | Chainguard's documentation, *Verifying skills* | Community and a vendor of a related product | instructions | search only |
| Context7 (`tools/context7.md`) | User Researcher | **The server itself advertises a skills-serving extension**; what it returns is not determined (`tools/context7.md`, re-audit of 2026-12-08) | https://mcp.context7.com/mcp | Vendor | tool-backed | **called** (handshake only) |
| Git (`tools/git.md`) | Software Engineer | The MCP project's `git` server for local operations; GitHub's own server is for the platform and not for git | https://github.com/modelcontextprotocol/servers | The MCP project | tool-backed | **opened (metadata and folder names)**: live, last push 2026-12-08, a `git` folder present; no skill for git found |
| Zod (`tools/zod.md`) | Software Engineer | **No project skill found.** Zod hosts a documentation file written for models; many community skills wrap it | https://zod.dev/llms.txt | Vendor (a docs file, not a skill) and community | none | **opened (status only)**: answers 200; the community skills are search only |
| PDF reading (`tools/pdf-reading.md`) | User Researcher | The `pdf` skill: a `SKILL.md`, `FORMS.md`, `REFERENCE.md`, a licence file and a `scripts` folder | https://github.com/anthropics/skills | Vendor (the model's own maker) | bundles scripts | **opened**: live, last push 2026-12-04; **one search result says these document skills are not available in Claude Code and another that the licence is source-available; neither was checked** |
| Web research (`tools/web-research.md`) | User Researcher | Search servers from four vendors: Brave (runs locally, needs a key), Exa (a keyless tier is claimed), Tavily, Firecrawl (a keyless tier is claimed) | https://github.com/brave/brave-search-mcp-server | Vendor, each | tool-backed | **opened (metadata)** for Brave, Exa, Tavily and Firecrawl: all live, MIT, last pushes between 2026-11-18 and 2026-12-08; the keyless claims are search only |
| Amazon Quick (`tools/amazon-quick.md`) | User Researcher, Product Owner | **No visitor for Quick itself found.** Quick takes MCP servers as actions (Atlassian's among them) and has skills in its desktop app | the vendor's documentation, search only | Vendor | host | search only |

**Not on the list:** Claude Desktop and Cowork, which are hosts that load skills and not tools a visitor is trained on; the MCP and subagents page, whose visitor, `mcp-builder`, is already a row of `chairs/skill-directory.md`; and the Figma pages beyond the first, which share its row. An empty row is not a finding that no visitor exists.

## What the list shows

1. **Eight of the eighteen rows have a vendor-published agent surface**: Jira, Figma, Playwright, i18next, axe-core, PDF reading, web research and, its home unsettled, Storybook. **Seven have none**: Forgejo, Wekan, OpenTelemetry, Vitest, the token tools, cosign and Zod, whose project offers a documentation file for models and no skill. The other three are a reference server (git), a server that advertises skills (Context7) and a host with no visitor of its own (Amazon Quick). **The Jira one is the largest read: sixteen skill folders**, which answers the question that started this list: yes, Atlassian publishes skills for its own server, in the same repository.
2. **Where no vendor publishes, the visitors are one person's repository or a directory listing.** Forgejo, Wekan, Vitest, the token tools and cosign are in that state. **A directory listing is not a repository**: one listing in this search pointed at a skill whose own scanner warned about writes on a live system.
3. **A tool-backed visitor cannot be visited in the read-only box.** Nine of the eighteen rows are tool-backed outright (Jira, Playwright, axe-core, Storybook, Forgejo, Wekan, Context7, git and web research), so the code-running box that `GE-Workshop#440` asks for decides how many of these can be measured at all.
4. **Two rows move quickly.** Storybook's repository was archived in September; Playwright now points agents to the command line before its server. Hence the 30-day clock.

## What this page does not do

It does not install, recommend or tier anything: tiers are the Composer's, and a row enters the skill directory only when he gives it one. **It does not say a visitor is right**: his standing ruling is that a visitor's accuracy is never trusted (`method/when-to-call-a-visitor.md`). It does not describe any tool, which is the point of the page.

## What would test it

Pick one row, call its visitor for one real task on a chair that has no method for it, and read the result with an independent fact read; **the Jira row is the best first case**, since the chair has tool pages for Jira and Wekan and no visit yet.
