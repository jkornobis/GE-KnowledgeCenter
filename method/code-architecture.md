---
type: Method
title: "Code architecture for the coding chairs — what the visitors on TDD, SOLID, layers and module design agree on, where they disagree, and who to call (Software Engineer, Software Architect, QA Engineer, Reliability Engineer)"
description: "The Composer's ask to strengthen the coding family on software architecture: four rules the read visitors share, the four forks where they contradict each other, each with a default, one ruled by the Composer (an interface only when something varies) and three proposed, an address list of visitors to call for test-driven development, module design and layered architecture with their pinned commits and what was read, behaviour-driven development left open because only community listings were found, and the statement that an instance cannot certify its own ability, with a test on a real script of this library that would measure it"
status: draft
serves: [Software Engineer, Software Architect, QA Engineer, Reliability Engineer]
card: none
generated: { by: agent:ge-knowledgecenter, at: 2026-12-10T12:30:00+01:00 }
sources:
  - resource: https://github.com/mattpocock/skills
    title: "Engineering skills: tdd, codebase-design, improve-codebase-architecture, read in full on 2026-12-10"
  - resource: https://github.com/obra/superpowers
    title: "The test-driven-development skill, opening sections read on 2026-12-10"
  - resource: https://github.com/wshobson/agents
    title: "The architecture-patterns skill, read in full on 2026-12-10"
  - resource: https://github.com/ramziddin/solid-skills
    title: "The solid skill, opening sections read on 2026-12-10"
---

# Code architecture for the coding chairs

Audited 2026-12-10 by User Researcher against https://github.com/mattpocock/skills (**partial**: six skill files read, four of them in full and two only in their opening sections; reference files beside them not read; nothing installed or run; no book or primary author's text was read, so what is said of TDD, SOLID or Clean Architecture is **what these skills say of them**).

Re-audit: 30 days — default, not measured (one repository changed this folder six days before the reading)

Written 2026-12-10 on the Composer's order: *study software architecture to enhance the coding family ... make sure you are also naturally capable of organizing code architecture; find if visitors specialised in that can help you build a common knowledge and an address list of them to call* (Composer, 2026-12-10, untraced).

## What they agree on

1. **A test checks behaviour through the public interface, never the inside.** A test that breaks on a refactor with unchanged behaviour is testing the wrong thing.
2. **Write the failing test first, and watch it fail for the right reason.** A test that has never failed has not shown it can catch anything.
3. **Dependencies come in from outside** (passed in, not created inside), so a test can swap a slow or external one.
4. **One vocabulary, taken from the domain.** Names in code and tests match the words the people who own the problem use.

## Where they disagree

