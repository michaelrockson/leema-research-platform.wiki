# Reddit Problem Discovery Service Wiki

## 1. What This Project Actually Is

This is not a Reddit scraper.

This is a **problem discovery system**.

The goal is simple:

> Turn noisy Reddit discussions into **validated, reusable problem insights**.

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

##### The flow looks like this:

1. **Ingress**

   * Pull posts + comments from selected subreddits
   * Auth handled properly via OAuth
   * No scraping hacks

2. **Process**

   * Clean text
   * Filter obvious noise
   * Run sentiment + heuristic checks

3. **Validate**

   * Send candidate problems to an LLM (Gemini)
   * Ask structured questions:

     * Is this a real problem?
     * Is it recurring?
     * Is it actionable?

4. **Egress**

   * Structured results not raw text dumps (still in the works)
   * Ready for Notion, DBs, dashboards or ranking systems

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
* **LLMs are evaluators, not decision-makers**

LLMs are used to *judge*, not to freestyle.

Each responsibility lives in the right place:

* Clients talk to external APIs
* Services contain business logic
* Pipelines orchestrate flow
* Engines run things

If something breaks, you know **where** and **why**.


## 5. Project Structure (Why It’s Laid Out This Way)

```
clients/     -> Thin API wrappers (Reddit, Gemini)
engines/     -> Runnable entry points (what you actually execute)
services/    -> Core logic (where thinking happens)
pipelines/   -> Step-by-step data processing flows
database/    -> Models + DB setup (SQLAlchemy)
utils/       -> Shared helpers, logging
config/      -> System Settings
```

This layout exists so:

* You don’t end up with god-scripts
* Each part can be tested independently
* New agents or pipelines don’t break existing ones


## 6. Tech Stack (Only What Matters)

* **Python 3.11+** — modern, stable, async-friendly
* **Reddit API (OAuth)** — official, not scraped
* **Gemini (Google LLM)** — problem validation
* **SQLAlchemy** — models and persistence
* **Structured logging** — observability over print spam
* **Env-based config** — no secrets in code

Nothing exotic. Nothing trendy for the sake of it.


## 7. Running the Project

### Prerequisites

* Python 3.11+
* Reddit API credentials
* Gemini API key

### Setup

```bash
git clone https://github.com/[your-username]/Reddit-Problem-Discovery-Service.git
cd Reddit-Problem-Discovery-Service
```

```bash
python -m venv .venv
.\.venv\Scripts\activate   # Windows
pip install -r requirements.txt
```

Copy env vars:

```bash
cp .env.example .env
```

Required variables:

```
REDDIT_CLIENT_ID
REDDIT_CLIENT_SECRET
REDDIT_USER_AGENT
GEMINI_API_KEY
NOTION_API_KEY
NOTION_DB_ID
EMAIL_ADDRESS
EMAIL_APP_PASSWORD
RECIPIENT_ADDRESS
```

> Keep secrets out of version control.
> Production = secrets manager, always.

### Run an Engine

Example: ingress.py

```bash
python engines/ingress.py
```

Each engine is intentionally **explicit**.
If you want something to run, you run it directly.


## 8. What This Is Not

* Not a UI tool
* Not a growth-hacking scraper
* Not an “AI generates business ideas” toy

This is **infrastructure** for discovering problems not pitching solutions.


## 9. What I Learned Building This

* How to design backend systems that don’t collapse as they grow
* How to treat LLMs as *components*, not magic
* How to structure long-running ingestion workflows
* How to integrate third-party APIs safely
* How to build systems meant to be extended, not rewritten

This project is more about **systems thinking** than Reddit itself.


## 10. Contributing

PRs are welcome if they:

* Improve signal quality
* Improve extensibility
* Add tests or examples
* Push the system forward (not sideways)

If you open a PR:

* Include tests **or**
* Include a short demo showing the change

No drive-by PRs.


## 11. Why This Exists (Final Note)

This project exists because **good ideas come from understanding pain** not brainstorming.

Reddit already has the data.
This system just makes it usable.
