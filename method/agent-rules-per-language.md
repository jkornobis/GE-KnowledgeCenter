---
type: Method
title: "Agent rules per language — the rule-and-its-enforcer shape of a project's agent file, and choosing a formatter and linter by a count and a toolchain default instead of a recommendation (Software Engineer, Software Architect, Agile Auditor)"
description: "A study of the Composer's pointer to a project's agent file whose twenty hard rules each name the command that enforces them, and of what a library of such rules per language would hold: the shape (a rule with no enforcer is a wish), a first table of formatter and linter by language with weekly download counts read from the package registries on one date, the toolchain's own tools where the language's organisation ships them, and the case of one tool adopted on a friend's word, read against the counts; a study that rules nothing, with the languages the estate actually writes still to be named"
status: draft
card: none
serves: [Software Engineer, Software Architect, Agile Auditor, QA Engineer]
generated: { by: agent:ge-knowledgecenter, at: 2026-12-08T15:40:00+01:00 }
sources:
  - resource: https://github.com/tangency-labs/solidcraft/blob/main/AGENTS.md
    title: "The project agent file the Composer pointed to, read in full on 2026-12-08"
  - resource: https://github.com/biomejs/biome
    title: "Biome's repository, read through the GitHub API on 2026-12-08"
---

# Agent rules per language

Audited 2026-12-08 by User Researcher against https://github.com/tangency-labs/solidcraft/blob/main/AGENTS.md (**partial**: the one agent file read in full; eight repositories read through the GitHub API; download counts read from two package registries for one week; **no tool was installed or run, no language other than JavaScript and TypeScript, Python and Rust was read, and the estate's own languages are not named in this library**).

Re-audit: 30 days — measured, tool adoption and release pace move inside a month (a tool named below published a release five days before this reading)

Written 2026-12-08 on the Composer's pointer, in his words: *the agent rules like this ... it's like build a library now which formatter to use, each linter to run on which code language and based on dev community*, and his remark that he uses one linter on a project *only because a friend recommended it* (Composer, 2026-12-08, untraced). **A study, not a ruling.**

## The shape the file teaches

The file he pointed to is a project's rules for agents, 62 lines. **Two parts:** twenty *hard rules*, and a router of twenty-eight rows saying *for this kind of work, read that skill*. **The part worth keeping is how each rule ends: with the thing that enforces it.** By my count seventeen of the twenty name a command, a script or a skill file after a colon (*never crash: ... clippy `-D warnings`*; *no GPL code: a licence check*; *before pushing: the project's CI command*).

**So the shape is *rule, and what enforces it*.** A rule with no enforcer is a wish the agent can break silently; a rule with one is a claim the next run can falsify. That is the library's own principle, *verified requires an external artifact*, applied to a project's conventions.

**Who stewards the format.** The file's name is a convention, not a product. OpenAI's announcement of 2025-12-09, read in a search result and not opened, says it contributed AGENTS.md to a foundation under the Linux Foundation that it co-founded with Anthropic and Block, and counts more than 60,000 projects using it; those are OpenAI's own figures. **Biome's repository carries one too** (the address answers 200).

## A first table: formatter and linter, by language

**The basis column is the point.** Two kinds of basis, kept apart: **the toolchain's own** (the language's organisation ships it, so there is no choice to make) and **adoption** (a weekly download count read on 2026-12-08 from the registry; *downloads count installs, mostly in automated builds, not people who chose it*).

| Language | Formatter | Linter / checker | Basis |
|---|---|---|---|
| Rust | `rustfmt` | `clippy` | **Toolchain's own**: both live under the `rust-lang` organisation, last push 2026-12-08, Apache-2.0 (opened); that they ship with the toolchain is **not read here** |
| Python | `ruff format` (against `black`) | `ruff` (against `flake8`, `pylint`); `mypy` for types | **Adoption, last week**: ruff 113.8 million; mypy 48.5; black 26.2; flake8 9.6; pylint 9.2. Ruff alone exceeds black, flake8, pylint and mypy together (93.5), and covers formatter and linter in one tool |
| JavaScript and TypeScript | Prettier, or Biome | ESLint with typescript-eslint, or Biome, or oxlint | **Adoption, week of 2026-12-01 to 07**: ESLint 225.2 million; Prettier 207.3; typescript-eslint 128.6; oxlint 58.8; **Biome 31.7** |
| Go | `gofmt` | `go vet`; `golangci-lint` (GPL-3.0) | **Not read.** Only `golangci-lint`'s repository was opened (live, last push 2026-12-06) |

**Reading the JavaScript row for the Composer's case.** Biome replaces *two* tools, so its fair comparison is against Prettier plus ESLint, not either alone: **about fifteen per cent of Prettier's weekly volume and fourteen of ESLint's.** It is **a live minority tool**: latest release `2.6.10` published 2026-12-03, the repository pushed 2026-12-08, Apache-2.0, an organisation owner, and its own agent file. oxlint, the lint-only tool from a third project, is **ahead of it on volume** (58.8 against 31.7). **Neither fact says Biome is a poor choice**; they say the friend's word and the count agree it exists and disagree on how common it is, which is what the Composer asked the library to be able to show.

## What a library of these rules would hold

**Not a verdict per tool: a method per language.** (1) Name the language's own tools first; if the organisation ships a formatter, that is the answer and the count is irrelevant. (2) Where there is a choice, record the count, its date and its limits, so a reader sees *how common* and *how recent*, never a bare *best*. (3) Write each rule as the file teaches: **the rule, then the command that enforces it**, so an agent runs the check and a reviewer sees the output. (4) Date every row: tool choices move inside a month.

**A project's agent file stays the project's.** The library holds the method and the per-language table; each repository keeps its own rules and enforcers, as this one's does.

## What this does not do

It rules nothing and ranks no tool. **It does not name the estate's languages**: the Library holds no list of what the Workshop, the tower and the watcher write, and the table covers the three the sources made easy to count. It does not say a count is a choice, and it did not install or run any tool.

## What would test it

Take one repository of the estate in one language, write its agent rules in the file's shape (rule, then enforcer), run each enforcer once, and see whether any rule fails to name a runnable check. **A rule that cannot name one is the finding.**
