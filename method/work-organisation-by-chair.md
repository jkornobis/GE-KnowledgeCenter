---
type: Method
title: "Organising the work of each chair — for all twelve: a shape to fill, the checks a script could run, a reference to read and a visitor to call (Product Owner, Agile Facilitator, all chairs)"
description: "A preparation, not a ruling: for each of the twelve chairs, the shape its work could be organised in, the part of that shape a script could check and the part only judgement can, reading references whose addresses answered on the day, and the visitor skills that could carry the practice, including the Product Owner's epic, story, task and subtask cut; the shapes are sketches to verify against the sources, none of which was read in full"
status: draft
serves: [Product Owner, Agile Facilitator, UX Designer, Design Engineer, Content Designer, User Researcher, QA Engineer, Accessibility Specialist, Software Engineer, Software Architect, Reliability Engineer, Agile Auditor]
card: none
generated: { by: agent:ge-knowledgecenter, at: 2026-12-11T00:20:00+01:00 }
sources:
  - resource: https://scrumguides.org/scrum-guide.html
    title: "The Scrum Guide, address checked 2026-12-11"
  - resource: https://sre.google/sre-book/postmortem-culture/
    title: "Google SRE, postmortem culture, address checked 2026-12-11"
  - resource: https://www.w3.org/TR/wcag-em/
    title: "WCAG-EM, address checked 2026-12-11"
  - resource: https://github.com/deanpeters/Product-Manager-Skills
    title: "A product manager skills repository, folder names read 2026-12-11"
---

# Organising the work of each chair

Audited 2026-12-11 by User Researcher against https://scrumguides.org/scrum-guide.html (**partial, and read this first**: every reading address below answered with the title expected, **but no source was read in full**; **the shapes and checks are sketches from general knowledge and search summaries, to be verified against their sources before a rule is made of them**; no visitor was installed, run or visited here).

Re-audit: 90 days — default, not measured

Prepared overnight on the Composer's order: *search the same notion on how to organise work for each ... best practices for each chair, with good reading references or visitors capable of using them* (Composer, 2026-12-10, untraced). **It rules nothing and tiers nothing.** It follows his question whether each chair has something like the coding chairs' linters.

## How to read a chair's block

**Shape** is what the work is poured into. **A script can check** is the lintable part: structure present or missing. **Judgement** is what no script can say. A lint that passes says the shape is filled, **never that the work is good**.

## Product Owner

**Written properly since, 2026-12-11:** `method/scope-cut.md` replaces this block's sketch, from passages of its sources.

