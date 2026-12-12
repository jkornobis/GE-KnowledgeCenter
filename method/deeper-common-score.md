---
type: Method
title: "The deeper common score — a chair's best practice, with its technical detail removed, applies to every other chair (Agile Facilitator, all chairs)"
description: "The Composer's conviction, stated on 2026-12-12 as the deeper level of the common score he built at the start: remove the technical specifics from one chair's best practice and it applies to every other chair; his three examples (clean algorithm rules on planning and task handling, on naming design components and frames, and on drawing data as a progression of well-named graphs), five readings made the same day from books and the Library's own pages with the one that already holds as a rule, and a way to test it"
status: draft
serves: [Agile Facilitator, Agile Auditor, Software Engineer, Product Owner, UX Designer, Content Designer, User Researcher]
card: none
generated: { by: agent:ge-knowledgecenter, at: 2026-12-12T12:00:00+01:00 }
sources:
  - resource: https://raw.githubusercontent.com/jkornobis/GE-KnowledgeCenter/main/method/common_score_matrix.md
    title: "The Common Score, the matrix this page goes one level below"
---

# The deeper common score

Audited 2026-12-12 by User Researcher against https://raw.githubusercontent.com/jkornobis/GE-KnowledgeCenter/main/method/common_score_matrix.md (**partial**: the readings come from passages of books given that day and from this library's pages, read once). They are readings, not tests.

Re-audit: 90 days — default, not measured

Written 2026-12-12 on the Composer's words. **The conviction is his; the readings are the Library's.**

## His statement

> *"I'm sure of one thing, chair best practices, if any technical specificity is removed, can be apply on every other chair. It's the deeper level of common score I elaborate at the beginning of GE. Rule of clean algorithmic can apply on planning and tasks managing; can apply on how you name your design component and frame; can apply on how represent Data and make it instantly understood by build a natural progression of well named graph."* (Composer, 2026-12-12, untraced)

**The common score** (`method/common_score_matrix.md`) maps what the chairs share, act by act. This is **one level below it**: a practice carried by one chair is a pattern, and the pattern outlives the tool it was written in.

## Readings made the same day

| A rule from one chair | With the technical detail removed | Where it applies | Status |
|---|---|---|---|
| Three strikes and refactor: remove duplication at the third copy, not before | Act on the third recurrence | The Agile Auditor fires on the third recurrence (`method/agile_auditor_catalog.md`) | **Already a rule here** |
| Preconditions and postconditions split the blame | What must be true before, and what must be true after | A card's *ready* and its *done when*; a story's criteria (`method/scope-cut.md`) | A reading |
| Interface apart from implementation | What a reader must know to use it, apart from how it is made | A page's description against its body; a visitor's address against its files | A reading |
| Test behaviour, not implementation | Judge the result by what the person can then do | The Composer's two scores, *could act* and *acts as he wants* | **Already a rule here** |
| Good tests are isolated, specific and fast | Independent, one reason to fail, quick to run | Cards of one deliverable each (the atomic rule); small stories | A reading |

**Two of five already hold as rules.** The other three are readings and may be wrong.

## His three examples

1. **Clean algorithm rules on planning and task handling.** A small step that is checked before the next is the same shape as incremental development.
2. **Naming a design component and its frame.** One name for one concept is the content designer's rule and the coder's.
3. **Showing data as a natural progression of well-named graphs.** The nearest support found is the data-quality book. It says a reading depends on fit and clear annotation (`method/research-shape.md`).

## How to test it

Take one rule from a chair and strip its tool. Apply it to a second chair's real work. **If a check emerges that fails on honest work, the pattern is real for that pair.** If nothing emerges, say so on this page. The scope shape (`method/scope-cut.md`) is one such attempt, from the code chairs' planning habits to the Product Owner. Its first trial found one check that failed and was changed.

## What this page does not do

It does not add a rule or a gate. It does not claim that every practice transfers: **a rule that survives removing its tool is the only kind this page is about.**