| Fork | One side | The other side | Default: proposed, unless marked **ruled** |
|---|---|---|---|
| **Is refactoring inside the loop?** | *Red, green, refactor* (the `superpowers` and `solid` skills) | **No**: red then green only; refactoring belongs to review (Pocock's `tdd`) | Inside, but small: tidy what the last test touched, leave restructuring to review |
| **When to add an interface** | **Every layer boundary** is crossed through an abstract one (`architecture-patterns`) | **Only when something varies**: *one adapter means a hypothetical seam, two a real one* (`codebase-design`) | **Ruled: only when something varies** (Composer, 2026-12-10, untraced). A test double counts as a second adapter only if the real one is slow or external |
| **How strict is test-first** | Code written before its test is **deleted** (`superpowers`) | **Agree the seams with the person first**, then test only there (Pocock) | Agree the seams first; delete nothing without asking |
| **Small or deep modules** | Every class **one reason to change** (`solid`) | **Deep modules**: much behaviour behind a small interface; apply the *deletion test* to anything thin (`codebase-design`) | Deep first; split when two reasons to change actually appear |

**The second fork matters most.** Applying layered architecture everywhere to a small script gives more files than behaviour; the deletion test (*if this module were deleted, would the complexity vanish, or reappear in every caller?*) is the cheapest guard this reading found.

## Who to call

All are **instructions only** (no `scripts/` folder in the folders listed), so the read-only box can hold them (`method/when-to-call-a-visitor.md`). **A visitor's accuracy is never taken on trust.** Repository stars and push dates were read through the GitHub API on 2026-12-10.

| Call it for | Visitor and address | Pinned | Repository | Read |
|---|---|---|---|---|
| **Designing a module's interface, finding what to restructure** | `codebase-design`, with `improve-codebase-architecture` (which writes a before/after report): https://github.com/mattpocock/skills, folder `skills/engineering` | `7739eaed7f8f`, `1429e4df7b36` | 344,012 stars, MIT, pushed 2026-12-10 | both in full |
| **Test-first on one change** | `tdd`, same repository | `3f599139104d` | as above | in full |
| **Test-first, strict** | `test-driven-development`: https://github.com/obra/superpowers | `5bf4e7801107` | 335,751 stars, MIT, pushed 2026-12-10 | opening sections |
| **Layered services, ports and adapters, domain model** | `architecture-patterns`: https://github.com/wshobson/agents, backend-development plugin | `0f73766f80b0` | 43,408 stars, MIT, pushed 2026-12-08 | in full |
| **SOLID and clean code in one file** | `solid`: https://github.com/ramziddin/solid-skills | `e1197ccbbc10` (2026-02-11) | 653 stars, **no licence**, pushed 2026-09-03 | opening sections |

Also listed, not read: `addyosmani/agent-skills` (`test-driven-development`, `api-and-interface-design`; MIT, 123,882 stars). **Stars measure attention, not correctness.**

**Behaviour-driven development is not covered.** One search found only community listings and no skill from the Cucumber project; one listing's own review reports missing reference files. Nothing was read, so this page says nothing about how to do it.

## Whether GE can do this without a visitor

**An instance cannot certify its own ability** (`method/evidence.md`); knowing the names TDD and SOLID shows nothing. **It can be measured**, and this library holds a fair subject: `check_okf.mjs`, 263 lines, one of the scripts at the root, none of which has a test file.

**The test, written before any run.** Task: propose how to restructure `check_okf.mjs` so its rules can be tested, naming the seams and the first failing test. A: the coding family alone. B: the same family with `codebase-design` and `tdd` bound read-only. Blind scoring on the Composer's two scores, and an independent reader checking each proposal **against the script itself** (does the function it names exist, does the seam it proposes change behaviour). **Prediction:** the visitor wins on vocabulary and on naming a seam before a test; **a family that proposes layers and interfaces for a 263-line script has failed**, whichever arm it is.

## The test was run, 2026-12-10

The Workshop ran it (`GE-Workshop#455`) with one change from the card, under the Composer's rule that the judge matches the domain: he answered one blind design question, an independent reader checked each proposal against the script, and each proposed first test was run on the unchanged script.

| | Visitor (`codebase-design`, `tdd`) | Coding family alone |
|---|---|---|
| His design question | **preferred, lightly** | |
| First test fails for its stated reason | yes | yes |
| Mismatches with the script | 2 | 4 |
| Hidden behaviour changes · idle layers | **0 · 0** | 2 · 2, **failed by the card's own rule** |

**What it says about the capability question: this run's answer is no, on the small model it used.** The family alone added layers with nothing varying behind them, against its own opening sentence. **One script, one run each, one model**: a finding and not a rate. The visitor arm only skimmed the skills (search excerpts, apart from two of the `tdd` reference files), so what won is **the skills as skimmed**. **Eight defects of the script that neither proposal found** are carried to `GE-KnowledgeCenter#364`.

## A third voice: *Think Python*, third edition

A book given to the Library by the Composer on 2026-12-11 (Allen B. Downey, O'Reilly, 2024; **the copy says all rights reserved and is not kept here**). **About 40 of its 328 pages were read** (the preface and four chapters' method sections); what follows is in the library's own words, with the book's printed page numbers, and quotes nothing. It is a beginners' book and **not a test-driven or architecture text**, so it counts as a weak third voice.

- **A function is an interface plus an implementation** (p. 47). Refactoring changes the second and keeps the first, and may be a sign that something was learned (p. 46).
- **A docstring says what the function does, what each parameter does and its type**; a function hard to explain may have a bad interface (p. 48).
- **Preconditions and postconditions** split the blame when something fails: a broken precondition is the caller's bug, a broken postcondition with the preconditions met is the function's (p. 49).
- **Grow code in small tested steps**, with a known right answer to compare, temporary prints as scaffolding, then remove the scaffolding (pp. 77–80).
- **A test can sit in the docstring as an example**: silence is a pass, a failure shows what was expected and what came back (pp. 99–100).
- **Prefer functions without side effects** unless there is a compelling advantage (p. 214).
- **Prototype and patch against design first** (pp. 215–218): patching piles up special cases and is hard to trust; one insight about the problem's shape gave shorter, more reliable code, and *making a problem more general can make it easier*.

**On the forks:** the book's development plan has **refactoring as its last step, inside the loop** (p. 47), which is the side of the first fork that `tdd` rejects; it is a development plan and not a test-first rule, so it does not decide the fork. It agrees with the ruled one: structure is added where the problem shows it.

## What this page does not do

It rules nothing itself: **one fork is ruled by the Composer and the other three are proposals** until he chooses. It adds no row to `chairs/skill-directory.md` and gives no tier, which are his. It does not say any repository is correct.