- **Shape:** *epic* (an outcome, with the measure that would show it) → *story* (who, wants what, why; with acceptance criteria) → *task* (one piece of work a story needs) → *subtask* (a step one person finishes in a sitting). A **Definition of Done** applies to every item; acceptance criteria to one story. Split a story **vertically**, so each part is usable alone.
- **A script can check:** each story has a user, a want, a reason and at least one acceptance criterion; each task points to a story and each story to an epic; no epic without a measure; no story left unsplit above an agreed size.
- **Judgement:** whether the cut delivers value, and what comes first (`method/ranking.md`).
- **Read:** [Scrum Guide](https://scrumguides.org/scrum-guide.html) · [User stories, Mountain Goat](https://www.mountaingoatsoftware.com/agile/user-stories) · Bill Wake's INVEST (`xp123.com`, refused a script fetch) · Jeff Patton's story mapping (blocked a script fetch).
- **Visitors:** `epic-breakdown-advisor` and `user-story-splitting` in [deanpeters/Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) (licence not asserted); `write-spec` in [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins).

## Agile Facilitator

**Written properly since, 2026-12-11:** `method/workflow-shape.md` replaces this block's sketch, from passages of its sources.

- **Shape:** a **definition of workflow** (states, what lets an item move, limit on work in progress), one close-out format, a retrospective with one action.
- **A script can check:** no item in a state that does not exist; work-in-progress limit not exceeded; each retrospective has an owner and an action; the turn's ending (`protocols/endings.md`).
- **Judgement:** whether the right thing is being limited.
- **Read:** [Kanban Guides](https://kanbanguides.org/) · [Retromat](https://retromat.org/en/).
- **Visitors:** `sprint-planning` and `standup` in knowledge-work-plugins.

## Agile Auditor

**Written properly since, 2026-12-11:** `method/review-shape.md` replaces this block's sketch, from passages of its sources.

- **Shape:** a **premortem** before (*it failed: why?*), a **blameless review** after, and a catalogue of patterns with one action each.
- **A script can check:** a ruling carries its trace; a finding has a count and an action; a review names contributing causes and no person.
- **Judgement:** whether a pattern is real.
- **Read:** [Premortem, HBR](https://hbr.org/2007/09/performing-a-project-premortem) · [Blameless postmortem, PagerDuty](https://postmortems.pagerduty.com/culture/blameless/).
- **Visitors:** none found for pattern detection (`chairs/tool-gaps.md`).

## UX Designer

**Written properly since, 2026-12-11:** `method/design-brief-shape.md` replaces this block's sketch, from passages of its sources.

- **Shape:** the **double diamond** (discover, define, develop, deliver), a problem statement before a solution, a journey map, a heuristic pass.
- **A script can check:** a design brief has a problem, a user and a success measure before options; options are numbered with their difference.
- **Judgement:** everything visual, which is the Composer's.
- **Read:** [Design Council](https://www.designcouncil.org.uk/our-resources/framework-for-innovation/) · [Ten usability heuristics, NN/g](https://www.nngroup.com/articles/ten-usability-heuristics/) · [Journey mapping, NN/g](https://www.nngroup.com/articles/journey-mapping-101/).
- **Visitors:** [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) (folders for research, strategy, interaction and critique); `design-critique` in knowledge-work-plugins.

## Design Engineer

**Written properly since, 2026-12-11:** `method/component-shape.md` replaces this block's sketch, from passages of its sources.

- **Shape:** a **component definition of done**: anatomy, states, tokens only, keyboard use, documentation, tests; tokens in the community-group format.
- **A script can check:** no raw colour or size where a token exists; each state has a story; the token file validates.
- **Judgement:** whether a new component should exist.
- **Read:** [Carbon component checklist](https://carbondesignsystem.com/contributing/component-checklist/) · [Design Tokens Format Module](https://www.designtokens.org/tr/drafts/format/).
- **Visitors:** `design-system` and `design-handoff` in knowledge-work-plugins.

## Content Designer

**Written properly since, 2026-12-11:** `method/content-shape.md` replaces this block's sketch, from passages of its sources.

- **Shape:** a style guide with a terminology list; for a message, *what happened, why, what to do*.
- **A script can check:** banned and preferred words, sentence length, one term per concept (a prose linter).
- **Judgement:** tone, and whether it helps the reader.
- **Read:** [Writing for GOV.UK](https://www.gov.uk/guidance/content-design/writing-for-gov-uk) · [GOV.UK A to Z](https://www.gov.uk/guidance/style-guide/a-to-z) · [Vale, a prose linter](https://vale.sh/).
- **Visitors:** `ux-copy` (visited, worth jamming with); Vale's agent tools (`chairs/tool-gaps.md`).

## User Researcher

**Written properly since, 2026-12-11:** `method/research-shape.md` replaces this block's sketch, from passages of its sources.

- **Shape:** a **research plan** (question, participants, method, when, what changes), then *observation → finding → recommendation*, each finding linked to its evidence.
- **A script can check:** a plan has a question and a decision it serves; no finding without a source.
- **Judgement:** whether the sample supports the claim.
- **Read:** [Plan a round of research, GOV.UK](https://www.gov.uk/service-manual/user-research/plan-round-of-user-research) · [Analysis and synthesis, Defra](https://digital.defra.gov.uk/user-research/analysis-and-synthesis).
- **Visitors:** `user-interview-synthesis` (visited, worth jamming with); `user-research` and `research-synthesis` in knowledge-work-plugins.

## QA Engineer

**Written properly since, 2026-12-11:** `method/test-shape.md` replaces this block's sketch, from passages of its sources.

- **Shape:** a **test strategy** (what is tested at which level, and what is not), many small tests and few end-to-end, **exploratory charters** (*explore X with Y to find Z*).
- **A script can check:** each story's acceptance criteria has a test; no test skipped without a reason; the level mix.
- **Judgement:** which risk is worth testing.
- **Read:** [Practical test pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) · [Heuristic Test Strategy Model](https://www.satisfice.com/download/heuristic-test-strategy-model).
- **Visitors:** `testing-strategy` in knowledge-work-plugins; `tdd` (`chairs/skill-directory.md`).

## Accessibility Specialist

**Written properly since, 2026-12-11:** `method/accessibility-audit-shape.md` replaces this block's sketch, from passages of its sources.

- **Shape:** **WCAG-EM**: scope, explore, sample, evaluate, report.
- **A script can check:** the automatable rules (ACT, axe-core), **a minority of the criteria**; that a report states its scope and sample.
- **Judgement:** everything a screen-reader user meets that a rule cannot read.
- **Read:** [WCAG-EM](https://www.w3.org/TR/wcag-em/) · [ACT Rules](https://www.w3.org/WAI/standards-guidelines/act/rules/) · [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/).
- **Visitors:** Deque's server (`chairs/tool-visitor-address-list.md`); `accessibility-review` (visited, not needed).

## Software Engineer

- **Shape and checks:** `method/code-architecture.md` and `method/agent-rules-per-language.md` hold them: rule, then the command that enforces it.
- **Read:** [Code review guide, Google](https://google.github.io/eng-practices/review/) · [The Twelve-Factor App](https://12factor.net/).
- **Visitors:** `codebase-design` and `tdd` (visited, Critical).

## Software Architect

**Written properly since, 2026-12-11:** `method/decision-record-shape.md` replaces the decision-record part of this sketch.

- **Shape:** an **arc42** outline for the system, **C4** diagrams for views, one **decision record** per decision, a few quality scenarios.
- **A script can check:** a decision record has context, decision and consequences; a quality goal has a scenario with a measure; dependency rules between layers.
- **Judgement:** which quality matters most.
- **Read:** [arc42](https://arc42.org/overview) · [C4 model](https://c4model.com/) · [MADR](https://adr.github.io/madr/).
- **Visitors:** `architecture` and `system-design` in knowledge-work-plugins; `architecture-patterns` in [wshobson/agents](https://github.com/wshobson/agents).

## Reliability Engineer

**Written properly since, 2026-12-11:** `method/reliability-shape.md` replaces this block's sketch, from passages of its sources.

- **Shape:** an **objective** per service with an **error budget** and what happens when it is spent; a runbook per alert; a blameless postmortem.
- **A script can check:** each alert links a runbook; each objective has a window and a number; a postmortem has causes and actions with owners.
- **Judgement:** which objective the users feel.
- **Read:** [Postmortem culture](https://sre.google/sre-book/postmortem-culture/) · [Error budget policy](https://sre.google/workbook/error-budget-policy/).
- **Visitors:** `postmortem-writing` (visited) and `incident-runbook-templates` in wshobson/agents; `incident-response` in knowledge-work-plugins.

## What this suggests, and what would test it

1. **A shape has a lintable half in every chair**; the most ready are the Product Owner's (parent links and required fields), the Software Architect's (decision records) and the Reliability Engineer's (alert to runbook).
2. **No chair needs a linter before it has a shape it uses.** The Product Owner's cut is the one to try first: write one real epic in the shape, then write the checks, and see which one fails on honest work. **A check that fails on good work is removed.**
3. **Not done:** no source read in full, no visitor visited, no repository's skill content read here.
