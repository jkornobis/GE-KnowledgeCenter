---
type: Method
title: "The decision record shape — context, decision, status and consequences, what a script can check, and what a first run on a real log of 416 records found (Software Architect, Agile Auditor)"
description: "The Software Architect's shape for one decision per record, from Michael Nygard's original post and the MADR template, with the checks a script can run and a first run on one project's real log of 416 records: a check demanding the template's headings fails all of them, a check searching for words passes nearly anything, and the log's own recurring headings are the honest thing to check, present together in only a few of the latest records"
status: draft
serves: [Software Architect, Agile Auditor, Product Owner]
card: none
generated: { by: agent:ge-knowledgecenter, at: 2026-12-11T16:45:00+01:00 }
sources:
  - resource: https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
    title: "Michael Nygard, Documenting Architecture Decisions, passages read on 2026-12-11"
  - resource: https://raw.githubusercontent.com/adr/madr/main/template/adr-template.md
    title: "The MADR template, its headings read on 2026-12-11"
---

# The decision record shape

Audited 2026-12-11 by User Researcher against https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions (**partial**: passages of the post and the template's headings; arc42 and C4, named in the sketch, were only glanced at and carry nothing here).

Re-audit: 90 days — default, not measured

Written 2026-12-11 on the Composer's choice of the next chair. **A proposal.**

## The shape

**Nygard's four parts**, one decision per record, a page or two, written as to a future developer: **Context** (the forces, stated as facts, without judging), **Decision** (*we will ...*), **Status** (proposed, accepted, deprecated or superseded, with the replacement named), **Consequences** (all of them, good, bad and neutral). A reversed record is **kept and marked**, never removed.

**MADR** adds *considered options*, *decision drivers* and an optional *confirmation*: how compliance is checked, automatically or by review.

## What a script can check

| Check | Fails or warns |
|---|---|
| Each record has an identifier and a date | fails |
| Each record carries the parts **the project itself uses** | fails |
| A superseded record names its replacement, and the replacement exists | fails |
| A related record or issue named in it exists | warns |
| A decision with no stated cost or consequence | warns |

**What no script can say:** whether the context is true, whether the options were real, whether the consequences are all there.

## A first run on a real log

**One project's decision log, 416 records, searched by pattern on 2026-12-11.** This is a crude search and not a parser.

| Check tried | Result |
|---|---|
| A heading *Consequences*, as the template has it | **0 of 416**: the check fails every record |
| A word such as *consequence*, *cost* or *supersedes* anywhere | 137 of 416: passes or fails on wording, says nothing |
| A date | 414 of 416 |
| In the latest 38 records, the log's own headings: the ruling, what was set aside, what it costs, a level | level 37 · ruling 26 · set aside 12 · cost 4 · **all four 3** |

**What it shows.** **A lint that imposes a template on a log that never used it reports only that the log is not the template.** The useful check starts from **the log's own headings**, and the first thing it finds is that they are not used consistently, which is either a gap in the records or a sign that the shape is not required. **Which it is, is the project's owner's to say.** One log, one day.
