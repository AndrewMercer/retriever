# Retriever — AI-in-the-Loop Writer's Log

Raw ore for the **Authoring** and **Reflection** pages. The whole point of Retriever
is the honest account of where AI helped and where it didn't — and that account is
only as good as the notes taken while it was fresh. So capture as you go; refine later.

**The discipline:** after each working session (project chat *or* Claude Code), jot a
quick entry. Keep it raw and honest — the bad takes and dead ends are the valuable
bits. Don't polish here; polishing happens on the actual pages.

**Per-entry prompts:**
- What was I trying to do?
- What did AI genuinely help with?
- Where did it fall short, mislead, or need steering?
- What would I never hand to it?

---

## Entries

### 2026-06-20 — Design & strategy phase (project chat)

**What was happening:** Scoping the whole thing from "should I freelance?" through to a
locked concept, stack, IA, name, and project setup. No build yet — pure design.

**Where AI helped:**
- Fast structuring of fuzzy decisions into clear forks (Upwork or not, niche width,
  flagship vs. mini-pieces, MkDocs vs. Sphinx, Option A vs. B). Good for laying
  trade-offs out quickly.
- Genuine pushback. On the self-documenting concept it argued *against* the idea —
  flagged the navel-gazing risk and the "no real product-docs sample" gap — rather
  than just agreeing. The call stayed mine.
- Divergent generation. The naming round threw out a wide spread fast; "Retriever"
  fell out of it and I recognised why it fit (breed = retrieval = the search feature).
  AI generated; I picked the one with meaning.

**Where it fell short / needed steering:**
- **Context dependence (the big one).** A scaffold plan drafted in a *separate,
  lower-context session* had quietly drifted — dropped the differentiators, shifted
  the concept. Same model, thinner context, a measurably worse plan. Both artifacts
  exist to compare. [Strongest reflection thread so far.]
- Confident specifics. AI states details (tooling, background facts) with full
  confidence; some needed sanity-checking before they hardened into the brief. Verify
  before anything goes in the record.
- Recall vs. verification. Current facts (Upwork fees, how Projects actually work, name
  availability) needed real searches, not the model's first confident answer.

**Deliberate guardrail set this session:** AI does *not* scaffold the build. Its role is
advisor and in-the-loop assistant, because the artifact's honesty depends on the build
being mine. (That decision is itself reflection material.)

---

### 2026-06-20 — First Claude Code session (setup phase)

**What was happening:** First hands-on session. Getting oriented in Claude Code, moving project files into the right folder structure, and starting to understand what the first build step actually requires.

**Where AI helped:**
- Explained the MkDocs + Material install clearly: both come from a single `pip install mkdocs-material` command, with `mkdocs` pulled in as a dependency. No separate installs needed.
- Identified the only system-level prerequisite: Python 3.8+ and pip. Nothing exotic.
- Outlined the two key commands (`mkdocs new`, `mkdocs serve`) and explained why we'd skip `mkdocs new` to keep the skeleton intentional.
- Explained the `requirements.txt` pin: just `pip freeze` after a happy local install, so CI matches exactly.

**Where it fell short / needed steering:**
- Nothing notable yet — early orientation questions with factual answers. The real test comes when we start building.

**Practical note:** Asked about Python before diving in — sensible checkpoint before assuming the environment is ready.

**On requirements.txt:** AI explained the purpose clearly before generating the file — pinning exact package versions so CI and anyone else running the project gets an identical environment. The explanation made the "why" obvious: without it, a future pip install might silently grab a newer version and break the build. For a portfolio piece where the pipeline is the point, a reproducible build is worth demonstrating explicitly. The file was generated from `pip freeze` rather than written by hand, which captures all transitive dependencies (not just the top-level ones you asked for), so the lock is complete.

---

### 2026-06-21 — First working site (setup phase continued)

**What was happening:** Got the skeleton site actually running. Created `mkdocs.yml`, the `docs/` folder, and placeholder pages for all 8 sections, then fired up `mkdocs serve` for the first time.

**Where AI helped:**
- Built the skeleton structure quickly — `mkdocs.yml` with Material theme, nav wired to all 8 pages, placeholder `.md` files. Mechanical work; got it right first time.
- Diagnosed a Python PATH problem without me having to leave the session. Python was installed but the Windows Store aliases were intercepting the `python` command. AI found the real install, explained why it was happening, and worked around it for the session.
- Flagged a notable warning from the MkDocs serve output: MkDocs 2.0 is coming with breaking changes and no migration path. Didn't panic or over-explain — just noted it and moved on. Good signal-to-noise.

**Where it fell short / needed steering:**
- The PATH fix was session-only. The underlying Windows Store alias problem still exists and will need sorting properly (via Settings > App execution aliases) when working from a desktop rather than a phone. AI couldn't resolve it fully because the settings UI isn't scriptable.
- Working from my phone added friction — couldn't open the browser to see the site myself. Had to take AI's word that the server started correctly. (It did, but worth noting the remote-session limitation.)

**First real build moment:** `mkdocs serve` ran and the site loaded. The 8-page skeleton is there, Material theme is applied, nav works. It's not much to look at — but the pipeline is real.

---

### 2026-06-21 — Understanding the GitHub/Pages/Actions stack

**What was happening:** Before setting up the GitHub repo, asked AI to explain how the three services fit together and why they matter for this project specifically.

**The picture as explained:**
- **GitHub** — cloud home for the repo. Public and inspectable, which is the whole point: the repo itself is part of the portfolio proof.
- **GitHub Actions** — automation triggered on every push. For Retriever: install Python, install dependencies from `requirements.txt`, run `mkdocs build`, publish output. Defined in a YAML workflow file that lives in the repo.
- **GitHub Pages** — free static hosting. Serves the built site at a public URL (`username.github.io/retriever`). No server to manage.

**The flow:**
```
push code → Actions builds the site → Pages publishes it → live URL updates
```

**Why it matters for this project:** The pipeline is the portfolio piece. A client looking at Retriever can see not just the docs, but *how* the docs are built and deployed — green CI badge, public workflow file, live URL. That's the proof that this is pipeline engineering, not just a themed blog. The `requirements.txt` pin from the previous session slots in here: it's what guarantees the Actions build matches the local build.

**Reflection thread:** The automated publish loop is also what makes the "build-then-document" discipline honest — every time a page is written and pushed, the live site updates. There's no separate deploy step to forget.

---

## Threads to develop on the Reflection page — keep these yours

Candidate arguments only. Don't let AI write the verdicts; that judgment is the whole
asset.

- **Context is the lever.** The low-context-plan drift vs. the warm-project version —
  the clearest evidence that AI output tracks the framing you give it.
- **Sounding board vs. author.** Where AI's pushback improved a decision, and where you
  had to overrule it.
- **Divergent AI, convergent human.** Generation is cheap; meaning and selection
  weren't delegable.
- **The honesty constraint.** Why you deliberately kept AI *out* of the build — and
  whether that turns out to be the right call.
