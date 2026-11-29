---
type: Chair Reference
title: "The skill directory — per chair, the skill agents worth knowing, with address, version, the Composer's tier and the jam result, every one unvisited"
description: "The directory at the door of the building: nineteen skill agents across all twelve chairs, each with its address, the repository head on 2026-11-29 as a pinned version, the tier the Composer gave on 2026-11-20, a caution where the skill runs code, and a jam result that reads unvisited until a visit has been scored by him on his two scores; seeded from chairs/skills-candidates.md and updated only from a jam result the Workshop hands over as a proposal — no skill was installed or run, and a reputation is not a result"
status: draft
card: none
serves_all: true
generated: { by: agent:ge-knowledgecenter, at: 2026-11-29T15:30:00+01:00 }
sources:
  - resource: https://raw.githubusercontent.com/jkornobis/GE-KnowledgeCenter/main/chairs/skills-candidates.md
    title: "The 2026-11-20 ratings this directory is seeded from, whose reading and audit notes it does not repeat"
  - resource: https://github.com/anthropics/skills
    title: "anthropics/skills — repository head read through the GitHub API on 2026-11-29"
---

# The skill directory

Written 2026-11-29 for `GE-KnowledgeCenter#272`, the second page of a pair with `method/the-building.md`: the building's
directory at the door. **A skill is listed here to be called, and it is called only after a jam has scored it.** The Workshop's
`GE-Workshop#397` reads this page to choose a visitor and hands each result back as a proposal; the Library writes the result
in after the Composer has scored it.

## How to read a row

- **Address** is where the skill lives. **Version** is the repository's head commit on **2026-11-29**, read through the GitHub
  API. **It is not the commit read on 2026-11-20**: the audit of that day recorded no commit, so the first visit pins the
  version again and the cell is replaced then.
- **Tier** is the Composer's, given one row at a time on 2026-11-20 (`chairs/skills-candidates.md`); an instance records it and
  never assigns it.
- **Caution** is what the 2026-11-20 audit saw where a skill runs code or reaches out. It is a reading of one file, not a clean
  bill; a blank cell means nothing was seen in the file read, not that nothing is there.
- **Jam result** reads **unvisited** for every row today. A visit is the A/B run of `GE-Workshop#397`: the same task with and
  without the skill, with the task, the Library commit, the skill version and the transcripts pinned, scored blind by him on
  *could act* and *acts as he wants*.

## The directory

| Chair | Skill | Address | Version (head, 2026-11-29) | Tier | Caution | Jam result |
|---|---|---|---|---|---|---|
| UX Designer | `frontend-design` | anthropics/skills, `skills/frontend-design` | `e4bb5d960d` | Critical | | unvisited |
| Design Engineer | `web-artifacts-builder` | anthropics/skills, `skills/web-artifacts-builder` | `e4bb5d960d` | Emerging | | unvisited |
| QA Engineer | `webapp-testing` | anthropics/skills, `skills/webapp-testing` | `e4bb5d960d` | Critical | | unvisited |
| QA Engineer | `playwright-skill` | lackeyjb/playwright-skill | `dd47a6a023` | Critical | | unvisited |
| Software Engineer | `superpowers` | obra/superpowers | `22f0b463e7` | Important | | unvisited |
| Software Engineer | Trail of Bits security skills | trailofbits/skills | `149d7b21f4` | Important | | unvisited |
| Software Architect | `mcp-builder` | anthropics/skills, `skills/mcp-builder` | `e4bb5d960d` | Important | | unvisited |
| Software Architect | `adr-skill` | skillrecordings/adr-skill, `skills/adr-skill` | `2fc2269f83` | Critical | Three Node scripts, not read; no license visible; installs through npm | unvisited |
| Software Architect | `architecture-decision-records` | wshobson/agents, `plugins/documentation-generation/skills/architecture-decision-records` | `c96b5f6552` | Important | | unvisited |
| Software Architect | `documentation-and-adrs` | addyosmani/agent-skills, `skills/documentation-and-adrs` | `e997ac5b9a` | Important | | unvisited |
| Content Designer | `internal-comms` | anthropics/skills, `skills/internal-comms` | `e4bb5d960d` | Emerging | | unvisited |
| Content Designer | `brand-guidelines` | anthropics/skills, `skills/brand-guidelines` | `e4bb5d960d` | Critical | | unvisited |
| Agile Auditor, Agile Facilitator | `skill-creator` | anthropics/skills, `skills/skill-creator` | `e4bb5d960d` | Important | | unvisited |
| Product Owner, Software Architect | `get-shit-done` | gsd-build/get-shit-done | `bdcaab2c75` | Critical | | unvisited |
| Accessibility Specialist | `accessibility-review` | anthropics/knowledge-work-plugins, `design/skills/accessibility-review` | `5e504ae114` | Critical | | unvisited |
| Accessibility Specialist | `a11y-audit` | alirezarezvani/claude-skills, `engineering-team/a11y-audit/skills/a11y-audit` | `d3cc4c6202` | Critical | Bundles Python scripts, not read; its fix option edits project source files | unvisited |
| Accessibility Specialist | AccessLint skills | AccessLint/skills | `d460dabd4d` | Important | Runs unpinned npm packages, can launch Chrome and attach to a signed-in session, optional hosted service that stores findings | unvisited |
| Reliability Engineer | `postmortem-writing` | wshobson/agents, `plugins/incident-response/skills/postmortem-writing` | `c96b5f6552` | Important | | unvisited |
| User Researcher | `user-interview-synthesis` | mohitagw15856/pm-claude-skills, `skills/user-interview-synthesis` | `90ec080d4e` | Emerging | | unvisited |

**All twelve chairs have at least one row**; the Agile Facilitator and the Agile Auditor share one, and several skills
serve two chairs. **Nineteen rows, nineteen unvisited.** The tiers say how much the Composer wants a chair to know a skill, not
how well it works.

## How a row changes

**Only a scored visit changes a jam result**, and a result comes with the visit's pinned record: the task file, the Library
commit, the skill version, the transcripts, and the two scores as he gave them. The Workshop hands a result back as a
proposal on `GE-Workshop#397`; the Library writes it here and in the jam list after he has scored. **A skill that scores worse
than the Library alone is recorded the same way**: the directory holds findings, not endorsements, and a *worse* is a finding.

**Adding a row is the Composer's.** A new skill enters as *unvisited* with a tier he gives; an instance that finds one proposes
it with the address and the version it read, and does not tier it.

## What this page does not do

**It installs nothing, runs nothing and recommends nothing.** A skill can run code; Anthropic's own guidance is to install only
from trusted sources and to read a skill's files first (`method/skill-authoring-lessons.md`), and the cautions above are the
little the audit saw. **It does not say a Critical skill works**: *Critical* is the Composer's weight on knowing it. **It does
not carry the jam list's fourteen items**, which are methods to test and not skill agents to call (`chairs/jam-list.md`).

## What would test it

The first visit: the Workshop picks one row, runs the A/B of `#397`, and the row's version and result are replaced by what that
run pinned. Until then the directory is a list of addresses, and it says so in every last cell.
