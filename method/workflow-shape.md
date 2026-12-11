---
type: Method
title: "The workflow shape — a written definition of how work flows, explicit policies, a limit on work in progress and four measures (Agile Facilitator)"
description: "The workflow shape — a written definition of how work flows, explicit policies, a limit on work in progress and four measures, written for the Agile Facilitator from passages of its sources, with the checks a script can run, what no script can say, and what a first trial on this library's own material found or why none was possible"
status: draft
serves: [Agile Facilitator, Product Owner]
card: none
generated: { by: agent:ge-knowledgecenter, at: 2026-12-11T18:00:00+01:00 }
sources:
  - resource: https://kanbanguides.org/english/
    title: "Kanban Guides, the Kanban Guide, passages read on 2026-12-11"
---

# The workflow shape

Audited 2026-12-11 by User Researcher against https://kanbanguides.org/english/ (**partial**: passages found by search and read, not whole documents; nothing installed).

Re-audit: 90 days — default, not measured

Written 2026-12-11 on the Composer's order to finish the chairs unattended, for the Agile Facilitator. **A proposal; the sketch in `method/work-organisation-by-chair.md` is replaced for this chair.**

## The shape

A **Definition of Workflow** is the shared, explicit account of how work flows: what an item is, its states from started to finished, **explicit policies** on how items move, and a **service level expectation** (*for instance, 85 per cent finished in eight days or less*). Four measures: **work in progress, throughput, work item age, cycle time**.

## What a script can check

| Check | Fails or warns |
|---|---|
| Each item is in a state the definition names | fails |
| Work in progress is within its limit | fails |
| An item older than the service level is flagged | warns |
| An item states when it is done | fails |

**What no script can say:** whether the states match how work really moves, and which limit helps. **A check that fails on honest work is changed or removed.**

## First trial

**This library's board, 2026-12-11:** its 34 open cards have **two states, open and closed**, no limit and no service level; **15 state when they are done**, 3 a date. **No definition of workflow exists to check against**, which is the finding.
