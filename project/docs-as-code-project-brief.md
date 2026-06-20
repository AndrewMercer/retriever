# Retriever — Docs-as-Code Pipeline Project Brief

> Seed context for the project. This is the durable design record: drop it into
> the project knowledge base so every new chat and Claude Code session starts warm.

**Project name:** **Retriever** — a retriever fetches; *retrieval* is exactly what
the search layer does. (Quiet nod to a certain golden retriever; safe for public use.)

## What this project is

A flagship **portfolio piece** to support Andrew's move into freelance work
helping teams set up and optimise documentation publishing pipelines.

- **Target market:** broad **docs-as-code / static-site publishing** — *not*
  DITA-specific. Structured-authoring / DITA experience sits underneath as the
  credibility anchor, not the surface pitch.
- **Why public + inspectable:** for pipeline work the artefact itself is the
  proof. The deliverable is a GitHub repo **plus** a live site a client can poke
  at. Show, don't tell.

## The concept — Option B (locked)

The site is **self-documenting**: it documents the building of a *complete*
docs-as-code pipeline, with an honest "AI in the loop" thread running through it.
The live site is its own proof — working search, downloadable PDF, green CI — and
the closing **reflection page** gives honest judgment on where AI helped and
where it didn't.

*Rejected alternative (Option A):* documenting a fictional CLI/product instead.
Set aside because B is more distinctive, lower invention overhead, and more
relevant to the exact clients being targeted. Don't re-litigate unless the build
hits a wall.

## Stack

- **Spine:** MkDocs + Material
- **Hosting / CI:** GitHub · GitHub Actions · GitHub Pages
- **Differentiators — in scope from the start, NOT "later":**
  - **Static search** — Pagefind (preferred, modern) or Lunr (known ground) *[open]*
  - **PDF output** — WeasyPrint-based MkDocs plugin
  - **Editorial quality gates** — Vale + markdownlint + link-check, run in CI
  - **CI/CD to Pages**, ideally with PR previews

The differentiators are the whole point — they're what make this read as
*pipeline engineering* rather than a themed blog. Strip them out and the project
collapses to the `mkdocs new` baseline.

## Information architecture (narrative journey)

A linear journey, ~8 pages. Merge or split as the build dictates.

1. **The setup** — repo, local Material running, *and a barebones live deploy*
   (pipeline real from day one)
2. **Authoring** — writing the Markdown; structure, voice, what AI flattens
3. **Build & theme** — `mkdocs.yml`, nav, Material config
4. **Search** — wiring in Pagefind (or Lunr)
5. **PDF output** — the print rendition
6. **Quality gates** — Vale + markdownlint + link-check
7. **CI/CD** — the real gated Actions workflow
8. **Reflection** — the money page

**Narrative twist:** the skeleton deploys *early* (page 1) but the proper CI page
comes *late* (page 7). Page 1's deploy is "hello world"; page 7 is the grown-up
gated workflow. That contrast is itself good narrative.

## Build order (local-first)

1. Local Material site running (`mkdocs serve`)
2. Barebones deploy live **early** — CI green, Pages serving a placeholder
3. Then iterate content and differentiators, one layer at a time
4. **Build-then-document loop:** build a stage, then document it while it's
   fresh. Pipeline and prose grow together — that's the whole trick.
5. Each layer should be a complete, shippable state. Guard against scope creep:
   "big" must not quietly become "never finished."

## Guardrails (non-negotiable)

- **Neutral content only.** No employer or client IP in the public repo —
  invented or open-licensed content only.
- **Andrew drives the build; Claude does NOT scaffold the whole thing.** The
  reflection page's value is Andrew's *real* experience of building it with AI
  assistance. If Claude builds it wholesale, there's nothing honest left to
  write. Claude's role here is the in-the-loop assistant (literally the subject
  matter) and a design/strategy sounding board — not the author of the repo.
- **Keep an AI-use scratch log** throughout: what was asked, what helped, what
  was wrong, what you'd never delegate. Raw ore for the authoring and reflection
  pages, and the genuinely original material.
- **Reflection page = editorial judgment, not hype.** It's what separates this
  from a tutorial. Keep notes for it the whole way through, not as an
  afterthought.

## Open decisions

- Search: **Pagefind vs Lunr**
- Exact PDF plugin and styling approach
- Vale style / config (base style + any custom rules)
- Final repo/site handle form (e.g. `retriever`, `retriever-docs`, or a qualified
  domain) — name itself is settled as **Retriever**

## Working split

- **Project chat sessions** = the design / strategy layer — thinking out loud,
  locking decisions, stepping back when the build hits a fork.
- **Claude Code sessions** = the hands-on build.
- This brief is the shared context that keeps both warm across sessions.
