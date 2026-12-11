---
type: Method
title: "The accessibility audit shape — define the scope, explore, sample, evaluate, report, and say what the sample cannot claim (Accessibility Specialist)"
description: "The accessibility audit shape — define the scope, explore, sample, evaluate, report, and say what the sample cannot claim, written for the Accessibility Specialist from passages of its sources, with the checks a script can run, what no script can say, and what a first trial on this library's own material found or why none was possible"
status: draft
serves: [Accessibility Specialist, QA Engineer, Content Designer]
card: none
generated: { by: agent:ge-knowledgecenter, at: 2026-12-11T18:00:00+01:00 }
sources:
  - resource: https://www.w3.org/TR/wcag-em/
    title: "W3C, WCAG-EM, passages read on 2026-12-11"
---

# The accessibility audit shape

Audited 2026-12-11 by User Researcher against https://www.w3.org/TR/wcag-em/ (**partial**: passages found by search and read, not whole documents; nothing installed).

Re-audit: 90 days — default, not measured

Written 2026-12-11 on the Composer's order to finish the chairs unattended, for the Accessibility Specialist. **A proposal; the sketch in `method/work-organisation-by-chair.md` is replaced for this chair.**

## The shape

WCAG-EM's five steps: **define the scope** (the product, the conformance target, the assistive technology it must work with), **explore** (common views and essential functions), **select a sample**, **evaluate** it, **report**. **A conformance claim for a whole site cannot rest on a sample alone.**

## What a script can check

| Check | Fails or warns |
|---|---|
| The report states scope, target and baseline | fails |
| The report lists its sample | fails |
| Images carry a text alternative | fails |
| Automated rules pass | warns: **they cover a minority of the criteria** |

**What no script can say:** everything a rule cannot read: whether an alternative says what the image says, whether a keyboard order makes sense. **A check that fails on honest work is changed or removed.**

## First trial

**This library, 2026-12-11, one narrow check and not an audit:** its one Markdown image has an alternative, and its public diagram carries a title, a description and an image role. **No automated rule engine was run**: none was available in this session.
