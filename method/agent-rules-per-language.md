---
type: Method
title: "Agent rules per language — the rule-and-its-enforcer shape of a project's agent file, and choosing a formatter and linter by a count and a toolchain default instead of a recommendation (Software Engineer, Software Architect, Agile Auditor)"
description: "A study of the Composer's pointer to a project's agent file whose twenty hard rules each name the command that enforces them, and of what a library of such rules per language would hold: the shape (a rule with no enforcer is a wish), a first table of formatter and linter by language with weekly download counts read from the package registries on one date, the toolchain's own tools where the language's organisation ships them, and the case of one tool adopted on a friend's word, read against the counts; a study that rules nothing, with one scan of the most-starred repositories of fifteen languages for an agent file and the tools they name, and the estate's own languages counted, and five TypeScript projects' agent files read in full with what they share: every rule names its check, baselines that only shrink, generated files listed by path"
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

Audited 2026-12-08 by User Researcher against https://github.com/tangency-labs/solidcraft/blob/main/AGENTS.md (**partial**: six agent files read in full (the Composer's pointer and five TypeScript projects); eight repositories read through the GitHub API; 732 repositories scanned for an agent file; download counts read from two package registries for one week; **no tool was installed or run, no agent file outside these six was read beyond a text search for tool names, and Go, Java, Ruby and the other families are counted but not read**).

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

## What the best-known repositories say, by language

**The Composer's idea, measured once:** *find the best repositories with these rules to map a code practice by language family* (Composer, 2026-12-08, untraced). **The scan:** for each of fifteen languages, the 50 most-starred non-archived repositories whose main language it is (the GitHub search, 2026-12-08, 732 repositories because Zig has 32), and whether each carries an `AGENTS.md` at the root of its default branch (the raw address answers 200). **281 of 732, 38 per cent, do.** The files were then searched, as plain text, for the names of known formatters, linters and test runners.

**Limits first, because they change how to read the table.** *Most-starred* is popularity, not quality, and the lists include collections of links (an *awesome* list per language) that are not code. *A file mentions a name* is not *the project enforces it*: the matching is by substring, so a Rust monorepo that mentions `go test` or a C++ project that names `pyright` counts, and those cross-language hits are visible below. Only the project's own rules say what it enforces. One run, one date.

| Language | Carry an agent file | Names that recur in those files (count of files) |
|---|---|---|
| Rust | 24 of 50 | `clippy` 15, `cargo fmt` or `rustfmt` 10, `cargo test` 16 |
| Python | 19 of 50 | `pytest` 10, `ruff` 6, `pre-commit` 6, `mypy` 2; **`black` none** |
| TypeScript | 32 of 50 | `vitest` 12, `tsc` 8, **`oxlint` 7**, `pre-commit` 6, `eslint` 5, `prettier` 4, **`biome` 2** |
| JavaScript | 18 of 50 | `eslint` 7, `prettier` 5, `vitest` 3, `tsc` 3 |
| Go | 31 of 50 | `go test` 18, `golangci-lint` 8, `gofmt` 5, `go vet` 4 |
| Java | 20 of 50 | `spotless` 8, `checkstyle` 5 |
| C++ | 23 of 50 | `clang-format` 5 |
| C# | 13 of 50 | `dotnet format` 2, `editorconfig` 2 |
| Ruby | 20 of 50 | `rubocop` 11 |
| PHP | 12 of 50 | `phpstan` 6 |
| Kotlin | 21 of 50 | `detekt` 3, `spotless` 3 |
| Swift | 15 of 50 | `swiftlint` 2, `swiftformat` 1 |
| Shell | 11 of 50 | `shellcheck` 4 |
| Dart | 11 of 50 | `dart format` 5, `dart analyze` 2 |
| Zig | 11 of 32 | none of the names searched recurred |

**What it shows.** (1) **Each language family has a visible default** in what its own projects write down: `clippy` and `cargo fmt` for Rust, `golangci-lint` and `gofmt` for Go, `rubocop` for Ruby, `phpstan` for PHP, `spotless` and `checkstyle` for Java. (2) **Python's files name `ruff` and never `black`**, which agrees with the registry count above. (3) **For TypeScript the agent files name `oxlint` (7) well ahead of `biome` (2)**, again agreeing with the registry order. **That is two independent measures pointing the same way**, though both are about popularity and neither is about fit. (4) **Test runners recur more than formatters**: the file most often says *how to check*, which is the shape the study found worth keeping.

**What it does not show.** Whether a rule is followed; whether the file was written by a person or by an agent (several of the most-starred carry files that are agent products themselves); which of these projects is a model to copy. The five best files of one family, TypeScript, are read in the next section; the other families are counted and not read.

## The estate's own languages

Read from the tracked files of four local clones on 2026-12-08, by extension (the fifth repository of the estate has no clone here):

| Repository | Mostly |
|---|---|
| The Library | Markdown 146, JavaScript modules 23 |
| The Workshop | Markdown 218, JavaScript modules 99, Astro 61, MDX 30, TypeScript 11, YAML 8, Python 7 |
| The tower | HTML 44, Astro 12, shell 11, Python 11, JavaScript modules 8 |
| The watcher | Markdown 355, Python 35, Astro 17, JavaScript modules 16, TypeScript 11 |

