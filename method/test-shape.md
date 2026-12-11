---
type: Method
title: "The test shape — tests at different levels, more of the cheap ones, and a trace from each acceptance criterion (QA Engineer)"
description: "The test shape — tests at different levels, more of the cheap ones, and a trace from each acceptance criterion, written for the QA Engineer from passages of its sources, with the checks a script can run, what no script can say, and what a first trial on this library's own material found or why none was possible"
status: draft
serves: [QA Engineer, Software Engineer]
card: none
generated: { by: agent:ge-knowledgecenter, at: 2026-12-11T18:00:00+01:00 }
sources:
  - resource: https://martinfowler.com/articles/practical-test-pyramid.html
    title: "Fowler's site, The Practical Test Pyramid, passages read on 2026-12-11"
---

# The test shape

Audited 2026-12-11 by User Researcher against https://martinfowler.com/articles/practical-test-pyramid.html (**partial**: passages found by search and read, not whole documents; nothing installed).

Re-audit: 90 days — default, not measured

Written 2026-12-11 on the Composer's order to finish the chairs unattended, for the QA Engineer. **A proposal; the sketch in `method/work-organisation-by-chair.md` is replaced for this chair.**

## The shape

1. **Write tests at different levels of granularity**, and **fewer the higher the level**.
2. **Avoid duplicating** at a higher level what a lower test already proves.
3. **Each acceptance criterion of a story has a test** that would fail without it (`method/scope-cut.md`).
4. Exploratory sessions with a written charter are named in the sketch and **were not read**: the session-based testing article's page gave only its introduction.

## What a script can check

| Check | Fails or warns |
|---|---|
| Each acceptance criterion names its test | fails |
| A script or module has a test file | fails |
| A skipped test states why | fails |
| More end-to-end tests than unit tests | warns |

**What no script can say:** which risk is worth a test, and whether a passing test proves anything. **A check that fails on honest work is changed or removed.**

## First trial

**This library, 2026-12-11:** its root holds **23 scripts and no test file**. The second check fails on all of them; the gap is recorded for one of them as `GE-KnowledgeCenter#364`.
