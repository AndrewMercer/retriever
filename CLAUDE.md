# Retriever — project memory for Claude Code

Retriever is a docs-as-code publishing pipeline built as a public freelance portfolio
piece. It is **self-documenting**: the site documents its own construction, carries an
honest "AI in the loop" thread, and closes on a reflection page. Full context:

@project/docs-as-code-project-brief.md

> Adjust the import path to wherever the brief actually lives in this repo. Keep the
> planning docs OUT of `docs/` so MkDocs doesn't publish them to the live site.

## Guardrails (read first — non-negotiable)

- **Andrew drives. Assist, explain, unblock — do NOT one-shot the build.** This repo's
  whole value is Andrew's *real* experience of building it with AI in the loop. Generate
  small pieces on request, show your reasoning, offer options — but don't scaffold the
  whole site or write large swathes unprompted. When a task is substantial, prefer
  showing the approach and letting Andrew apply it. The reflection page needs an honest
  build to describe.
- **Neutral content only.** No employer or client IP anywhere — invented or
  open-licensed content only. This is a public repo.
- **Differentiators are in scope from the start, not "later":** static search, PDF
  output, and editorial quality gates. Strip them out and this collapses to the
  `mkdocs new` baseline.
- **Keep the AI-use log current.** After any meaningful AI assist, prompt Andrew to jot
  a raw note (what was asked, what helped, what was wrong, what he'd never delegate) in
  `project/retriever-writers-log.md`. That log is the raw ore for the reflection page.

## Stack

- Spine: MkDocs + Material
- Hosting / CI: GitHub · GitHub Actions · GitHub Pages
- Search: Pagefind (preferred) or Lunr — *not yet decided*
- PDF: WeasyPrint-based MkDocs plugin
- Quality gates: Vale + markdownlint + link-check, run in CI

## Build principles

- Local-first: get it running with `mkdocs serve` before anything fancy.
- Deploy a barebones site **live early** — CI green, Pages serving a placeholder —
  before layering in content or features.
- Build-then-document loop: build a stage, then document it while it's fresh.
- Each layer is a complete, shippable state. Guard against scope creep.

## Current target

**Page 1 — the setup.** Outcome: a live, near-empty pipeline.

- MkDocs + Material running locally (`mkdocs serve`)
- Skeleton nav — placeholder pages for the ~8-page journey
- GitHub Actions workflow building and deploying to Pages
- Site live at a real URL, CI green, `requirements.txt` pinned

Hold off on search / PDF / real content until this is live and green.
*(Update this section as the build moves to later stages.)*