**No clone tracks a formatter or linter configuration file** (no Biome, ESLint, Prettier or Ruff file, no editor config, no shell-check file; the package manifests were not read for inline settings). **One has an agent file** (the Workshop's documentation site), and it has a `check` script that runs the Astro checker. **So the estate writes JavaScript modules, TypeScript, Astro, Python and shell, and enforces none of their style by a tracked file.** For those families the registry counts read the same day are: Astro's own checker 7.0 million weekly against 2.0 for the community Prettier plugin; `markdownlint-cli2` 3.4 million; and for shell the `shellcheck` and `shfmt` repositories are both live (last pushes 2026-12-03 and 2026-12-07). A table for them is the next step, not this page's.

## Five TypeScript files, read in full

**Chosen by popularity among the TypeScript projects that are not themselves agent products**, so a project with an established contribution process: n8n (25 KB), Playwright (11 KB), Supabase (7 KB), Immich (2.5 KB) and Angular (2 KB). Read on 2026-12-08, in full. Each row says what the file names; **the last column is what it enforces, in the file's own words, by a command or a check.**

| Project | Formatter and linter it names | The rule, and what enforces it |
|---|---|---|
| n8n | **Biome for formatting, Oxlint, Vize for Vue templates, ESLint for the node packages, lefthook hooks** | Layered ESLint configs, one per package kind; a CI *code-health* check rejects a package that turns a rule down, with existing debt in a baseline file that **only shrinks**; encryption rules enforced in CI and not silenceable by a disable comment |
| Playwright | ESLint and `tsc`, run together by one command | `npm run flint` before a PR and never before each commit; **import boundaries declared in `DEPS.list` files, checked by the same command**; every dependency version at least seven days old |
| Supabase | **`oxfmt` for formatting**, a lint step, `typos` | Lint ratchets (*warning counts cannot increase*); named exports only, *lint-enforced*; generated files never hand-edited, with a path list |
| Immich | None named: every task runs through one task runner | *Never hand-edit* a listed set of generated files; a CI job fails if the API clients are stale; a translation file kept key-sorted by a CI job |
| Angular | `pnpm lint` | Standalone components by default in tests; an *act, wait, assert* pattern instead of manual change detection |

**What the five (with SolidCraft's, six) share.**
1. **Every rule that matters names its check**, or points to the page that does. The two files that do not (Immich's *no comments*, Angular's test style) are the shortest.
2. **A baseline that only shrinks** (n8n, Supabase, SolidCraft): a check may be added to old code without failing it, so long as the count of exceptions never grows. **That is how a rule becomes enforceable on a codebase that already breaks it.**
3. **Generated files are listed by path and forbidden to hand-edit** (Supabase, Immich, SolidCraft).
4. **The file is split by directory**: a short root file and nested ones read before touching that folder (n8n, Immich, Supabase, SolidCraft).
5. **Two of the five name the newer tools** (n8n runs Biome, Oxlint and ESLint together; Supabase formats with `oxfmt`), Playwright names ESLint alone, and Immich and Angular name no tool; **none of the five names the most-downloaded pair, Prettier with ESLint, together.** So a count of downloads and what a large project writes down are not the same measure, and the second is the one an agent reads.

**Two rules that go against the usual agent default.** Immich forbids LLM-generated pull requests and agent-written titles, descriptions and comments. **Playwright revokes, by name, the attribution footers that coding agents add by default** (a `Co-Authored-By` trailer, a *generated with* line) *in every artifact*, and forbids pushing without an explicit instruction to push. **A project's own file wins over an agent's default in that project**; any instance of this estate working in such a repository should read the file before its first commit, which is the same discipline as reading a repository's template before opening a pull request.

## What a library of these rules would hold

**Not a verdict per tool: a method per language.** (1) Name the language's own tools first; if the organisation ships a formatter, that is the answer and the count is irrelevant. (2) Where there is a choice, record the count, its date and its limits, so a reader sees *how common* and *how recent*, never a bare *best*. (3) Write each rule as the file teaches: **the rule, then the command that enforces it**, so an agent runs the check and a reviewer sees the output. (4) Date every row: tool choices move inside a month.

**A project's agent file stays the project's.** The library holds the method and the per-language table; each repository keeps its own rules and enforcers, as this one's does.

## The test was run, 2026-12-11

The Workshop ran it on its own documentation site (`GE-Workshop#450`, comment 9403, read on the card; the site was not built or checked here). **Eight rules were written as rule-then-enforcer and each run once. Six name a runnable check; two do not**: a deployment target, and formatting and linting, for which no tool is configured. **One rule that does have an enforcer had been failing for three months unseen**, because no gate runs it (`GE-Workshop#464`). **The shape held** (two of eight is *a few*, so the stated weakening is not met), and it adds one thing the study had only argued: **an enforcer nobody runs enforces nothing.** One repository, one run.

## What this does not do

It rules nothing and ranks no tool. **It does not table the estate's languages beyond counting them**: Astro, shell and Markdown have counts and no row yet. It does not say a count is a choice, and it did not install or run any tool.

## What would test it

Take one repository of the estate in one language, write its agent rules in the file's shape (rule, then enforcer), run each enforcer once, and see whether any rule fails to name a runnable check. **A rule that cannot name one is the finding.**
