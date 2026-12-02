---
type: Method
title: "Model cost figures — the vendor's list prices re-read on 2026-12-02, what the estate's own runs cost on each model, and what neither says (Product Owner, Software Architect, Agile Auditor)"
description: "What a session on each current model costs, in two layers kept apart: the list prices per million tokens for Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2 as the pricing page states them on 2026-12-02, including Haiku 5.5's price by prompt length and the rule that cached tokens count toward it; and the measured cost of the estate's own runs, five boxed readers at $0.025 on Haiku 5.5 against $1.214 on Opus 5.5 where list prices alone predict 40 times — one run each, estimates from the list and not bills, with Sonnet 5.5 and the thinker's call cost unmeasured or unexplained"
status: draft
card: none
serves: [Product Owner, Software Architect, Agile Auditor, Agile Facilitator, Software Engineer]
generated: { by: agent:ge-knowledgecenter, at: 2026-12-02T20:00:00+01:00 }
sources:
  - resource: https://platform.claude.com/docs/en/about-claude/pricing
    title: "Pricing, first-party, read in full 2026-12-02 through a fetch agent; the page shows no date"
  - resource: https://platform.claude.com/docs/en/about-claude/models/overview
    title: "Models overview, first-party, read in full 2026-12-02 through a fetch agent; the page shows no date"
---

# Model cost figures

Audited 2026-12-02 by Agile Auditor against https://platform.claude.com/docs/en/about-claude/pricing (the price table and the Haiku 5.5 rule, read in full the same day; the estate's measured runs are quoted from the Workshop's record and were not re-run).

Re-audit: 90 days — default, not measured (prices change with a model release, and no interval between price changes has been measured for this page).

Written 2026-12-02 for `GE-KnowledgeCenter#283`, from a fresh reader's question *which model for a small subagent, at what cost?*, which it could answer only in part. **Two layers, kept apart because they answer different questions:** what the vendor lists, and what the estate's own runs measured. **Neither is a bill.**

## The list prices

Per million tokens, in US dollars, as the pricing page states them on 2026-12-02:

| Model | Input | Output | Cache hit |
|---|---|---|---|
| Haiku 5.5, prompt up to 100,000 tokens | $0.10 | $0.50 | $0.01 |
| Haiku 5.5, prompt over 100,000 tokens | $0.50 | $2.50 | $0.05 |
| Sonnet 5.5 | $2 | $10 | $0.10 |
| Opus 5.5 | $4 | $20 | $0.20 |
| Fable 5.2 | $8 | $40 | $0.20 |

**What the table implies at list price, for a prompt under 100,000 tokens:** Sonnet 5.5 costs 20 times Haiku 5.5, Opus 5.5 costs 40 times, Fable 5.2 costs 80 times, on input and on output alike. The Batch API is half of each figure.

**Haiku 5.5 is the one model priced by prompt length.** A request over 100,000 tokens pays the higher row. The page says that **a request's prompt length counts all of its input tokens, including cache reads and cache writes**, and that a request over the threshold pays the higher price even when part of it is a cache hit. **Whether the higher price applies to the whole request or only to the tokens above 100,000 the page does not state**; its wording suggests the whole request, which is a reading and not a rule.

**A newer tokenizer produces about 30 % more tokens for the same text** on Claude 4.7 and later, Haiku 5.5 included, so a figure counted on an older model understates the newer one.

All four have a 1M-token context and a 128K max output (models overview). **The vendor's own guidance is to start with Opus 5.5 for most workloads and to move to Fable 5.2 for demanding reasoning, or when evals on Opus 5.5 at higher effort still fall short.**

## What the estate's own runs cost

From the Workshop's record, in order of how directly they compare. **The figures in the transcripts are estimates computed from list prices, not invoices**, and each is one run.

| Measure | Haiku 5.5 | Opus 5.5 | Source |
|---|---|---|---|
| Five boxed readers answering the standing measure's five questions, 2026-11-28 | **$0.025** | **$1.214** | `GE-Workshop#350`, the first run: about 1/48 |
| Five readers on a fresh set of questions, 2026-11-29 | $0.037 | not run | `GE-Workshop#350` |
| Drafts of the jam visits, per draft, 2026-11-29 to 12-01 | $0.006 to $0.022 | not run | `GE-Workshop#397` |
| A bell-woken session at wake, 2026-10-08 | about 43,000 prompt tokens, under the 100,000 threshold | not measured | `GE-Workshop#255` |

**The measured ratio, 48, is not the list ratio, 40.** Opus 5.5 cost about 20 % more than the list prices alone predict relative to Haiku 5.5 on the same task. **Nothing read explains it**: more tokens read or written by the larger model on the same questions is the likeliest cause and was not checked.

## What neither layer says

- **Sonnet 5.5 has no measured run**, only a list price. The middle tier is the gap, and the Workshop's plan runs it only if the two ends ever disagree.
- **The thinker's call cost is unexplained.** Nine calls of the Library's Auditorium cost 4,184 to 6,115 tokens each, against 68,000 to 70,000 recorded on 2026-11-03; the Workshop holds that discrepancy on `GE-Workshop#331`. **No figure for a thinker call on this page can be trusted until it closes.**
- **Quality is not here.** Cost per run says nothing about whether the answer is right; on the five questions Haiku 5.5 scored 5 of 5 and Opus 5.5 4 of 5 (`method/standing-measure.md`), which is one run and one scorer.
- **The plan the estate pays on is not these prices.** Subscription use is not billed per token; the figures are the price of the same work if it were.

## What this page does not do

**It recommends no model.** Which model fills which role is the Composer's per stack (`GE-Workshop#286`), and the judgement *never a cost choice* about the top tier, on `method/evidence.md`, is his. **It does not state the prices of retired or limited-availability models**, which the pricing page also lists.

## What would test it

Re-read the pricing page on the next model release and compare it row for row; and one run of the five questions on Sonnet 5.5, so the middle row has a measurement. Neither has been made.
