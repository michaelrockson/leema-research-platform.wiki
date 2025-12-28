# Reddit Problem Discovery Service Wiki

# 1. What This Project Actually Is

This is not a Reddit scraper.

This is a backend-first, composable problem-discovery system that works specifically with Reddit as the single input source. It turns noisy Reddit discussions into validated, reusable problem insights.

The goal:
> Turn noisy Reddit discussions into validated, reproducible problem insights that teams can act on.

Who this is built for:
- Founders looking for market problems
- Developers doing idea research
- Researchers studying real user pain

Instead of manually scrolling subreddits hoping to “notice” something interesting, this service:

* Pulls real discussions from niche subreddits
* Filters out low-signal content
* Analyzes sentiment and intent
* Uses an LLM to decide: *“Is this actually a real problem or just noise?”*
* Outputs structured data you can store, rank, and reuse later

This is built for:

* Founders looking for market problems
* Developers doing idea research
* Researchers studying real user pain

If you’re tired of “idea vibes” and want **repeatable problem discovery**, this is for you.

# 2. The Problem This Solves

Manual Reddit research is slow, inconsistent and hard to scale. High-signal issues are scattered across posts and nested comment threads, and it's hard to tell what is recurring, actionable, or just a one-off rant.

This system automates:
- Data acquisition from configured subreddits
- Signal filtering and sentiment/heuristic analysis
- LLM-backed validation to decide whether something is a real problem
- Packaging of validated findings into structured briefs for storage or delivery


# 3. High-level flow (Input / Process / Output)

The project is easiest to reason about as three layers:

- Input (acquisition)
  - Pull posts + comments from configured subreddits via the Reddit API
  - Implemented by `clients/reddit_client.py`, `services/ingress/`, and `engines/ingress.py`

- Process (analysis & validation)
  - Clean and filter text, run sentiment and heuristic checks and ask an LLM (Gemini) to evaluate candidate problems
  - Implemented by `pipelines/`, `services/core/` and `engines/core.py`

- Output (delivery)
  - Persist curated briefs to the local database, optionally render and email HTML summaries and (optionally) sync to Notion
  - Implemented by `services/egress/`, `engines/egress.py`, `database/`, and `utils/templates/`


# 4. Architecture Philosophy

- Backend-first and composable: small services and pipelines that can be replaced or extended independently.
- Deterministic pipelines: LLMs are evaluators that help judge candidate problems, not free-form generators that make final product decisions.
- Clear responsibilities: clients handle API calls, services contain business logic, pipelines orchestrate data flow, engines run the jobs.


# 5. Project structure (how it maps to the layers)

- `clients/` thin wrappers for external APIs (Reddit, Gemini)
- `services/ingress/` Reddit-specific ingestion and higher-level acquisition logic
- `pipelines/` step-by-step data processing flows (sentiment, filters, summarization)
- `services/core/` core business logic and LLM validation
- `services/egress/`  delivery logic (email rendering, storage, optional Notion)
- `engines/`  runnable entrypoints: `ingress.py`, `core.py`, `egress.py`
- `database/`  SQLAlchemy models & persistence
- `utils/` helpers, logging, templates (`utils/templates/card.html`)


# 6. Tech stack
- Python 3.11+
- Reddit API (OAuth)
- Gemini (Google LLM) client
- SQLAlchemy
- Jinja2 for email templates
- SMTP example using Gmail (app password)

This layout exists so:

* You don’t end up with god-scripts
* Each part can be tested independently
* New agents or pipelines don’t break existing ones

# 7. Environment Variables

Required (minimum to run Reddit ingestion + validation):
- REDDIT_CLIENT_ID
- REDDIT_CLIENT_SECRET
- REDDIT_USER_AGENT
- GEMINI_API_KEY

Optional / output-related:
- NOTION_API_KEY  (Notion sync is present but under review)
- NOTION_DB_ID
- EMAIL_ADDRESS
- EMAIL_APP_PASSWORD  (Gmail app password recommended)
- RECIPIENT_ADDRESS

Security: use a secrets manager for production and never commit secrets to source control.


## 8. How to run (Windows quick start)

1) Create & activate venv

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

2) Copy env file

```powershell
copy .env.example .env
```

3) Run engines in order (example)

```powershell
python engines\ingress.py
python engines\core.py
python engines\egress.py
```


## 9. Notes & current limitations
- The codebase is explicitly focused on Reddit; other platforms are not implemented.
- Notion sync exists in the code but is marked as "under review" in `services/egress/egress_service.py` treat it as optional and disabled until validated.
- `utils/templates/card.html` is required by the email renderer; missing templates will raise at runtime.
- SMTP example uses Gmail; use an app password and secure account settings.


## 10. Migration / refactor suggestion (non-breaking)
If you want clearer folder names (e.g., `input/`, `process/`, `output/`) without breaking imports, follow a shim-based approach:

1. Create new packages `input/`, `process/`, `output/` with `__init__.py` that re-export the existing modules (thin compatibility shims).
2. Update new code to import from `input`, `process`, `output` gradually.
3. Run tests/lint and update remaining imports incrementally.

This keeps runtime stable and avoids a single large rename.


## 11. Contributing
PRs welcome. Good contributions:
- Improve signal quality and filters
- Harden Notion and email egress (make optional at runtime)
- Add unit tests for pipelines and services
- Add a scheduler/CLI wrapper for automated runs

When opening a PR, include tests or a short demo showing the change.
