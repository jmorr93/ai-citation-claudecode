# ai-citation-claudecode
Using claude code program your own query tracking, mention and citation dashboard so you know how and when your brand is mentioned. 

# Build an AI Citation Tracker with Claude Code or Codex

A step-by-step guide to standing up your own "are we showing up in AI answers?" tracker —
the same system this repo implements. It measures how often a brand is **mentioned** and
**cited** when people ask AI assistants (ChatGPT, Claude, Gemini, Perplexity) questions in
your category, and surfaces *why* you're missing when you are.

**Time to working v1:** ~1–2 hours with an AI coding agent. **Cost:** a few dollars of API
spend per audit.

---

## The architecture (WAT): why it stays reliable

Three layers, separated on purpose:

- **Workflows** — plain-English markdown SOPs in `workflows/` (what to do, step by step).
- **Agents** — the AI coding assistant (Claude Code / Codex). It reads a workflow, calls the
  right tools in order, handles failures, asks when unsure. It *orchestrates*; it doesn't
  do the math.
- **Tools** — deterministic Python scripts in `tools/`. They do the actual work (query
  engines, score responses, aggregate, build the dashboard).

**Why it matters:** if the AI does every step directly, accuracy compounds downward (five
90%-accurate steps ≈ 59% success). Push execution into testable Python and the agent stays
in its lane — reasoning and coordination — where it's strong.

---

## Prerequisites

- Python 3.9+ and `pip`
- API keys for the engines you want to track: OpenAI, Anthropic, Google (Gemini),
  Perplexity. (You can start with a subset.)
- Claude Code or Codex installed.

---

## Step 1 — Scaffold the project

Tell your agent: *"Set up a WAT-structured project with `tools/`, `workflows/`, `config/`,
`data/results/`, and a `dashboard/` folder. Add a `CLAUDE.md` (or `AGENTS.md`) describing the
WAT architecture so you reload the rules each session."* Commit early.

```
config/queries.json     # the questions you track, grouped by funnel stage
config/brands.json      # your brand + competitors, with matching rules
tools/                  # the deterministic scripts
data/results/           # one JSON per audit run (your source of truth)
dashboard/              # static HTML + generated data.js
workflows/              # markdown SOPs
```

## Step 2 — Define what you measure (`config/`)

- **`queries.json`** — 20–30 real buyer questions, split into awareness / consideration /
  decision. Mix generic ("best luxury outdoor grills") with branded ("is X worth it").
- **`brands.json`** — your brand name + variants, your competitors, and **disambiguation
  rules**. (Critical lesson: "Kalamazoo" is also a city. Add `required_contexts` like
  "grill, outdoor kitchen" and `exclude_if_present` like "Michigan, university" so a city
  mention isn't counted as a brand mention.) Add `owned_domains` (e.g. `yourbrand.com`) so
  the tracker can tell *your* cited pages from third-party ones.

## Step 3 — Wire API keys (`.env`)

```
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
GOOGLE_API_KEY=...
PERPLEXITY_API_KEY=...
```

Never commit `.env`. Engines with a missing key are simply skipped (see Pitfall #2).

## Step 4 — Build the engine wrappers (`tools/`)

One function per engine, each returning a uniform `{"text": ..., "sources": [...]}`. Ask your
agent to write a thin client per provider. **Two modes** are worth supporting from day one:

- **Plain mode** (no web) → measures **mentions** (brand named in the answer). Stable,
  comparable over time.
- **Web mode** (web search / grounding tools) → measures **citations** (your *pages* cited
  as sources). Run as a *separate* audit so it doesn't move your mention numbers.

> 🔑 **Have the agent verify model IDs and tool APIs live before trusting them.** Model
> names churn. Ask it to "list available models from the API and confirm a test call
> succeeds" rather than hard-coding from memory.

## Step 5 — Run an audit

```bash
pip install -r requirements.txt
python tools/run_citation_tracker.py --mode mentions     # the baseline
python tools/run_citation_tracker.py --mode citations    # who cites your pages
```

Each run writes `data/results/YYYY-MM-DD-<mode>.json` and refreshes the dashboard.

## Step 6 — See it

```bash
python tools/build_dashboard.py     # flattens results into dashboard/data.js
open dashboard/index.html
```

Tabs: **Mentions** (who names you + accuracy), **Citations** (which of your pages get cited,
per engine), **Diagnostics** (per-AI root cause when you're missing), plus a trend view.

---

## Common failure points (learned the hard way)

1. **Deprecated model IDs (silent 0%).** A retired model (e.g. `gemini-2.0-flash`) returns a
   404 for *every* call, so that engine shows 0% — looking like a brand problem, not a config
   bug. **Fix:** have the agent list current models from the API and smoke-test one call
   before a full run. Log model swaps in a changelog.

2. **Missing API key = silently skipped engine.** No key → the engine drops out and your
   "overall" number quietly covers fewer platforms. **Fix:** print which engines are active
   at the top of every run; treat a 0/0 engine as *missing data*, not a real zero.

3. **Reasoning models return empty text.** Newer reasoning models can spend the whole token
   budget thinking and return `""`. Guard with `content or ""` so it doesn't crash, and know
   those count as "not mentioned."

4. **Hung requests stall the whole run.** Without a per-request timeout, one stuck call can
   hang for *hours*. **Fix:** set an explicit client `timeout` (e.g. 600s) and `max_retries=0`
   so your own backoff is the single retry authority. This took one of our runs from 4.7
   hours back to ~25 minutes.

5. **Web mode changes your mention rates.** Turning on web search makes answers different
   from plain mode, breaking comparison with history. **Fix:** keep two separate audits —
   plain for mentions, web for citations — and never mix them.

6. **City/brand-name collisions.** Plain string matching over-counts. Use context windows
   with required/excluded keywords (Step 2).

7. **Search-redirect URLs instead of real domains.** Some engines (Gemini grounding) return
   wrapper/redirect links, not the source domain. **Fix:** resolve the redirect *and* fall
   back to the result's `title` (which carries the real domain) if resolution times out —
   otherwise your "who's cited" list fills with `vertexaisearch...` noise.

8. **Live-web citation rates vary run-to-run.** Web-grounded results reflect the live web, so
   a single run's citation rate is noisy. **Read the trend across audits, not one number.**

9. **Grounded vs. ungrounded isn't apples-to-apples.** Perplexity/Gemini search the web;
   plain ChatGPT/Claude don't. Lower rates there partly mean "no web access," not "absent."

10. **Optimistic "any-engine" headline.** Counting a query as a win if *any* engine mentions
    you inflates the topline. Report a stricter **average-per-engine** number alongside it.

---

## Tips for driving the AI agent

- **Make it brainstorm, then plan, then build.** Spec → plan → implement beats "just code it."
- **Demand TDD on the tools.** Deterministic scripts should have tests; the agent will follow
  if you ask. They're your safety net for later refactors.
- **Tell it to verify live, not from memory** — model IDs, SDK tool shapes, response fields.
- **Keep a changelog** of model swaps and methodology changes so dashboard trends are
  attributable.
- **Review before big spend.** Audits cost money and time — have the agent confirm scope and
  do a one-query smoke test before a full 25×N run.
