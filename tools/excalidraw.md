---
type: Tool
title: "Tool: Excalidraw"
description: "Excalidraw as a drawing tool GE can use: a hand-drawn whiteboard, and its official MCP server that streams drawings into a chat as an interactive app, hosted by the vendor or deployed by you; written from the project's own repositories, not from any machine, so what is read, what is documented and what is not run are kept apart"
status: draft
serves: [UX Designer, Design Engineer, Agile Facilitator]
card: none
generated: { by: agent:ge-knowledgecenter, at: 2026-12-08T18:30:00+01:00 }
sources:
  - resource: https://github.com/excalidraw/excalidraw-mcp
    title: "Excalidraw's own MCP App server, README read in full on 2026-12-08"
  - resource: https://github.com/excalidraw/excalidraw
    title: "The whiteboard itself, repository metadata and latest release read on 2026-12-08"
---

# Tool: Excalidraw

Audited 2026-12-08 by User Researcher against https://github.com/excalidraw/excalidraw-mcp (**partial**: the server's README read in full, both repositories' metadata, the whiteboard's latest release, and one Context7 lookup; **nothing was installed, connected or run, and no page of this library was written from any machine**).

Re-audit: 30 days — default, not measured (the server's last push is 2026-03-24 and the whiteboard's is the day of this reading, so the two clocks differ; the first should be measured on the next visit)

**Chair:** UX Designer — `Serves:` only; also the Design Engineer and the Agile Facilitator, who draw options for the Composer (`method/when-to-draw.md`). **No lever of the register is required by this tool**, and the chair's canon needs none (`tools/chair-levers.md`).

## Context7

| Field | Value |
|---|---|
| Library ID | `/excalidraw/excalidraw-mcp` for the server and `/excalidraw/excalidraw` for the whiteboard, resolved 2026-12-08, **not recalled** |
| Snippets · reputation · benchmark | server 266 · High · 61.56; whiteboard 1,392 · High · 65.78 |

A benchmark score is a dated reading: re-resolve rather than copy it forward. The lookup also lists a community server by an individual (531 snippets, High, 70.3), which is **not** the vendor's.

## What it is

**The whiteboard** is an open-source virtual whiteboard for sketching hand-drawn-looking diagrams, MIT-licensed, latest release v0.18.1 on 2026-04-21, 137 thousand stars, pushed the day of this reading. **The official server is a separate repository in the same organisation**, described as an MCP App: *a server that streams hand-drawn diagrams with smooth viewport camera control and interactive fullscreen editing*. An **MCP App** is an extension of the Model Context Protocol by which a server returns an interactive interface into the chat, not only text.

## Critical — read in the server's README

- **User Researcher** — **Where it runs is a choice with a privacy edge.** The README recommends a **remote server at the vendor's own address**, so what is drawn passes through the vendor; it also gives a local install (a downloadable extension or a build from source) and **a one-click deployment of your own copy to a hosting service**. *Documented, not run.*
- **User Researcher** — **It needs a client that supports MCP Apps.** The README names Claude, ChatGPT, VS Code and Goose among them and says another client can add it as a custom connector. **Whether the client this session runs on renders an MCP App is not determined.**
- **User Researcher** — **The repository carries no licence in its metadata** (the whiteboard is MIT). The README's links point at an earlier repository of an individual, so the address moved; **which repository is the source of truth is not determined here**.
- **User Researcher** — **A community server also exists** with its own agent skill, live, MIT, last push 2026-11-28, and the library's address list names it as the other route (`chairs/tool-visitor-address-list.md`). It is a different project and is not vetted here.

## Known issues

**Not read.** No issue tracker, Stack Overflow tag or friction was read for this page, so it carries **no defect or friction claim**. A re-audit that reads both is owed before this page is cited for what breaks.

## Limits — where this instrument stops

| Limit | Class |
|---|---|
| A drawing is the eye's judgement, not evidence | **reasoning** (`method/when-to-draw.md`) |
| The hosted route sends the drawing to the vendor | **tool**, a choice |
| Rendering depends on the client supporting MCP Apps | **tool**, not determined here |
| The server's last push is nine months before this reading | **tool**, a maintenance signal and not a verdict |

**What it is good for, stated plainly:** drawing the options for a layout or a structure as a hand-drawn sketch the Composer judges at a glance, with the drawing kept as a file. **What it is not for:** anything that must be true. A sketch carries proportion and order, not facts.

## What this page does not do

It does not say the tool is installed anywhere, run on any machine or recommended. **Whether to adopt it, and where its drawings are kept, are the Composer's.**
