---
type: Method
title: "The component shape — a definition of done with tokens, states, keyboard use, documentation and tests (Design Engineer)"
description: "The component shape — a definition of done with tokens, states, keyboard use, documentation and tests, written for the Design Engineer from passages of its sources, with the checks a script can run, what no script can say, and what a first trial on this library's own material found or why none was possible"
status: draft
serves: [Design Engineer, UX Designer, Accessibility Specialist]
card: none
generated: { by: agent:ge-knowledgecenter, at: 2026-12-11T18:00:00+01:00 }
sources:
  - resource: https://carbondesignsystem.com/contributing/component-checklist/
    title: "Carbon Design System, component checklist, passages read on 2026-12-11"
  - resource: https://www.designtokens.org/tr/drafts/format/
    title: "Design Tokens Community Group, format module, passages read on 2026-12-11"
---

# The component shape

Audited 2026-12-11 by User Researcher against https://carbondesignsystem.com/contributing/component-checklist/ (**partial**: passages found by search and read, not whole documents; nothing installed).

Re-audit: 90 days — default, not measured

Written 2026-12-11 on the Composer's order to finish the chairs unattended, for the Design Engineer. **A proposal; the sketch in `method/work-organisation-by-chair.md` is replaced for this chair.**

## The shape

Carbon's checklist asks that **design specs use only the system's tokens** for colour and type, with the reason stated: reusability, maintenance, accessibility and theming. A component also has its **states**, **keyboard use**, **documentation** and **tests**; token files follow the community group's format.

## What a script can check

| Check | Fails or warns |
|---|---|
| No raw colour or type value where a token exists | fails |
| Every state has a documented example | fails |
| Each component has keyboard notes and a test | fails |
| The token file validates against the format | fails |

**What no script can say:** whether the component should exist, and whether its API will age well. **A check that fails on honest work is changed or removed.**

## First trial

**Not tried: this library has no component.** The first real component of a project is the test.
