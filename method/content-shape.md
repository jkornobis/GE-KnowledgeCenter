---
type: Method
title: "The content shape — one term per concept, short sentences, and a message that says what happened, why and what to do (Content Designer)"
description: "The content shape — one term per concept, short sentences, and a message that says what happened, why and what to do, written for the Content Designer from passages of its sources, with the checks a script can run, what no script can say, and what a first trial on this library's own material found or why none was possible"
status: draft
serves: [Content Designer, UX Designer, Product Owner]
card: none
generated: { by: agent:ge-knowledgecenter, at: 2026-12-11T18:00:00+01:00 }
sources:
  - resource: https://insidegovuk.blog.gov.uk/2014/08/04/sentence-length-why-25-words-is-our-limit/
    title: "GOV.UK blog, why 25 words is the limit, passages read on 2026-12-11"
---

# The content shape

Audited 2026-12-11 by User Researcher against https://insidegovuk.blog.gov.uk/2014/08/04/sentence-length-why-25-words-is-our-limit/ (**partial**: passages found by search and read, not whole documents; nothing installed).

Re-audit: 90 days — default, not measured

Written 2026-12-11 on the Composer's order to finish the chairs unattended, for the Content Designer. **A proposal; the sketch in `method/work-organisation-by-chair.md` is replaced for this chair.**

## The shape

GOV.UK's rule: **a sentence longer than 25 words is broken up**, or, if it cannot be, kept in plain words. The post cites research that comprehension falls sharply as average sentence length grows. A message a reader acts on says **what happened, why, and what to do**; one term names one concept.

## What a script can check

| Check | Fails or warns |
|---|---|
| A sentence is over 25 words | warns |
| A banned or replaced term appears | fails |
| An error message lacks what to do next | fails |

**What no script can say:** tone, and whether the reader can act. **A check that fails on honest work is changed or removed.**

## First trial

**This library's 64 method pages, 2026-12-11, by a crude sentence split that leaves out tables, headings and code:** **38 per cent of 2,708 sentences are over 25 words.** The check as written would warn on more than a third of the library: either the library changes how it writes, or this limit is not its own. **He ruled it the same day:** **A sentence in a new or edited page is 25 words at most** (Composer, 2026-12-11, untraced). A longer one is broken up, or kept in plain words if it cannot be. Old pages are not rewritten for it: a page comes under the limit when someone edits it. It warns and does not block: no gate runs it.
