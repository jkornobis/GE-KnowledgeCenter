---
type: Method
title: "The reliability shape — an objective with its error budget, a playbook for each alert, a blameless postmortem on stated triggers, and what a script can check of each (Reliability Engineer, Software Architect, Agile Auditor)"
description: "The Reliability Engineer's shape from Google's SRE book and workbook: a measured indicator and its objective, an error budget with a policy for when it is spent, an actionable page with a playbook, a blameless postmortem whose triggers are decided before the incident, with a table of what a script can check against what only judgement can, and no trial run because this library runs no service"
status: draft
serves: [Reliability Engineer, Software Architect, Agile Auditor, Software Engineer]
card: none
generated: { by: agent:ge-knowledgecenter, at: 2026-12-11T16:10:00+01:00 }
sources:
  - resource: https://sre.google/sre-book/service-level-objectives/
    title: "Google SRE book, service level objectives, passages read on 2026-12-11"
  - resource: https://sre.google/workbook/error-budget-policy/
    title: "Google SRE workbook, example error budget policy, passages read on 2026-12-11"
  - resource: https://sre.google/sre-book/monitoring-distributed-systems/
    title: "Google SRE book, monitoring distributed systems, passages read on 2026-12-11"
  - resource: https://sre.google/sre-book/postmortem-culture/
    title: "Google SRE book, postmortem culture, passages read on 2026-12-11"
  - resource: https://sre.google/workbook/on-call/
    title: "Google SRE workbook, on-call, passages searched on 2026-12-11"
---

# The reliability shape

Audited 2026-12-11 by User Researcher against https://sre.google/sre-book/service-level-objectives/ (**partial**: passages of five Google pages found by search and read, not every page whole; one company's practice, written for services far larger than a home or small-team estate; **nothing was run**).

Re-audit: 90 days — default, not measured

Written 2026-12-11 on the Composer's order to do the next chair properly. **A proposal**; the shape in `method/work-organisation-by-chair.md` was a sketch and this replaces it.

## The shape, in four pieces

1. **Indicator and objective.** An *SLI* is a measured quantity of the service level; an *SLO* is a target value or range for it. The book advises **as few objectives as possible**, kept simple, and says 100 per cent is neither realistic nor desirable.
2. **Error budget and its policy.** The budget is one minus the objective (a 99.9 per cent objective leaves 0.1 per cent). The example policy: at or above the objective, releases proceed; **budget exceeded over the last four weeks, changes stop except the most urgent fixes and security**; one incident using more than 20 per cent of it requires a postmortem with a top-priority action.
3. **Alerts and playbooks.** **Every page should be actionable and need intelligence**; a page that only needs a robotic response should not be a page. The books say each alert should have a playbook entry: severity, impact, how to debug, what mitigates.
4. **Postmortem.** A written record of the incident, its impact, what was done, root causes and **follow-up actions**; **blameless**; its **triggers decided before** an incident (for instance user-visible degradation past a threshold, any data loss, a manual intervention, a slow resolution, or a monitoring failure); reviewed, since *an unreviewed postmortem might as well never have existed*.

## What a script can check

| Check | Fails or warns |
|---|---|
| Each objective names an indicator, a number and a window | fails |
| An error budget policy says what happens when it is spent | fails |
| Each alert links a playbook that exists | fails |
| A playbook has severity, impact and a mitigation | fails |
| A postmortem has impact, root causes and at least one action with an owner | fails |
| A postmortem names no person as the cause | warns: **a script finds names, not blame** |
| An action from a postmortem still open past its date | warns |
| A playbook not touched since its alert changed | warns |

**What no script can say:** whether the indicator measures what a user feels, whether the objective is right, whether a page was worth waking someone, and whether the root cause is deep enough.

## For a small estate

**The sources assume teams and pagers.** The smallest honest version is one objective for the one thing that must work, a playbook for each alert that exists, and a postmortem when something breaks that the owner noticed. **This reduction is the Library's reading, not the sources'.**

## A voice from practice: *Python for DevOps*

The Composer gave this book on 2026-12-12 (Gift, Behrman, Deza and Gheorghiu, O'Reilly, 2020; all rights reserved, so the copy is not kept). Passages of two chapters were read: chapter 7 on monitoring and logging, and the opening of chapter 8 on pytest. The notes are in the library's own words, with the book's page numbers. They quote nothing.

- **Do not rely on people to deploy** (pp. 163–164). The book calls manual changes in a crisis the first antipattern. It says building, testing and deploying must be fully automated, and that setting up continuous integration and delivery has the largest first effect.
- **Log centrally and by level** (pp. 164–165). Send exceptions to one place. Keep debug output in the code behind a log level, instead of print statements, so it can be switched on in production.
- **Design for the failure.** Ask what removes the manual work when a service goes down (p. 166). The book's example is a service built to keep running with a full disk, not to prevent the full disk.
- **Build or buy.** Ask whether the thing is a core competency of the business (p. 166). The book argues that running one's own mail server is a poor use of effort for a company that sells something else.
- **A pipeline is full of checks** (p. 193). A download that fails should fail the build step. The chapter then teaches pytest, with a plug-in that tests a server's real state.

**Against this library.** The first rule matches a Workshop finding. A site had not built for three months, because no gate built it. **A check that nobody runs enforces nothing.**

## Not tried

**No trial was run**: this library runs no service, and it carries nothing about any estate's. The test: take one existing alert, write its playbook in the shape, and see which check fails on honest work.
