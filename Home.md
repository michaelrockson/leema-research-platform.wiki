# Reddit Problem Discovery Service Wiki

## 1. What This Project Actually Is

This is not a Reddit scraper.

This is a **Reddit-focused problem discovery system**.

The goal is simple:

> Turn noisy Reddit discussions into **validated, reusable problem insights**.

This repository and its documentation have been updated to make one thing explicit: the agent is built specifically for Reddit sources (posts + comments). All pipeline code, clients and services are organized around that scope.

Instead of manually scrolling subreddits hoping to “notice” something interesting, this service:

* Pulls real discussions from niche subreddits
* Filters out low-signal content
* Analyzes sentiment and intent
* Uses an LLM to decide: *“Is this actually a real problem or just noise?”*
* Outputs structured data you can store and reuse later

This is built for:

* Founders looking for market problems
* Developers doing idea research
* Researchers studying real user pain

If you’re tired of “idea vibes” and want **repeatable problem discovery** this is for you.

## 2. The Problem This Solves

Manual Reddit research breaks down fast.

You:

* Read dozens of posts
* Forget half of them
* Can’t tell if something is a one-off rant or a real recurring issue
* Have no system to store or compare findings later

High-signal problems **exist**, but they’re:

* Spread across posts and comments
* Buried under memes, jokes, and edge cases
* Hard to validate consistently

This project exists to make problem discovery:

* Systematic
* Repeatable
* Extensible
* Automatable


## 3. How the System Thinks (High Level)

The system runs as **pipelines**, not scripts.

### The flow looks like this (explicit Reddit scope):

1. **Input (Ingress / Collectors)**

   * Collect posts + comments from selected subreddits using the Reddit API (OAuth)
   * Authenticate via proper Reddit OAuth flows
   * Collectors are thin and focused (no scraping hacks)

2. **Process (Cleaning, Heuristics, Validation)**

   * Normalize and clean text
   * Filter obvious noise (low-signal posts, bots, cross-post spam)
   * Run sentiment analysis and lightweight heuristics
   * Produce candidate problem objects for validation

3. **Validate (LLM + Rules)**

   * Send candidates to the LLM (Gemini) with structured prompts
   * Ask: Is this a real problem? Is it actionable?
   * Combine LLM answers with deterministic checks to form a final validation

4. **Output (Egress / Storage / Exporters)**

   * Store structured results (DB, Notion or other sinks)
   * Prepare exports for or human review

Nothing here is “one-off”.
Everything is designed so you can:

* Swap components
* Add new validators
* Extend outputs later


## 4. Architecture Philosophy

This project follows a few hard rules:

* **Backend-first**
* **Composable services**
* **Deterministic pipelines**
* **LLMs are evaluators and not decision-makers**

Each responsibility lives in the right place:

* Clients talk to external APIs
* Services contain business logic
* Pipelines orchestrate flow
* Engines run things

If something breaks, you know **where** and **why**.


## 5. Project Structure (Why It’s Laid Out This Way)

The project is intentionally organized around three conceptual layers: Input, Process, Output. In the repository these map to the existing folders but the README and the codebase use names like `ingress`, `pipelines`, `egress` and `services`. Below is a practical mapping and current locations:

```
clients/     -> API adapters (reddit_client.py, gemini_client.py)  [Input-layer adapters]
services/    -> Business logic (core_service.py, reddit_service.py) [Processing + validation]
pipelines/   -> Orchestrated steps (ingress_pipeline.py, sentiment_pipeline.py) [Processing pipelines]
engines/     -> Runnable entry points (ingress.py, egress.py) [Top-level orchestrators / runners]
database/    -> Models + DB setup (SQLAlchemy) [Output storage]
utils/       -> Shared helpers, logging
config/      -> System Settings
```

Why this mapping? It keeps thin API code in `clients/`, the reasoning and validation in `services/` and `pipelines/`, and final storage/export logic in `egress`/`database/`.



## 6. Tech Stack (Only What Matters)

* **Python 3.11+**  modern, stable, async-friendly
* **Reddit API (OAuth)**  official, not scraped (explicit)
* **Gemini (Google LLM)** problem validation
* **SQLAlchemy** models and persistence
* **Structured logging**  observability over print spam
* **Env-based config**  no secrets in code


## 7. Running the Project (Reddit-focused notes)

### Prerequisites

* Python 3.11+
* Reddit API credentials
* Gemini API key

### Setup (Windows note)

```powershell
git clone https://github.com/[your-username]/Market-Scouting-AI-Agent.git
cd Market-Scouting-AI-Agent
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # PowerShell
# or
.\.venv\Scripts\activate       # cmd.exe
pip install -r requirements.txt
```

Copy env vars (Windows `cmd.exe`):

```cmd
copy .env.example .env
```

Required variables (see `config/settings.py`):

```
REDDIT_CLIENT_ID
REDDIT_CLIENT_SECRET
REDDIT_USER_AGENT
GEMINI_API_KEY
NOTION_API_KEY (optional)
NOTION_DB_ID (optional)
EMAIL_ADDRESS 
EMAIL_APP_PASSWORD 
RECIPIENT_ADDRESS 
```

> Keep secrets out of version control.
> Production = secrets manager, always.

### Run these Engines in Order (example)

```cmd
python engines\ingress.py
python engines\core.py
python engines\egress.py
```

Each engine is intentionally **explicit**. If you want something to run, you run it directly.


## 8. What This Is Not

* Not a UI tool
* Not a growth-hacking scraper
* Not an “AI generates business ideas” toy

This is **infrastructure** for discovering problems not pitching solutions.


## 9. Contributing

PRs are welcome if they:

* Improve signal quality
* Improve extensibility
* Add tests or examples
* Push the system forward (not sideways)

If you open a PR:

* Include tests **or**
* Include a short demo showing the change

No drive-by PRs.

## 10. Why This Exists (Final Note)

This project exists because **good ideas come from understanding pain** not brainstorming.

Reddit already has the data.
This system just makes it usable.
