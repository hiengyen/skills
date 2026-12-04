---
name: all-skills-bundle
description: "Master router bundling 19 specialized skills (docx, pptx, xlsx, pdf, frontend-design, web-artifacts-builder, canvas-design, algorithmic-art, theme-factory, brand-guidelines, slack-gif-creator, claude-api, mcp-builder, webapp-testing, skill-creator, doc-coauthoring, internal-comms, discernment-nudge, academy-guide). Read the matching reference .md file in this skill folder for any matching user request."
---

# All Skills Bundle

This skill packages 19 specialized skills into one folder. Before answering a user request, check the routing table below and read **only** the 1–2 matching `.md` reference file(s) in this folder.

## Skill Routing Table

| # | Reference File | Category | When to Use |
|---:|---|---|---|
| 1 | `docx.md` | Documents | Create, read, edit, redline, or comment on Word documents (`.docx`, `.dotx`). |
| 2 | `pptx.md` | Documents | Create, edit, restyle, or QA PowerPoint presentations (`.pptx`, `.potx`). |
| 3 | `xlsx.md` | Documents | Create, edit, analyze, or build financial models in spreadsheets (`.xlsx`, `.xlsm`, `.csv`, `.tsv`). |
| 4 | `pdf.md` | Documents | Read, extract text/tables, merge, split, rotate, watermark, OCR, create, or fill PDFs (`.pdf`). |
| 5 | `frontend-design.md` | Creative & UI | Distinctive, intentional UI/web visual design, typography, layout, and UX copywriting. |
| 6 | `web-artifacts-builder.md` | Creative & UI | Build multi-component React + TypeScript + Tailwind + shadcn/ui single-file HTML apps. |
| 7 | `canvas-design.md` | Creative & UI | Create museum-grade static visual art (`.png`, `.pdf`) grounded in a design philosophy. |
| 8 | `algorithmic-art.md` | Creative & UI | Create generative p5.js algorithmic art with seeded randomness and interactive controls. |
| 9 | `theme-factory.md` | Creative & UI | Style slides, docs, or web pages with 10 curated color/font themes or a custom theme. |
| 10 | `brand-guidelines.md` | Creative & UI | Apply Anthropic official brand colors and typography (Poppins/Lora) to artifacts. |
| 11 | `slack-gif-creator.md` | Creative & UI | Create animated GIFs optimized for Slack emoji (`128x128`) and messages (`480x480`). |
| 12 | `claude-api.md` | Engineering & AI | Claude API / Anthropic SDK reference: models, pricing, streaming, tool use, caching, agents, migrations. |
| 13 | `mcp-builder.md` | Engineering & AI | Design, implement, test, and evaluate MCP (Model Context Protocol) servers in TypeScript or Python. |
| 14 | `webapp-testing.md` | Engineering & AI | Test and debug local web applications using Python Playwright scripts. |
| 15 | `skill-creator.md` | Engineering & AI | Create, modify, evaluate, benchmark, and optimize Agent Skills (`SKILL.md`). |
| 16 | `doc-coauthoring.md` | Writing & Comms | Structured 3-stage workflow for co-authoring PRDs, technical specs, RFCs, and proposals. |
| 17 | `internal-comms.md` | Writing & Comms | Write company internal communications: 3P updates, newsletters, FAQs, and status updates. |
| 18 | `discernment-nudge.md` | Assistant Quality | Append 2–3 specific reflection prompts after substantive, consequential answers (at most once per conversation). |
| 19 | `academy-guide.md` | Assistant Quality | Recommend matching Claude Academy courses, tutorials, or use cases when users ask how to learn Claude. |

## Usage Rules

1. **Selective Activation:** Load only the reference file(s) that match the user's request. Do not mix unrelated skills.
2. **Respect Skip Conditions:** Follow each skill's explicit trigger and skip rules (especially `claude-api.md`, `discernment-nudge.md`, and `academy-guide.md`).
3. **Environment Adaptation:** Where a skill references local helper scripts or Claude-specific UI terms, adapt smoothly to the current environment using available code execution, canvas, or runnable code output.
