# GEO Citation Tracker

Track how often your brand gets **mentioned** and **cited** by AI assistants — ChatGPT,
Claude, Gemini, and Perplexity — when people ask questions in your category. When you're
missing from the answer, it diagnoses *why* and hands you a prioritized fix list.

This is **Generative Engine Optimization (GEO)** — the AI-answer analogue of SEO. As buyers
move from ten blue links to one synthesized answer, being absent from that answer means
losing the customer before you ever knew they existed.

> Domain-agnostic template. Replace the `YourBrand` / `CompetitorA` / `[category]`
> placeholders with your own and bring your own API keys.

---

## What it does

- **Mentions** — measures whether AI *names* your brand (plain mode, a stable baseline).
- **Citations** — measures whether AI cites *your pages* as sources (web-search mode).
- **Diagnostics** — when you're missing, runs 5 root-cause checks (content gap, competitive
  displacement, source gap, query intent, knowledge gap) and emits ranked recommendations.
- **Trends** — archives every run so you can watch the numbers move over time.
- **Context-aware detection** — won't count a false positive when your brand name collides
  with a common word or place.

---

## How it's built — the WAT framework

Three layers, so probabilistic AI handles reasoning while deterministic code handles execution:

- **Workflows** — plain-English markdown SOPs (what to do).
- **Agent** — an AI coding assistant (Claude Code / Codex) that reads a workflow and
  orchestrates the tools, handling failures.
- **Tools** — small, tested Python scripts that do the actual work.

See [`PROJECT_OUTLINE.md`](PROJECT_OUTLINE.md) for the full design.

---

## Quick start

```bash
# 1. Install
pip install -r requirements.txt

# 2. Add your API keys
cp .env.example .env        # then fill in your keys

# 3. Define what you track
#    config/queries.json  → your buyer questions, by funnel stage
#    config/brands.json   → your brand + competitors + matching rules

# 4. Run
python tools/run_citation_tracker.py --mode mentions     # baseline: who names you
python tools/run_citation_tracker.py --mode citations    # web search: who cites your pages

# 5. View
python tools/build_dashboard.py && open dashboard/index.html
```

---

## Configuration

**`.env`** (never commit this):
```
OPENAI_API_KEY=sk-xxxxxxxx
ANTHROPIC_API_KEY=sk-ant-xxxxxxxx
PERPLEXITY_API_KEY=pplx-xxxxxxxx
GOOGLE_API_KEY=AIzaxxxxxxxx
```

**`config/brands.json`** — tell it who you are and how to match you:
```json
{
  "primary_brand": "yourbrand",
  "brands": {
    "yourbrand": {
      "variants": ["YourBrand", "YourBrand Inc"],
      "required_contexts": ["[category]", "[signature feature]"],
      "exclude_if_present": ["[ambiguity term]"],
      "owned_domains": ["yourbrand.com"]
    },
    "competitora": { "variants": ["CompetitorA"] }
  }
}
```

The `required_contexts` / `exclude_if_present` lists power the name-collision filter — e.g. a
cookware brand "Aurora" counts only near kitchen terms, never near "city" or "borealis."

---

## Two audit modes

| Mode | Engines | Measures | Read it as |
|------|---------|----------|------------|
| `mentions` | plain (no web) | brand *named* in the answer | stable baseline, compare over time |
| `citations` | web-search / grounding | your *pages* cited as sources | a trend across runs (live web varies) |

Keep them separate so web-mode answers never move your mention baseline.

---

## Output

- **Console** — a per-run summary with two headline numbers: *any-engine reach* (cited by ≥1
  engine) and *average per engine* (the stricter, fairer figure).
- **Dashboard** — Mentions, Citations, Diagnostics, and Trends views.
- **Report** — a multi-sheet workbook archived per run.

---

## Gotchas (read before your first real run)

- **Model IDs churn.** A retired model 404s on every call and that engine silently reads 0% —
  looks like a brand problem, is a config bug. Verify model IDs live before a run.
- **A missing key silently drops an engine.** Print active engines up front; treat 0/0 as
  *missing data*, not a true zero.
- **Set a per-request timeout** (and disable the SDK's own retries) so one hung call can't
  stall a run for hours.
- **Resolve search-redirect URLs.** Some grounding tools return wrapper links, not real
  domains — resolve them (fall back to the result title) or your "who cited us" list fills with noise.

---

## Project structure

```
geo-citation-tracker/
├── tools/        # query engines, detect mentions, diagnose, aggregate, report
├── workflows/    # markdown SOPs the agent follows
├── config/       # queries.json, brands.json
├── tests/        # context-detection + aggregation tests
├── results/      # historical JSON (one file per run)
├── reports/      # generated reports
└── dashboard/    # static HTML dashboard
```

---

## Requirements

- Python 3.9+
- API keys for the engines you want to track (start with a subset — missing ones are skipped)
- An AI coding assistant (Claude Code or Codex) is recommended for the orchestration layer,
  but the tools run standalone.

---

## License

MIT — use it, fork it, make it yours.
